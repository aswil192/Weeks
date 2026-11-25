## 1. Navigation Commands

Moving around the filesystem and understanding where you are.

| Command        | Purpose                                                                                             |
| -------------- | --------------------------------------------------------------------------------------------------- |
| `pwd`          | Print working directory (where am I?)                                                               |
| `cd <dir>`     | Change directory (`cd ..`, `cd ~`, `cd -`, `cd /`)                                                  |
| `ls`           | List directory contents (`-l` long, `-a` hidden, `-h` human-readable, `-R` recursive, `-t` by time) |
| `tree`         | Visual directory tree (may need install)                                                            |
| `pushd`/`popd` | Save and return to directory stacks                                                                 |
| `realpath`     | Resolve absolute path                                                                               |

---
## 2. File Management

Creating, copying, moving, deleting, and inspecting files and directories.

| Command                 | Purpose                                                  |
| ----------------------- | -------------------------------------------------------- |
| `touch`                 | Create empty file / update timestamp                     |
| `mkdir`                 | Make directory (`-p` create parents)                     |
| `cp`                    | Copy (`-r` recursive, `-p` preserve attrs, `-v` verbose) |
| `mv`                    | Move / rename                                            |
| `rm`                    | Remove (`-r` recursive, `-f` force, `-i` interactive)    |
| `rmdir`                 | Remove empty directory                                   |
| `ln`                    | Create links (`-s` symbolic, default hard link)          |
| `file`                  | Identify file type                                       |
| `stat`                  | Detailed file metadata (inode, permissions, timestamps)  |
| `cat`                   | Concatenate / display file                               |
| `less` / `more`         | Page through file (`less` preferred)                     |
| `head` / `tail`         | First/last lines (`-n`, `tail -f` to follow logs)        |
| `wc`                    | Word/line/byte count (`-l`, `-w`, `-c`)                  |
| `diff`                  | Compare files                                            |
| `tar`                   | Archive (`tar -czvf out.tar.gz dir/`, `tar -xzvf`)       |
| `gzip` / `bzip2` / `xz` | Compress                                                 |
| `zip` / `unzip`         | ZIP archives                                             |
#### Concepts to learn

- **Inodes** — metadata structure behind each file
- **Hard links vs. symbolic links** — same inode vs. pointer to a path
- **File permissions** — `rwx`, `chmod` (symbolic `u+x` and octal `755`)
- **Ownership** — `chown`, `chgrp`
- **Globbing/wildcards:** `*`, `?`, `[abc]`, `{a,b}`
- **Redirection & pipes:** `>`, `>>`, `<`, `2>`, `|`, `tee`

---
## 3. Text Processing

Transforming, filtering, and reformatting text streams — the heart of Linux power usage.

| Command            | Purpose                                                        |
| ------------------ | -------------------------------------------------------------- |
| `cat`              | Display / concatenate                                          |
| `gerp`             | Filter lines by pattern                                        |
| `sed`              | Stream editor (`s/old/new/g`, delete, insert)                  |
| `awk`              | Field-based processing and reporting                           |
| `cut`              | Extract columns (`-d` delimiter, `-f` fields)                  |
| `sort`             | Sort lines (`-n` numeric, `-r` reverse, `-k` key, `-u` unique) |
| `uniq`             | Remove adjacent duplicates (`-c` count, `-d` only dups)        |
| `tr`               | Translate/delete characters (`tr 'a-z' 'A-Z'`)                 |
| `paste`            | Merge files side by side                                       |
| `join`             | Join files on a common field                                   |
| `column`           | Format into columns (`-t`)                                     |
| `fmt` / `fold`     | Reformat/wrap text                                             |
| `rev`              | Reverse each line                                              |
| `nl`               | Number lines                                                   |
| `split` / `csplit` | Split files                                                    |
| `tee`              | Write to file _and_ stdout                                     |

---
## 4. Search Operation

Locating files and searching within their contents.
#### File search

