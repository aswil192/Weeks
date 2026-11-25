## 1. Process Monitoring

Observing running processes — their state, resource consumption, parent/child relationships, and behavior over time.

**The process model recap:**

- Every process has a **PID**, a **PPID** (parent), an **owner (UID)**, a **state**, and resource usage.
- **PID 1** (`systemd`) is the ancestor of everything.
- **States:** `R` running, `S` sleeping (interruptible), `D` uninterruptible sleep (I/O wait), `T` stopped, `Z` zombie, `I` idle kernel thread.

| Command                                                | Purpose                                                              |
| ------------------------------------------------------ | -------------------------------------------------------------------- |
| `ps aux`                                               | All processes, BSD-style (user, PID, %CPU, %MEM, STAT, COMMAND)      |
| `ps -ef`                                               | All processes, UNIX-style (UID, PID, PPID, C, STIME, TTY, TIME, CMD) |
| `ps -eo pid,ppid,user,%cpu,%mem,stat,cmd --sort=-%cpu` | Custom columns, sorted                                               |
| `pstree -p`                                            | Process tree with PIDs                                               |
| `pgrep <name>` / `pidof <name>`                        | Find PIDs by name                                                    |
| `top`                                                  | Live process view (press `P`=CPU, `M`=mem, `k`=kill, `1`=per-CPU)    |
| `htop` / `atop` / `btop`                               | Enhanced interactive monitors                                        |
| `watch -n 1 'ps aux --sort=-%cpu \| head'`             | Snapshot every second                                                |

- **Zombie (`Z`)** — child exited but parent hasn't called `wait()`; consume no resources but hold a PID. Fix: make the parent reap them (or restart it).
- **Uninterruptible sleep (`D`)** — usually stuck in I/O (bad disk/NFS). Investigate with `ps -eo state,pid,cmd | grep ^D`.
- **Load average** — from `uptime`: 1/5/15-minute moving averages of runnable + uninterruptible processes. Compare to core count (`nproc`); a load of 4 on a 4-core box = fully utilized.
- **Process tree** — useful to find what spawned a runaway process (`pstree -sp <pid>`).
- **`/proc/<pid>/`** — live kernel view: `status`, `cmdline`, `fd/`, `limits`, `io`, `smaps`.

---
## 2. Memory Usage

Understanding how RAM is allocated, used, cached, and when the system is under pressure.

#### Core commands

