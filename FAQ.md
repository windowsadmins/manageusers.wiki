# FAQ

Questions a shared-Mac administrator asks in the first week.

### Is this the Windows equivalent of my "delete home directories older than N days" script?

Yes, with one structural difference. On macOS a home directory is a directory; on
Windows a profile is a directory **plus** a `ProfileList\<SID>` registry entry
plus per-SID state, and the two halves must be removed together or the next logon
gets a temporary profile. ManageUsers uses the supported `DeleteProfileW` API for
this, and has a dedicated pass that repairs half-deleted state left behind by
hand-rolled scripts. See [Architecture](Architecture#profile-deletion-strategy).

### What timestamp is "last used"? Is it equivalent to `last` on macOS?

No. It is `LocalProfileLoadTime` from the profile's registry key — the last time
Windows **loaded** the profile. It is not a SAM `lastLogon` value, not a logoff
time, and not derived from an event log. For stale profiles with no registry
entry, it falls back to the newest modification time among the immediate children
of the profile folder, excluding registry hive files. Details in
[Selection Logic](Selection-Logic#the-timestamps).

### And "created"? Surely that's the account creation date?

No — it is the NTFS creation timestamp of the **profile folder**. Re-imaging,
profile migration, folder copies and restores all move it. If neither the profile
folder nor `C:\Users\<name>` exists, creation date falls back to *now*, so the
account reads as zero days old and the retention pass will never delete it.

### Can I use wildcards in the exclusion list, like `svc-*`?

No. Exclusions are **exact, case-insensitive string matches**. `svc-*` protects
an account literally named `svc-*`. This is the single most dangerous wrong
assumption you can make with this tool — one line per account, spelled exactly.
See [Exclusions](Exclusions#matching-semantics--read-this-first).

Confusingly, the policy `match:` criteria in the same file **are** regexes.
Different mechanism, different semantics.

### Is there a real dry-run mode?

`--simulate` suppresses account deletion, profile deletion and recycle-bin
clearing, and reports every decision with `_SIMULATED` audit actions. But two
paths have no simulate guard and run for real: the **orphan pass** (which
`net user /delete`s any non-excluded account with no profile) and the
**login-screen hide** registry write. Set your exclusions correctly *before* the
first dry run. See
[CLI Reference](CLI-Reference#what---simulate-does-not-cover).

### Why would it delete an account that has never been used?

Two reasons, both by design:

1. An account with **no profile at all** is removed by the orphan pass with no
   age check whatsoever. That is what catches provisioning leftovers — and also
   what catches a service account you forgot to exclude, or an account created
   yesterday for a first logon next week.
2. Under `login_and_creation`, a never-logged-in account is treated as infinitely
   stale on the login half of the test, so only its creation age decides.

### Are domain or Entra ID accounts deleted?

No directory object is ever touched. ManageUsers is purely local: it enumerates
the local SAM and the local `ProfileList`. What it *does* remove is the **cached
Entra ID profile** left on a shared device — `ProfileList` entries under
`S-1-12-1-…` with no local account behind them. Those are the bulk of what
accumulates on a shared Windows lab machine.

### What protects the account that's currently signed in?

Two guards. The console user reported by `quser` is added to the exclusion set at
the start of the run, and at deletion time the account is re-checked for an
`Active` session — if it has one, the deletion is **deferred** into
`Sessions.yaml` and retried next run rather than executed. Both guards parse
English `quser` output and can miss on a localized system or with a truncated
user name.

### Does it protect administrators, SYSTEM and service accounts?

`SYSTEM`, `LOCAL SERVICE` and `NETWORK SERVICE` are never in scope — profile
enumeration only considers SIDs starting `S-1-5-21-` or `S-1-12-1-`, and account
enumeration filters to normal user accounts. Local **administrators** are
protected by default via `delete_admins: false`, checked against real
Administrators group membership. `Administrator`, `Guest`, `DefaultAccount`,
`WDAGUtilityAccount` and `defaultuser0` are hardcoded exclusions. Everything else
— including your SSH and agent accounts — is your responsibility to list.

### What gets left behind after a profile is deleted?

Scheduled tasks registered under the account, cached credentials / IdentityStore
entries, BitLocker key protectors, the `SpecialAccounts\UserList` hide entry, and
the empty `$Recycle.Bin\<SID>` folder itself. Locked files can also leave a
partial profile folder, which is retried on the next run. The full list is in
[Selection Logic](Selection-Logic#what-is-not-cleaned-up).

### Recycle bins? My Mac tooling never had to think about this.

On Windows a user's deleted files live in `<volume>:\$Recycle.Bin\<SID>` on the
root of **every** volume, outside the profile. Deleting a profile leaves them
there, unattributable, forever. ManageUsers clears a SID's bins as part of
removing its profile, and sweeps bins whose SID no longer appears in
`ProfileList` at the end of every run. Only the contents are deleted; the folder
belongs to Windows.

### Can I test a policy rule without touching a real device?

Partly. `--inventory <path>` lets you evaluate against an arbitrary
`Inventory.yaml`, so you can confirm which rule matches. Combined with
`--simulate` that gives you the policy decision safely. The account and profile
inventory always comes from the live machine — there is no way to simulate a
different fleet of accounts.

### It says "using built-in defaults". What is running?

A live 28-day `login_and_creation` policy with end-of-term dates of 30 April,
31 August and 31 December, and no exclusions beyond the five built-ins. That is
the fallback for a missing config **and** for a config that fails to parse — a
YAML syntax error silently discards your exclusion list. Always confirm
`Loaded N policy rule(s) from Config.yaml` after a config change.

### Why is one of my devices deleting things when I set `duration_days: -1`?

`-1` stops the retention pass and the stale-profile pass. It does not stop the
orphan pass (accounts with no profile) or corrupt-profile remediation (dangling
`ProfileList` entries, folders missing `NTUSER.DAT`) — both ignore retention
entirely, because both states break the next logon. The only complete off switch
is removing the scheduled task.

### `force_at_end_of_term` on my default policy does nothing.

Correct. It is parsed but never acted on — the end-of-term branch exists only
inside the rule-matching loop. Only a device that matches a named rule with
`force_at_end_of_term: true` can force-delete.

### The README says `area` and `room` are OR'd. Which is right?

The code, which ANDs every specified criterion. See
[Selection Logic → Rule matching](Selection-Logic#rule-matching).

### Why are my release downloads unsigned?

By design. The release workflow strips the signing certificate from the package
metadata before building, so no signing material ever touches a public runner.
Sign the binaries and MSIs with your own certificate before deploying, or build
from source with `build.ps1`, which signs and verifies as part of the build.

### Can two copies run at once?

No. A `Global\ManageUsers` mutex makes it machine-wide exclusive; a second
instance exits with code `2`. A manual run started while the scheduled task is
mid-run will simply fail with that code.

### Does exit code 0 mean everything worked?

It means the process completed. Individual deletion failures do not change it —
a device where every profile delete is failing on locked files still exits `0`.
Watch the audit log for `_FAILED` actions, not just the task result. See
[Logging and Auditing](Logging-and-Auditing).

### Where is the log file? It used to be one flat file.

Operational output now goes into a per-day directory:
`C:\ProgramData\ManagedUsers\logs\<yyyy-MM-dd>\manageusers.log`, with a
structured `events.jsonl` beside it carrying the same entries one JSON object per
line. The audit log did not move — it is still
`C:\ProgramData\ManagedUsers\logs\manageusers.audit.log` at the root, because it
has to outlive the day directories. There is no fallback to the old flat path;
if you have a monitoring rule pinned to it, repoint it. Details in
[Logging and Auditing](Logging-and-Auditing).

### How long are logs kept?

Day directories are deleted whole once they are more than 30 days old, checked at
the start of every run. Within a day, `manageusers.log` rotates at 10 MB keeping
five generations; `events.jsonl` is not size-rotated and grows until its day
directory ages out. The audit log is exempt from the age sweep entirely and is
capped only by the same 10 MB / five-generation rotation, so it is the only file
that can hold years of history.

### How do I turn up logging when something is wrong?

You cannot, and you do not need to. There is no `--verbose`, no `--debug` and no
log-level config key; every account evaluated is already logged with its
timestamps and the reason it was kept or deleted. If a run is confusing, run it
with `--simulate` and read the decisions rather than looking for hidden output.

### Where do I start?

[Safe Deployment](Safe-Deployment). Then [Exclusions](Exclusions). Then a dry
run.
