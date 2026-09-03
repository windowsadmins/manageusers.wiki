# Logging and Auditing

Two log files, both plain text, both in `C:\ProgramData\ManagedUsers\logs`.

| File | Contents |
|---|---|
| `manageusers.log` | Everything — every evaluation, every skip, every warning, plus a mirror of every audit entry |
| `manageusers.audit.log` | Only deletion decisions and outcomes. This is the file you keep. |

Every audit entry is written to **both** files. The audit log exists so that
"which accounts were deleted, when, and why" survives after the noisier
operational log has rotated away.

## Line format

```text
[yyyy-MM-dd HH:mm:ss] LEVEL message
```

Local machine time, no timezone offset, level left-padded to five characters.

```text
[2026-02-27 03:00:04] INFO  ManageUsers starting
[2026-02-27 03:00:05] WARN  Could not resolve SID for olduser — skipping
[2026-02-27 03:00:09] ERROR Verification failed — user student2 may not be fully deleted
```

Levels are `INFO`, `WARN` and `ERROR`. Audit entries are always written at
`INFO`, with the message shaped as `ACTION | key=value key=value`.

There is **no verbosity switch**. The tool logs every account it evaluates and
its reason for keeping or deleting it, at all times.

## Rotation

| Property | Value |
|---|---|
| Trigger | File size above 10 MB, checked once at process start |
| Generations kept | 5 (`manageusers.log.1` … `manageusers.log.5`) |
| Scheme | `.N` shifts to `.N+1`, oldest dropped, current file becomes `.1` |
| On rotation failure | Logging continues by appending to the oversized file |

Both files rotate independently under the same rules. Retention is size-based
only — nothing is discarded by age. A device that deletes a handful of accounts a
week will hold years of audit history; a device thrashing with warnings will not.
If audit history matters to you, ship the audit log off the device.

## Legacy log migration

Earlier releases wrote to `C:\ProgramData\Management\Logs\ManageUsers.log` and
`ManageUsers.audit.log`. On the first run of a current build, if the new file
does not exist and the old one does, the old file and its rotated generations are
**moved** to the new location. The migration is best-effort; a failure leaves the
old files alone and starts fresh at the new path.

## Audit action catalogue

Grep these strings. They are the contract.

### Run boundaries

| Action | Detail fields |
|---|---|
| `RUN_START` | `mode=` simulate\|live, `force=`, `usage=`, `policy=` the resolved policy, `endOfTerm=` |
| `RUN_SUMMARY` | `mode=`, `removed=` count, `items=[…]` the names removed this run |

### Decisions

| Action | Meaning |
|---|---|
| `DELETE_DECISION` | An account or profile was selected for deletion. The `reason=` field states which strategy fired and the observed ages, e.g. `created 61d ago, last login 44d ago (threshold 30d, LoginAndCreation)`. Written in simulate mode too. |

There is no matching `KEEP_DECISION` audit action. Accounts that are kept are
logged only in the operational log, as `CreationOnly: …— keep` or
`LoginAndCreation: … — keep`.

### Account outcomes

| Action | Meaning |
|---|---|
| `USER_DELETE_SIMULATED` | Dry run: this account would have been deleted |
| `USER_DELETE_DEFERRED` | An `Active` session exists; queued in `Sessions.yaml` and retried next run |
| `USER_DELETED` | Account and profile removed and verified. Includes `sid=` and `profile=` |
| `USER_DELETE_FAILED` | `reason=account removal failed` (the `net user /delete` step) or `reason=verification failed, account or profile remnants remain` |
| `ORPHAN_USER_REMOVED` | An account with no profile was deleted by the orphan pass. **Not age-gated, and not suppressed by `--simulate`.** |
| `ORPHAN_USER_REMOVE_FAILED` | The same, unsuccessful |

### Profile outcomes

| Action | Meaning |
|---|---|
| `STALE_PROFILE_REMOVE_SIMULATED` | Dry run: this profile folder would have been removed |
| `STALE_PROFILE_SKIPPED` | `reason=hive loaded, profile in use` — retried next run |
| `STALE_PROFILE_REMOVED` | Folder and `ProfileList` entry removed |
| `STALE_PROFILE_REMOVE_FAILED` | `reason=profile directory could not be fully removed` — expect a remnant folder |

