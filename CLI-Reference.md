# CLI Reference

`manageusers.exe` is a single self-contained executable with no subcommands. It
takes four options plus the two supplied by the command-line framework.

```text
manageusers.exe [--simulate|-s] [--force|-f] [--live] [--inventory <path>]
```

The application manifest requests `requireAdministrator`, so an unelevated
invocation from an interactive session raises a UAC prompt or fails outright. In
practice it runs as SYSTEM from a scheduled task.

## Options

| Option | Alias | Type | Default | Effect |
|---|---|---|---|---|
| `--simulate` | `-s` | flag | off | Dry run. Suppresses account deletion, stale/corrupt profile deletion and recycle-bin clearing. Decisions are still evaluated and logged with `_SIMULATED` audit actions. **Not a complete no-op — see below.** |
| `--force` | `-f` | flag | off | Sets the policy to `duration_days: 0`, `strategy: login_and_creation`, bypassing `Config.yaml` rules entirely. Every non-excluded account and stale profile becomes eligible. |
| `--live` | — | flag | off | No-op. Live is already the default when `--simulate` is absent. Provided so a scheduled command line can state its intent explicitly. |
| `--inventory` | — | path | `C:\ProgramData\Management\Inventory.yaml` | Read device facts from a different YAML file. Does not change where `Config.yaml` or `Sessions.yaml` are read from. |
| `--help` | `-h`, `-?` | flag | — | Usage, from the command-line framework. |
| `--version` | — | flag | — | Prints the assembly version, a `yyyy.MM.dd.HHmm` build timestamp. |

`--simulate` and `--force` are independent. `--simulate --force` shows you what a
force run would destroy, subject to the exception below.

## What `--simulate` does not cover

Two code paths have no simulate guard and execute for real during a dry run:

| Path | Effect during `--simulate` |
|---|---|
| Orphan account removal | `net user "<name>" /delete` runs for every non-excluded, non-protected local account that has no matching `ProfileList` entry. The account is really deleted. |
| Login-screen hiding | Every name in the effective exclusion set is written as `DWORD 0` under `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList`. |

Set your [exclusions](Exclusions) correctly **before** the first dry run, not
after reading its output. See [Safe Deployment](Safe-Deployment).

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The run completed. Individual deletion failures do **not** change this — check the audit log for `_FAILED` actions. |
| `1` | Unhandled exception during the run. The message and stack trace are written to the log at `ERROR`. Also the framework's exit code for an invalid command line. |
| `2` | Another instance is already running. The single-instance guard is the named mutex `Global\ManageUsers`; `Another instance of ManageUsers is already running.` is written to stderr. |

A zero exit is "the process finished", not "everything was deleted successfully".
Monitoring that only watches the exit code will miss a device where every profile
delete is failing on locked files.

## Examples

Dry run on one device and read the decisions:

```powershell
& 'C:\Program Files\sbin\manageusers.exe' --simulate
```

```powershell
Get-Content 'C:\ProgramData\ManagedUsers\logs\manageusers.audit.log' -Tail 200
```

Live run, policy from `Config.yaml`:

```powershell
& 'C:\Program Files\sbin\manageusers.exe'
```

Preview a full end-of-term style sweep without touching anything the simulate
guard covers:

```powershell
& 'C:\Program Files\sbin\manageusers.exe' --simulate --force
```

Evaluate against a different device profile, for testing a policy rule before
deploying it:

```powershell
& 'C:\Program Files\sbin\manageusers.exe' --simulate --inventory 'D:\test\kiosk-inventory.yaml'
```

Check the installed version, as the packaging's install check does:

```powershell
& 'C:\Program Files\sbin\manageusers.exe' --version
```

Run remotely and capture only the decisions:

```powershell
Invoke-Command -ComputerName WKS-0001 -ScriptBlock {
    & 'C:\Program Files\sbin\manageusers.exe' --simulate
    Select-String -Path 'C:\ProgramData\ManagedUsers\logs\manageusers.audit.log' -Pattern 'DELETE_DECISION|SIMULATED'
}
```

## Console output

Every log line is mirrored to stdout in the same format used in the log file:

```text
[2026-02-27 03:00:04] INFO  ManageUsers starting
[2026-02-27 03:00:04] INFO  Mode: SIMULATE | Force: False
[2026-02-27 03:00:04] WARN  Config file not found: C:\ProgramData\Management\ManageUsers\Config.yaml — using built-in defaults
```

`WARN` lines are yellow and `ERROR` lines red on a console that supports colour.
Output encoding is set to UTF-8. Redirecting stdout captures the same content as
the operational log, minus rotation.

There is no flag that changes how much is logged — no `--verbose`, no `--debug`,
no `--log-level`. Every account evaluated is reported with its ages and reason
regardless. The same run also appends to
`C:\ProgramData\ManagedUsers\logs\<yyyy-MM-dd>\manageusers.log` and to the
`events.jsonl` structured stream beside it; see
[Logging and Auditing](Logging-and-Auditing).

## Behaviour worth knowing at the command line

- **Force is device-wide, not per-account.** There is no way to force the
  deletion of a single named account; `--force` sets the threshold to zero for
  everything on the machine. To reap one account, use `deletable_admins` (for an
  admin) or delete it by hand.
- **A deferred account is not reported as deleted.** `DeleteUser` returns success
  when it defers, so the "N user(s) removed" summary counts deferrals. The audit
  log distinguishes them: `USER_DELETE_DEFERRED` versus `USER_DELETED`.
- **The run summary counts orphans optimistically.** Orphan removals are added to
  the count whether or not `net user /delete` succeeded; the per-item audit
  actions (`ORPHAN_USER_REMOVED` / `ORPHAN_USER_REMOVE_FAILED`) are authoritative.
- **There is no `--config` flag.** Only the inventory path is overridable.

## See also

- [Selection Logic](Selection-Logic) — what the run actually decides
- [Logging and Auditing](Logging-and-Auditing) — the audit action catalogue
- [Scheduling](Scheduling) — the unattended invocation
