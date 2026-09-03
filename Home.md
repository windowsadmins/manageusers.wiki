# ManageUsers

**ManageUsers deletes local user accounts and their profiles.** It is a signed,
self-contained Windows binary that runs unattended as SYSTEM on shared devices —
labs, classrooms, kiosks, render nodes — and reaps accounts that are past a
retention threshold, along with their profile directories, their `ProfileList`
registry entries, and their per-volume recycle bins.

Read [Selection Logic](Selection-Logic) and [Exclusions](Exclusions) before you
deploy it. Run [`--simulate`](CLI-Reference) first, every time, on every new
scope. [Safe Deployment](Safe-Deployment) is the rollout order that keeps you out
of trouble.

## The macOS analogue

If you administer shared Macs you have run some version of the "delete local
accounts whose home directory hasn't been touched in N days" script — the family
of tools around `sysadminctl -deleteUser`, `dscl . -delete /Users/<name>`, and
the various `remove_stale_users`/`DeleteInactiveUsers` LaunchDaemons that ship in
MDM script libraries. ManageUsers is that idea implemented as a first-class
Windows binary, with the Windows-specific parts done properly:

| macOS concept | ManageUsers equivalent |
|---|---|
| `dscl . -list /Users` | `NetUserEnum` (netapi32), normal accounts only |
| `/Users/<name>` home directory | profile directory from `ProfileImagePath` |
| Nothing — a home dir is just a directory | `HKLM\...\ProfileList\<SID>` registry entry, deleted with the folder |
| `sysadminctl -deleteUser -secure` | `net user /delete` + `DeleteProfileW` |
| `~/.Trash` inside the home dir | `<volume>:\$Recycle.Bin\<SID>` — **outside** the profile, on every volume |
| Last-login from `last`/`wtmp` | `LocalProfileLoadTime` from the profile's registry key |
| A plist of accounts to skip | [`exclusions:`](Exclusions) in `Config.yaml` / `Sessions.yaml` |
| `launchd` `StartCalendarInterval` | Scheduled Task running as SYSTEM ([Scheduling](Scheduling)) |

The one difference that catches Mac admins out: on Windows a profile is *not*
just a folder. Deleting `C:\Users\someone` without removing the matching
`ProfileList` SID key leaves a broken profile that gives the next logon a
temporary profile. ManageUsers uses the supported `DeleteProfileW` API for
exactly this reason, and it has a dedicated pass that repairs the half-deleted
state left behind by hand-rolled scripts. See [Architecture](Architecture).

## What it does in one run

1. Loads the device's `Inventory.yaml` (area / location / usage) and picks the
   first matching policy rule from `Config.yaml`.
2. Builds the effective exclusion set — built-ins, config, machine-local, and the
   user currently at the console.
3. Retries any deletion deferred from a previous run.
4. Enumerates enabled local accounts, resolves each SID, reads creation date and
   last profile-load time.
5. Deletes the accounts that exceed the policy threshold.
6. Deletes local accounts that have **no profile at all**, with no age check.
7. Deletes profile folders in `C:\Users` that no longer belong to any local
   account (typically Entra ID cached profiles), subject to the same threshold.
8. Remediates corrupt profile state (dangling `ProfileList` entries, folders
   missing `NTUSER.DAT`) — **regardless of retention policy**.
9. Clears recycle bins whose SID no longer has a profile.
10. Writes every decision to an append-only audit log.

Step 6 is the one that surprises people. See
[Selection Logic → the orphan pass](Selection-Logic#the-orphan-pass-no-age-check).

## Quick start

Install the MSI for the machine's architecture, then look — do not touch —
before you arm anything:

```powershell
msiexec /i ManageUsers-x64-2026.02.27.1226.msi /qn
```

Run a dry run from an elevated prompt and read the log it writes:

```powershell
& 'C:\Program Files\sbin\manageusers.exe' --simulate
```

```powershell
Get-Content 'C:\ProgramData\ManagedUsers\logs\manageusers.audit.log' -Tail 100
```

Every line in that audit log tagged `_SIMULATED` is something a live run would
have deleted. If that list contains anything you want to keep, fix
[`exclusions:`](Exclusions) and run the dry run again. Only then schedule it.

> `--simulate` suppresses account deletion, profile deletion and recycle-bin
> clearing. It does **not** suppress the orphan pass or the login-screen registry
> write. See [CLI Reference → what --simulate does not cover](CLI-Reference#what---simulate-does-not-cover).

## Contents

| Page | What's in it |
|---|---|
| [Installation](Installation) | Supported platforms, MSI/nupkg/zip, build from source, verification, uninstall |
| [Configuration](Configuration) | Every file, every key, every default, in tables |
| [Selection Logic](Selection-Logic) | Exactly which accounts get deleted and how the ages are computed |
| [Exclusions](Exclusions) | The allow-list, its exact matching semantics, and the built-in guards |
| [Safe Deployment](Safe-Deployment) | Recommended rollout order — dry run, narrow scope, broad |
| [CLI Reference](CLI-Reference) | Flags, exit codes, worked examples |
| [Architecture](Architecture) | Components, run order, on-disk state, what it shells out to |
| [Scheduling](Scheduling) | Scheduled task, privileges, single-instance guard |
| [Logging and Auditing](Logging-and-Auditing) | Log paths, line format, rotation, audit event catalogue |
| [Troubleshooting](Troubleshooting) | Symptom → cause → fix for the real failure paths |
| [Development](Development) | Repo layout, build, CI, how a release is cut |
| [FAQ](FAQ) | Questions a shared-Mac admin asks on day one |

## Scope and limits

ManageUsers manages **local** accounts and **local** profiles. It does not talk
to a directory service, does not delete Entra ID or Active Directory objects, and
does not remove anything from a network home. It only ever removes state from the
machine it runs on.