Corrupt-profile remediation reuses the `STALE_PROFILE_*` actions; the corruption
itself is recorded in the operational log as a `WARN` line reading
`Corrupt profile state: <name> (SID: …) — <reason>`.

### Recycle bins

| Action | Meaning |
|---|---|
| `RECYCLE_BIN_REMOVE_SIMULATED` | Dry run, includes `bytes=` |
| `RECYCLE_BIN_REMOVED` | Contents of a deleted user's bin cleared, `owner=`, `sid=`, `path=`, `bytes=` |
| `RECYCLE_BIN_REMOVE_FAILED` | With `reason=` |
| `ORPHANED_RECYCLE_BIN_REMOVE_SIMULATED` / `_REMOVED` / `_REMOVE_FAILED` | Same, for the end-of-run sweep of bins whose SID has no profile. `owner=` is often `unknown` — that is the point, nothing is left to attribute the files to. |

The `bytes=` field is measured before deletion and is useful for reporting
reclaimed space.

## Auditing what was removed

Everything deleted in one run, one line:

```powershell
Select-String -Path 'C:\ProgramData\ManagedUsers\logs\manageusers.audit.log' -Pattern 'RUN_SUMMARY' | Select-Object -Last 1
```

Every account deletion with its reason, across all retained generations:

```powershell
Get-ChildItem 'C:\ProgramData\ManagedUsers\logs\manageusers.audit.log*' |
    Select-String -Pattern 'USER_DELETED|ORPHAN_USER_REMOVED|DELETE_DECISION'
```

Every failure worth chasing:

```powershell
Select-String -Path 'C:\ProgramData\ManagedUsers\logs\manageusers.audit.log' -Pattern '_FAILED|_SKIPPED|_DEFERRED'
```

Space reclaimed by recycle-bin clearing:

```powershell
Select-String -Path 'C:\ProgramData\ManagedUsers\logs\manageusers.audit.log' -Pattern 'RECYCLE_BIN_REMOVED' |
    ForEach-Object { [int64]([regex]::Match($_.Line, 'bytes=(\d+)').Groups[1].Value) } |
    Measure-Object -Sum
```

Confirm the guards were in force on the last run:

```powershell
Select-String -Path 'C:\ProgramData\ManagedUsers\logs\manageusers.log' -Pattern 'Exclusions loaded|Administrator protection|Console user detected'
```

Fleet-wide collection, adjusted for however you reach your devices:

```powershell
Invoke-Command -ComputerName (Get-Content .\devices.txt) -ScriptBlock {
    Select-String -Path 'C:\ProgramData\ManagedUsers\logs\manageusers.audit.log' -Pattern 'RUN_SUMMARY' |
        Select-Object -Last 1
} | Select-Object PSComputerName, Line
```

## Lines that should make you stop

| Log line | Why it matters |
|---|---|
| `Config file not found: … — using built-in defaults` | The device is running a live 28-day policy you did not write |
| `Failed to parse Config.yaml: … — using built-in defaults` | Your exclusion list has been discarded for this run |
| `Config.yaml has no policies defined — using built-in defaults` | Exclusions survive, but the policy is the built-in default |
| `Administrator enumeration returned no members — admin accounts may be left unprotected this run` | The admin guard did not apply |
| `NetLocalGroupGetMembers(…) failed with code N — administrator protection may be incomplete` | Same, partial |
| `ProfileList could not be read; skipping orphaned recycle bin sweep` | Registry access problem; the sweep did nothing (this is the safe direction) |
| `Could not resolve SID for <name> — skipping` | An account was silently excluded from evaluation |
| `No SID for <name>; recycle bin could not be located and may remain` | Deleted profile, orphaned bin left behind until a later sweep |
| `Orphaned user (no profile): <name>` | Pass 2 has a target — verify it is not a service account |
| `Inventory file not found` | The device fell through to `default_policy` |
| `Using DateTime.Now — policy evaluation may be inaccurate` | A profile folder's timestamps were unreadable |

## Retention advice

The audit log is the only record that an account existed. Copy it somewhere
central on a schedule; the device's own copy is size-capped and a chatty failure
loop can push real history out of the retained generations. A daily collection of
the last `RUN_SUMMARY` per device is enough for reporting; a full copy of
`manageusers.audit.log*` is what you want when someone asks where their files
went.

## See also

- [Troubleshooting](Troubleshooting) — what to do about the lines above
- [Selection Logic](Selection-Logic) — how a `DELETE_DECISION` is reached
