## 1. User Account

Every process on Linux runs under a user identity. User accounts define _who_ can log in and _what_ they can do.

#### Account types

| Type                 | UID range (typical) | Purpose                                                           |
| -------------------- | ------------------- | ----------------------------------------------------------------- |
| root                 | 0                   | Superuser — unrestricted access                                   |
| System/service users | 1-999               | Run daemons (e.g., www-data, sshd, nobody) — no interactive login |
| Regular users        | 1000+               | Human accounts                                                    |
#### Key Files

| File                   | Contents                                         |
| ---------------------- | ------------------------------------------------ |
| `/etc/passwd`          | User account info (world-readable, no passwords) |
| `/etc/shadow`          | Password hashes + aging (root-only readable)     |
| `/etc/group`           | Group definitions                                |
| `/etc/gshadow`         | Group passwords/admins                           |
| `/etc/login.defs`      | Defaults for UID ranges, password aging          |
| `/etc/default/useradd` | Defaults for `useradd`                           |
| `/etc/skel/`           | Template files copied to new home directories    |
`/etc/passwd` format:
```
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash
 │     │  │    │      │           │            │
 │     │  │    │      │           │            └─ login shell
 │     │  │    │      │           └─ home directory
 │     │  │    │      └─ GECOS (comment/full name)
 │     │  │    └─ primary GID
 │     │  └─ UID
 │     └─ password placeholder (x = see /etc/shadow)
 └─ username
```

`/etc/shadow` format:
```
alice:$6$salt$hash...:19500:0:99999:7:::
       │              │    │  │    │ └─ inactive/expire
       │              │    │  │    └─ warning days
       │              │    │  └─ max days
       │              │    └─ min days
       │              └─ last change (days since epoch)
       └─ hash ($6$=SHA-512, $y$=yescrypt, ! = locked)
```

#### User management commands

| Command              | Purpose                                                         |
| -------------------- | --------------------------------------------------------------- |
| `useradd`            | Create user (`-m` home, `-s` shell, `-G` groups, `-u` UID)      |
| `adduser`            | Friendlier Debian/Ubuntu wrapper                                |
| `usermod`            | Modify (`-aG` append groups, `-L`/`-U` lock/unlock, `-s` shell) |
| `userdel`            | Delete (`-r` remove home)                                       |
| `passwd`             | Set/change password (`-l` lock, `-u` unlock, `-e` expire)       |
| `chage`              | Password aging (`-l` list, `-M` max days, `-E` expire date)     |
| `id`                 | Show UID/GID/groups                                             |
| `whoami`, `who`, `w` | Current user info                                               |
| `su - <user>`        | Switch user (with login shell)                                  |
examples:
```
sudo useradd -m -s /bin/bash -G sudo,developers alice
sudo passwd alice
sudo usermod -aG docker alice          # APPEND to docker group
sudo chage -M 90 -W 7 alice            # 90-day max, 7-day warning
sudo userdel -r bob                    # remove user + home
```

---
## 2. Groups

A collection of users used to grant permissions collectively. Simplifies access management.

**Group types:**

- **Primary group** — assigned to the user in `/etc/passwd` (field 4); new files inherit this GID.
- **Supplementary groups** — additional memberships granting extra access; stored in `/etc/group`.

`/etc/group` format (4 fields):
```
developers:x:1001:alice,bob,carol
    │      │  │    └─ members (supplementary)
    │      │  └─ GID
    │      └─ password placeholder
    └─ group name
```

#### Group management commands:

| Command         | Purpose                                                         |
| --------------- | --------------------------------------------------------------- |
| `groupadd`      | Create group (-g GID)                                           |
| `groupmod`      | Modify (`-n` rename, `-g` new GID)                              |
| `groupdel`      | Delete group                                                    |
| `gpasswd`       | Administer group membership (`-a` add, `-d` remove, `-A` admin) |
| `groups`        | Show a user's groups                                            |
| `newgrp`        | Start a shell with a different primary group                    |
| `id -Gn <user>` | List group names                                                |
Examples:
```
sudo groupadd developers
sudo groupadd -g 1500 projectx
sudo usermod -aG developers alice
sudo gpasswd -a bob developers
sudo gpasswd -d carol developers
groups alice                    # alice : alice developers docker
```

---
## 3. File Permissions

The `rwx` bit model controlling read/write/execute access for three classes: **owner (u)**, **group (g)**, **others (o)**.

#### Permission meaning by object type:

| Bit     | On a file               | On a directory                              |
| ------- | ----------------------- | ------------------------------------------- |
| `r` (4) | Read contents           | List entries (`ls`)                         |
| `w` (2) | Modify contents         | Create/delete/rename entries                |
| `x` (1) | Execute (script/binary) | Enter directory (`cd`), access files inside |
Viewing Permissions:
```
$ ls -l
-rwxr-xr--  1 alice developers  4096 Nov 20 10:00 script.sh
│└┬┘└┬┘└┬┘
│ │  │  └─ others: r--
│ │  └─ group: r-x
│ └─ owner: rwx
└─ file type (- file, d dir, l symlink, c char dev, b block dev, s socket, p pipe)
```

