# Privacy and Licensing

## Local-first operation

NRS Workbench does not include telemetry. Runner discovery, status, resource readings, diagnostics and Git repository state are read locally. Inspecting them does not require a GitHub API token.

Settings and application logs are stored under `%LOCALAPPDATA%\NRSWorkbench`. Git operations use the installed Git and existing credential manager; NRS Workbench does not store Git credentials or GitHub tokens.

## Review before sharing

- Exported settings contain local runner and repository paths. Paths may disclose usernames, drive letters or project names.
- Runner diagnostic logs may contain paths and operational messages.
- Do not publish runner credential files, tokens or private repository data.

Portable configuration uses an explicit allow-list and excludes runner credentials, Git credentials, tokens, repository files and diagnostic logs.

## License

NRS Workbench is source-available under the **PolyForm Noncommercial License 1.0.0**. It is not described as OSI-approved open source. The public license restricts commercial use. Read [LICENSE](https://github.com/Nfreakz/nrs-workbench/blob/main/LICENSE) and [COMMERCIAL-LICENSING.md](https://github.com/Nfreakz/nrs-workbench/blob/main/COMMERCIAL-LICENSING.md) for the governing terms and commercial-licensing information.

**En español:** NRS Workbench funciona localmente y no incorpora telemetría. Revisa rutas y logs antes de compartirlos. El proyecto usa PolyForm Noncommercial 1.0.0; consulta la licencia para conocer sus condiciones.