| Command               | Purpose                                                     |
| --------------------- | ----------------------------------------------------------- |
| `find`                | Powerful file search by name, type, size, time, permissions |
| `locate` / `updatedb` | Fast index-based search                                     |
| `which`               | Locate a command in `$PATH`                                 |
| `whereis`             | Locate binary, source, man page                             |
| `type`                | Show how a command resolves (alias, builtin, file)          |
Find examples
```
find /var/log -name "*.log" -mtime -7          # logs modified in last 7 days
find . -type f -size +100M                     # files larger than 100 MB
find /home -user alice -perm -u+w              # alice's writable files
find . -name "*.tmp" -delete                   # delete temp files
find . -type f -exec grep -l "TODO" {} \;      # files containing "TODO"
```


#### Content search

| Option         | Meaning                           |
| -------------- | --------------------------------- |
| `-i`           | Case-insensitive                  |
| `-r` / `-R`    | Recursive                         |
| `-n`           | Show line numbers                 |
| `-v`           | Invert match                      |
| `-l`           | List matching filenames only      |
| `-c`           | Count matches                     |
| `-w`           | Whole-word match                  |
| `-E`           | Extended regex (or `egrep`)       |
| `-A`/`-B`/`-C` | Context lines after/before/around |
Grep examples
```
grep -rn "error" /var/log/
grep -E "^(GET|POST)" access.log
grep -v "^#" config.conf
```

---
## 5. Administrative Commands

Commands that inspect and manage the system — typically requiring `sudo`.

#### System information

| Command                            | Purpose                         |
| ---------------------------------- | ------------------------------- |
| `uname -a`                         | Kernel/system info              |
| `hostnamectl`                      | Hostname and OS details         |
| `uptime`                           | Uptime and load average         |
| `free -h`                          | Memory usage                    |
| `df -h` / `du -sh`                 | Disk space / directory size     |
| `lsblk` / `blkid`                  | Block devices                   |
| `lscpu`, `lsmem`, `lspci`, `lsusb` | Hardware details                |
| `dmesg`                            | Kernel ring buffer messages     |
| `who`, `w`, `last`                 | Logged-in users / login history |

#### Process & resource management

| Command                    | Purpose            |
| -------------------------- | ------------------ |
| `ps aux`, `top`, `htop`    | Process monitoring |
| `kill`, `pkill`, `killall` | Send signals       |
| `nice`, `renice`           | Adjust priority    |
| `nohup`, `&`, `disown`     | Detach processes   |
#### Service & log management

| Command                                     | Purpose         |
| ------------------------------------------- | --------------- |
| `systemctl status/start/stop/restart <svc>` | Manage services |
| `systemctl enable/disable <svc>`            | Boot behavior   |
| `journalctl -u <svc>`                       | Service logs    |
| `journalctl -xe`                            | Recent errors   |
#### User & permission administration

| Command                            | Purpose               |
| ---------------------------------- | --------------------- |
| `useradd`, `usermod`, `userdel`    | Manage users          |
| `groupadd`, `groupmod`, `groupdel` | Manage groups         |
| `passwd`                           | Change passwords      |
| `chmod`, `chown`, `chgrp`          | Permissions/ownership |
| `sudo`, `visudo`                   | Privileged execution  |
#### Storage & file-system

| Command                      | Purpose                  |
| ---------------------------- | ------------------------ |
| `mount / umount`             | Mount filesystems        |
| `fdisk` / `parted` / `lsblk` | Partition management     |
| `mkfs.ext4` / `mkfs.xfs`     | Create filesystems       |
| `fsck`                       | Filesystem check         |
| `blkid`                      | UUIDs / filesystem types |

#### Networking

| Command                             | Purpose                  |
| ----------------------------------- | ------------------------ |
| `ip addr`, `ip route`               | Interfaces / routing     |
| `ss -tulnp`                         | Listening sockets        |
| `ping`, `traceroute`, `dig`, `curl` | Connectivity/diagnostics |
| `nmcli`                             | NetworkManager control   |
#### Package management (Distro-specific)

```
apt update && apt install <pkg>      # Debian/Ubuntu
dnf install <pkg>                    # Fedora/RHEL
pacman -S <pkg>                      # Arch
zypper install <pkg>                 # openSUSE
```