Symbolic vs. octal `chmod`:

| Symbolic    | Octal | Meaning                 |
| ----------- | ----- | ----------------------- |
| `u+x`       | —     | Add execute for owner   |
| `g-w`       | —     | Remove write from group |
| `o=r`       | —     | Set others to read only |
| `a+r`       | —     | Add read for all        |
| `rwxr-xr-x` | 755   | Standard dir/executable |
| `rw-r--r--` | 644   | Standard file           |
| `rwx------` | 700   | Private dir             |
| `rw-------` | 600   | Private file            |
```
chmod 755 script.sh          # octal
chmod u+x,g-w script.sh      # symbolic
chmod -R 750 /srv/app        # recursive
chmod u+s file               # setuid
```

#### Special Permission bits

| Bit    | Octal        | Effect on file                            | Effect on directory                                   |
| ------ | ------------ | ----------------------------------------- | ----------------------------------------------------- |
| setuid | 4000 (`u+s`) | Runs as **file owner**, not invoking user | (ignored on Linux dirs)                               |
| setgid | 2000 (`g+s`) | Runs with file's group                    | New files inherit directory's group                   |
| sticky | 1000 (`+t`)  | (legacy)                                  | Only **owner** can delete/rename files (e.g., `/tmp`) |
```
chmod 4755 /usr/bin/passwd    # setuid — why passwd can write /etc/shadow
chmod 2775 /shared/team       # setgid — team files inherit group
chmod 1777 /tmp               # sticky
```

---
## 4. Ownership

Each file has an **owner (UID)** and a **group (GID)**. Ownership determines which permission triple applies.

Ownership commands:

| Command                         | Purpose                          |
| ------------------------------- | -------------------------------- |
| `chown`                         | Change owner (`chown user file`) |
| `chown user:group file`         | Change both at once              |
| `chown :group file`             | Change group only                |
| `chgrp`                         | Change group only                |
| `chown -R`                      | Recursive                        |
| `chown --reference=fileA fileB` | Copy ownership from another file |
```
sudo chown alice report.txt
sudo chown alice:developers project/
sudo chown -R www-data:www-data /var/www/html
sudo chgrp -R developers /srv/project
```

- **Only root** (or the owner, for group changes within their groups) can `chown`. Non-root owners can `chgrp` to a group they belong to.
- **New file ownership** defaults to the creating user's UID and their **primary group** (or directory's group if setgid is set).
- Ownership vs. permissions — ownership determines _which_ permission bits apply; permissions determine _what_ is allowed.
- **`/etc/skel`** — files here are copied into new home directories, inheriting ownership automatically.

---
## 5. Privilege Management

How Linux controls who can perform administrative actions (become root, run privileged commands) — and how to do it safely.

The `root` account:

- UID 0 — bypasses permission checks entirely.
- Direct root login is discouraged (audit trail, accidental damage).
- Prefer **`sudo`** for accountable escalation.

#### `su` vs `sudo`

|                | `su`                       | `sudo`                                |
| -------------- | -------------------------- | ------------------------------------- |
| Requires       | Target user's **password** | **Your own** password                 |
| Scope          | Full shell as target       | Single command (by default)           |
| Auditing       | Minimal                    | Logged (`/var/log/auth.log`, journal) |
| Granularity    | All-or-nothing             | Per-command, per-user rules           |
| Recommendation | Use sparingly (`su -`)     | **Preferred**                         |
```
su -                    # login as root (needs root password)
su - alice              # login shell as alice
sudo command            # run one command as root
sudo -i                 # interactive root shell
sudo -u www-data cmd    # run as another user
sudo -l                 # list your sudo privileges
```

The `sudoers` file —` /etc/sudoers`:

- **Always edit with `visudo`** (syntax-checked, file-locked).
- Drop-in files in `/etc/sudoers.d/` are cleaner for per-user rules.

**sudoers rule format:**
```
user  host=(runas)  commands
```

Examples:
```
alice   ALL=(ALL:ALL) ALL                    # full sudo
bob     ALL=(ALL) /usr/bin/systemctl restart nginx   # one command
%developers ALL=(ALL) NOPASSWD: /usr/bin/docker     # group, no password
```

#### Best practices for privilege management

1. **Least privilege** — grant only the commands needed, not blanket `ALL`.
2. **Prefer sudo over root shells** — every action is logged.
3. **Use groups** (`sudo`, `wheel`) for role-based grants.
4. **Never edit sudoers directly** — always `visudo`.
5. **Review** `/etc/sudoers.d/` and `sudo -l` output regularly.
6. **Disable direct root SSH** (`PermitRootLogin no` in `/etc/ssh/sshd_config`).
7. **Set `timestamp_timeout`** — limit how long sudo remembers auth.
8. **SELinux/AppArmor** add another privilege layer beyond DAC (Mandatory Access Control).
9. **`pkexec`** — GUI/policy-based escalation alternative (Polkit).
10. **Audit:** `journalctl _COMM=sudo`, `/var/log/auth.log`, `lastcomm` (process accounting).




