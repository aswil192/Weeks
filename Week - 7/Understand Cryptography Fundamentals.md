**Cryptography** is the math behind modern cybersecurity. It protects data while it travels across public networks (like the internet) and while it sits saved on hard drives or servers.

---
## 1. What is Cryptography?

Literally meaning "secret writing," **cryptography** scrambles readable information so only authorized people or systems can read and trust it.

It takes normal, readable data (**plaintext**), runs it through a math formula (**cipher**) using a secret value (**key**), and turns it into scrambled text (**ciphertext**). Only someone with the right key can turn it back (**decryption**) into readable data.

![Plaintext encryption and decryption flow](extra/Pasted%20image%2020261221184855.jpg)

- **Plaintext:** The original, readable message or file (like a password, chat message, or log line).
- **Cipher (Encryption Algorithm):** The math recipe that scrambles the data (for example, `AES` or `RSA`).
- **Key:** The secret value that controls the recipe. Even if an attacker knows which recipe you used, they cannot unlock the data without the key.
- **Ciphertext:** The scrambled, unreadable result.

---
## 2. Security Goals

Cryptography is not just about hiding secrets. It solves **4 main security goals** so data stays safe even if an attacker intercepts it:

![Cryptography security goals](extra/Pasted%20image%2020261221184935.jpg)

| Security Goal | Simple Question | Main Tool Used |
| :--- | :--- | :--- |
| **Confidentiality** | Who is allowed to read this? | Encryption (`AES`, `RSA`, `ChaCha20`) |
| **Integrity** | Was this changed or damaged? | Hashing & Keyed Hashes (`SHA-256`, `HMAC`) |
| **Authentication** | Who actually sent this? | Digital Signatures, Certificates, Passwords |
| **Non-Repudiation** | Can the sender deny sending it later? | Digital Signatures (Public/Private Keys) |

---
## 3. Confidentiality (Keeping Secrets Private)

**Confidentiality** makes sure sensitive data stays private so only approved people or systems can read it.

- **How it works:** Using **encryption**. If a hacker spies on your network traffic, they only see random-looking gibberish instead of your passwords or messages.
- **Everyday examples:** `HTTPS` protecting web browsing, `AES-256` locking a laptop's hard drive, or end-to-end encryption in messaging apps.
- **What it stops:** Eavesdropping and data leaks.

---
## 4. Integrity (Detecting Tampering)

**Integrity** makes sure data has not been changed, corrupted, or faked—whether by a network glitch or an attacker—without you noticing.

- **How it works:** Using **cryptographic hashing** (like `SHA-256`). A hash turns any file or message into a fixed-length "fingerprint." If even **one single letter or bit** changes, the entire fingerprint changes completely (called the **avalanche effect**).
- **Everyday examples:**
  - Checking the `SHA-256` checksum of a downloaded installer to verify it wasn't swapped with malware.
  - Checking whether a log file or database entry was edited after being saved.
- **What it stops:** Hidden edits, corrupted files, and attackers changing messages mid-flight (**Man-in-the-Middle** tampering).

---
## 5. Authentication (Proving Identity)

**Authentication** proves **who** a user, server, or device really is—so you know you are talking to the real thing, not an imposter.

- **How it works:** By proving you hold a secret (like a password, API key, or a **private key** used to create a digital signature). An **HMAC** mixes a secret key with a hash so you can check both *who sent it* and *that it wasn't changed* at the same time.
- **Everyday examples:**
  - Your browser checking a website's `HTTPS` certificate to confirm you are really on your bank's site, not a fake copy.
  - Using an `SSH` key to log into a remote Linux server.
- **What it stops:** Impersonation, fake websites, and spoofing.

---
> **Non-repudiation** builds on authentication: using a digital signature created with a sender's private key, the sender cannot truthfully claim later, *"I never sent that."*
