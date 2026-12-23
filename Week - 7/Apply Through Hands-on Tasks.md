This guide shows the core security concepts in action using real captures and terminal checks.

---
## 1. Analyze HTTPS Traffic

When you visit an HTTPS website, your data is encrypted before leaving your device. Even if someone captures your network packets in Wireshark, they can see *who* you are talking to, but the actual page content shows up as **Encrypted Application Data** instead of readable text.

![Wireshark HTTPS encrypted payload capture 1](extra/Pasted%20image%2020261221193000.png)

![Wireshark HTTPS encrypted payload capture 2](extra/Pasted%20image%2020261221193043.png)

---
## 2. Investigate Certificates

Browsers use digital certificates to verify that a website is real before trusting it. Viewing the certificate details shows **who owns the site** (`*.google.com`), **who vouched for it** (`Google Trust Services`), **when it expires**, and its unique **SHA-256 fingerprints**.

![Browser certificate viewer for google.com](extra/Pasted%20image%2020261221193448.png)

---
## 3. Explore Hashing Workflows

Hashing creates a unique digital fingerprint for a file. Even a tiny change to what is inside the file produces a completely different hash.

![MD5 hash of file.txt before editing](extra/Pasted%20image%2020261221193851.png)

After changing the contents of `file.txt`:

![MD5 hash of file.txt after editing](extra/Pasted%20image%2020261221194027.png)

> The entire hash value changed completely, even though `file.txt` kept the exact same filename.
