**Script scheduling** lets you run scripts automatically on a timer or when an event happens—turning manual one-time commands into reliable background jobs.

Understanding **5 core areas**—when jobs run, how scripts are written, how runs are controlled, how you watch them, and how to handle failures—helps you automate safely.

![Pasted image 20261211232500](extra/Pasted%20image%2020261211232500.png)

---
## 1. Scheduled Execution (When Jobs Run)

**Scheduled execution** starts scripts automatically at set times, intervals, or triggers instead of someone running them by hand.

- **Schedules & intervals:** Tools like **cron**, `systemd` timers, and Kubernetes `CronJob`s run tasks on a schedule—for example, every 15 minutes or every night at 2:00 AM.
  - A standard cron schedule has 5 parts: `minute hour day-of-month month day-of-week`.
- **Use UTC & synced clocks:** Always schedule jobs in **UTC** (so Daylight Saving Time doesn't skip or double-run a job) and keep system clocks synced with **NTP**.
- **Missed runs & events:** Decide ahead of time what happens if a server was offline during a scheduled time (skip it or run it late), and use event triggers (like a new file arriving) when timing depends on outside work.

---
## 2. Automated Tasks (Writing Safe Scripts)

**Automated tasks** are the actual scripts that run on the schedule—like backups, cleanups, security scans, or daily reports.

- **Don't assume your terminal setup:** Schedulers run in a bare-bones environment. Always use full file paths, set your working directory, and point directly to the right Python virtual environment.
- **Safe to run twice (Idempotency):** Write scripts so that if a job accidentally runs twice in a row, it won't break data or create duplicates. Keep passwords out of the script—pass settings via environment variables or config files.
- **Clear success/failure codes:** Return exit code `0` when everything succeeds and a non-zero code (like `1`) when something fails so the scheduler knows whether to alert you.

---
## 3. Job Management (Controlling Runs)

**Job management** controls how jobs start, stop, pause, and share resources without tripping over each other.

- **Prevent overlapping runs:** If a job runs every 5 minutes, what happens if one run takes 7 minutes? Use locks (like `flock` or a scheduler's "Forbid overlap" setting) so a new run doesn't collide with the old one.
- **Time limits & resource caps:** Set a maximum runtime timeout so a stuck network call doesn't hang forever, and limit CPU/memory usage so batch jobs don't slow down live user apps.
- **Keep jobs in Git:** Store both the script and its schedule in version control, with a clear note on who owns it and what it does.

---
## 4. Monitoring Execution (Knowing It Actually Ran)

**Monitoring execution** checks that scheduled jobs actually started, finished on time, and succeeded.

- **Save clear logs:** Record standard output, errors, timestamps, and exit codes to log files (with log rotation so disks don't fill up).
- **Watch for missing runs (Dead-man's switch):** Don't just alert when a script crashes—also alert if a daily job fails to report "I finished!" on time. That catches silent failures like a turned-off scheduler.
- **Track how long jobs take:** If a backup normally takes 2 minutes and suddenly takes 20 minutes, catch the slowdown early before it misses its deadline.

---
## 5. Reliability Considerations (Handling Surprises)

**Reliability** protects your scheduled jobs when networks glitch, tokens expire, or servers reboot.

| Problem | What Can Go Wrong | Simple Fix |
| :--- | :--- | :--- |
| **Temporary glitch** | Brief Wi-Fi/network drop or API rate limit (`429`) | Retry a few times, waiting slightly longer each try |
| **Half-finished work** | Script crashes halfway through writing a file | Write to a temp file first, then rename; make retries safe |
| **Expired logins** | An API key or password expires overnight | Use auto-rotating tokens and check login before heavy work |
| **Server goes down** | The single machine running cron reboots or dies | Run critical schedules on a redundant cluster or cloud runner |

```python
import time
from pathlib import Path

def run_with_retry(task_fn, retries: int = 3, base_delay: float = 1.0) -> None:
    """Run a task and retry with growing delays if it fails."""
    for attempt in range(1, retries + 1):
        try:
            task_fn()
            return
        except Exception as exc:
            if attempt == retries:
                raise RuntimeError(f"Task failed after {retries} attempts: {exc}") from exc
            sleep_for = base_delay * (2 ** (attempt - 1))  # 1s, 2s, 4s...
            time.sleep(sleep_for)

if __name__ == "__main__":
    marker = Path("/tmp/last_scheduled_task.txt")
    run_with_retry(lambda: marker.write_text(f"ok:{time.time()}\n", encoding="utf-8"))
```
