**Monitoring automation** constantly watches your servers, apps, files, and settings in the background and notifies you when something breaks or changes—without anyone having to check manually.

Think of it as **5 layers of watching**: the machine → the app → important files → configuration changes → sending smart alerts.

---
## 1. System Monitoring (Watching the Machine)

**System monitoring** checks the basic health and hardware usage of servers, virtual machines, and containers.

- **What it watches:**
  - **CPU:** Is the processor overloaded?
  - **Memory (RAM):** Is the machine running out of memory?
  - **Disk:** Is storage filling up, or reading/writing too slowly?
  - **Network:** Is traffic flowing smoothly, or are packets being dropped?
- **How it works:** A small, lightweight helper program runs on the machine and collects these numbers every few seconds without slowing down the main apps.
- **Watching trends, not just spikes:** A quick 1-second CPU jump is usually fine, but disk space steadily climbing toward 100% tells you it will crash soon unless cleaned up.

---
## 2. Service Monitoring (Watching the App)

**Service monitoring** checks whether your apps, websites, and databases are actually working for users—not just whether the server is powered on.

- **Active checks vs. passive metrics:**
  - **Active checks (probing):** Pretending to be a user—pinging a port, loading a `/health` web page, checking if an SSL certificate is about to expire, or running a quick test query.
  - **Passive metrics:** Measuring real traffic as it happens—how many requests arrive, how many fail with errors, and how slow responses are.
- **Understanding dependencies:** If a website stops working because its database is down, good monitoring points to the database as the real problem instead of blaming every app that uses it.
- **Measuring user impact:** Tracking uptime and speed targets (SLOs) shows whether real users are having a good experience.

---
## 3. File Monitoring (Watching Important Files)

**File monitoring** watches specific files and folders for unexpected edits, deletions, permission changes, or sudden growth.

- **Security watching (File Integrity):** Critical files—like system commands, SSH login keys, admin permission files, and website code—are fingerprinted using a **hash** (like SHA-256). If a single letter changes, the fingerprint changes, alerting you to possible tampering.
- **Operations watching:** Watching log files or upload folders to catch files that grow huge out of nowhere or jobs that stop writing updates.
- **Instant vs. scheduled checks:** The operating system can trigger an instant alert the moment a local file is touched (using tools like `inotify` on Linux), while scheduled scans double-check everything periodically to make sure nothing slipped past.

---
## 4. Change Detection (Spotting Drift)

**Change detection** notices when a server's settings, installed software, or firewall rules no longer match what they are supposed to be.

- **Expected vs. actual state:** Keep your "official" setup saved in version control (like Git). Automation regularly compares live servers against that saved blueprint.
- **Approved vs. accidental changes:** Helps you tell the difference between a planned update and someone logging in manually to tweak a setting and forgetting to record it ("configuration drift").
- **Clear before-and-after history:** Saves exactly *what* changed, *when*, and *who* changed it, making it easy to undo a bad edit if something breaks.

---
## 5. Alerting Workflows (Sending Smart Alerts)

**Alerting workflows** filter raw warnings into clear, grouped notifications sent to the right person—without flooding everyone with noise.

| Stage | What Happens | Why It Matters |
| :--- | :--- | :--- |
| **1. Check & Wait** | Require a problem to last for a short window (e.g., 2 minutes) before alerting | Ignores tiny 5-second hiccups that fix themselves |
| **2. Group & Quiet** | Bundle related alerts together (e.g., if a server is down, mute its 10 child alerts) | You get 1 clear incident instead of 11 noisy messages |
| **3. Route & Escalate** | Send critical issues to on-call responders; send minor ones to chat or tickets | Matches urgency to the right response speed |
| **4. Fix & Auto-Close** | Include troubleshooting steps, run auto-fixes if safe, and close when recovered | Speeds up fixes and keeps alert queues clean |

- **Golden rule of alerting:** Every alert should tell you *what* is wrong, *why* it matters, and *what to check first*. If an alert needs no action, turn it off or tune it.

```python
from dataclasses import dataclass

@dataclass
class HostSample:
    host: str
    disk_used_pct: float
    service_ok: bool
    config_hash: str
    expected_hash: str

def evaluate_host(sample: HostSample) -> list[str]:
    alerts = []
    if not sample.service_ok:
        alerts.append(f"CRITICAL [{sample.host}]: service health check failed")
    if sample.disk_used_pct >= 90.0:
        alerts.append(f"WARNING [{sample.host}]: disk usage at {sample.disk_used_pct:.1f}%")
    if sample.config_hash != sample.expected_hash:
        alerts.append(f"CHANGE [{sample.host}]: configuration drift detected")
    return alerts
```
