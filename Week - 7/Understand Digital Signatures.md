A **digital signature** works like a tamper-proof wax seal made with math. It uses a sender's **private key** to lock a hash of a message so anyone with the matching **public key** can verify **who sent it** and **that nobody changed it**.

![How digital signatures work](extra/Pasted%20image%2020261221190823.jpg)

---
## 1. Identity Verification (Who Signed This?)

A digital signature proves that whoever signed the data possesses the matching **private key**.

- **What it proves:** The signature was created by the private key paired with the public key you are checking.
- **What else you need:** You still need to know *who* truly owns that public key (usually via a certificate). Otherwise, an attacker could create their own key pair, sign malware, and claim to be someone else.
- **Difference from `HMAC`:** An `HMAC` uses one *shared* secret key, so only people who already share that secret can check it (and any of them could forge it). A digital signature lets *anyone* verify it using the public key, while only the private key owner can create it.

---
## 2. Non-Repudiation (No Taking It Back)

**Non-repudiation** means a sender cannot convincingly deny creating or approving a signed file or message later.

- **Why it works:** Only the owner holds the private key, so a valid signature is strong proof that it came from them.
- **Real-world limits to remember:**
  - **Shared or stolen keys:** If a private key leaks—or if five developers share the exact same signing key—you lose proof of *which* person actually signed it.
  - **Trusted timestamps:** Adding a verified timestamp from a timestamp server proves a file was signed *before* a key expired or got revoked.

---
## 3. Signature Workflows (How Signing Works)

Signing a huge 5 GB file directly with asymmetric math would be way too slow. Instead, real systems use a two-step **hash-then-sign** workflow (using algorithms like `Ed25519`, `ECDSA`, or `RSA-PSS`):

1. **Hash the file:** Run the file through a hash function (like `SHA-256`) to get a tiny, fixed-size fingerprint.
2. **Sign the fingerprint:** Lock that fingerprint using the signer's **private key** (ideally kept inside a cloud KMS or hardware token so it can't be copied).
3. **Attach the details:** Include the signature, the algorithm name, and the signer's certificate or key ID alongside the file (or in a separate `.sig` file).
4. **Keep signing keys safe in automation:** In CI/CD build pipelines, keep signing keys inside a secure KMS or use short-lived keys instead of leaving static private keys inside repository variables.

---
## 4. Verification Process (Checking a Signature)

Verification should follow a strict **"fail closed"** rule—if *any* single check fails, reject the file right away:

1. **Check the signer's key/certificate:** Find the public key or certificate and make sure it isn't expired or used for the wrong purpose.
2. **Check if it was revoked:** Make sure the certificate hasn't been canceled due to a key leak.
3. **Re-hash the received file:** Compute a fresh hash of the file you just received.
4. **Verify the math:** Use the public key to check that the signature matches your fresh hash. Never skip this step just because a `.sig` file exists.

---
## 5. Trust Models (How Do We Know Which Keys to Trust?)

Math can tell you a signature matches a public key—**trust models** decide which public keys you accept in the first place.

![Digital signature trust models](extra/Pasted%20image%2020261221190928.jpg)

| Trust Model | How Keys Are Trusted | Common Example | Main Trade-off |
| :--- | :--- | :--- | :--- |
| **Certificate Hierarchy (PKI)** | Trusted Root CAs vouch for smaller CAs, which vouch for websites/apps | `HTTPS` websites, company device certs | If a major CA gets hacked or makes a mistake, many users are affected |
| **Web of Trust** | Individual users personally verify and sign each other's keys | `PGP` / `OpenPGP` communities | Hard for everyday users to manage at large scale |
| **Trust On First Use (TOFU) / Pinning** | Save or hardcode a key's fingerprint the first time you trust it | `SSH` `known_hosts`, pinned app keys | Vulnerable if attacked on the very first connection; key changes require updates |
| **Direct Allowlist** | Manually pre-load trusted keys directly onto the device | Computer firmware (`Secure Boot`), isolated servers | Takes extra admin work as the number of devices grows |
