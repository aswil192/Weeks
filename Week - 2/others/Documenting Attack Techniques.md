
## Table of Contents

- [[#1. Reconnaissance]]
- [[#2. Initial Access]]
- [[#3. Execution]]
- [[#4. Persistence]]
- [[#5. Privilege Escalation]]
- [[#6. Defense Evasion]]
- [[#7. Credential Access]]
- [[#8. Discovery]]
- [[#9. Lateral Movement]]
- [[#10. Collection & Exfiltration]]
- [[#11. Command & Control (C2)]]
- [[#12. Impact]]
- [[#Detection Cheat Sheet]]

---

## 1. Reconnaissance
| Technique | Description | Common Tools | Detection |
|---|---|---|---|
| OSINT gathering | Passive info collection on targets | theHarvester, Maltego, Shodan | N/A (passive) |
| Port scanning | Enumerate open ports/services | Nmap, Masscan | Firewall/IDS logs, scan signatures |
| Subdomain enumeration | Discover exposed subdomains | Amass, Sublist3r | DNS query logs |
| Web fingerprinting | Identify tech stack | Wappalyzer, WhatWeb | Web server logs |

---

## 2. Initial Access
- **Phishing** — malicious attachments/links (email, SMS)
- **Valid accounts** — leaked/weak credentials
- **Exploit public-facing apps** — unpatched CVEs (VPN, web apps)
- **Supply chain compromise** — third-party software/dependencies
- **Drive-by compromise** — malicious sites/ads
- **Physical access** — USB drops, tailgating

---

## 3. Execution
- **Command & Scripting Interpreters** — PowerShell, Bash, Python, WMI
- **Scheduled tasks / Cron** — timed execution
- **User execution** — tricking user into running payload
- **Exploitation for client execution** — Office macros, browser RCE

---

## 4. Persistence
- Registry Run keys / Startup folder
- Scheduled tasks / systemd services
- Account creation / SSH authorized_keys
- Web shells on servers
- Bootkit / firmware implants

---

## 5. Privilege Escalation
| OS | Technique |
|---|---|
| Windows | Token impersonation, UAC bypass, unquoted service paths, DLL hijacking |
| Linux | SUID binaries, sudo misconfig, cron jobs, kernel exploits |
| Cloud | IAM misconfig, role chaining |

---

## 6. Defense Evasion
- **Obfuscation / encoding** — PowerShell `-enc`, base64 payloads
- **Living off the Land (LOLBins)** — certutil, mshta, rundll32
- **Rootkits / bootkits**
- **Log tampering / timestomping**
- **AV/EDR bypass** — AMSI patching, direct syscalls

---

## 7. Credential Access
- **Kerberoasting / AS-REP Roasting** (AD)
- **LSASS dumping** — Mimikatz, procdump
- **Password spraying / brute force**
- **Credential dumping from browsers / keychains**
- **Phishing for credentials** (fake portals)

---

## 8. Discovery
- Network share enumeration (`net view`, `smbclient`)
- AD enumeration (BloodHound, PowerView)
- Cloud resource enumeration (ScoutSuite, Pacu)
- System info gathering (`whoami`, `systeminfo`, `uname -a`)

---

## 9. Lateral Movement
- **Pass-the-Hash / Pass-the-Ticket**
- **RDP / SSH pivoting**
- **SMB / WinRM / PsExec**
- **Remote service creation**
- **Internal phishing**

---

## 10. Collection & Exfiltration
- Data staging (archiving, compression)
- Exfil over **C2 channel**, **DNS tunneling**, **HTTPS**, **cloud storage**
- Clipboard / screen capture / keylogging

---

## 11. Command & Control (C2)
| Channel | Example |
|---|---|
| HTTP/HTTPS beaconing | Cobalt Strike, Sliver |
| DNS tunneling | dnscat2 |
| Domain fronting | CDN abuse |
| Social media / legit services | Telegram, GitHub |

---

## 12. Impact
- **Ransomware** — encryption + extortion
- **Data destruction / wipers**
- **Defacement**
- **Denial of Service (DoS/DDoS)**
- **Business email compromise (BEC)**

---

## References
- MITRE ATT&CK: https://attack.mitre.org/
- CISA Known Exploited Vulnerabilities: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- OWASP Top 10: https://owasp.org/www-project-top-ten/

---