**Secure communications** combine encryption, hashing, and certificates so two devices can talk across untrusted networks (like public Wi-Fi or the internet) without anyone spying, editing messages, or pretending to be someone else.

---
## 1. HTTPS (Safe Web Browsing)

**HTTPS** (HTTP Secure) is simply normal web traffic (`HTTP`) wrapped inside an encrypted **`TLS`** tunnel, usually on port `443` (or `HTTP/3` over `QUIC`, which builds `TLS 1.3` right in).

- **What `HTTPS` hides:** Webpage content, passwords, login cookies, form inputs, API tokens, and which specific page URL path you visit.
- **What `HTTPS` does *not* hide:** Your IP address, the server's IP address, roughly how much data you send, and your DNS lookups (unless you also encrypt DNS).
- **No silent downgrades:** Modern websites use **`HSTS`**, which tells your browser, *"Only ever connect to me over HTTPS—never fall back to unencrypted HTTP."*

---
## 2. TLS (The Security Layer Under HTTPS)

**TLS** (Transport Layer Security) is the protocol that agrees on keys, checks who the server is, and locks all data moving between your device and a server.

![TLS secure connection overview](extra/Pasted%20image%2020261221191107.jpg)

- **Step 1 — Handshake:** Client and server agree on a `TLS` version and encryption methods, verify the server's certificate, and set up temporary shared symmetric keys (using `ECDHE` for forward secrecy). Sometimes *both* sides check each other's certificates (**mTLS**).
- **Step 2 — Record Layer (Sending data):** Actual messages are broken into chunks, encrypted with fast authenticated encryption (like `AES-GCM` or `ChaCha20-Poly1305`), and numbered in order so attackers cannot replay old packets.
- **Why `TLS 1.3` is better:** It drops weak old features, forces forward secrecy on every connection, and finishes the handshake faster (1 round trip instead of 2).

---
## 3. SSL History (Why People Still Say "SSL")

**SSL** (Secure Sockets Layer) was the original protocol from the 1990s before **TLS** replaced it. People still say *"SSL certificate"* out of habit, even though real `SSL` is completely retired and unsafe.

| Version | Status Today | Key Takeaway |
| :--- | :--- | :--- |
| **`SSL 2.0` / `SSL 3.0`** | **Broken & retired** | Full of security flaws (`POODLE`, weak checks); never use |
| **`TLS 1.0` / `TLS 1.1`** | **Retired** | Disabled by modern browsers due to outdated ciphers |
| **`TLS 1.2`** | **Older, still supported** | Safe *only* when configured with modern ciphers and `ECDHE` |
| **`TLS 1.3`** | **Current standard** | Faster setup, simpler choices, and strong security by default |

---
## 4. Secure Channels (Safe Pipes for Data)

A **secure channel** is a protected connection across an unsafe network that guarantees **privacy**, **no tampering**, **freshness** (blocking replayed packets), and **verified identity**.

- **Common examples:** `TLS` (`HTTPS`, secure APIs), `SSH` (remote server logins), and VPN tunnels (`WireGuard`, `IPsec`).
- **Stopping replay attacks:** Sequence numbers and one-time nonces prevent an attacker from recording a valid encrypted packet (like *"transfer \$100"*) and sending it again to trigger it twice.
- **Zero-trust networks (`mTLS`):** Inside modern cloud apps, microservices use **mutual TLS (`mTLS`)** so *both* the client service and server service prove their identity before sharing data.

---
## 5. Certificate Concepts (Digital ID Cards)

**Certificates** (`X.509`) act like digital passports: they connect a website name to a public key and carry a trusted signature so your browser doesn't need to know every website's key ahead of time.

![Certificate chain of trust](extra/Pasted%20image%2020261221191145.jpg)

- **Chain of Trust:**
  1. **Root CA:** A top-level trusted authority pre-installed on your OS or browser (kept offline for safety).
  2. **Intermediate CA:** Approved by the Root CA to handle daily certificate signing.
  3. **Leaf Certificate:** The actual certificate installed on a website or server.
- **What gets checked:** Does the website name match the certificate's **Subject Alternative Name (`SAN`)** list? Is today's date within the **valid start and end dates**? Are the **signatures** valid up the chain?
- **Canceling & renewing:** If a certificate's private key leaks, it must be revoked (via **CRLs**, **OCSP**, or short expiration windows). Most sites automate renewals with tools like **ACME** (used by Let's Encrypt) so certificates don't accidentally expire and break the site.
