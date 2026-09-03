# Development

## Repository layout

```text
manageusers/
├── build.ps1                    build, sign and package for local/enterprise use
├── build-info.yaml              cimipkg package metadata template
├── .env.example                 package identity placeholders for cimipkg
├── ManageUsers.sln
├── deploy/                      example package manifest
├── scripts/
│   └── postinstall.ps1          runs at install time
├── .github/workflows/
│   ├── ci.yml                   restore + build on PR and push to main
│   └── release.yml              tag-triggered release
└── src/ManageUsers/
    ├── ManageUsers.csproj
    ├── app.manifest             requireAdministrator, Windows 10/11 compatibility
    ├── Program.cs               System.CommandLine entry point, mutex, exit codes
    ├── Models/                  AppConstants, DTOs for the three YAML files
    └── Services/                Engine, Config, Policy, Enumeration, Deletion,
                                 RecycleBin, Repair, Log
```

## Prerequisites

| Tool | Needed for |
|---|---|
| .NET SDK 10.0 | Building and publishing |
| Windows SDK signing tools (`signtool.exe`) | `build.ps1` signing; located automatically via `PATH`, `Program Files\Windows Kits\10\bin`, or the `KitsRoot10` registry value |
| `cimipkg` | MSI and nupkg packaging |
| Windows x64 or arm64 host | The project targets `net10.0-windows` |

## Project settings

| Property | Value |
|---|---|
| `TargetFramework` | `net10.0-windows` |
| `RuntimeIdentifiers` | `win-x64;win-arm64` |
| `AssemblyName` | `manageusers` |
| `PublishSingleFile` / `SelfContained` | `true` |
| `PublishTrimmed` | `true`, `TrimMode=partial` |
| `EnableCompressionInSingleFile` | `true` |
| `Nullable` | `enable` |
| `LangVersion` | `preview` |
| Version | `yyyy.MM.dd.HHmm`, evaluated at build time |

Two package references only: `System.CommandLine` (2.0.0-beta4) and `YamlDotNet`
(16.3.0).

Because the publish is trimmed, avoid adding reflection-heavy dependencies.
`SuppressTrimAnalysisWarnings` is on, so the compiler will not tell you when you
have broken something that only fails at runtime — test the published
single-file binary, not just a `dotnet run` build.

## Building

Restore and build the solution:

```powershell
dotnet restore ManageUsers.sln
```

```powershell
dotnet build ManageUsers.sln --configuration Release --no-restore
```

Publish a self-contained single-file binary the way the release workflow does:

```powershell
dotnet publish src/ManageUsers/ManageUsers.csproj -c Release -r win-x64 --self-contained -o publish/win-x64
```

### build.ps1

The repository build script wraps publish, signing and packaging.

| Parameter | Type | Effect |
|---|---|---|
| `-Architecture` | `x64` \| `arm64` \| `both` | Default `both` |
| `-Thumbprint` | string | Use a specific certificate from `Cert:\CurrentUser\My` or `Cert:\LocalMachine\My` |
| `-AllowUnsigned` | switch | Development build with no signing. Not for production |
| `-Msi` | switch | Package existing binaries from `release/` into MSI without rebuilding; implies no signing |
| `-Nupkg` | switch | Also produce `.nupkg` packages |
| `-Clean` | switch | Remove `release/` and the project `bin`/`obj` first |
| `-ListCerts` | switch | List usable code-signing certificates and exit |
| `-FindCertSubject` | string | List certificates whose subject contains this string and exit |

Certificate selection, when `-Thumbprint` is not given, prefers a certificate
whose subject contains `$env:SIGNING_CERT_SUBJECT`, then falls back to the
`CurrentUser` store and the latest expiry. Signing retries across four
timestamping authorities (DigiCert, Sectigo, Entrust, Comodo) up to three times,
and verifies each signature with `signtool verify /pa`.

A development build:

```powershell
.\build.ps1 -AllowUnsigned -Architecture x64
```

A signed build of both architectures with packages:

```powershell
.\build.ps1 -Nupkg
```

Outputs land in `release/<arch>/manageusers.exe` and `build/`.

## Tests

There is **no test project in this repository** and the CI workflow does not run
`dotnet test`. Changes to selection logic must be validated on a real device with
`--simulate`, comparing the audit log against a known account inventory. Given
what the tool does, that verification is not optional — see
[Safe Deployment](Safe-Deployment).

## CI

`.github/workflows/ci.yml` runs on pull requests to `main` and pushes to `main`.

