# Settings and Configuration Transfer

## Settings

The Settings window includes runner roots and discovery pattern, dashboard refresh interval, BUSY-stop confirmation, tray behavior, queue settings, desktop notifications and the interface language.

The interface language is Spanish, English or Catalan. Restart the application after saving a language change. Settings and application logs are stored under `%LOCALAPPDATA%\NRSWorkbench`.

The v0.18.4 release candidate on `main` adds an optional Buy Me a Coffee link in Settings. It opens an external website only after a click and does not send application diagnostics. This control is not in the published v0.18.3 ZIP.

## Export and import

Portable configuration transfer includes supported preferences and local runner/repository paths. It excludes runner credentials, Git credentials, tokens, repository files and diagnostic logs.

Imported values appear in Settings for review. They are not saved until **Save** is pressed. Missing paths are reported; runner roots can be detected on the current PC; repository paths are remapped only when there is one unambiguous matching Git working tree.

If an import would replace existing repository registrations, review the keep/replace/cancel choice before saving. Registering a path does not copy, move or delete the repository itself.

Exported paths may reveal usernames, drive letters or folder names. Review the JSON before sharing it.

**En español:** La exportación incluye preferencias y rutas, pero no credenciales ni archivos de repositorios o runners. Al importar, los valores no se guardan hasta pulsar **Guardar**.
