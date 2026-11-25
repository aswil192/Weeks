## 1. Log Parsing

Extracting structured signal (counts, IPs, users, error classes, timelines) from semi-structured text logs — reliably, across rotation, without parsing `ls`-style pitfalls.

**Design principles:**

1. **Know your source format.** Don't write fragile column offsets against `journalctl` human output; use `-o json` or `-o short-iso`.
2. **Handle rotation.** Include `.1`, `.2.gz` (`zgrep`, `zcat`).
3. **Normalize before counting.** Replace variable tokens (IPs, PIDs, timestamps) so identical errors group together.
4. **Treat log content as untrusted** — a malicious log line can contain `$(...)`, spaces, or control chars. Never `eval` log data.
5. **Fail loudly on missing inputs** (unless `--allow-missing`).

---
## 2. User Auditing

Enumerating accounts, group memberships, password/aging state, privilege grants, and login history to detect drift or compromise — read-only by default.

**What to check:**

| Area                | Source                                    | Signal                                    |
| ------------------- | ----------------------------------------- | ----------------------------------------- |
| Accounts            | `/etc/passwd`                             | UID 0 duplicates, unexpected UIDs, Shells |
| Shadow              | `/etc/shadow`                             | empty/locked passwords, aging             |
| Groups              | `/etc/group`                              | members of `sudo`/`wheel`/`docker`/`disk` |
| Sudo                | members of `sudo`/`wheel`/`docker`/`disk` | NOPASSWD, broad `ALL`, shell commands     |
| Logins              | `last`, `lastb`, `lastlog`, `wtmp`        | recent/failed logins, never-logged-in     |
| Keys                | `~/.ssh/authorized_keys`, `/root/.ssh`    | unexpected keys                           |
| Escalation binaries | find / -perm -4000                        | setuid/setgid inventory                   |

---
## 3. System Monitoring

 Periodic observation of processes, memory, disk, and services with thresholds that produce actionable signal — the automation backbone for detecting "things going wrong" before users do.

>**Design:** measure → compare to threshold → emit structured event (stderr/log + exit code) → let a scheduler (systemd timer/cron) or the script itself alert. Keep **baseline** config external (`/etc/security-monitor.conf`) so tuning doesn't touch code.

---
## 4. Automated Reporting

Turning the above into **scheduled, consistent, tamper-evident reports** — plaintext for humans, structured (JSON/TSV) for machines, delivered to a known location (file, email, syslog, HTTP endpoint).

**Report design principles:**

- **Stable schema** — same fields every run; machine consumers depend on it.
- **Timestamp + host + version** in the header.
- **Separate stdout (report) from stderr (diagnostics)** so redirection is clean.
- **Atomic writes** — write to `tmp`, `mv` into place, so readers never see partial reports.
- **Retention + integrity** — keep N days, hash reports (`sha256sum`), optionally sign.
- **Exit codes** — 0 = healthy, 1 = warnings, 2 = critical (documented and stable).

---
## 5. Security Administration Tasks

Automated actions that _change_ state — adding/removing users, locking accounts, rotating keys, tightening permissions, responding to alerts. These carry the highest risk: **dry-run by default, `--apply` to act, explicit scope, full audit log, idempotency, rollback path.**

**Safety contract for action scripts:**

1. **Read-only unless `--apply`** is passed.
2. **Validate every target** (regex for usernames, resolve paths, refuse `..`/symlinks).
3. **Idempotent** — safe to re-run; detect "already done" and skip.
4. **Log every action** to a tamper-evident audit file (who, what, when, result), _before and after_.
5. **Preserve evidence** for destructive actions (`cp -a` backup, hashes).
6. **Least privilege** — require root only for the mutation step; drop to unprivileged for checks.
7. **Refuse to run on the wrong host/scope** — guard with a host allowlist, maintenance window, or confirmation token.
8. **Test** in a container/VM; rehearse on a non-prod host.

