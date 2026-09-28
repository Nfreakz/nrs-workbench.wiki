# Managing Runners

## Dashboard

The table shows each detected runner's state, name, host/agent, GitHub target, mode, process ID, RAM use, uptime and runner version. CPU, RAM and system-drive figures at the bottom describe the whole PC, not one runner.

Use **Search runner** to filter by name, agent, GitHub target, label or path. Search filters the visible list; totals and bulk actions still refer to all detected runners.

Sort by name, state, GitHub target or RAM. Manual order lets you move a selected runner up or down; the order is saved.

## States

- **READY**: connected and available for a matching job.
- **BUSY**: processing a job.
- **STOPPED**: no active runner listener is detected.
- **STARTING / STOPPING**: a control action is in progress.
- **ERROR / UNREGISTERED**: the runner needs attention; inspect its state and diagnostic logs.

## Controls and logs

Select a runner before using **Start**, **Stop** or **Restart**. Stopping a BUSY runner can interrupt its job; the application can ask for confirmation. The tray menu also provides quick actions.

Manual runner starts remain available while [Smart Queue](Automatic-Runner-Queue) is active. A runner you stop manually is not restarted by the queue. Check the queue dashboard to see which runners are active, queued or manually stopped.

The selected-runner panel includes its folder, mode, host, process information and GitHub link where available. **Open folder** opens the installation; **Diag** opens its local `_diag` folder. Review logs before sharing because they may contain paths.

**En español:** Busca, ordena y supervisa runners desde el panel. Detener un runner BUSY puede interrumpir su trabajo. Puedes iniciar runners manualmente con Smart Queue activa; los que detengas manualmente permanecen detenidos.