| Step | Detail |
|---|---|
| Runner | `windows-latest`, 30-minute timeout |
| .NET | `10.0.x` via `actions/setup-dotnet` |
| Cache | `~\.nuget\packages`, keyed on the project and `Directory.*.props` files |
| Restore | `dotnet restore ManageUsers.sln` |
| Build | `dotnet build ManageUsers.sln --configuration Release --no-restore` |

Concurrency is grouped per ref with `cancel-in-progress`. Permissions are
`contents: read`. The timezone is pinned to `America/Vancouver`, which matters
because the version stamp is a local-time timestamp.

## Cutting a release

`.github/workflows/release.yml` triggers on any pushed tag matching `v*`.

1. **Version** is derived from the tag with the leading `v` stripped, so
   `v2026.02.27.1226` produces `2026.02.27.1226`, and is passed as `Version`,
   `AssemblyVersion` and `FileVersion`.
2. **Build** publishes `win-x64` and `win-arm64`, self-contained, into
   `dist/x64` and `dist/arm64`.
3. **cimipkg** is downloaded from the latest `windowsadmins/cimian-pkg` release
   — `cimipkg-win-x64.zip` if present, otherwise a bare `cimipkg.exe`. The job
   fails if neither is available.
4. **Package** stages `payload/` and `scripts/` per architecture and renders
   `build-info.yaml`, substituting `${TIMESTAMP}`, `${ARCH}`,
   `${PACKAGE_ID_PREFIX}` and `${PACKAGE_DEVELOPER}`, and **removing the
   `signing_certificate:` line entirely** so cimipkg does not attempt to sign on
   the runner. MSI first, then nupkg.
5. **Zips** the bare executable per architecture.
6. **Creates the GitHub release** with generated notes, sandwiched between a
   build-info preamble (SDK version, runner OS, workflow run URL) and signing
   instructions for downstream consumers.

Releasing is therefore just:

```powershell
git tag v2026.02.27.1226
```

```powershell
git push origin v2026.02.27.1226
```

**Every published artifact is unsigned.** That is a deliberate property of the
public release path: signing is the deploying organization's responsibility, with
its own certificate. See [Installation → Signing](Installation#signing-before-deployment).

The workflow needs `contents: write` and uses the built-in `GITHUB_TOKEN`; no
additional secrets are involved, and no signing material ever reaches the runner.

## Package metadata

`build-info.yaml` is a template with placeholders resolved by cimipkg from
`.env` first and then process environment variables:

| Placeholder | Source | Example |
|---|---|---|
| `${TIMESTAMP}` | build/release | `2026.02.27.1226` |
| `${ARCH}` | build/release | `x64` |
| `${PACKAGE_ID_PREFIX}` | `.env` / environment | `com.github.windowsadmins` |
| `${PACKAGE_DEVELOPER}` | `.env` / environment | `Windows Admins Open Source` |
| `${SIGNING_CERT_CN}` | environment | Removed entirely in the public release workflow |

An unset `PACKAGE_ID_PREFIX` leaves the literal placeholder in the identifier,
which is deliberately loud rather than silently wrong.

Fixed values in the template:

```yaml
postinstall_action: script
install_location: 'C:\Program Files\sbin'
```

`deploy/` holds an example manifest for a package-management system, showing the
install-check pattern: binary present, scheduled task present, and `--version`
matching the package version.

## Coding conventions

- Enumeration is **P/Invoke or registry**, never WMI, COM, ADSI or PowerShell.
  Keep it that way: the tool runs on locked-down shared devices where script
  execution is noisy or disabled.
- Anything that destroys data gets an `Audit()` entry with enough key/value
  detail to reconstruct the decision. Adding a new deletion path without an audit
  action is a defect.
- Any new destructive path needs an explicit `_simulate` guard. Two existing
  paths lack one — the orphan pass and the login-screen registry write — and that
  is a known wart, documented in
  [CLI Reference](CLI-Reference#what---simulate-does-not-cover), not a pattern to
  copy.
- Failures around a single account are logged and stepped over; only a run-level
  failure throws. Be careful that "fail open" never means "delete more".
- Nullable reference types are on. New code should not suppress them.
- Comments explain **why**, particularly around Windows behaviour that looks
  arbitrary (legacy junction ACLs, hive-file timestamps, `ERROR_MORE_DATA`
  paging). Preserve them.

## See also

- [Architecture](Architecture) — what each service does
- [Installation](Installation) — what ships and how it is verified
