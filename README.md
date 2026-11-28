
# PENETRATION TESTING REPORT — MEDIROZA GENERAL HOSPITAL

A comprehensive black-box penetration testing report detailing findings across initial access, offline password cracking, sensitive data exposure, and remediation strategies for healthcare infrastructure.

<div align="center">

![Project](https://img.shields.io/badge/PROJECT-PENETRATION%20TESTING-8A2BE2?style=for-the-badge&labelColor=555555)
![Targets](https://img.shields.io/badge/TARGETS-MEDIROZA%20HOSPITAL-A52A2A?style=for-the-badge&labelColor=555555)
![OS](https://img.shields.io/badge/OS-KALI%20LINUX%20%2F%20LITESPEED-008000?style=for-the-badge&labelColor=555555)

![Skill](https://img.shields.io/badge/SKILL-RECON%20%2F%20CRACKING%20%2F%20REPORTING-CC0000?style=for-the-badge&labelColor=555555)
![Internship](https://img.shields.io/badge/INTERNSHIP-NETWORKWALKS%20B084-556B2F?style=for-the-badge&labelColor=555555)


</div>

---

⚠️ Disclaimer

This project was performed strictly as part of an authorized cybersecurity training engagement under the Networkwalks Cybersecurity Internship program.

All testing activities were conducted only against the designated training target, Mediroza General Hospital, within the permitted educational environment.

The techniques, tools, commands, and methodologies demonstrated in this repository must never be used against systems, websites, networks, applications, or data without explicit authorization from the owner.

Sensitive information discovered during the assessment has been redacted or excluded from this public repository wherever appropriate. Only information required for educational documentation and assessment purposes is included.

---


🎯 Project Overview

This project documents a full black-box penetration testing assessment conducted against the simulated Mediroza General Hospital environment as part of Week 4 of the **Networkwalks Cybersecurity Internship — Batch B084.**

The assessment was performed in a controlled and authorized training environment and followed a structured penetration-testing methodology covering reconnaissance, enumeration, initial access, data security testing, critical exposure analysis, and professional security reporting.

The engagement was completed across four milestones:

| Milestone | Objective | Status |
|---|---|---|
| M1 – Initial Access | Recon the target and retrieve 3 confidential (encrypted) patient PDF reports | ✅ Complete |
| M2 – Data Extraction | Crack the encryption on all 3 retrieved PDFs | ✅ Complete |
| M3 – Critical Exposure | Find a further critical data exposure on the server | ✅ Complete |
| M4 – Reporting | Write a full professional penetration testing report | ✅ Complete |


---


🧭 Assessment Methodology

The assessment followed a black-box methodology.


 ````text
Reconnaissance
      ↓
Enumeration
      ↓
Vulnerability Identification
      ↓
Manual Validation
      ↓
Controlled Exploitation
      ↓
Impact Assessment
      ↓
Evidence Collection
      ↓
Risk Rating
      ↓
Remediation
````

---


##  Tools Used

The table below lists each tool used in this report and its purpose.

| Tool | Purpose |
|---|---|
| Kali Linux  | Operating system for penetration testing|
| whois                | Domain registration information.   |
| whatweb              | Web technology identification.         |
| dig             | DNS lookup and IP resolution.             |
| curl              | HTTP headers and website resources. |
| wafw00f              | Web application firewall fingerprinting.     |
| dnsrecon             | DNS record enumeration.               |
| Networkwalks Hash Calculator | Get the hash values of files  |
| Networkwalks Password Cracker | Crack password of files  |

---


#  💎 Milestone 1 - Attack and patients reports getting

---

### 🫆 Footprinting & Reconnaissance

I conducted reconnaissance on the target website, `https://medirozahospital.com`, using several tools in Kali Linux, including <code>WHOIS, WhatWeb, NSLookup, cURL, WAFW00F, and DNSRecon</code>. Each tool helped gather different types of information about the domain, its infrastructure, and the technologies used by the website.

I began with <code>WHOIS</code> to collect publicly available domain registration details, such as registrar information, registration dates, and name servers. However, the results did not reveal any significant or useful information for the assessment.

---

![whois.png](/screenshots/whois.png)

---
