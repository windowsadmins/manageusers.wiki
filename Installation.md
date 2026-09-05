# Installation

## Supported platforms

| Property | Value |
|---|---|
| Operating system | Windows 10 and Windows 11 (declared in the application manifest) |
| Architectures | x64 and arm64 |
| Runtime prerequisites | None. Published self-contained and single-file; no .NET runtime is required on the device |
| Privileges | The manifest requests `requireAdministrator`. Intended to run as SYSTEM from a scheduled task |
| Install location | `C:\Program Files\sbin\manageusers.exe` |

Windows Server is not declared in the manifest and is not a target; the tool is
built for shared endpoint devices.

## Release artifacts

Each tagged release publishes, per architecture:

| Artifact | Contents |
|---|---|
| `ManageUsers-<arch>-<version>.msi` | Installer built by `cimipkg` — payload plus the postinstall script |
| `ManageUsers-<arch>-<version>.nupkg` | The same payload as a NuGet/Chocolatey-style package |
| `manageusers-<arch>.zip` | The bare `manageusers.exe` |

> **Releases are published unsigned, by design.** The release workflow strips the
> signing certificate from the package metadata before building, so nothing on
> GitHub carries a code signature. Sign the binaries and the MSI with your own
> certificate before deploying to managed devices — see
> [Signing](#signing-before-deployment).

Versions are `yyyy.MM.dd.HHmm` build timestamps, derived from the git tag at
release time (`v2026.02.27.1226` produces version `2026.02.27.1226`).

## Install from MSI

```powershell
msiexec /i ManageUsers-x64-2026.02.27.1226.msi /qn
```

The package's postinstall does three things and nothing else:

1. Verifies `manageusers.exe` exists at the install location.
2. Creates `C:\ProgramData\Management\ManageUsers` and
   `C:\ProgramData\ManagedUsers\logs`.
3. Seeds `Sessions.yaml` **only if it does not already exist**, with a starter
   exclusion list and an empty `DeferredDeletes`.

It deliberately does **not** register a scheduled task. Scheduling is a separate
decision, owned by your configuration management, so the schedule can change
without rebuilding the binary. See [Scheduling](Scheduling).

Installing therefore does not arm anything. Nothing runs until you invoke the
binary or register a task.

## Install from zip

For testing, or when your deployment system prefers a plain file drop:

```powershell
Expand-Archive .\manageusers-x64.zip -DestinationPath 'C:\Program Files\sbin' -Force
```

```powershell
New-Item -ItemType Directory -Force -Path 'C:\ProgramData\Management\ManageUsers', 'C:\ProgramData\ManagedUsers\logs' | Out-Null
```

The binary creates its log directory itself on first run, but creating the config
directory up front lets you place `Config.yaml` before anything executes — which
is what you want, because a missing config means a **live 28-day default policy**.

## Verification

Confirm the binary runs and reports the expected version:

```powershell
& 'C:\Program Files\sbin\manageusers.exe' --version
```

Confirm a signature, if you signed it:

```powershell
Get-AuthenticodeSignature 'C:\Program Files\sbin\manageusers.exe' | Format-List Status, SignerCertificate
```

Confirm the working directories exist:

```powershell
Test-Path 'C:\ProgramData\Management\ManageUsers', 'C:\ProgramData\ManagedUsers\logs'
```

The packaging's own install check applies the same three tests a deployment
system would: the binary exists, the scheduled task `WinAdmins-ManageUsers`
exists, and `--version` output matches the expected package version.

## Signing before deployment

Release artifacts are unsigned. Sign both the binaries and the installers with
your organization's code-signing certificate, timestamping with an RFC 3161
server:

```powershell
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /n "Your Certificate Name" .\manageusers.exe
```

```powershell
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /n "Your Certificate Name" .\ManageUsers-x64-2026.02.27.1226.msi
```

Sign the binary first, then repackage, then sign the MSI — signing an MSI whose
payload changes afterwards invalidates nothing but leaves you shipping an
unsigned executable inside a signed installer.

Alternatively build from source with `build.ps1`, which signs as part of the
build and verifies each signature with `signtool verify /pa`. See
[Development](Development).

## Build from source

```powershell
git clone https://github.com/windowsadmins/manageusers.git
```

```powershell
.\build.ps1 -AllowUnsigned -Architecture x64
```

Requires the .NET 10 SDK; producing MSI or nupkg packages additionally requires
`cimipkg`, and signing requires the Windows SDK signing tools. Full details in
[Development](Development).

## Upgrade

Install the newer MSI over the old one. Nothing in `C:\ProgramData` is touched by
an upgrade: `Config.yaml`, `Sessions.yaml` and the logs all survive, and
`Sessions.yaml` is only seeded when absent.

One migration happens automatically on the first run of a current build: logs
from the old location (`C:\ProgramData\Management\Logs\ManageUsers.log` and
`ManageUsers.audit.log`, plus their rotated generations) are moved to the root of
`C:\ProgramData\ManagedUsers\logs`. It is best-effort; a failure leaves the old
files in place and logging starts fresh at the new path.

Note that the migrated operational log lands flat at that root rather than in a
day directory, and is therefore swept by the 30-day retention rule along with the
other loose files there. The audit log is exempt from that sweep. New operational
output goes to `C:\ProgramData\ManagedUsers\logs\<yyyy-MM-dd>\manageusers.log`
with `events.jsonl` beside it — see [Logging and Auditing](Logging-and-Auditing).

## Uninstall

The MSI declares `unattended_uninstall: false`, so removal is not silent by
default. Remove the schedule first, then the product:

```powershell
Unregister-ScheduledTask -TaskName 'WinAdmins-ManageUsers' -Confirm:$false
```

```powershell
Get-Package -Name 'ManageUsers' | Uninstall-Package
```

Uninstalling does not remove configuration or logs. Clean those up deliberately —
keep the audit log if you may need to answer where a profile went:

```powershell
Remove-Item 'C:\ProgramData\Management\ManageUsers' -Recurse -Force
```

Nothing the tool wrote to `SpecialAccounts\UserList` is removed by uninstalling.
Accounts hidden from the sign-in screen stay hidden until you delete those values
by hand:

```powershell
Get-Item 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList'
```

## Next

Do not schedule it yet. Read [Safe Deployment](Safe-Deployment).
