# Troubleshooting

## A runner does not appear

1. Open **Settings** and check that a configured root contains the runner's `actions-runner*` folder.
2. Check the folder-name pattern.
3. Use **Detect automatically** or enter the root yourself, then save.
4. Refresh the dashboard.

## A job stays queued

The job's `runs-on` labels and runner group must match. Check the workflow and runner registration. With the automatic queue enabled, a runner may be offline while GitHub waits for a matching one to come online; idle runners rotate every 45 seconds.

NRS Workbench does not read GitHub's remote job backlog, so it cannot show which queued job is waiting or why GitHub found no match.

## CPU is still high

Set the queue limit to one. Jobs already in progress are not stopped when the queue is enabled, so CPU use may stay high until they finish. The resource strip measures the whole PC.

## A runner will not start or stop

For a Windows service runner, try running NRS Workbench as administrator. For an interactive runner, check that its installation contains `run.cmd`. Inspect its local `_diag` logs for errors.

## Import reports missing paths

Paths from another PC may not exist here. Detect local runner roots, verify repository matches and review the import summary before saving.

**En español:** Si un runner no aparece, revisa su ruta raíz y el patrón `actions-runner*`. Si la carga sigue alta, limita la cola a un runner; los trabajos activos terminarán antes de reducir el número conectado.