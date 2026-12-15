**What this file is (in simple words):** Three ready-to-use report templates used in real security work. Security teams use standard templates so important facts—like what broke, how serious it is, and how to fix it—are never forgotten.

1. **Vulnerability Assessment / Penetration Test Report** — Shares security bugs found during testing and how to fix them.
2. **Security Incident Response & Post-Mortem Report** — Explains what happened during a real attack or breach, how it was stopped, and how to prevent it next time.
3. **Cloud & Infrastructure Compliance Audit Report** — Checks whether servers and cloud accounts follow required security rules (pass/fail checklist).

### Quick Key Terms Used Below
- **CVSS:** A 0–10 score showing how dangerous a security bug is (9–10 = Critical).
- **IDOR:** A bug where changing an ID in a URL lets you see another user's private data.
- **XSS:** A bug where an attacker injects malicious script into a web page.
- **IoCs (Indicators of Compromise):** Clues left behind by an attacker (bad IP addresses, leaked keys, malicious file hashes).
- **5 Whys:** Asking "why?" five times to find the real root problem instead of just blaming a surface mistake.
- **CAPA (Corrective & Preventive Action):** Concrete follow-up tasks with an owner and deadline so the same issue doesn't happen again.
- **Least Privilege:** Giving each account only the minimum permissions it truly needs.

---

# 1. Vulnerability Assessment & Penetration Test Report

## Document Control
* **Target System / Application:** `[Application / Infrastructure Name]`
* **Assessment Type:** `[Black-box / Gray-box / White-box Penetration Test / Vulnerability Scan]`
* **Testing Window:** `[YYYY-MM-DD]` to `[YYYY-MM-DD]`
* **Prepared By:** `[Security Engineer / Team Name]`
* **Overall Risk Posture:** `[Critical / High / Medium / Low]`

---

## 1.1 Executive Summary
A plain-language overview for managers and non-technical leaders.
* **Objective:** `[e.g., Check if the customer portal is secure before launching to the public.]`
* **Key Takeaways:** `[Total bugs found, biggest business risks, and what security controls worked well.]`
* **Immediate Recommendations:** `[Top 2–3 urgent fixes to do first.]`

---

## 1.2 Scope & Methodology

### In-Scope Assets
* `https://app.example.com` (Web Application)
* `https://api.example.com/v2` (REST API)
* `203.0.113.0/24` (External Perimeter Network)

### Out-of-Scope Assets
* Third-party payment processor endpoints
* Denial-of-Service (DoS/DDoS) testing and social engineering

### Methodology & Frameworks
Testing was conducted using manual exploitation techniques and automated scanning aligned with:
* **OWASP Top 10 (2021)** & **OWASP ASVS**
* **NIST SP 800-115** (Technical Guide to Information Security Testing and Assessment)
* **CVSS v3.1 / v4.0** for severity scoring

---

## 1.3 Findings Summary

| ID | Finding Title | Severity | CVSS | Affected Asset | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `VULN-001` | Broken Object Level Authorization (IDOR) | Critical | 9.1 | `api.example.com/v2/users/{id}` | Open |
| `VULN-002` | Stored Cross-Site Scripting (XSS) | High | 7.4 | `app.example.com/profile` | Open |
| `VULN-003` | Missing Rate Limiting on Authentication | Medium | 5.3 | `auth.example.com/login` | Open |
| `VULN-004` | Verbose Server Error Headers | Low | 3.1 | `api.example.com` | Remediated |

---

## 1.4 Detailed Technical Findings

### `[VULN-001]` Broken Object Level Authorization (IDOR)
* **Severity:** Critical (`CVSS: 9.1`)
* **Affected Component:** `GET /api/v2/users/{user_id}/invoices`
* **Description:** The API checks that you are logged in, but does not check whether the requested `user_id` actually belongs to you before returning billing records.
* **Steps to Reproduce:**
  1. Log in as a normal user (`User A`, ID `1004`).
  2. Capture the request to `GET /api/v2/users/1004/invoices`.
  3. Change the ID to `1005` (`User B`) and send the request again.
  4. The server replies `HTTP 200 OK` with `User B`'s private invoice details.
* **Business Impact:** Any logged-in user can look up and download private financial data belonging to other customers.
* **Remediation (How to Fix):** Check on the server side that the requested `user_id` matches the currently logged-in user before returning data.
* **Verification Criteria:** Asking for someone else's ID must always return `HTTP 403 Forbidden`.

---

# 2. Security Incident Response & Post-Mortem Report

## Incident Metadata
* **Incident ID:** `INC-2026-0042`
* **Incident Title:** `[e.g., Unauthorized IAM Access Key Usage in Production]`
* **Severity Level:** `[SEV-1 (Critical) / SEV-2 (High) / SEV-3 (Medium)]`
* **Incident Commander:** `[Name]`
* **Current Status:** `[Contained / Eradicated / Recovered / Closed]`
* **Date & Time Detected (UTC):** `[YYYY-MM-DD HH:MM UTC]`
* **Date & Time Resolved (UTC):** `[YYYY-MM-DD HH:MM UTC]`

