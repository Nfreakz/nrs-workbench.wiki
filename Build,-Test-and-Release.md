# Build, Test and Release

## Build from source

Builds require Windows 10/11 and the .NET 8 SDK. Run these commands from the repository root:

```powershell
dotnet restore .\NRSWorkbench.sln
dotnet build .\NRSWorkbench.sln -c Release --no-restore
```

For a local test build, use `RUN_ME_FIRST.cmd`.

## Run tests and audit

```powershell
dotnet run --project .\tests\NRS.Workbench.SmokeTests\NRS.Workbench.SmokeTests.csproj -c Release
.\scripts\public-audit.ps1
```

Smoke tests cover Git behavior, portable configuration privacy and round-tripping, and runner-queue limits, idle rotation and BUSY-runner protection.

## CI and releases

CI runs on the project's trusted local Windows x64 self-hosted runner. It builds the solution, runs smoke tests and the public-source audit, then creates and inspects a temporary Windows ZIP without uploading a release. The repository does not run untrusted pull-request code on that persistent runner.

A tagged release uses a separate workflow to create a portable Windows package and attach it to a GitHub prerelease. A release tag is created only after the release commit and version are reviewed.

See [Releasing](https://github.com/Nfreakz/nrs-workbench/blob/main/docs/RELEASING.md) and [Testing](https://github.com/Nfreakz/nrs-workbench/blob/main/docs/TESTING.md).

**En español:** Para compilar necesitas Windows y el SDK .NET 8. CI ejecuta build, pruebas y auditoría en el runner local de Windows; las releases se publican mediante una etiqueta revisada.