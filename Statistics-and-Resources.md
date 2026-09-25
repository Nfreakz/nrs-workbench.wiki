# Statistics and Resources

## Host resource strip

The main window shows CPU use, logical processor count, physical RAM used/total and system-drive space used/total. These figures cover the whole PC, including other applications; they are not totals for runner processes. Readings refresh every three seconds. The application version appears beside its name.

## Runner statistics

Open **Statistics** to analyse locally retained `_diag/Worker_*.log` files. The view includes job outcomes, runtimes, runner summaries and history filters.

A counted item is a job processed by a runner, not an entire GitHub workflow. One workflow can contain multiple jobs. Statistics describe diagnostic history still present on this PC; they are not a complete GitHub account history.

A job is marked successful, failed or cancelled only when the local log contains an identifiable terminal result. Ambiguous records remain unclassified.

## Progress and logs

For BUSY runners, NRS Workbench reads local Worker diagnostics to show the current phase and, when comparable local history exists, estimated progress. Estimates are not reported by GitHub and depend on retained logs.

Use **Diag** in runner details to open the local diagnostic folder. Review logs before sharing.

**En español:** CPU, RAM y disco son métricas del PC completo y se actualizan cada tres segundos. Las estadísticas usan los logs Worker que aún existan localmente; no representan todo el historial de GitHub.