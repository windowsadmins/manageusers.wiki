# Exclusions

The exclusion list is the only mechanism that unconditionally protects an
account. Get its semantics wrong and ManageUsers will reap something you meant to
keep. This page states them exactly, from `ConfigService.GetEffectiveExclusions`
and `AppConstants.AlwaysExcludedUsers`.

## Matching semantics — read this first

| Property | Behaviour |
|---|---|
| Match type | **Exact string equality.** Nothing else. |
| Case sensitivity | **Case-insensitive** (`StringComparer.OrdinalIgnoreCase`). `SvcAdmin`, `svcadmin` and `SVCADMIN` are the same entry. |
| Wildcards | **Not supported.** `svc-*` protects an account literally named `svc-*` and nothing else. |
| Prefix / substring | **Not supported.** `svc` does not protect `svc-backup`. |
| Regex | **Not supported.** Unlike policy `match:` criteria, exclusions are not patterns. `.` is a literal dot. |
| Whitespace | Each entry is `Trim()`-ed. Leading/trailing spaces are harmless. |
| Blank entries | Null, empty and whitespace-only entries are dropped. |
| Domain qualification | Entries are compared against the **bare local account name** as returned by `NetUserEnum` — no `MACHINE\` prefix, no UPN. Write `svc-backup`, not `CONTOSO\svc-backup`. |
| Duplicates | The set is a `HashSet`; duplicates across sources collapse harmlessly. |

The identical set is also compared against **profile folder names** in the stale
profile pass, again as exact, case-insensitive equality. A profile folder named
`svc-backup.MACHINENAME` is **not** protected by an exclusion entry of
`svc-backup` — the folder name is not the account name.

> If you take one rule from this page: **one line per account, spelled exactly as
> the account is named.** No patterns.

## Where exclusions come from

Four sources are merged into one case-insensitive set at the start of every run.

### 1. Built-in, always excluded

Hardcoded in `AppConstants.AlwaysExcludedUsers` and not configurable:

```text
Administrator
DefaultAccount
Guest
WDAGUtilityAccount
defaultuser0
```

### 2. `Config.yaml` → `exclusions:`

The fleet-wide list, deployed with your configuration management. This is where
service accounts that exist on every device belong.

```yaml
exclusions:
  - svc-admin
  - svc-helpdesk
  - kiosk-user
```

### 3. `Sessions.yaml` → `Exclusions:`

Machine-local overrides, editable on the device itself. Note the capital `E` —
`Sessions.yaml` uses PascalCase keys while `Config.yaml` uses snake_case.

```yaml
Exclusions:
  - local-svc-account
