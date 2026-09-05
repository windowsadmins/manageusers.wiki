# Scheduling

ManageUsers is a one-shot process, not a service. It runs, evaluates, deletes and
exits. Recurrence is entirely the Task Scheduler's job.

The MSI's postinstall deliberately does **not** create the task — the schedule is
treated as a preference owned by configuration management so it can change
without rebuilding the binary. The installed package's own install check does
look for a task named `WinAdmins-ManageUsers`, so that is the name to use if you
want the packaging's version check to consider the device correctly installed.

## Required privileges

| Requirement | Why |
|---|---|
| Run as `SYSTEM` (`S-1-5-18`) | Deleting another user's profile tree, removing `HKLM\…\ProfileList` subkeys, clearing `$Recycle.Bin\<SID>` folders, and writing `SpecialAccounts\UserList` all need more than a standard elevated token |
| `RunLevel = Highest` | The manifest requests `requireAdministrator` |
| No user needs to be logged on | The tool has no UI and no user-session dependency |

It runs correctly in session 0. It shells out to `quser`, `logoff`, `taskkill`,
`net` and `manage-bde`, all of which are session-0 safe, and it never touches a
foreground API.

## Registering the task

Daily at 03:00 plus a startup trigger, which is what the project's own deployment
uses:

```powershell
$action    = New-ScheduledTaskAction -Execute 'C:\Program Files\sbin\manageusers.exe'
$triggers  = @(
    (New-ScheduledTaskTrigger -Daily -At 3am),
    (New-ScheduledTaskTrigger -AtStartup)
)
$principal = New-ScheduledTaskPrincipal -UserId 'SYSTEM' -LogonType ServiceAccount -RunLevel Highest
$settings  = New-ScheduledTaskSettingsSet -StartWhenAvailable -ExecutionTimeLimit (New-TimeSpan -Hours 2) -MultipleInstances IgnoreNew

Register-ScheduledTask -TaskName 'WinAdmins-ManageUsers' -Action $action -Trigger $triggers -Principal $principal -Settings $settings -Force
```

`-StartWhenAvailable` matters on devices that are off overnight; without it a
missed daily trigger is simply skipped.

Add `--simulate` to the action during a pilot so the schedule is exercised
without arming the retention passes — remembering that the
[orphan pass still deletes accounts under `--simulate`](CLI-Reference#what---simulate-does-not-cover):

```powershell
$action = New-ScheduledTaskAction -Execute 'C:\Program Files\sbin\manageusers.exe' -Argument '--simulate'
```

## Choosing a run time

| Consideration | Guidance |
|---|---|
| Nobody logged on | An account with an `Active` session is **deferred**, not deleted. A schedule that always overlaps with use never converges — the same accounts defer every run |
| Loaded hives | A disconnected session keeps a hive loaded under `HKEY_USERS`; stale profiles for that SID are skipped |
| Duration | Deleting a large profile with a full recycle bin can take minutes. Give the task a generous execution time limit |
| Maintenance windows | Pair the startup trigger with the daily one so devices that were off still get a run |

## Single-instance behaviour

A named mutex, `Global\ManageUsers`, makes concurrent runs impossible
machine-wide. A second instance writes
`Another instance of ManageUsers is already running.` to stderr and exits with
code `2`.

That guard is independent of the Task Scheduler's own `MultipleInstances`
setting, but set `IgnoreNew` anyway so an overlapping trigger does not produce
noisy exit-2 task history.

Consequence worth planning for: an ad-hoc manual run while the scheduled task is
mid-run will simply fail with exit 2. Check first:

```powershell
Get-Process manageusers -ErrorAction SilentlyContinue
```

## Verifying the task

```powershell
Get-ScheduledTask -TaskName 'WinAdmins-ManageUsers' | Select-Object TaskName, State
```

```powershell
Get-ScheduledTaskInfo -TaskName 'WinAdmins-ManageUsers' | Select-Object LastRunTime, LastTaskResult, NextRunTime
```

`LastTaskResult` maps directly to the process
[exit code](CLI-Reference#exit-codes): `0` completed, `1` fatal error, `2`
already running. A `0` does **not** mean every deletion succeeded — check the
audit log for `_FAILED` actions.

Confirm the run actually happened and what it decided:

```powershell
Select-String -Path 'C:\ProgramData\ManagedUsers\logs\manageusers.audit.log' -Pattern 'RUN_START|RUN_SUMMARY' | Select-Object -Last 4
```

## Fleet monitoring

Two signals are worth collecting centrally:

Last run outcome per device:

```powershell
Invoke-Command -ComputerName (Get-Content .\devices.txt) -ScriptBlock {
    Get-ScheduledTaskInfo -TaskName 'WinAdmins-ManageUsers' |
        Select-Object LastRunTime, LastTaskResult
}
```

Devices whose config never loaded — these are running the built-in 28-day default
rather than your policy:

```powershell
Invoke-Command -ComputerName (Get-Content .\devices.txt) -ScriptBlock {
    Select-String -Path "C:\ProgramData\ManagedUsers\logs\$(Get-Date -Format yyyy-MM-dd)\manageusers.log" -Pattern 'using built-in defaults' |
        Select-Object -Last 1
}
```

## Removing the schedule

This is the complete off switch. Setting every policy to `duration_days: -1`
stops the retention and stale-profile passes but not the orphan or
corrupt-profile passes; unregistering the task stops everything.

```powershell
Unregister-ScheduledTask -TaskName 'WinAdmins-ManageUsers' -Confirm:$false
```

## See also

- [Safe Deployment](Safe-Deployment) — when to register the task at all
- [CLI Reference](CLI-Reference) — exit codes and flags
- [Troubleshooting](Troubleshooting) — permission denied, deferred forever
