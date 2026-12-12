
Security tools, automation scripts, and network utilities in Python rely on a handful of high-leverage librariesâ€”`requests`, `json`, `os`, `socket`, and `subprocess`â€”to talk to APIs, parse payloads, interact with the operating system, open network connections, and launch external commands. Each module also carries distinct security risks if fed untrusted input or misconfigured.

---
## 1. Requests

The third-party **`requests`** library simplifies HTTP/HTTPS communication for API clients, security scanners, and webhook integrations.

![Pasted image 20261212163106.jpg](extra/Pasted%20image%2020261212163106.jpg)

- **Always set a `timeout`:** Omitting `timeout` can cause a script to hang indefinitely on a stalled server or slow-loris-style response.

- **Keep TLS certificate verification enabled:** Never set `verify=False` in production code (it disables server certificate validation and exposes traffic to man-in-the-middle interception); if a private CA is required, pass `verify="/path/to/ca-bundle.pem"`.

- **Validate URLs and responses:** When fetching user-supplied URLs, validate schemes (`https`) and block internal/loopback IP ranges to prevent Server-Side Request Forgery (SSRF), and call `resp.raise_for_status()` to catch HTTP error statuses.

```python
import requests

headers = {"Accept": "application/json", "User-Agent": "SecurityCheck/1.0"}
try:
    resp = requests.get("https://httpbin.org/get", headers=headers, timeout=5)
    resp.raise_for_status()
    data = resp.json()
    print(data.get("url"))
except requests.RequestException as exc:
    print(f"HTTP error: {exc}")
```

---
## 2. JSON

Python's built-in **`json`** module parses and serializes JSON data exchanged with web APIs, configuration files, and security logs.

- **Treat parsed JSON as untrusted data:** `json.loads()` produces plain Python dicts, lists, strings, numbers, booleans, and `None`â€”it does not execute code, but you still must validate expected keys, types, and size limits before acting on fields.

- **Avoid logging secrets:** Never serialize raw tokens, API keys, or session cookies into unencrypted JSON logs or error payloads.

```python
import json

raw_payload = '{"host": "10.0.0.15", "open_ports": [22, 443], "active": true}'
parsed = json.loads(raw_payload)

if isinstance(parsed, dict) and isinstance(parsed.get("open_ports"), list):
    print("Monitored host:", parsed["host"])
    print("Formatted output:", json.dumps(parsed, indent=2))
```

---
## 3. OS

The built-in **`os`** module interacts with environment variables, file paths, and operating system metadata.

- **Read secrets from environment variables, not hardcoded strings:** Store API keys and credentials in environment variables or a secret manager rather than committing them to source control.

- **Prevent path traversal:** Untrusted filenames like `../../etc/passwd` can escape an intended directory. Resolve paths and verify they stay inside a safe base directory (`os.path.commonpath` or `pathlib.Path.resolve()`), and avoid `os.system()` when argument lists are needed.

```python
import os

env_mode = os.environ.get("APP_ENV", "production")
base_dir = os.path.abspath("./reports")
requested_file = os.path.basename("audit_summary.txt")  # strips directory components
safe_path = os.path.abspath(os.path.join(base_dir, requested_file))

if os.path.commonpath([base_dir, safe_path]) == base_dir:
    print(f"[{env_mode}] Safe report path: {safe_path}")
```

---
## 4. Socket

The built-in **`socket`** module provides low-level network programming over TCP/IP and UDPâ€”useful for port checks, banner grabs, and custom network protocols.

- **Set explicit socket timeouts:** Call `sock.settimeout(seconds)` so network calls do not block forever on unreachable hosts or filtered ports.

- **Close sockets deterministically:** Always close sockets inside a `with` context block (`with socket.create_connection(...) as sock:`) so file descriptors are released cleanly.

- **Respect scope and authorization:** Only scan or connect to systems and networks you own or have explicit written authorization to test.

The diagrams below illustrate how TCP sockets establish a connection via the three-way handshake (`SYN`, `SYN/ACK`, `ACK`).

![Pasted image 20261212163328.jpg](extra/Pasted%20image%2020261212163328.jpg)

```python
import socket

target_host = "example.com"
target_port = 443

try:
    with socket.create_connection((target_host, target_port), timeout=3.0) as sock:
        peer_ip, peer_port = sock.getpeername()
        print(f"Connected to {target_host} ({peer_ip}:{peer_port})")
except OSError as exc:
    print(f"Connection failed on {target_host}:{target_port}: {exc}")
```

---
## 5. Subprocess

The built-in **`subprocess`** module spawns external system commands and captures their output or exit status.

- **Never use `shell=True` with untrusted input:** Passing a string with `shell=True` invokes a system shell (`/bin/sh` or `cmd.exe`), creating a **command injection** risk if any part comes from user input or external data.

- **Pass arguments as a `list`:** Call `subprocess.run(["cmd", "arg1", "arg2"], shell=False, check=True, text=True, capture_output=True, timeout=10)` so arguments are passed directly to `execve` without shell interpretation.

```python
import subprocess

result = subprocess.run(
    ["python3", "--version"],
    shell=False,
    check=True,
    text=True,
    capture_output=True,
    timeout=5,
)
print("Interpreter version:", result.stdout.strip())
```