DeferredDeletes: []
```

The package's postinstall seeds this file, if absent, with the five built-ins
plus two placeholder administrative names. Treat the seeded file as a starting
point and replace those placeholders with your own account names.

### 4. The console user

Before evaluation, `quser` is run and the **first line containing `Active`** is
parsed; its first whitespace-delimited token (with any leading `>` stripped)
is added to the exclusion set for that run.

Caveats worth knowing:

- If `quser` fails or is unavailable, the failure is swallowed — no console user
  is detected and no error is raised. The run proceeds with one fewer guard.
- `quser` truncates long user names in its output. A truncated name will not
  match the real account name, so the console-user guard can silently miss.
- The parse looks for the literal English word `Active`; on a non-English Windows
  installation the state column may not contain it.

This is a best-effort guard, not a guarantee. There is a second, stronger guard
at deletion time — see [Live-session protection](#live-session-protection) below.

## Administrator protection

Independent of the exclusion list, ManageUsers refuses by default to delete any
account that is a member of the local Administrators group.

| Key | Type | Default | Effect |
|---|---|---|---|
| `delete_admins` | bool | `false` | `false` = local administrators are never deleted, in **both** the retention pass and the orphan pass. `true` = administrators are ordinary candidates. |
| `deletable_admins` | list of strings | empty | Named admin accounts that **are** eligible for deletion while `delete_admins` is still `false`. Matched case-insensitively by account name, exact match. |

Precedence: an account in `exclusions:` is never deleted, even if it is also
listed in `deletable_admins`. Entries in `deletable_admins` that are also in
`exclusions:` are dropped at load time. `deletable_admins` is meaningless when
`delete_admins: true`, because everything is already eligible.

Group membership is read with `NetLocalGroupGetMembers` against the group
resolved from the well-known `BUILTIN\Administrators` SID (`S-1-5-32-544`), so it
works on non-English Windows. Results are cached for the run.

**Failure mode to be aware of:** if that enumeration fails, the code logs
`administrator protection may be incomplete` and, when it gathered nothing at
all, `admin accounts may be left unprotected this run` — and then continues. It
does not abort. Grep for those strings when auditing a run that removed more than
you expected.

Administrator protection is a safety net for service and SSH accounts that have
no profile and never log on interactively. It is **not** a substitute for the
exclusion list — put those accounts in `exclusions:` as well.

## Other implicit guards

| Guard | Where | What it protects |
|---|---|---|
| Disabled accounts | Retention pass only | Accounts with `UF_ACCOUNTDISABLE` are skipped in pass 1. **They are not skipped in the orphan pass.** |
| Unresolvable SID | Retention pass | An account whose SID cannot be resolved is skipped with a warning. |
| Non-normal accounts | Enumeration | `NetUserEnum` is called with `FILTER_NORMAL_ACCOUNT`, so machine/trust/interdomain accounts are never enumerated. |
| System profile folders | Stale profile pass | `Public`, `Default`, `Default User`, `All Users` are never candidates. |
| Non-local SIDs | Profile enumeration | Only `ProfileList` SIDs starting `S-1-5-21-` (local/AD) or `S-1-12-1-` (Entra ID) are considered. `S-1-5-18/19/20` (SYSTEM, LOCAL SERVICE, NETWORK SERVICE) are never in scope. |
| Loaded registry hive | Stale profile + recycle bin | A SID with a hive open under `HKEY_USERS` is skipped as in use. If the check itself throws, the code assumes in-use. |
| Live console session | Account deletion | See below. |

### Live-session protection

At the moment of deletion, `IsUserAtConsole` re-runs `quser` and looks for a line
containing **both** the user name and `Active`. If found, the account is not
deleted: the name is appended to `DeferredDeletes` in `Sessions.yaml` and retried
at the start of the next run, when the session is presumably gone.

This is stricter than the console-user exclusion in one way (it is checked per
account, immediately before destruction) and looser in another (it matches the
name anywhere on the line, not just the user column).

## Making sure an account is excluded

Two checks, both cheap.

Confirm the effective exclusion count and the console user in the log:

```powershell
Select-String -Path "C:\ProgramData\ManagedUsers\logs\$(Get-Date -Format yyyy-MM-dd)\manageusers.log" -Pattern 'Exclusions loaded|Console user detected|Administrator protection'
```

Confirm each specific account was skipped rather than evaluated:

```powershell
Select-String -Path "C:\ProgramData\ManagedUsers\logs\$(Get-Date -Format yyyy-MM-dd)\manageusers.log" -Pattern 'Skipping excluded user: svc-backup'
```

An excluded account produces `Skipping excluded user: <name>`. A protected admin
produces `Skipping administrator account (protected; ...)`. If you see neither,
and instead see a `User: <name> | Created: ...` line, the account **is** being
evaluated and is one threshold away from deletion.

## Recommended baseline

Set this before the first live run on any device — the full list is discussed in
[Safe Deployment](Safe-Deployment#the-exclusion-list-to-set-before-the-first-run):

```yaml
delete_admins: false
deletable_admins: []
exclusions:
  - Administrator
  - DefaultAccount
  - Guest
  - WDAGUtilityAccount
  - defaultuser0
  - svc-admin
  - svc-backup
  - svc-imaging
  - kiosk
```

The five built-ins are redundant but harmless, and listing them documents intent
for whoever reads the file next.
