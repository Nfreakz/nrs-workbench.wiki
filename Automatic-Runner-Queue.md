# Automatic Runner Queue

Smart Queue manages how many configured runner listeners remain connected. GitHub assigns jobs to online, idle self-hosted runners that match the job's labels and runner group. When no matching runner is online, GitHub keeps the job queued until one becomes available.

## Enable it

1. Open **Settings**.
2. Enable Smart Queue.
3. Choose a maximum of **1** or **2 connected runners**.
4. Save and return to the dashboard.

The saved default is two. On a low-powered PC, start with one and observe CPU use. CPU and RAM limits can pause the queue before it starts more work when the host is under load.

## How it works

- Keeps no more than the selected number of eligible runners connected once existing jobs finish.
- Starts stopped runners one at a time as capacity becomes available.
- Rotates an idle connected runner after 45 seconds so runners with different labels or targets can take turns.
- Stops only idle runners; it does not stop a runner detected as BUSY.
- If more jobs are already running than the selected limit, it lets them finish, then removes excess idle listeners. It cannot cancel work already assigned by GitHub.
- Manual starts remain available. Runners stopped manually are not restarted by queue rotation.

The queue dashboard shows active, queued and manually stopped runners. Pause stops scheduling without interrupting active jobs; Resume restarts scheduling.

The queue does not query GitHub's job backlog or choose a specific queued job. It uses local runner state and rotates idle runners on a fixed interval; GitHub performs job-to-runner matching.

## Keep it running

NRS Workbench must remain open or in the system tray to keep managing runners. Closing the main window hides it to the tray while the queue is enabled. Choosing **Exit** explicitly warns that connected runners may continue accepting jobs without the configured limit after the manager exits.

Disabling the queue starts runners it stopped under queue control. Runners stopped manually remain stopped. Several runners may then accept jobs at once.

**En español:** Smart Queue gestiona 1 o 2 runners conectados y rota los que están libres. Puedes pausarla sin interrumpir jobs activos. Los runners detenidos manualmente permanecen detenidos. NRS Workbench debe seguir abierto o en la bandeja.
