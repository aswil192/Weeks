This section covers where Linux logs live, how to read and correlate them, and how to spot security-relevant events. Log analysis is the backbone of both troubleshooting and incident response.

understand **how logging works** on modern Linux, because it determines _where_ you look:

- **`systemd-journald`** — the default collector on most distros. Captures kernel messages, stdout/stderr of services, and syslog. Query with `journalctl`. Stored in `/run/log/journal/` (volatile) or `/var/log/journal/` (persistent, if enabled).
- **`rsyslog`** / **`syslog-ng`** — traditional syslog daemons that also receive journald-forwarded messages and write plain-text files under `/var/log/`.
- **Application-native logs** — many services write their own files (e.g., `/var/log/nginx/`, `/var/log/mysql/`).
- **Audit subsystem (`auditd`)** — kernel-level security event auditing → `/var/log/audit/audit.log`.

>**Idea:** > The _same_ event may appear in multiple places (journal → rsyslog file → app log). Knowing the pipeline prevents "I can't find it" confusion.

## 1. System logs

Kernel messages, boot events, hardware errors, and general system daemon activity.

**Where to look:**

| Source                         | Location / command                                                     |
| ------------------------------ | ---------------------------------------------------------------------- |
| Kernel ring buffer             | `dmesg` (needs `kernel.dmesg_restrict=0` for non-root in some distros) |
| Persistent kernel log          | `/var/log/kern.log`, `/var/log/messages`                               |
| Full system log (journal)      | `journalctl`                                                           |
| Boot-specific                  | `journalctl -b`, `journalctl -b -1` (previous boot)                    |
| Boot timing                    | `systemd-analyze`, `systemd-analyze blame`                             |
| General syslog (Debian/Ubuntu) | `/var/log/syslog`                                                      |
| General syslog (RHEL/Fedora)   | `/var/log/messages`                                                    |
| Boot messages                  | `/var/log/boot.log`                                                    |

**What to look for in system logs:**

- **OOM killer** — `Out of memory: Killed process <pid> (<name>)`
- **Filesystem errors** — `EXT4-fs error`, `XFS (sdX): ...`, remount read-only
- **Hardware failures** — `ata`, `nvme`, `USB disconnect`, `mce` (machine check), `EDAC`
- **Boot failures** — `Failed to start <unit>`, `dependency failed`
- **Segfaults** — `segfault at ... ip ... sp ... error ...` (from `dmesg`); correlate with the crashing binary
- **Clock/time issues** — `Clock skew`, NTP problems
- **Kernel taint** — `Tainted: P` (proprietary module) in `dmesg` — a support-relevant flag

---
## 2. Authentication Logs

Records of logins, logouts, sudo/su escalations, SSH sessions, and authentication failures. This is where most **security signal** lives.

**Where to look:**

| Source             | Location                                                                                     |
| ------------------ | -------------------------------------------------------------------------------------------- |
| Debian/Ubuntu auth | `/var/log/auth.log`                                                                          |
| RHEL/Fedora auth   | `/var/log/secure`                                                                            |
| Auth (journal)     | `journalctl -u sshd`, `journalctl _COMM=sudo`, `journalctl -t sudo`                          |
| Login history      | `/var/log/wtmp` (`last`), `/var/log/btmp` (`lastb` — failed), `/var/log/lastlog` (`lastlog`) |
| PAM / su / sudo    | `/etc/pam.d/`, messages in auth log                                                          |
| SSH specific       | `/var/log/auth.log` or `journalctl -u ssh`; can also set `SyslogFacility AUTH`               |

**Commands:**

| Command                            | Purpose                           |
| ---------------------------------- | --------------------------------- |
| `last`                             | Successful logins (wtmp)          |
| `lastb`                            | Failed logins (btmp) — needs root |
| `lastlog`                          | Last login per user               |
| `who` / `w`                        | Currently logged-in users         |
| `journalctl -u sshd --since today` | SSH events today                  |
| `journalctl _COMM=sudo`            | All sudo invocations              |
| `ausearch -m USER_LOGIN`           | From auditd (if enabled)          |
**Important concepts:**

- **`wtmp`/`btmp`/`lastlog` are binary** — read them with `last`/`lastb`/`lastlog`, not `cat`.
- **Log rotation** — auth logs rotate (`auth.log.1`, `.2.gz`); check the archives for history.
- **Remote forwarding** — centralizing auth logs to a syslog server is a security best practice (local logs can be tampered with by an attacker).
- **journald rotation vs. rsyslog rotation** — two independent retention policies; know your retention window.

---
## 3. Service Logs

Logs emitted by individual daemons and applications — web servers, databases, containers, custom apps.

- **Log levels** — `error` vs `warn` vs `info` — filter to signal, not noise.
- **Structured logging** — JSON logs are parseable with `jq`; `journalctl -o json-pretty`.
- **Correlation IDs** — modern apps tag requests with a trace ID; grep it across services.
- **Retention** — journald (`SystemMaxUse=`, `MaxRetentionSec=`) vs. logrotate (`rotate`, `maxage`) — know your window before an incident.
- **Centralization** — ship logs off-box (rsyslog remote, Filebeat, Fluent Bit, Loki, ELK) so an attacker can't wipe them.
- **Container logs** — ephemeral by default; configure drivers/persistence deliberately.

---
## 4. Log Investigation

A disciplined method for going from a symptom or alert to a root cause using logs — not just grepping randomly.

**The investigation loop:**