| Command             | Purpose                                              |
| ------------------- | ---------------------------------------------------- |
| `free -h`           | Summary: total/used/free/shared/buff-cache/available |
| `vmstat 1`          | Virtual memory + CPU + I/O every second              |
| `vmstat -s`         | Memory statistics summary                            |
| `cat /proc/meminfo` | Raw kernel memory counters                           |
| `smem` / `ps_mem`   | Per-process proportional memory (PSS)                |
| `slabtop`           | Kernel slab cache usage                              |
| `swapon --show`     | Swap devices/**usage**                               |
**Reading `free -h`**
```
              total   used   free   shared  buff/cache  available
Mem:           15Gi   6.2Gi  1.1Gi  312Mi    8.4Gi       8.7Gi
Swap:          2.0Gi   0B     2.0Gi
```

- **used** = total − free − buff/cache
- **buff/cache** = page cache + buffers (reclaimable — this is _good_, not waste)
- **available** = what's realistically available for new apps (the number that matters)
- **Linux uses free RAM for caching** — "free" being low is normal and healthy.

---
## 3. Disk Utilization

Monitoring capacity (how full), usage (who's using it), and I/O performance (how fast).

#### Capacity — how full

| Command                             | Purpose                                       |
| ----------------------------------- | --------------------------------------------- |
| `df -h`                             | Filesystem usage, human-readable              |
| df -i                               | **Inode** usage (can fill up before bytes do) |
| `du -sh <dir>`                      | Directory size                                |
| du -h --max-depth=1 /var \| sort -h | Top space consumers in a directory            |
| `ncdu <dir>`                        | Interactive disk usage browser                |
| `lsblk`                             | Block devices and mount points                |
| `findmnt`                           | Mount tree                                    |

#### I/O Performance

| Command        | Purpose                                           |
| -------------- | ------------------------------------------------- |
| `iostat -xz 1` | Per-device throughput, IOPS, latency, utilization |
| `iotop -oPa`   | Per-process I/O (needs root)                      |
| `vmstat 1`     | `bi`/`bo` blocks in/out, `wa` I/O wait            |
| `pidstat -d 1` | Per-process I/O                                   |
| `dstat -d`     | Combined I/O view                                 |
| `sar -d 1 5`   | Historical/periodic disk stats (sysstat)          |

---
## 4. Service Management

Controlling long-running daemons — starting, stopping, enabling at boot, checking health, and reading their logs. On modern Linux this is **systemd**.

### Systemd basics

| Command                                          | Purpose                                           |
| ------------------------------------------------ | ------------------------------------------------- |
| `systemctl status <svc>`                         | State, PID, recent logs                           |
| `systemctl start/stop/restart <svc>`             | Control runtime state                             |
| `systemctl reload <svc>`                         | Reload config without restart (if supported)      |
| `systemctl enable/disable <svc>`                 | Boot-time auto-start                              |
| `systemctl is-active/is-enabled/is-failed <svc>` | Script-friendly checks                            |
| `systemctl list-units --type=service`            | Running services                                  |
| `systemctl list-unit-files --state=enabled`      | What starts at boot                               |
| `systemctl list-units --failed`                  | Broken services                                   |
| `systemctl cat <svc>`                            | Show unit file(s)                                 |
| `systemctl edit <svc>`                           | Create drop-in override (preferred over editing)  |
| `systemctl daemon-reload`                        | After editing unit files                          |
| `systemctl mask <svc>`                           | Prevent starting entirely (stronger than disable) |

---

## 4. Performance Observation

Measuring and interpreting CPU, memory, disk, and network behavior to find bottlenecks and trends.

- **CPU:** utilization (`%us/%sy`), saturation (run queue / load), errors (machine checks)
- **Memory:** utilization (`available`), saturation (swap `si/so`), errors (OOM)
- **Disk:** utilization (`%util`), saturation (`aqu-sz`, latency), errors (`dmesg`)
- **Network:** utilization (bandwidth), saturation (drops/retransmits), errors (`ip -s link`)

#### The Toolkit

| Tool                     | What it shows                                                            |
| ------------------------ | ------------------------------------------------------------------------ |
| `uptime` / `w`           | Load averages                                                            |
| `top` / `htop`           | Live CPU/mem/process                                                     |
| `vmstat 1`               | CPU (`us sy id wa st`), memory, I/O, context switches                    |
| `mpstat -P ALL 1`        | **Per-CPU** utilization (spot single-core bottlenecks)                   |
| `pidstat 1`              | Per-process CPU/mem/I/O                                                  |
| `iostat -xz 1`           | Disk I/O detail                                                          |
| sar                      | Historical metrics (sysstat); `sar -u`, `sar -r`, `sar -d`, `sar -n DEV` |
| `ss -s` / `ss -tunap`    | Socket summary / connections                                             |
| `perf top` / `perf stat` | CPU profiling, hardware counters                                         |
| `strace -c -p <pid>`     | Syscall counts/timing                                                    |
| `ltrace`                 | Library call tracing                                                     |
| `bpftrace` / `bcc` tools | Deep kernel tracing (advanced)                                           |

**Reading `vmstat 1`:**
```
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 2  0      0 500000  20000 800000    0    0    10    40  500 1200  8  3 88  1  0
```

- **r** — runnable processes (> cores = CPU contention)
- **b** — blocked (I/O wait) processes
- **si/so** — swap in/out (sustained > 0 = memory pressure)
- **us/sy/id/wa/st** — user / system / idle / I/O-wait / steal (steal = hypervisor contention on VMs)
- **cs** — context switches/sec










