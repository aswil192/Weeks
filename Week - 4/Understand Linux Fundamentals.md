## 1. Linux Ecosystem

The collection of components, communities, and distributions that make up the Linux world.

#### Concepts

- Kernel — the core of the OS (manages hardware, memory, processes). Created by Linus Torvalds (1991), licensed under GPLv2.
- GNU utilities — userland tools (bash, coreutils, gcc) that combine with the kernel to form a usable OS ("GNU/Linux").
- Distributions (distros) — packaged bundles of kernel + tools + package manager. Examples: Debian-based: Debian, Ubuntu, Mint (.deb, apt)
- Red Hat-based: RHEL, Fedora, CentOS Stream (.rpm, dnf)
- Arch-based: Arch, Manjaro (pacman)
- SUSE-based: openSUSE (zypper)
- Desktop environments: GNOME, KDE Plasma, XFCE.
- Package managers — install/update/remove software and resolve dependencies.
- Init systems — systemd (most common), OpenRC, SysVinit.
- Community & governance — FSF, Linux Foundation, distro maintainers, upstream projects.

---
## 2. File System Hierarchy

| Path            | Purpose                                                        |
| --------------- | -------------------------------------------------------------- |
| `/`             | Root of the entire tree                                        |
| `/bin`,`/sbin`  | Essential binaries (often symlinks to `/usr/bin`, `/usr/sbin`) |
| `/usr`          | User programs, libraries, shared data                          |
| `/etc`          | System-wide configuration files                                |
| `/home`         | User home directories                                          |
| `/root`         | Root user's home                                               |
| `/var`          | Variable data (logs, spools, databases)                        |
| `/tmp`          | Temporary files (cleared on reboot)                            |
| `/dev`          | Device files                                                   |
| `/proc`         | Virtual FS exposing kernel/process info                        |
| `/sys`          | Virtual FS exposing hardware/kernel info                       |
| `/mnt`,`/media` | Mount points for filesystems/removable media                   |
| `/opt`          | Optional/add-on software                                       |
| `/lib`,`/lib64` | Shared libraries                                               |

---
## 3. Users and Groups

Linux is a multi-user system; every process runs under a user identity with associated permissions.

#### Concepts

- User types: root (UID 0), system/service users, regular users.
- Files: /etc/passwd (user accounts), /etc/shadow (password hashes), /etc/group (groups), /etc/gshadow.
- UID / GID — numeric identifiers behind usernames/group names.
- Primary vs. supplementary groups.
- Permissions model: `rwx` for owner/group/others (read, write, execute) on files and directories.
- Special permissions: setuid, setgid, sticky bit.
- Commands to practice:

	- `useradd`, `usermod`, `userdel`, `passwd`
	- `groupadd`, `groupmod`, `groupdel`
	- `id,` `whoami`, `groups`
	- `chmod`, `chown`, `chgrp`,` umask`

- Privilege escalation: `sudo`, `su`, and `/etc/sudoers`.
- Access control lists (ACLs): `getfacl`, `setfacl` for finer-grained permissions.

---
## 4. Processes

A running instance of a program, with its own PID, memory space, and resources.

#### Concepts

- **Process lifecycle:** fork → exec → exit; parent/child relationships; the **init/systemd** process (PID 1) as ancestor of all processes.
- **States:** running, sleeping, stopped, zombie, orphan.
- **Foreground vs. background jobs:** `&`, `jobs`, `fg`, `bg`, `Ctrl+Z`.
- **Signals:** `SIGTERM`, `SIGKILL`, `SIGHUP`, `SIGINT`; send with `kill`, `pkill`, `killall`.
- **Monitoring commands:**

    - `ps aux`, `ps -ef`
    - `top`, `htop`
    - `pgrep`, `pidof`
    - `/proc/<pid>/` for process details

- **Resource limits:** `ulimit`, `nice`/`renice` (priorities).
- **Scheduling:** `cron`, `at` (though systemd timers are the modern alternative).
- **Namespaces & cgroups** — the foundation of containers (process isolation and resource control).

---
## 5. System Services

Long-running background programs (daemons) that provide functionality — networking, logging, scheduling, etc.

#### Concepts

- **Daemons** — background processes (e.g., `sshd`, `cron`, `nginx`).
- **Init system** — the first process (PID 1) that starts and manages services. **systemd** is the standard on most distros.
- **systemd units:** `.service`, `.socket`, `.target`, `.timer`, `.mount`.
- **Unit locations:** `/etc/systemd/system/` (admin), `/lib/systemd/system/` (packaged), `/usr/lib/systemd/system/`.
- **Commands to practice:**
    
    - `systemctl start|stop|restart|status <service>`
    - `systemctl enable|disable <service>` (boot behavior)
    - `systemctl list-units --type=service`
    - `systemctl daemon-reload`
    - `journalctl -u <service>` (logs)
    
- **Targets** — systemd's replacement for runlevels (e.g., `multi-user.target`, `graphical.target`).
- **Legacy alternatives:** SysVinit (`service`, `/etc/init.d/`), OpenRC.
- **Logging:** `rsyslog`/`journald`; viewing logs with `journalctl`, `/var/log/`.







