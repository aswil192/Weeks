**Asymmetric encryption** (also called **public-key cryptography**) uses a mathematically linked **pair of keys**—a **public key** and a **private key**—instead of one shared secret. While symmetric encryption is great for speed, asymmetric encryption solves two huge problems: **safely agreeing on secrets over public networks** and **proving who created data**.

---
## 1. Public Keys (The Open Padlock)

A **public key** is the half of the pair you can safely share with anyone in the world—like handing out open padlocks.

- **What it can do:** Lock (encrypt) messages so *only* the matching private key can open them, or check a **digital signature** created by that private key.
- **What it cannot do:** It cannot unlock messages locked with it, and it cannot create fake signatures.
- **Important catch:** "Public" does not automatically mean "safe to trust blindly." If a hacker tricks you into using *their* public key instead of your friend's, you end up locking your message for the hacker. That is why public keys are wrapped inside trusted **certificates**.

![Public and private key encryption](extra/Pasted%20image%2020261221190144.png)

---
## 2. Private Keys (The Secret Key)

A **private key** is the secret half of the pair that **only the owner** ever holds and must never share.

- **What it can do:** Unlock messages locked with its matching public key, and create **digital signatures** that prove identity.
- **Stays in one place:** Unlike a symmetric key (which must be copied to both sides), a private key never needs to leave its owner's device, hardware token, or secure vault.
- **What happens if it leaks:** Anyone who steals a private key can pretend to be the owner—signing fake code or messages—and potentially unlock past traffic if temporary session keys weren't used.

---
## 3. Key Exchange (Agreeing on a Secret in Public)

Asymmetric math is much slower than symmetric math, so systems don't use it to encrypt huge files or entire video streams. Instead, they use asymmetric crypto at the start to **safely agree on a fast symmetric key**.

![Asymmetric key exchange](extra/Pasted%20image%2020261221190308.jpg)

- **Diffie-Hellman / `ECDH` (Shared Secret Math):** Both sides create temporary key pairs, swap only their public parts over the internet, and each calculate the exact same secret number locally. Anyone eavesdropping sees only the public parts and cannot figure out the shared secret.
- **Forward Secrecy (`ECDHE`):** By creating brand-new temporary keys for *every* connection, even if someone steals a server's main identity key years later, they still cannot unlock old recorded traffic.
- **Avoid static `RSA` key transport:** Sending a secret encrypted directly with a server's long-term `RSA` key lacks forward secrecy, so modern `TLS 1.3` removed it.

---
## 4. Digital Trust (Knowing Who Owns a Key)

Math proves that a public key and private key belong together—it does **not** tell you whether a key actually belongs to `google.com` or to a scammer. **Digital trust** connects keys to real identities:

- **Certificates & Certificate Authorities (PKI):** Trusted organizations called **Certificate Authorities (CAs)** check who owns a domain and sign an **X.509 certificate** saying, *"Yes, this public key belongs to this website."* Your browser checks that signature against its built-in list of trusted CAs.
- **Public logs & short lifespans:** Public certificate logs help catch fake certificates quickly, and short-lived certificates shrink the window of damage if a key is stolen.
- **Trust On First Use (TOFU) & Pinning:** Tools like `SSH` save a server's key fingerprint the first time you connect (`known_hosts`) and warn you loudly if that key ever changes later.

---
## 5. Practical Applications

| Where It Is Used | Common Tools | What It Does |
| :--- | :--- | :--- |
| **`HTTPS` / `TLS` websites** | `ECDHE` (key exchange), `ECDSA` / `RSA` (signing) | Proves the website is real and sets up a fast symmetric session key |
| **Software & app signing** | `Ed25519`, `ECDSA`, `RSA` | Proves an installer or update really came from the developer untouched |
| **`SSH` & automated logins** | `Ed25519`, `ECDSA` | Logs you into servers safely without typing or sending passwords |
| **Signed emails & documents** | `RSA`, `ECC` (`PGP`, `S/MIME`) | Proves who wrote an email and that nobody edited it |
| **Device secure boot** | `ECC`, `RSA` | Checks that a computer's startup firmware is genuine before running it |

---
> **Simple rule to remember:** **Asymmetric encryption handles trust and key setup; symmetric encryption handles the heavy lifting of locking the actual data.** Also, because future quantum computers threaten today's `RSA` and `ECDH` math, organizations are beginning to upgrade key exchange to post-quantum-safe algorithms.
