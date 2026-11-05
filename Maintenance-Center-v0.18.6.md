# Maintenance Center v0.18.6

Included in [NRS Workbench v0.18.6](https://github.com/Nfreakz/nrs-workbench/releases/tag/v0.18.6) and later.

- Workbench and PREVIEW logs can be reviewed for low-risk cleanup.
- Old runner diagnostic files in _diag are opt-in; removing them reduces local history.
- The newest Runner and Worker logs survive cleanup. BUSY runners are skipped.
- Runner _work is inventory-only; automatic cleanup never deletes it.
- Long scans stream partial results and label incomplete measurements.
- Unsafe paths, Windows junctions and reparse points are excluded from cleanup.

See [README](https://github.com/Nfreakz/nrs-workbench) and [Testing](https://github.com/Nfreakz/nrs-workbench/blob/main/docs/TESTING.md). First test cleanup on disposable runners and non-production logs.