---

## 2.1 Executive Summary
* **What Happened:** `[Brief 2–3 sentence explanation of the incident.]`
* **Root Cause:** `[e.g., Compromised developer credentials committed to a public repository.]`
* **Impact:** `[Systems affected, data exposed/exfiltrated, customer downtime duration.]`
* **Resolution:** `[Actions taken to contain, eradicate, and prevent recurrence.]`

---

## 2.2 Incident Timeline (UTC)

| Timestamp (UTC) | Event / Action Taken | Source / Actor |
| :--- | :--- | :--- |
| `2026-12-10 08:14` | Anomalous API calls (`ListBuckets`, `GetObject`) detected from unrecognized IP. | Cloud SIEM Alert |
| `2026-12-10 08:22` | On-call engineer acknowledged alert and escalated to Incident Response Team. | SOC Analyst |
| `2026-12-10 08:35` | Compromised IAM access key deactivated and active sessions revoked. | IR Lead |
| `2026-12-10 09:10` | Forensic audit of CloudTrail logs confirmed scope of accessed objects. | Security Engineer |
| `2026-12-10 11:00` | Credentials rotated across dependent services; normal operations verified. | Platform Team |

---

## 2.3 Indicators of Compromise (IoCs)

| Type | Indicator Value | Context / Notes |
| :--- | :--- | :--- |
| IPv4 Address | `198.51.100.42` | Source IP performing unauthorized API enumeration |
| IAM Access Key | `AKIAIOSFODNN7EXAMPLE` | Compromised key (now deleted) |
| User-Agent | `aws-cli/2.15.0 Python/3.11` | Used during anomalous session |
| File Hash (SHA-256) | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` | Malicious script dropped on staging host |

---

## 2.4 Root Cause Analysis (5 Whys)
1. **Why did unauthorized access occur?** An attacker obtained a valid AWS IAM access key.
2. **Why was the access key available to the attacker?** It was hardcoded in a configuration file pushed to a public Git repository.
3. **Why was the secret committed without being blocked?** Pre-commit secret scanning hooks were not enabled on the repository.
4. **Why did the key allow broad data access?** The IAM user had overly permissive `AmazonS3ReadOnlyAccess` instead of least-privilege bucket scoping.
5. **Root Cause:** Lack of automated secret scanning in CI/CD pipelines combined with static long-lived credentials.

---

## 2.5 Corrective & Preventive Action Plan (CAPA)

| Action ID | Corrective Action | Priority | Owner | Target Date |
| :--- | :--- | :--- | :--- | :--- |
| `CAPA-01` | Enable automated secret scanning and push protection across all Git organizations. | P1 | DevSecOps | `[YYYY-MM-DD]` |
| `CAPA-02` | Migrate workloads from static IAM keys to short-lived OIDC / IAM Roles. | P1 | Cloud Infra | `[YYYY-MM-DD]` |
| `CAPA-03` | Enforce least-privilege S3 bucket policies and block public access globally. | P2 | Security Ops | `[YYYY-MM-DD]` |

---

# 3. Cloud & Infrastructure Compliance Audit Report

## Audit Overview
* **Environment Audited:** `[AWS Production / Azure Core / Kubernetes Cluster]`
* **Compliance Benchmark:** `[CIS Benchmarks v3.0 / ISO 27001 / SOC 2 Type II / PCI-DSS v4.0]`
* **Audit Date:** `[YYYY-MM-DD]`
* **Auditor:** `[Name / Compliance Team]`

---

## 3.1 Control Assessment Summary

| Control ID | Control Domain | Requirement | Status | Gap / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `IAM-01` | Identity & Access | MFA enforced for all console and privileged users | **Pass** | Verified via IAM credential report |
| `NET-04` | Network Security | No security groups allow `0.0.0.0/0` ingress on SSH/RDP | **Fail** | 2 legacy bastions expose port 22 |
| `LOG-02` | Logging & Monitoring | Audit logs enabled across all regions with integrity validation | **Pass** | Centralized in immutable log archive |
| `ENC-03` | Data Protection | All object storage buckets encrypted at rest using KMS CMK | **Partial** | 1 analytics bucket uses default SSE-S3 |

---

## 3.2 Remediation Roadmap

1. **Restrict Administrative Ingress (`NET-04`):** Replace direct SSH access on the two legacy bastion hosts with AWS Systems Manager Session Manager / Zero-Trust VPN within 7 days.
2. **Standardize KMS Encryption (`ENC-03`):** Update Terraform module for the analytics storage bucket to enforce customer-managed KMS keys within 14 days.