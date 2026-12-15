This guide puts the core automation concepts into practice with ready-to-run Python scripts and templates.

---
## 1. Build log analysis script

**Core idea:** Automatically read a log file line by line, pull out key fields (IP addresses, web paths, HTTP status codes, and error levels), count the most frequent ones, and print a clean summary or JSON report.

- **How it works:**
  1. **Parse:** Uses regular expressions (`re`) to match web server logs or general app error logs (`ERROR`, `WARN`, `CRIT`).
  2. **Count:** Uses Python's `Counter` to tally status codes, top client IPs, and most-visited URLs.
  3. **Report:** Calculates the error rate percentage, saves a few sample error lines, and outputs either a human-readable summary or a `.json` file.

```python
#!/usr/bin/env python3
"""Analyze log files for status codes, top sources/paths, and error entries."""

from __future__ import annotations

import argparse
import json
import re
import sys
from collections import Counter
from dataclasses import dataclass, field
from pathlib import Path

# Matches Common/Combined Log Format:
# 127.0.0.1 - frank [10/Oct/2026:13:55:36 +0000] "GET /api/items HTTP/1.1" 200 1024
COMBINED_LOG_RE = re.compile(
    r'^(?P<ip>\S+)\s+\S+\s+\S+\s+\[(?P<timestamp>[^\]]+)\]\s+'
    r'"(?P<method>[A-Z]+)\s+(?P<path>\S+)(?:\s+\S+)?"\s+'
    r'(?P<status>\d{3})\s+(?P<size>\d+|-)'
)

# Fallback for generic application logs containing a level and message:
# 2026-12-11 10:15:00 ERROR [auth] Invalid token for user=42
GENERIC_LEVEL_RE = re.compile(
    r"\b(?P<level>DEBUG|INFO|NOTICE|WARN(?:ING)?|ERROR|CRIT(?:ICAL)?|ALERT|EMERG(?:ENCY)?)\b",
    re.IGNORECASE,
)


@dataclass
class LogReport:
    total_lines: int = 0
    parsed_http_lines: int = 0
    unmatched_lines: int = 0
    status_counts: Counter[str] = field(default_factory=Counter)
    ip_counts: Counter[str] = field(default_factory=Counter)
    path_counts: Counter[str] = field(default_factory=Counter)
    level_counts: Counter[str] = field(default_factory=Counter)
    error_samples: list[str] = field(default_factory=list)
    max_error_samples: int = 10

    def record_error(self, line: str) -> None:
        if len(self.error_samples) < self.max_error_samples:
            self.error_samples.append(line.rstrip("\r\n"))

    def to_dict(self, top_n: int) -> dict:
        error_http = sum(
            count for code, count in self.status_counts.items() if code.startswith(("4", "5"))
        )
        error_levels = sum(
            count
            for lvl, count in self.level_counts.items()
            if lvl.upper() in {"ERROR", "CRIT", "CRITICAL", "ALERT", "EMERG", "EMERGENCY"}
        )
        total_errors = error_http + error_levels
        error_rate_pct = (
            round((total_errors / self.total_lines) * 100, 2) if self.total_lines else 0.0
        )

        return {
            "total_lines": self.total_lines,
            "parsed_http_lines": self.parsed_http_lines,
            "unmatched_lines": self.unmatched_lines,
            "error_rate_percent": error_rate_pct,
            "status_codes": dict(sorted(self.status_counts.items())),
            "log_levels": dict(self.level_counts.most_common()),
            "top_ips": self.ip_counts.most_common(top_n),
            "top_paths": self.path_counts.most_common(top_n),
            "error_samples": self.error_samples,
        }


def analyze_file(path: Path, max_samples: int = 10) -> LogReport:
    report = LogReport(max_error_samples=max_samples)

    with path.open("r", encoding="utf-8", errors="replace") as handle:
        for line in handle:
            report.total_lines += 1
            http_match = COMBINED_LOG_RE.match(line)

            if http_match:
                report.parsed_http_lines += 1
                ip = http_match.group("ip")
                path_str = http_match.group("path")
                status = http_match.group("status")

                report.ip_counts[ip] += 1
                report.path_counts[path_str] += 1
                report.status_counts[status] += 1

                if status.startswith(("4", "5")):
                    report.record_error(line)
                continue

            level_match = GENERIC_LEVEL_RE.search(line)
            if level_match:
                level = level_match.group("level").upper()
                if level == "WARNING":
                    level = "WARN"
                elif level == "CRITICAL":
                    level = "CRIT"
                report.level_counts[level] += 1

                if level in {"ERROR", "CRIT", "ALERT", "EMERG"}:
                    report.record_error(line)
            else:
                report.unmatched_lines += 1

    return report


def print_human_report(report_dict: dict, source: str) -> None:
    print(f"=== Log Analysis: {source} ===")
    print(f"Total lines:       {report_dict['total_lines']}")
    print(f"Parsed HTTP lines: {report_dict['parsed_http_lines']}")
    print(f"Unmatched lines:   {report_dict['unmatched_lines']}")
    print(f"Error rate:        {report_dict['error_rate_percent']}%")

    if report_dict["status_codes"]:
        print("\nHTTP Status Codes:")
        for code, count in report_dict["status_codes"].items():
            print(f"  {code}: {count}")

    if report_dict["log_levels"]:
        print("\nLog Levels:")
        for lvl, count in report_dict["log_levels"].items():
            print(f"  {lvl}: {count}")

    if report_dict["top_ips"]:
        print("\nTop Client IPs:")
        for ip, count in report_dict["top_ips"]:
            print(f"  {ip}: {count}")

    if report_dict["top_paths"]:
        print("\nTop Requested Paths:")
        for req_path, count in report_dict["top_paths"]:
            print(f"  {req_path}: {count}")

    if report_dict["error_samples"]:
        print("\nSample Error Lines:")
        for sample in report_dict["error_samples"]:
            print(f"  {sample}")


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Analyze web or application log files.")
    parser.add_argument("logfile", type=Path, help="Path to the log file")
    parser.add_argument("-n", "--top", type=int, default=5, help="Number of top IPs/paths to show")
    parser.add_argument(
        "--samples", type=int, default=10, help="Max number of sample error lines to keep"
    )
    parser.add_argument("--json", action="store_true", help="Output results as JSON")
    parser.add_argument("-o", "--output", type=Path, help="Optional file path to write output")
    return parser.parse_args(argv)


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    if not args.logfile.is_file():
        print(f"Error: File not found: {args.logfile}", file=sys.stderr)
        return 1

    report = analyze_file(args.logfile, max_samples=args.samples)
    payload = report.to_dict(top_n=args.top)

    if args.json:
        rendered = json.dumps(payload, indent=2)
        if args.output:
            args.output.write_text(rendered + "\n", encoding="utf-8")
        else:
            print(rendered)
    else:
        print_human_report(payload, str(args.logfile))
        if args.output:
            args.output.write_text(json.dumps(payload, indent=2) + "\n", encoding="utf-8")

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

#### Usage

```zsh
# Basic Summary
python log_analyzer.py /var/log/nginx/access.log --top 10