- **Log levels** — `error` vs `warn` vs `info` — filter to signal, not noise.
- **Structured logging** — JSON logs are parseable with `jq`; `journalctl -o json-pretty`.
- **Correlation IDs** — modern apps tag requests with a trace ID; grep it across services.
- **Retention** — journald (`SystemMaxUse=`, `MaxRetentionSec=`) vs. logrotate (`rotate`, `maxage`) — know your window before an incident.
- **Centralization** — ship logs off-box (rsyslog remote, Filebeat, Fluent Bit, Loki, ELK) so an attacker can't wipe them.
- **Container logs** — ephemeral by default; configure drivers/persistence deliberately.

**Common investigation mistakes to avoid:**

- **Only looking at the app log** — the _cause_ is often in the kernel/system log.
- **Ignoring rotation** — the incident may be in `app.log.1.gz`; `zgrep` the archives.
- **Assuming timestamps are UTC** — `date -u`, check `timedatectl`; many logs are UTC, shells are local.
- **Ignoring clock skew** — NTP failure means cross-host correlation is unreliable (`timedatectl status`).
- **Trusting one log line** — attackers and bugs both emit plausible messages; triangulate.
- **Forgetting the previous boot** — `journalctl -b -1` for crashes/reboots.

---
## 5. Security Indicators

Log patterns that suggest compromise, attack, or misconfiguration — the "signatures" to hunt for during monitoring and incident response.

**Category 1 — Authentication attacks:**

| Indicator                                   | Where             | Meaning                         |
| ------------------------------------------- | ----------------- | ------------------------------- |
| Many `Failed password` from one IP          | auth.log / secure | Brute force / password spraying |
| Many `Invalid user`                         | auth.log          | Username enumeration            |
| `Failed password for root`                  | auth.log          | Direct root brute force         |
| `Accepted` from a new/unusual IP            | auth.log          | Possible account takeover       |
| Successful login **after** many failures    | auth.log          | Possible successful brute force |
| `pam_faillock`/`pam_tally2` lockouts        | auth.log          | Attack crossing threshold       |
| reverse mapping checking getaddrinfo failed | sshd              | Suspicious source DNS           |

**Category 2 — Privilege escalation:**

| Indicator                                      | Where               | Meaning                                       |
| ---------------------------------------------- | ------------------- | --------------------------------------------- |
| `sudo: ... COMMAND=/bin/bash` or `/bin/sh`     | sudo/journal        | Interactive shell via sudo — often suspicious |
| `sudo: ... COMMAND=/usr/bin/passwd`            | sudo                | Password changes on other accounts            |
| `su: session opened for user root`             | auth.log            | Root shell via su                             |
| `useradd`/`usermod -aG sudo`/`wheel`           | auth.log, audit     | New privileged account — check who            |
| Unexpected `setuid` binary execution           | auditd (`-w` rules) | Privilege escalation                          |
| `pam_unix(...): authentication failure` bursts | auth.log            | Credential stuffing                           |
| `SESSION` with unusual TTY/PWD                 | sudo                | Anomalous escalation context                  |

**Category 3 — Persistence / tampering:**

| Indicator                                             | Where                                 | Meaning                 |
| ----------------------------------------------------- | ------------------------------------- | ----------------------- |
| New cron entries (`/etc/cron*`, crontab)              | cron log, audit                       | Persistence             |
| New systemd units enabled                             | `journalctl -u systemd`, audit        | Persistence via service |
| SSH `authorized_keys` modified                        | audit `-w /root/.ssh`, `~/.ssh`       | Backdoor key            |
| `/etc/passwd`, `/etc/shadow`, `/etc/sudoers` modified | auditd `-w` watches                   | Local account tampering |
| `auditd` stopped / logs truncated                     | `journalctl -u auditd`, log size drop | Anti-forensics          |
| `rsyslog`/`journald` config changed                   | audit, file mtime                     | Log suppression         |

**Category 4 — Network / service abuse:**

| Indicator                                           | Where                   | Meaning                          |
| --------------------------------------------------- | ----------------------- | -------------------------------- |
| HTTP `401`/`403` bursts                             | access.log              | Auth bypass attempts / scanning  |
| HTTP `200` on `/admin`, `/.env`, `/wp-login.php`    | access.log              | Vulnerability probing / exposure |
| Web scanner user-agents (`sqlmap`, `nikto`, `nmap`) | access.log              | Automated attack                 |
| `Invalid method` / malformed requests               | access.log              | Fuzzing                          |
| Outbound connections to unusual ports/hosts         | audit/ebpf/network logs | C2 / exfiltration                |
| DNS to suspicious domains                           | dns logs                | Beaconing                        |

**Category 5 — System-level red flags:**

| Indicator                                            | Where                         | Meaning                                       |
| ---------------------------------------------------- | ----------------------------- | --------------------------------------------- |
| Kernel taint (`Tainted:`)                            | dmesg                         | Unofficial/proprietary module loaded          |
| New kernel modules loaded                            | `journalctl -k`, `lsmod` diff | Rootkit possibility                           |
| `/tmp` executables running                           | audit/`lsof`                  | Common malware staging                        |
| Processes with deleted binaries (`exe -> (deleted)`) | `lsof`, `/proc/*/exe`         | Evasion / self-update                         |
| `dmesg` cleared, journal gaps                        | journal, audit                | Anti-forensics                                |
| Clock manipulation                                   | `timedatectl`, journal        | Log correlation defeat                        |
| `ACPI`/`MCE`/`EDAC` errors                           | dmesg                         | Hardware fault (not security, but correlates) |





