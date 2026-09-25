# Repositories and Git

## Register local repositories

Open **Repositories** and add a working tree by choosing its folder, or scan a folder you select. Scanning is limited to that location; NRS Workbench does not crawl every drive.

The list reads local Git state: branch and upstream, changed files, ahead/behind counts, remote, latest commit and clean/conflict status. Repository actions use Git installed on Windows.

## Guarded actions

- **Fetch** updates remote-tracking information and prunes deleted remote branches.
- **Pull** is fast-forward-only and requires a clean working tree, an upstream and no divergence.
- **Push** requires confirmation and is blocked when the remote is ahead or there is nothing local to push.
- **Commit** lets you select files, review a local diff and confirm. It blocks conflicts and staged files outside the selected set rather than silently including them.

NRS Workbench does not store Git credentials. Git uses the user's existing configuration and credential manager.

## Switch branches

The branch action switches to an existing local branch. The working tree must be clean and conflict-free, and the application checks the repository again just before switching. It does not create branches, fetch, merge, rebase or discard local changes.

**En español:** Añade repositorios seleccionando sus carpetas o escaneando una ubicación concreta. Pull solo permite avance rápido, Push pide confirmación y Commit permite revisar los archivos y el diff.