# Export JSON report
python log_analyzer.py app.log --json --output report.json
```

---
## 2. Create a Monitoring Tool 

**Core idea:** Watch a machine's hardware and live web endpoints in a loop, warn you when limits are crossed, and save history to a CSV file.

- **How it works:**
  1. **System check:** Uses `psutil` to measure CPU, RAM, and disk usage percentages.
  2. **Service check:** Uses `requests` to test if listed URLs respond with healthy HTTP status codes and measures response speed (latency in ms).
  3. **Alert & log:** Compares readings against `THRESHOLDS` (like 85% CPU), prints `[ALERT]` warnings if crossed, and appends every check to `monitor_log.csv`.

```zsh
pip install psutil requests
```

```python
import csv
import datetime
import os
import time
import psutil
import requests

# --- Configuration ---
INTERVAL_SECONDS = 5
LOG_FILE = "monitor_log.csv"

THRESHOLDS = {
    "cpu_percent": 85.0,
    "memory_percent": 85.0,
    "disk_percent": 90.0,
}

ENDPOINTS = [
    {"name": "Example API", "url": "https://httpbin.org/get", "timeout": 5},
]


def ensure_log_header(filepath: str) -> None:
    if not os.path.exists(filepath):
        with open(filepath, mode="w", newline="", encoding="utf-8") as f:
            writer = csv.writer(f)
            writer.writerow([
                "timestamp",
                "cpu_percent",
                "memory_percent",
                "disk_percent",
                "endpoint_name",
                "endpoint_status",
                "latency_ms",
                "alerts",
            ])


