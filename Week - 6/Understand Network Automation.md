**Network automation** uses code and scripts to configure, check, and talk to routers, switches, firewalls, and web services—instead of logging into each device and typing commands by hand.

Learning **5 core building blocks**—from basic sockets up to automated safety checks and scanning—explains how network tools work under the hood.

![Pasted image 20261211215204](extra/Pasted%20image%2020261211215204.jpg)

---
## 1. Socket Programming Fundamentals (Opening a Connection)

A **socket** is like a phone line in software that lets two programs send data to each other over a network. To connect, it needs an **IP address** (which machine) and a **port number** (which app on that machine).

- **TCP vs. UDP:**
  - **TCP (`SOCK_STREAM`):** Reliable and ordered—makes sure every piece of data arrives in the exact right order (like a phone call). Most automation uses TCP.
  - **UDP (`SOCK_DGRAM`):** Fast and lightweight—sends packets without waiting for confirmation (like sending postcards).
- **How a server listens:** Create socket → pick IP & port (`bind`) → wait for callers (`listen`) → answer a caller (`accept`) → talk (`send`/`recv`) → hang up (`close`).
- **How a client connects:** Create socket → dial the server (`connect`) → talk → hang up (`close`).
- **Always use timeouts:** Set a time limit (for example, 3 seconds) and handle connection errors so one offline router doesn't freeze your whole script.

```python
import socket

# Connect to a device on port 22 (SSH) with a 3-second timeout and read its greeting
with socket.create_connection(("192.0.2.10", 22), timeout=3.0) as sock:
    banner = sock.recv(1024)
    print(banner.decode(errors="replace").strip())
```

---
## 2. Network Communication (How Data Travels)

Sockets rely on lower network layers to carry messages safely from one machine to another.

- **Local vs. long-distance addresses:** **MAC addresses** deliver data inside the same local network, while **IP addresses** guide packets across different networks and routers.
- **Starting & ending TCP:** TCP begins with a quick 3-step greeting (`SYN`, `SYN-ACK`, `ACK`) to make sure both sides are ready, and closes cleanly when done.
- **Knowing where messages end:** TCP sends a continuous stream of bytes, so apps use markers—like a newline, a message length, or structured **JSON/XML**—to tell where one message stops and the next begins.
- **Encryption for safety:** Plain sockets send readable text anyone on the wire could spy on. Real-world automation wraps connections in **SSH** or **TLS** (like HTTPS) to keep passwords and configs private.

---
## 3. Service Interaction (Talking to Devices & APIs)

Automation tools talk to devices using standard management protocols instead of raw sockets directly.

| Method / Protocol | Common Port | Data Format | Best Used For |
| :--- | :--- | :--- | :--- |
| **SSH / CLI** | `22` | Plain text commands | Running `show` commands or updating older devices |
| **NETCONF** | `830` (over SSH) | XML | Safe, all-or-nothing config edits with easy rollback |
| **RESTCONF / REST API** | `443` (HTTPS) | JSON or XML | Talking to modern controllers, cloud networks, and firewalls |
| **gRPC / gNMI** | `9339` / custom TLS | Protocol Buffers (binary) | Fast, real-time live stats streaming from modern gear |
| **SNMP** | `161` / `162` (UDP) | OID numbers | Polling basic counters and interface up/down status |

- **Logins & smart retries:** Authenticate with API tokens or SSH keys (not hardcoded passwords), and if a device is temporarily busy, wait a moment and retry a few times—don't spam it in an endless loop.

---
## 4. Automated Checks (Verify Before & After)

Good network automation doesn't just push changes blindly—it checks that the network is healthy before and after every change.

- **Pre-checks (Before):** Save a snapshot of routing tables, neighbor connections, interface errors, and current config before touching anything.
- **Post-checks (After):** Check the exact same things right after the change and compare them to the "before" snapshot to prove everything works as planned.
- **Auto-rollback (Undo button):** If a post-check fails (for example, a link drops or a device becomes unreachable), automatically restore the saved backup config.

---
## 5. Basic Scanning Concepts (Discovering What's on the Network)

Network scanning finds out which devices are online, which ports are open, and what services are running so your device list stays accurate.

- **Finding live hosts:** Send pings (ICMP), local ARP requests, or quick TCP knocks on common ports to see which IP addresses respond.
- **Checking ports & services:** Test whether ports are **open** (accepting connections), **closed** (reachable, but nothing listening), or **filtered** (blocked by a firewall). Reading the service greeting ("banner") reveals what software is running.
- **Go slow & stay safe:** Limit how many devices you scan at once so you don't overload slow network equipment or trip security alarms.
- **Only scan with permission:** Never scan networks or IP ranges you aren't explicitly authorized to test, and always log when and where your scan ran.
