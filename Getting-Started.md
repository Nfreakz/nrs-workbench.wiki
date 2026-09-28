# Getting Started

## Requirements

- Windows 10 or Windows 11, 64-bit.
- The published Windows ZIP is a self-contained application. The .NET 8 SDK is only needed when building from source.
- Install Git for Windows if you want to use repository actions such as Fetch, Pull, Push or Commit. NRS Workbench does not need a GitHub token to inspect local runners or repositories.

## Install a published build

1. Open [Releases](https://github.com/Nfreakz/nrs-workbench/releases) and download the latest Windows ZIP.
2. Extract it to a folder you can write to.
3. Start `NRSWorkbench.exe`.

Check the release page for the version and release notes. The repository's `main` branch can contain work that is not included in the latest published ZIP.

## First runner setup

1. Open **Settings**.
2. Check the configured runner roots. A root should contain the `actions-runner*` folders you want to manage.
3. Use **Detect automatically** if the runner folders are in standard local locations, or enter the root paths yourself.
4. Save and return to the dashboard. Use **Refresh** if needed.

Select a runner to see its details and recent log. **Start**, **Stop** and **Restart** act on the selected runner. The tray menu also provides quick actions.

## Windows service runners

Controlling a runner installed as a Windows service can require administrator rights. Start NRS Workbench with **Run as administrator** when Windows denies a service action. The application can inspect ordinary interactive runners without elevation.

## Choose the interface language

Open **Settings**, choose Spanish, English or Catalan, and save. Restart the application for the interface language to change.

## Next

- [Managing Runners](Managing-Runners)
- [Automatic Runner Queue](Automatic-Runner-Queue)
- [Settings and Configuration Transfer](Settings-and-Configuration-Transfer)

**En español:** Descarga el ZIP desde **Releases**, extráelo y ejecuta `NRSWorkbench.exe`. En Configuración, revisa las rutas que contienen las carpetas `actions-runner*`, guarda los cambios y vuelve al panel. Para compilar desde el código sí necesitas el SDK de .NET 8.
