# Incident Support & Triage CLI (`incident_support.py`)

**What this is (in simple words):** A lightweight command-line tool that helps a team stay organized during an outage or security incident—without needing any external libraries or paid software. Everything is saved locally in a simple SQLite database file.

## Core Concepts Covered
- **Severity levels (`SEV1`–`SEV4`):** Ranks how urgent a problem is (`SEV1` = critical outage, `SEV4` = minor issue).
- **Incident lifecycle (`investigating` → `identified` → `monitoring` → `resolved`):** Tracks where the team is in fixing the problem.
- **Clear roles:** Assigns a **Commander** (leads response), **Comms** (updates users/team), **Tech Lead** (guides technical fix), and **Responder**.
- **Single timeline:** Every note, status update, and diagnostic check is saved with a UTC timestamp so nobody forgets what happened and when.
- **Automated diagnostics & postmortem:** Can quickly test disk space, web URLs, and TCP ports, attach results to the incident, and export a clean Markdown post-mortem report afterward.

---
## Full Python Script

```python
#!/usr/bin/env python3
"""
incident_support.py — Lightweight Incident Support & Triage CLI Utility.

Manages incident lifecycle, timeline logging, role assignment, health checks,
triage checklists, and Markdown postmortem generation using Python's standard
library and local SQLite storage.
"""

from __future__ import annotations

import argparse
import json
import os
import shutil
import socket
import sqlite3
import sys
import time
import urllib.error
import urllib.request
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

DEFAULT_DB_PATH = Path(
    os.environ.get("INCIDENT_DB_PATH", Path.home() / ".incident_support" / "incidents.db")
)

SEVERITIES = ("SEV1", "SEV2", "SEV3", "SEV4")
STATUSES = ("investigating", "identified", "monitoring", "resolved")
ROLES = ("commander", "comms", "tech_lead", "responder")

CHECKLISTS: dict[str, list[str]] = {
    "SEV1": [
        "Acknowledge incident and assign Incident Commander (IC) + Comms Lead.",
        "Open dedicated war room / bridge and pin incident summary.",
        "Assess customer impact scope, blast radius, and affected regions/services.",
        "Post initial stakeholder & status-page update within 15 minutes.",
        "Capture diagnostics, recent deploys/config changes, and error spikes.",
        "Execute mitigation or rollback; verify metrics recover before downgrading.",
        "Schedule blameless postmortem within 24–48 hours of resolution.",
    ],
    "SEV2": [
        "Assign Incident Commander and primary responder.",
        "Confirm blast radius and whether customer-facing SLAs are impacted.",
        "Check recent deployments, feature flags, and dependency health.",
        "Post status update to internal stakeholders every 30–60 minutes.",
        "Verify mitigation and monitor error rates before marking resolved.",
    ],
    "SEV3": [
        "Log incident owner and affected service/component.",
        "Gather logs/metrics and reproduce or isolate root cause.",
        "Apply fix or workaround and monitor for regression.",
        "Document resolution and follow-up ticket if needed.",
    ],
    "SEV4": [
        "Record issue details and reproduction steps.",
        "Schedule fix in normal sprint/backlog workflow.",
    ],
}


def utc_now_iso() -> str:
    return datetime.now(timezone.utc).replace(microsecond=0).isoformat()


def parse_iso(ts: str) -> datetime:
    return datetime.fromisoformat(ts)


def format_duration(start_iso: str, end_iso: str | None = None) -> str:
    start = parse_iso(start_iso)
    end = parse_iso(end_iso) if end_iso else datetime.now(timezone.utc)
    seconds = max(0, int((end - start).total_seconds()))
    days, rem = divmod(seconds, 86400)
    hours, rem = divmod(rem, 3600)
    minutes, secs = divmod(rem, 60)
    parts: list[str] = []
    if days:
        parts.append(f"{days}d")
    if hours:
        parts.append(f"{hours}h")
    if minutes:
        parts.append(f"{minutes}m")
    if not parts or secs and not days and not hours:
        parts.append(f"{secs}s")
    return " ".join(parts)


class IncidentStore:
    """SQLite-backed store for incidents, timeline events, and role assignments."""

    def __init__(self, db_path: Path) -> None:
        self.db_path = db_path
        self.db_path.parent.mkdir(parents=True, exist_ok=True)
        self.conn = sqlite3.connect(str(self.db_path))
        self.conn.row_factory = sqlite3.Row
        self.conn.execute("PRAGMA foreign_keys = ON;")
        self._init_schema()

    def _init_schema(self) -> None:
        self.conn.executescript(
            """
            CREATE TABLE IF NOT EXISTS incidents (
                id TEXT PRIMARY KEY,
                title TEXT NOT NULL,
                severity TEXT NOT NULL,
                status TEXT NOT NULL,
                service TEXT NOT NULL DEFAULT '',
                description TEXT NOT NULL DEFAULT '',
                created_at TEXT NOT NULL,
                updated_at TEXT NOT NULL,
                resolved_at TEXT
            );

            CREATE TABLE IF NOT EXISTS timeline_events (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                incident_id TEXT NOT NULL,
                timestamp TEXT NOT NULL,
                author TEXT NOT NULL,
                event_type TEXT NOT NULL,
                message TEXT NOT NULL,
                FOREIGN KEY (incident_id) REFERENCES incidents(id) ON DELETE CASCADE
            );

            CREATE TABLE IF NOT EXISTS role_assignments (
                incident_id TEXT NOT NULL,
                role TEXT NOT NULL,
                assignee TEXT NOT NULL,
                assigned_at TEXT NOT NULL,
                PRIMARY KEY (incident_id, role),
                FOREIGN KEY (incident_id) REFERENCES incidents(id) ON DELETE CASCADE
            );
            """
        )
        self.conn.commit()

    def close(self) -> None:
        self.conn.close()

    def _next_id(self) -> str:
        date_prefix = datetime.now(timezone.utc).strftime("%Y%m%d")
        prefix = f"INC-{date_prefix}-"
        row = self.conn.execute(
            "SELECT id FROM incidents WHERE id LIKE ? ORDER BY id DESC LIMIT 1",
            (f"{prefix}%",),
        ).fetchone()
        if not row:
            return f"{prefix}001"
        last_num = int(row["id"].split("-")[-1])
        return f"{prefix}{last_num + 1:03d}"

    def create_incident(
        self,
        title: str,
        severity: str,
        service: str = "",
        description: str = "",
        commander: str = "",
        author: str = "system",
    ) -> str:
        inc_id = self._next_id()
        now = utc_now_iso()
        with self.conn:
            self.conn.execute(
                """
                INSERT INTO incidents (id, title, severity, status, service, description, created_at, updated_at)
                VALUES (?, ?, ?, 'investigating', ?, ?, ?, ?)
                """,
                (inc_id, title, severity, service, description, now, now),
            )
            self.conn.execute(
                """
                INSERT INTO timeline_events (incident_id, timestamp, author, event_type, message)
                VALUES (?, ?, ?, 'created', ?)
                """,
                (inc_id, now, author, f"Incident opened ({severity}): {title}"),
            )
            if commander:
                self.conn.execute(
                    """
                    INSERT INTO role_assignments (incident_id, role, assignee, assigned_at)
                    VALUES (?, 'commander', ?, ?)
                    """,
                    (inc_id, commander, now),
                )
                self.conn.execute(
                    """
                    INSERT INTO timeline_events (incident_id, timestamp, author, event_type, message)
                    VALUES (?, ?, ?, 'role', ?)
                    """,
                    (inc_id, now, author, f"Assigned commander: {commander}"),
                )
        return inc_id

    def get_incident(self, inc_id: str) -> dict[str, Any] | None:
        row = self.conn.execute("SELECT * FROM incidents WHERE id = ?", (inc_id,)).fetchone()
        if not row:
            return None
        events = self.conn.execute(
            "SELECT * FROM timeline_events WHERE incident_id = ? ORDER BY timestamp ASC, id ASC",
            (inc_id,),
        ).fetchall()
        roles = self.conn.execute(
            "SELECT role, assignee, assigned_at FROM role_assignments WHERE incident_id = ? ORDER BY role ASC",
            (inc_id,),
        ).fetchall()
        data = dict(row)
        data["timeline"] = [dict(e) for e in events]
        data["roles"] = {r["role"]: r["assignee"] for r in roles}
        return data

    def list_incidents(
        self,
        status: str | None = None,
        severity: str | None = None,
        service: str | None = None,
    ) -> list[dict[str, Any]]:
        query = "SELECT * FROM incidents WHERE 1=1"
        params: list[Any] = []
        if status:
            query += " AND status = ?"
            params.append(status)
        if severity:
            query += " AND severity = ?"
            params.append(severity)
        if service:
            query += " AND service LIKE ?"
            params.append(f"%{service}%")
        query += " ORDER BY created_at DESC, id DESC"
        rows = self.conn.execute(query, params).fetchall()
        return [dict(r) for r in rows]

    def add_note(
        self,
        inc_id: str,
        message: str,
        author: str = "responder",
        event_type: str = "note",
    ) -> None:
        if not self.get_incident(inc_id):
            raise ValueError(f"Incident not found: {inc_id}")
        now = utc_now_iso()
        with self.conn:
            self.conn.execute(
                """
                INSERT INTO timeline_events (incident_id, timestamp, author, event_type, message)
                VALUES (?, ?, ?, ?, ?)
                """,
                (inc_id, now, author, event_type, message),
            )
            self.conn.execute(
                "UPDATE incidents SET updated_at = ? WHERE id = ?",
                (now, inc_id),
            )

    def update_incident(
        self,
        inc_id: str,
        status: str | None = None,
        severity: str | None = None,
        note: str | None = None,
        author: str = "responder",
    ) -> None:
        inc = self.get_incident(inc_id)
        if not inc:
            raise ValueError(f"Incident not found: {inc_id}")
        now = utc_now_iso()
        changes: list[str] = []
        new_status = status or inc["status"]
        new_severity = severity or inc["severity"]
        resolved_at = inc["resolved_at"]

        if status and status != inc["status"]:
            changes.append(f"status: {inc['status']} -> {status}")
            if status == "resolved" and not resolved_at:
                resolved_at = now
            elif status != "resolved":
                resolved_at = None

        if severity and severity != inc["severity"]:
            changes.append(f"severity: {inc['severity']} -> {severity}")

        with self.conn:
            self.conn.execute(
                """
                UPDATE incidents
                SET status = ?, severity = ?, updated_at = ?, resolved_at = ?
                WHERE id = ?
                """,
                (new_status, new_severity, now, resolved_at, inc_id),
            )
            if changes:
                self.conn.execute(
                    """
                    INSERT INTO timeline_events (incident_id, timestamp, author, event_type, message)
                    VALUES (?, ?, ?, 'status_change', ?)
                    """,
                    (inc_id, now, author, "; ".join(changes)),
                )
            if note:
                self.conn.execute(
                    """
                    INSERT INTO timeline_events (incident_id, timestamp, author, event_type, message)
                    VALUES (?, ?, ?, 'note', ?)
                    """,
                    (inc_id, now, author, note),
                )

    def assign_role(self, inc_id: str, role: str, assignee: str, author: str = "system") -> None:
        if not self.get_incident(inc_id):
            raise ValueError(f"Incident not found: {inc_id}")
        now = utc_now_iso()
        with self.conn:
            self.conn.execute(
                """
                INSERT INTO role_assignments (incident_id, role, assignee, assigned_at)
                VALUES (?, ?, ?, ?)
                ON CONFLICT(incident_id, role) DO UPDATE SET
                    assignee = excluded.assignee,
                    assigned_at = excluded.assigned_at
                """,
                (inc_id, role, assignee, now),
            )
            self.conn.execute(
                """
                INSERT INTO timeline_events (incident_id, timestamp, author, event_type, message)
                VALUES (?, ?, ?, 'role', ?)
                """,
                (inc_id, now, author, f"Assigned {role}: {assignee}"),
            )
            self.conn.execute("UPDATE incidents SET updated_at = ? WHERE id = ?", (now, inc_id))


def run_diagnostics(
    urls: list[str] | None = None,
    tcp_targets: list[str] | None = None,
    disk_path: str = "/",
    timeout: float = 5.0,
) -> dict[str, Any]:
    """Collect local host resource info and probe HTTP/TCP endpoints."""
    disk = shutil.disk_usage(disk_path)
    load_avg: tuple[float, float, float] | None = None
    if hasattr(os, "getloadavg"):
        try:
            load_avg = os.getloadavg()
        except OSError:
            load_avg = None

    result: dict[str, Any] = {
        "timestamp": utc_now_iso(),
        "hostname": socket.gethostname(),
        "disk": {
            "path": disk_path,
            "total_gb": round(disk.total / (1024**3), 2),
            "used_gb": round(disk.used / (1024**3), 2),
            "free_gb": round(disk.free / (1024**3), 2),
            "used_pct": round((disk.used / disk.total) * 100, 1) if disk.total else 0.0,
        },
        "load_avg": load_avg,
        "http_checks": [],
        "tcp_checks": [],
    }

    for url in urls or []:
        t0 = time.monotonic()
        entry: dict[str, Any] = {"url": url}
        try:
            req = urllib.request.Request(url, method="GET")
            with urllib.request.urlopen(req, timeout=timeout) as resp:
                entry["ok"] = 200 <= resp.status < 400
                entry["status_code"] = resp.status
        except urllib.error.HTTPError as exc:
            entry["ok"] = False
            entry["status_code"] = exc.code
            entry["error"] = str(exc.reason)
        except Exception as exc:
            entry["ok"] = False
            entry["error"] = str(exc)
        entry["latency_ms"] = round((time.monotonic() - t0) * 1000, 1)
        result["http_checks"].append(entry)

    for target in tcp_targets or []:
        t0 = time.monotonic()
        entry = {"target": target}
        try:
            host, port_str = target.rsplit(":", 1)
            port = int(port_str)
            with socket.create_connection((host, port), timeout=timeout):
                entry["ok"] = True
        except Exception as exc:
            entry["ok"] = False
            entry["error"] = str(exc)
        entry["latency_ms"] = round((time.monotonic() - t0) * 1000, 1)
        result["tcp_checks"].append(entry)

    return result


def render_postmortem_markdown(inc: dict[str, Any]) -> str:
    """Render a structured Markdown postmortem report for an incident."""
    duration = format_duration(inc["created_at"], inc.get("resolved_at"))
    roles_lines = (
        "\n".join(f"- **{role}**: {assignee}" for role, assignee in inc["roles"].items())
        or "- *Unassigned*"
    )
    timeline_lines = "\n".join(
        f"- `{ev['timestamp']}` **[{ev['event_type']}]** ({ev['author']}): {ev['message']}"
        for ev in inc["timeline"]
    )
    return f"""# Postmortem: {inc['id']} — {inc['title']}

## Summary
- **Incident ID:** {inc['id']}
- **Severity:** {inc['severity']}
- **Status:** {inc['status']}
- **Service:** {inc['service'] or 'N/A'}
- **Opened (UTC):** {inc['created_at']}
- **Resolved (UTC):** {inc['resolved_at'] or 'Ongoing'}
- **Duration:** {duration}

## Description
{inc['description'] or '_No description provided._'}

## Roles
{roles_lines}

## Timeline
{timeline_lines}

## Root Cause
_Summarize the underlying technical cause and contributing factors._

## Action Items
- [ ] Preventive fix: _Owner / Target Date_
- [ ] Detection / alerting improvement: _Owner / Target Date_
- [ ] Runbook / documentation update: _Owner / Target Date_
"""


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog="incident_support",
        description="Incident Support & Triage CLI Utility",
    )
    parser.add_argument(
        "--db",
        type=Path,
        default=DEFAULT_DB_PATH,
        help=f"Path to SQLite database (default: {DEFAULT_DB_PATH})",
    )
    sub = parser.add_subparsers(dest="command", required=True)

    # create
    p_create = sub.add_parser("create", help="Open a new incident")
    p_create.add_argument("title", help="Short incident title")
    p_create.add_argument("-s", "--severity", choices=SEVERITIES, default="SEV2")
    p_create.add_argument("--service", default="", help="Affected service or component")
    p_create.add_argument("--description", default="", help="Initial impact description")
    p_create.add_argument("--commander", default="", help="Incident Commander name/handle")
    p_create.add_argument("--author", default=os.environ.get("USER", "responder"))

    # list
    p_list = sub.add_parser("list", help="List incidents")
    p_list.add_argument("--status", choices=STATUSES)
    p_list.add_argument("--severity", choices=SEVERITIES)
    p_list.add_argument("--service")
    p_list.add_argument("--json", action="store_true", help="Output as JSON")

    # show
    p_show = sub.add_parser("show", help="Show full incident details and timeline")
    p_show.add_argument("incident_id")
    p_show.add_argument("--json", action="store_true", help="Output as JSON")

    # note
    p_note = sub.add_parser("note", help="Append a timeline note to an incident")
    p_note.add_argument("incident_id")
    p_note.add_argument("message")
    p_note.add_argument("--author", default=os.environ.get("USER", "responder"))

    # update
    p_upd = sub.add_parser("update", help="Update incident status, severity, or add note")
    p_upd.add_argument("incident_id")
    p_upd.add_argument("--status", choices=STATUSES)
    p_upd.add_argument("--severity", choices=SEVERITIES)
    p_upd.add_argument("--note")
    p_upd.add_argument("--author", default=os.environ.get("USER", "responder"))

    # assign
    p_assign = sub.add_parser("assign", help="Assign an incident role")
    p_assign.add_argument("incident_id")
    p_assign.add_argument("role", choices=ROLES)
    p_assign.add_argument("assignee")
    p_assign.add_argument("--author", default=os.environ.get("USER", "responder"))

    # checklist
    p_chk = sub.add_parser("checklist", help="Show triage checklist by severity")
    p_chk.add_argument("severity", choices=SEVERITIES, nargs="?", default="SEV1")

    # postmortem
    p_pm = sub.add_parser("postmortem", help="Generate a Markdown postmortem report")
    p_pm.add_argument("incident_id")
    p_pm.add_argument("-o", "--output", type=Path, help="Write report to file instead of stdout")

    # diagnostics
    p_diag = sub.add_parser("diagnostics", help="Run host/endpoint health checks")
    p_diag.add_argument("--url", action="append", default=[], help="HTTP(S) URL to probe")
    p_diag.add_argument("--tcp", action="append", default=[], help="host:port TCP target to probe")
    p_diag.add_argument("--disk-path", default="/", help="Filesystem path for disk check")
    p_diag.add_argument("--timeout", type=float, default=5.0)
    p_diag.add_argument("--attach", metavar="INCIDENT_ID", help="Attach summary to incident timeline")
    p_diag.add_argument("--json", action="store_true", help="Output raw JSON")

    return parser


def main(argv: list[str] | None = None) -> int:
    parser = build_parser()
    args = parser.parse_args(argv)

    if args.command == "checklist":
        print(f"=== {args.severity} Response Checklist ===")
        for idx, step in enumerate(CHECKLISTS[args.severity], start=1):
            print(f"  [ ] {idx}. {step}")
        return 0

    if args.command == "diagnostics":
        diag = run_diagnostics(
            urls=args.url,
            tcp_targets=args.tcp,
            disk_path=args.disk_path,
            timeout=args.timeout,
        )
        if args.attach:
            store = IncidentStore(args.db)
            try:
                summary = (
                    f"Diagnostics on {diag['hostname']}: "
                    f"disk {diag['disk']['used_pct']}% used ({diag['disk']['free_gb']} GB free)"
                )
                if diag["http_checks"]:
                    ok_cnt = sum(1 for c in diag["http_checks"] if c["ok"])
                    summary += f"; HTTP {ok_cnt}/{len(diag['http_checks'])} ok"
                if diag["tcp_checks"]:
                    ok_cnt = sum(1 for c in diag["tcp_checks"] if c["ok"])
                    summary += f"; TCP {ok_cnt}/{len(diag['tcp_checks'])} ok"
                store.add_note(args.attach, summary, author="diagnostics", event_type="diagnostics")
            finally:
                store.close()
        if args.json:
            print(json.dumps(diag, indent=2))
        else:
            d = diag["disk"]
            print(f"Host: {diag['hostname']} | Time: {diag['timestamp']}")
            print(f"Disk ({d['path']}): {d['used_gb']}/{d['total_gb']} GB ({d['used_pct']}% used, {d['free_gb']} GB free)")
            if diag["load_avg"] is not None:
                print("Load Avg (1m, 5m, 15m):", ", ".join(f"{x:.2f}" for x in diag["load_avg"]))
            for c in diag["http_checks"]:
                status = f"OK ({c.get('status_code')})" if c["ok"] else f"FAIL ({c.get('error', c.get('status_code'))})"
                print(f"HTTP {c['url']}: {status} [{c['latency_ms']} ms]")
            for c in diag["tcp_checks"]:
                status = "OK" if c["ok"] else f"FAIL ({c.get('error')})"
                print(f"TCP  {c['target']}: {status} [{c['latency_ms']} ms]")
        return 0

    store = IncidentStore(args.db)
    try:
        if args.command == "create":
            inc_id = store.create_incident(
                title=args.title,
                severity=args.severity,
                service=args.service,
                description=args.description,
                commander=args.commander,
                author=args.author,
            )
            print(inc_id)
        elif args.command == "list":
            rows = store.list_incidents(
                status=args.status,
                severity=args.severity,
                service=args.service,
            )
            if args.json:
                print(json.dumps(rows, indent=2))
            elif not rows:
                print("No incidents found.")
            else:
                for r in rows:
                    dur = format_duration(r["created_at"], r["resolved_at"])
                    svc = f" [{r['service']}]" if r["service"] else ""
                    print(f"{r['id']}  {r['severity']}  {r['status']:<13}  {dur:<10}  {r['title']}{svc}")
        elif args.command == "show":
            inc = store.get_incident(args.incident_id)
            if not inc:
                print(f"Error: incident {args.incident_id} not found.", file=sys.stderr)
                return 1
            if args.json:
                print(json.dumps(inc, indent=2))
            else:
                dur = format_duration(inc["created_at"], inc["resolved_at"])
                print(f"{inc['id']} — {inc['title']}")
                print(f"Severity: {inc['severity']} | Status: {inc['status']} | Service: {inc['service'] or 'N/A'} | Duration: {dur}")
                if inc["description"]:
                    print(f"Description: {inc['description']}")
                if inc["roles"]:
                    print("Roles:", ", ".join(f"{k}={v}" for k, v in inc["roles"].items()))
                print("Timeline:")
                for ev in inc["timeline"]:
                    print(f"  [{ev['timestamp']}] ({ev['author']}) {ev['event_type']}: {ev['message']}")
        elif args.command == "note":
            store.add_note(args.incident_id, args.message, author=args.author)
            print(f"Note added to {args.incident_id}.")
        elif args.command == "update":
            if not any([args.status, args.severity, args.note]):
                print("Error: specify at least one of --status, --severity, or --note.", file=sys.stderr)
                return 1
            store.update_incident(
                args.incident_id,
                status=args.status,
                severity=args.severity,
                note=args.note,
                author=args.author,
            )
            print(f"Updated {args.incident_id}.")
        elif args.command == "assign":
            store.assign_role(args.incident_id, args.role, args.assignee, author=args.author)
            print(f"Assigned {args.role}={args.assignee} on {args.incident_id}.")
        elif args.command == "postmortem":
            inc = store.get_incident(args.incident_id)
            if not inc:
                print(f"Error: incident {args.incident_id} not found.", file=sys.stderr)
                return 1
            md = render_postmortem_markdown(inc)
            if args.output:
                args.output.write_text(md, encoding="utf-8")
                print(f"Postmortem written to {args.output}")
            else:
                print(md)
    except ValueError as exc:
        print(f"Error: {exc}", file=sys.stderr)
        return 1
    finally:
        store.close()

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

This is a zero-dependency Python CLI for tracking production incidents, logging timelines, running quick host/endpoint diagnostics, and generating Markdown post-mortems. All incident data is stored locally in a SQLite database (defaulting to `~/.incident_support/incidents.db`, or custom via `--db <path>` or `INCIDENT_DB_PATH`).

---
## Quick Command Summary

- **Open & track (`create`, `update`, `list`, `show`):** Creates an incident with an auto ID (`INC-YYYYMMDD-001`), severity (`SEV1`–`SEV4`), and status, while tracking how long it has been open.
- **Keep notes & roles (`note`, `assign`):** Adds timestamped updates and records who is doing which job (`commander`, `comms`, `tech_lead`, `responder`).
- **Check health (`checklist`, `diagnostics`):** Prints step-by-step checklists by severity and tests local disk space, HTTP URLs, and TCP ports—and can save the check straight into the incident timeline.
- **Write report (`postmortem`):** Exports a clean Markdown report with the full timeline, roles, and placeholders for root cause and follow-up fixes.
---
## Usage Example

```zsh
# 1. Open a new incident
python3 incident_support.py create "Checkout API 5xx spike" -s SEV1 --service checkout-api --commander alice

# 2. View the SEV1 response checklist
python3 incident_support.py checklist SEV1

# 3. Assign a responder role and add a timeline note
python3 incident_support.py assign INC-20261211-001 comms bob
python3 incident_support.py note INC-20261211-001 "Identified bad config push in v2.4.1"

# 4. Run diagnostics and attach the summary to the incident
python3 incident_support.py diagnostics --url https://api.example.com/health --tcp db.internal:5432 --attach INC-20261211-001

# 5. Update status or resolve the incident
python3 incident_support.py update INC-20261211-001 --status resolved --note "Rolled back v2.4.1; error rate normal"

# 6. List or inspect incidents (add --json for machine-readable output)
python3 incident_support.py list --status investigating
python3 incident_support.py show INC-20261211-001

# 7. Export a Markdown postmortem report
python3 incident_support.py postmortem INC-20261211-001 -o postmortem.md
```