def check_endpoint(endpoint: dict) -> tuple[str, float | None, str | None]:
    start = time.perf_counter()
    try:
        resp = requests.get(endpoint["url"], timeout=endpoint.get("timeout", 5))
        latency_ms = round((time.perf_counter() - start) * 1000, 1)
        status = str(resp.status_code)
        if resp.status_code >= 400:
            return status, latency_ms, f"{endpoint['name']} returned HTTP {resp.status_code}"
        return status, latency_ms, None
    except requests.RequestException as exc:
        latency_ms = round((time.perf_counter() - start) * 1000, 1)
        return "ERROR", latency_ms, f"{endpoint['name']} unreachable: {exc}"


def collect_and_check() -> None:
    now = datetime.datetime.now().isoformat(timespec="seconds")

    # Non-blocking sampling over 1 second for accurate CPU reading
    cpu = psutil.cpu_percent(interval=1)
    mem = psutil.virtual_memory().percent
    disk = psutil.disk_usage("/").percent

    alerts = []
    if cpu > THRESHOLDS["cpu_percent"]:
        alerts.append(f"High CPU: {cpu:.1f}% (limit {THRESHOLDS['cpu_percent']}%)")
    if mem > THRESHOLDS["memory_percent"]:
        alerts.append(f"High Memory: {mem:.1f}% (limit {THRESHOLDS['memory_percent']}%)")
    if disk > THRESHOLDS["disk_percent"]:
        alerts.append(f"High Disk: {disk:.1f}% (limit {THRESHOLDS['disk_percent']}%)")

    endpoint_results = []
    for ep in ENDPOINTS:
        status, latency, ep_alert = check_endpoint(ep)
        if ep_alert:
            alerts.append(ep_alert)
        endpoint_results.append((ep["name"], status, latency))

    # Print status line
    ep_summary = ", ".join(
        f"{name}={status} ({latency}ms)" for name, status, latency in endpoint_results
    ) or "none"
    print(
        f"[{now}] CPU: {cpu:5.1f}% | RAM: {mem:5.1f}% | Disk: {disk:5.1f}% | Endpoints: {ep_summary}"
    )

    if alerts:
        for alert in alerts:
            print(f"  [ALERT] {alert}")

    # Append rows to CSV log
    with open(LOG_FILE, mode="a", newline="", encoding="utf-8") as f:
        writer = csv.writer(f)
        if endpoint_results:
            for name, status, latency in endpoint_results:
                writer.writerow([now, cpu, mem, disk, name, status, latency, " | ".join(alerts)])
        else:
            writer.writerow([now, cpu, mem, disk, "", "", "", " | ".join(alerts)])


def main() -> None:
    ensure_log_header(LOG_FILE)
    print(f"Starting monitor (every {INTERVAL_SECONDS}s). Logging to {LOG_FILE}. Press Ctrl+C to stop.")
    try:
        while True:
            cycle_start = time.monotonic()
            collect_and_check()
            elapsed = time.monotonic() - cycle_start
            sleep_for = max(0.0, INTERVAL_SECONDS - elapsed)
            time.sleep(sleep_for)
    except KeyboardInterrupt:
        print("\nMonitoring stopped.")


if __name__ == "__main__":
    main()
```

---
## 3. [Incident Support Tool](extra/Incident%20Support.md)

A zero-dependency Python CLI (`incident_support.py`) for tracking security/outage incidents, logging timelines, assigning responder roles, running quick health checks, and generating Markdown post-mortem reports using a local SQLite database.

---
## 4. [Security Report Templates](extra/Security%20Report%20Templates.md)

Ready-to-use Markdown templates (with plain-English explanations) for Pen Test Reports, Incident Response & Post-Mortems, and Cloud Compliance Audits.
