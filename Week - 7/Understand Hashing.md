**Hashing** is a **one-way** math process that turns data of any size (a password, a sentence, or a 10 GB video) into a short, fixed-length string called a **hash** or **digest**. Unlike encryption, hashing uses **no secret key** by default and **cannot be reversed** back into the original data.

---
## 1. Hash Functions (Digital Fingerprints)

A **cryptographic hash function** acts like a unique digital fingerprint for data (for example, `SHA-256` always outputs a `256`-bit fingerprint, no matter how big the input is).

- **Always consistent:** The exact same input *always* produces the exact same hash.
- **Avalanche effect:** Changing just one letter or bit flips roughly half of the output hash, making the new hash look completely unrelated to the old one.
- **One-way only:** Looking at a hash gives you zero clues about the original input, and you cannot "un-hash" it.
- **Very fast:** Standard hashes (`SHA-256`, `SHA-3`, `BLAKE3`) run super quickly—great for checking big files, **bad** for storing passwords directly.

![Avalanche effect in hashing](extra/Avalanche_effect.svg.webp)

---
## 2. Password Hashing (Protecting Logins)

People often pick short, predictable passwords. Because standard hashes like `SHA-256` are so fast, an attacker with modern GPUs can guess billions of passwords per second.

- **Use slow, memory-heavy password hashes:** Use **`Argon2id`** (top choice), **`bcrypt`**, or **`scrypt`**. They intentionally take extra time and memory, slowing down brute-force guessing massively.
- **Always add a Salt:** A **salt** is a unique random value added to each user's password *before* hashing. Even if two users pick the exact same password (`"password123"`), their stored hashes look completely different, defeating pre-made lookup tables (**rainbow tables**).
- **Optional Pepper:** A secret value stored separately from the database (like in a KMS) mixed in before hashing, adding an extra layer if the database leaks.

![Password hashing with salt](extra/Pasted%20image%2020261221190602.jpg)

---
## 3. Data Integrity (Spotting Changed Files)

Hashing lets you prove that a file or log hasn't changed—without needing to read or expose the original data.

- **Checking downloads:** Software sites post the `SHA-256` hash next to a download link. After downloading, you hash the file on your computer and confirm the two strings match.
- **Tamper-evident logs:** Security systems chain log hashes together so attackers can't quietly erase or edit past log entries without breaking the chain.
- **Watch out for active attackers:** A plain hash catches *accidental* corruption or basic file swaps. If a hacker can change *both* the download file and the `.sha256` text next to it, you need a keyed hash (**HMAC**) or a **digital signature** to prove who created it.

---
## 4. Hash Verification (Checking Safely)

Verifying a hash means computing a fresh hash and comparing it against a trusted saved one:

1. **Get the trusted hash:** Pull the expected hash from a signed source, official site, or your database.
2. **Compute cleanly:** Hash files in small chunks so huge files don't fill up RAM. For passwords, read the stored salt and settings, then re-run the same password hash function.
3. **Compare in constant time:** When comparing security tokens or `HMAC` values in code, use constant-time comparison (like `hmac.compare_digest` in Python) instead of `==`, so attackers can't guess matching characters by measuring tiny response-time differences.

---
## 5. Collision Awareness (Which Hashes to Trust)

A **collision** happens when two *different* inputs accidentally produce the exact same hash. Because hashes have a fixed length while inputs can be endless, collisions theoretically exist—a strong hash simply makes finding one practically impossible.

| Hash Algorithm | Current Status | What You Should Do |
| :--- | :--- | :--- |
| **`MD5`** | **Broken** for security | Attackers can fake matching `MD5` hashes easily; never use it for security |
| **`SHA-1`** | **Broken** for security | Collisions have been proven; retired from web certificates and signatures |
| **`SHA-256` / `SHA-512`** | **Safe standard** | Great for file integrity and checksums; pair with `HMAC` or signatures for trust |
| **`SHA-3` / `BLAKE2` / `BLAKE3`** | **Modern alternatives** | Built differently under the hood; fast and reliable modern choices |
