
---

# Penetration Testing Project — Mediroza General Hospital

A black-box external web application penetration test performed against a designated Networkwalks training target, `medirozahospital.com`, simulating an unauthenticated attacker from initial reconnaissance through to full data exposure.

> **Disclaimer:** This assessment was conducted strictly for educational purposes against an authorized Networkwalks training target. None of the techniques, payloads, or tools documented here should be used against any system without explicit written permission from its owner.

---

## 📋 Project Overview

| | |
|---|---|
| **Target** | medirozahospital.com |
| **Test Type** | Black-box, external web application |
| **Engagement** | Networkwalks, Batch B084, Week 4 |
| **Findings** | 7 total — 3 Critical, 2 High, 2 Medium |

The engagement traced a full attack chain: a disclosed `robots.txt` led to the patient portal, a SQL injection flaw bypassed login authentication, encrypted PDF reports were cracked offline, and metadata inside a cracked report pointed to a forgotten backup directory — which exposed a complete database dump containing confidential staff salary and shareholder records.

## 🗂️ Repository Structure
```
├── patient reports/
│   ├── mediroza_staff_shareholders.xlsx   # Staff & shareholder data recovered from the exposed DB backup
│   ├── patient_report_1.pdf               # Cracked patient report (encrypted PDF)
│   ├── patient_report_1.hash.txt          # Extracted hash used to crack patient_report_1.pdf
│   ├── patient_report_2.pdf               # Cracked patient report (encrypted PDF)
│   ├── patient_report_2.hash.txt          # Extracted hash used to crack patient_report_2.pdf
│   ├── patient_report_3.pdf               # Patient report containing the metadata lead to /old/
│   └── raw_details.txt                    # Raw command output / working notes captured during testing
├── screenshots/                           # Evidence captured at each stage of the assessment
├── Project_Report.docx                    # Full written Milestone 4 penetration test report
├── README.md
└── .gitattributes
```
## 🔗 Attack Chain Summary

1. **Reconnaissance** — `robots.txt` disclosed hidden paths (`/patient/`, `/staff/`, `/old/`), leading to the patient login page.
2. **Initial Access** — Username enumeration confirmed `admin` as valid; a SQL injection payload (`admin' --`) bypassed authentication entirely.
3. **Post-Exploitation** — Password-protected PDF reports were cracked offline using a wordlist; metadata in a cracked file revealed an internal note referencing a relocated backup.
4. **Data Exposure** — The `/old/` directory had directory listing enabled, exposing a full SQL database backup containing plaintext staff salary and shareholder data.

## 🛠️ Tools Used

- Manual SQL injection testing (login bypass)
- PDF password cracking (hash extraction + wordlist attack)
- Directory/metadata enumeration

## 📄 Full Report

The complete write-up — including detailed findings, risk ratings, evidence, and remediation recommendations — is available in [`Project_Report.docx`](./patient%20reports/Project_Report.docx).

## ⚠️ Key Findings

| # | Vulnerability | Location | Risk |
|---|---|---|---|
| 1 | Username enumeration on login page | `/patient/login.php` | Medium |
| 2 | SQL injection login bypass | `/patient/login.php` | **Critical** |
| 3 | Encrypted PDFs accessible after bypass | `/patient/reports/` | High |
| 4 | Weak PDF passwords, crackable with wordlist | `patient_report_*.pdf` | High |
| 5 | Sensitive metadata left in patient PDF | `patient_report_3.pdf` | Medium |
| 6 | Forgotten backup folder, directory listing on | `/old/` | **Critical** |
| 7 | Confidential staff & shareholder data in plaintext | `/old/*backup*.sql` | **Critical** |

## ✅ Remediation Priorities

- Use parameterised queries — never concatenate user input into SQL.
- Disable directory listing; never store database backups in a public web folder.
- Return a single generic error message for failed logins, regardless of which field was wrong.
- Store report files outside the web root, protected by strong, unique passwords.
- Strip author/comment metadata from documents before distribution.

---

*Prepared as part of the Networkwalks cybersecurity training program.*
