**Monitoring automation** continuously collects telemetry, checks service health, watches critical files, detects configuration or state drift, and routes actionable alerts without manual polling. Together, these five layers turn raw host and application behavior into fast, reliable operational awareness.

---
## 1. System Monitoring

**System monitoring** tracks host- and instance-level resource utilization and kernel health across servers, virtual machines, and containers.

- **Core resource metrics:** Measure CPU utilization and run-queue saturation, memory and swap pressure, disk IOPS/latency and filesystem capacity, and network interface throughput or packet drops.
- **Collection methods:** Pull or push metrics via lightweight host agents/exporters (such as `node_exporter`, Telegraf, or cloud host agents) at fixed scrape intervals, while keeping overhead low so monitoring itself does not starve workloads.
- **Baselines & trends:** Track rolling baselines and growth rates—such as disk fill rate or memory leak slopes—rather than relying solely on static peak numbers.

---
## 2. Service Monitoring

**Service monitoring** verifies whether applications, daemons, APIs, and dependencies are actually serving work—not just whether a process ID exists.

- **Active probes vs. passive telemetry:** Combine synthetic active probes (TCP port checks, HTTP/HTTPS health endpoints, TLS certificate expiry checks, DNS/database queries) with passive application metrics like request rate, error rate, and latency percentiles (RED/USE signals).

- **Dependency awareness:** Distinguish an upstream outage or database lock from a local service crash by mapping service dependencies and checking downstream health first.

- **Uptime & SLO tracking:** Record availability windows, response-time distributions, and error budgets to measure real user impact rather than raw host uptime.

---
## 3. File Monitoring

**File monitoring** watches specific files and directories for creation, modification, deletion, permission shifts, or abnormal growth.

- **Integrity & security watching:** Track critical system binaries, SSH authorized keys, `sudoers`, service unit files, and web roots using cryptographic hashes (such as SHA-256) and metadata (`mtime`, owner, mode) to spot unauthorized tampering or malware drops.

- **Operational & log file watching:** Monitor lock files, PID files, upload dropzones, queue directories, and log files for stalled updates, sudden size spikes, or permission errors that block ingestion.

- **Event-driven vs. polling watchers:** Use OS kernel notification APIs (such as `inotify` on Linux) for near-instant local alerts, paired with periodic hash scans across fleets to catch missed events or network-mounted paths.

---
## 4. Change Detection

**Change detection** identifies when configuration, system state, or infrastructure drift away from an expected baseline or declared desired state.

- **Desired-state & golden baselines:** Compare live configurations, running packages, firewall rules, or cloud resource attributes against version-controlled templates, configuration management runs, or known-good snapshots.

- **Drift classification:** Separate approved automation changes (such as a scheduled deployment or autoscaling event) from unauthorized or ad-hoc manual edits that create configuration drift.

- **Audit trails & diffs:** Capture before/after diffs, timestamps, and actor/source metadata so teams can pinpoint what changed right before a regression and roll back cleanly.

---
## 5. Alerting Workflows

**Alerting workflows** turn raw threshold breaches and change events into routed, deduplicated, and actionable responses with minimal fatigue.

| Stage                  | Key Mechanism                                  | Purpose                                                                                       |
| ---------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Evaluation             | Multi-window thresholds & `for` durations      | Filter out brief micro-spikes that self-heal within seconds                                   |
| Grouping & Suppression | Alert grouping, deduplication & inhibition     | Collapse cascading symptoms (for example, host down silencing child checks) into one incident |
| Routing & Escalation   | Severity tiers, on-call schedules & policies   | Send urgent pages to on-call responders and lower-severity tickets to queues or chat          |
| Remediation & Close    | Runbook links, auto-remediation & auto-resolve | Speed up triage with context and clear incidents automatically when health recovers           |
- **Actionability rule:** Every alert should state what is affected, why it matters, and what to check first—if an alert requires no human or automated action, tune or remove it.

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



