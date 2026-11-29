<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=48&pause=1000&color=1E90FF&center=true&vCenter=true&width=700&lines=NetworkWalks" alt="NetworkWalks"/>
  <br/>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=28&pause=1000&color=58A6FF&center=true&vCenter=true&width=700&lines=Cybersecurity+Internship" alt="Cybersecurity Internship"/>

 <br>

 ---
 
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

# ⚠️ Disclaimer

This project was performed strictly as part of an authorized cybersecurity training engagement under the Networkwalks Cybersecurity Internship program.

All testing activities were conducted only against the designated training target, Mediroza General Hospital, within the permitted educational environment.

The techniques, tools, commands, and methodologies demonstrated in this repository must never be used against systems, websites, networks, applications, or data without explicit authorization from the owner.

Sensitive information discovered during the assessment has been redacted or excluded from this public repository wherever appropriate. Only information required for educational documentation and assessment purposes is included.

---


# 🎯 Project Overview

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


## 🧭 Assessment Methodology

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


###  Tools Used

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



<img width="1600" height="995" alt="1" src="Screenshots/whois to to find domain name.png" />

---


I then used **WhatWeb** to identify the technologies and server information associated with the target website. The results revealed **HTML5, a LiteSpeed web server, and HTTP responses including 301 (Moved Permanently) and 403 (Forbidden)**. These findings provided useful information about the website's technology and server configuration.




<img width="1600" height="995" alt="1" src="Screenshots/whatweb .png" />

---

I used **DIG** to perform a DNS lookup on `medirozahospital.com`. The results returned a successful response (`NOERROR`) and resolved the domain to the IPv4 address **199.188.201.16**. The query also displayed a response time of **112 milliseconds** and a TTL value of **13,670 seconds**. This information helped identify the target's IP address and verify its DNS resolution.



<img width="1600" height="995" alt="1" src="Screenshots/dig to find ip adress.png" />

---




I used **cURL** with the `-I` option to examine the website's HTTP response headers. The results showed a **301 (Moved Permanently)** response, redirecting visitors to the HTTPS version of the website. The response also identified **LiteSpeed** as the web server, providing useful information about the website's server configuration.



<img width="1600" height="995" alt="1" src="Screenshots/curl i used to fing server .png" />

---

I used **WAFW00F** to identify whether a Web Application Firewall (WAF) was protecting the target website. The results indicated that the website was behind a **LiteSpeed Web Application Firewall**. This finding provided insight into the website's security infrastructure and the technology used to filter and manage incoming web requests.



<img width="1600" height="995" alt="1" src="Screenshots/waf00f.png" />

---

I used **DNSRecon** to enumerate the target domain's DNS records. The results identified two name servers, three mail servers, the domain's IP address, and several service records. The scan also revealed SPF and DMARC configurations, with `~all` and `p=none` policies, highlighting areas for further email security review. Additionally, the DNSSEC query returned no response, requiring further verification.



<img width="1600" height="995" alt="1" src="Screenshots/dnsrecon.png" />

---
I used **cURL** to retrieve and examine the website's `robots.txt` file. The results identified three paths—`/patient/`, `/staff/`, and `/old/`—that are excluded from search engine crawling. This provided useful information about the website's directory structure and highlighted potential entry points for further authorised security assessment.



<img width="1600" height="995" alt="1" src="Screenshots/curl used to find entering points.png" />

---

### Initial Access — Patient Portal

Manual browsing of the disclosed paths confirmed the `/patient/` directory was **not properly access-controlled**: navigating directly to `https://medirozahospital.com/patient/` returned a full directory listing rather than redirecting to the login page or returning a 403/404.

The directory listing exposed:



<img width="1600" height="995" alt="1" src="Screenshots/patient.png" />

---

I reviewed the patient portal's login page to observe how it responds to unsuccessful login attempts. During the assessment, the page displayed a **"Username not found"** message. This response may provide information about how the portal handles invalid usernames; however, further testing would be required to determine whether it could allow username identification or present an authentication-related security risk.

<img width="1600" height="995" alt="1" src="Screenshots/patient portal.png" />

---

After reviewing the patient portal's login page, I examined the reports section. The page displayed three password-protected laboratory PDF reports with download options. This finding identified documents available through the portal and provided the basis for the next assessment stage, which focused on evaluating the password protection applied to these files.

<img width="1600" height="995" alt="1" src="Screenshots/lab report patient.png" />

---

# Milestone 2 — PDF Encryption Analysis and Password Recovery

I used the **Networkwalks Hash Calculator** to extract password hashes from the three protected PDF reports. I then copied each hash into the **Networkwalks Password Cracker** and performed password-recovery testing separately for each file. The results were used to verify access to the corresponding PDF reports.

---

### Results

| PDF file | Encryption Analysis | Hash Extraction | Password Recovery |
|----------|:---:|:---:|:---:|
| `patient_report_1.pdf` | ✅ Completed | ✅ Completed | ✅ **`123456`** |
| `patient_report_2.pdf` | ✅ Completed | ✅ Completed | ✅ **`password`** |
| `patient_report_3.pdf` | ✅ Completed | ✅ Completed | ✅ **`!@#$%^&`** 

----

###  Evidence


<img width="1600" height="995" alt="1" src="Screenshots/cracking patient 1.png" />
*Password-auditing session showing `123456` matched for `patient_report_1.pdf`.*

<img width="1600" height="995" alt="1" src="Screenshots/locked patient 1.png" />

---

<img width="1600" height="995" alt="1" src="Screenshots/cracking patient 2.png" />
*Password-auditing session showing `Password` matched for `patient_report_2.pdf`.*

<img width="1600" height="995" alt="1" src="Screenshots/locked patient 2.png" />

---

<img width="1600" height="995" alt="1" src="Screenshots/cracking patient 3.png" />
*Password-auditing session showing `!@#$%^&` matched for `patient_report_3.pdf`.*

<img width="1600" height="995" alt="1" src="Screenshots/locked patient 3.png" />

---

# Milestone 3 — Critical Data Exposure on the Client Server

### 1. Objective

The objective of Milestone 3 was to conduct a thorough analysis of the information retrieved during the previous milestones, examine file properties, and identify further critical data exposure on the hospital server. The assessment focused on identifying:

- Employee salary information.
- Hospital shareholder details.
- Additional confidential information exposed through the server.

  ---

### 2. Discovery of the Database Backup

During the investigation, the exposed directory named `/old/` (disclosed earlier in `robots.txt`) was accessed directly. The directory displayed an index listing containing the following file:

| Field | Value |
|---|---|
| **Filename** | `mediroza_db_backup_2019.sql` |
| **Filetype** | SQL database backup |
| **Last modified** | 4 September 2026, 02:02 |


The directory listing revealed that a database backup file was accessible through the web server without authentication. Further examination of the SQL backup identified database tables containing sensitive hospital information, including employee salary records and shareholder details. These findings demonstrated the potential impact of unauthorised access to the exposed backup.

### 3. Finding 1 — Exposure of Employee Salary Information

Analysis of the SQL database backup revealed a table named `staff`, which contained employee records with fields including:

- Employee ID
- Full name
- Job title
- Department
- Email address
- Phone number
- National identification number
- Monthly salary (ZAR)
- Date joined

The records covered several hospital departments, including Diagnostics, Finance, Management, Cardiology, Internal Medicine, Emergency and Trauma, Human Resources, Information Technology, Pharmacy, Nursing, and Radiology. The presence of the `monthly_salary_zar` field confirmed that the exposed backup contained confidential employee compensation information.

**Security Impact:** Unauthorised access to these records could compromise employee privacy and expose sensitive personal and employment information. The combination of identification numbers, contact details, job information, and salary data could also increase the risk of identity-related fraud, targeted social engineering, and financial scams.

### 4. Finding 2 — Exposure of Hospital Shareholder Information

Further examination of the database backup identified a second table named `shareholders`. Its structure contained the following fields:

- Shareholder ID
- Shareholder name
- Share percentage
- Shares held
- Share class

The records included ownership information and share classifications, including **Ordinary** and **Preferential** shares. This confirmed that the exposed backup also contained information relating to the hospital's ownership structure.

**Security Impact:** Exposure of shareholder records could compromise the confidentiality of ownership arrangements and financial interests. This information could potentially be misused for impersonation, targeted fraud, or unauthorised business intelligence gathering.

---

### 5. Evidence Collected

| Evidence | Description |
|---|---|
| 1 | Directory listing of `/old/`, showing the exposed SQL database backup. |
| 2 | SQL database backup showing the structure and records of the `shareholders` table. |
| 3 | SQL database backup showing the structure and records of the `staff` table, including salary-related fields. |

---

### Exploiting /old/ enumerated path

I clicked and opened the file **`mediroza_db_backup_2019.sql`**.

<img width="1600" height="995" alt="1" src="Screenshots/old.png" />

---

The opened page showed the company's database backup data.

---

<img width="1600" height="995" alt="1" src="Screenshots/database backup data.png" />

---

<img width="1600" height="995" alt="1" src="Screenshots/share.png" />

---

### 6. Security Findings and Risk Assessment

| Finding | Risk Level | Reason |
|---|:---:|---|
| Exposed SQL database backup | 🔴 **Critical** | Confidential database information was accessible through a web directory. |
| Employee salary information exposure | 🟠 **High** | Employee compensation and personal information were present in the backup. |
| Shareholder information exposure | 🟠 **High** | Confidential ownership and shareholding information was exposed. |
| Exposure of employee personal information | 🟠 **High** | Contact details and national identification fields were present in the database. |

---

### 7. Recommendations


To address the identified database exposure and reduce the risk of unauthorised access, the following security measures are recommended:

1. **Remove exposed database backups:** Ensure that database backup files are not stored in publicly accessible web directories.
2. **Secure backup storage:** Store database backups outside the web root in access-restricted locations.
3. **Disable directory listing:** Configure the web server to prevent visitors from viewing directory contents.
4. **Review exposed files:** Scan the server for other publicly accessible backup files, temporary files, and outdated database copies.
5. **Strengthen access controls:** Enforce appropriate authentication and access restrictions for confidential administrative resources.
6. **Encrypt database backups:** Apply encryption to backup files containing sensitive employee and shareholder information.
7. **Apply role-based access control:** Restrict access to employee salary and shareholder records according to users' job responsibilities.
8. **Review server logs:** Examine web server access logs to identify any potential unauthorised access to the exposed backup.
9. **Establish regular security reviews:** Implement a consistent backup management process, including periodic access reviews and security checks.

---

## 📂 Consolidated Findings and Proof of Exploitation

### Finding 1: Exposed Patient Portal Directory Listing

**Description:** The patient portal directory exposed its contents through directory listing, revealing files and application resources, including `login.php`, `portal.php`, `download.php`, `reports/`, and `error_log`.

**Proof of exploitation:** Screenshot showing the accessible `/patient/` directory and its listed contents.

### Finding 2: Encrypted Patient PDF Reports

**Description:** Three password-protected PDF reports were identified and retrieved during the exercise. Their encryption settings were examined, and password hashes were extracted using `pdf2john`.

**Proof of exploitation:** Screenshots showing the three PDF files, encryption analysis using `qpdf`, password-auditing results, and successful document access.

### Finding 3: Exposed Database Backup

**Description:** An accessible `/old/` directory revealed a database backup named `mediroza_db_backup_2019.sql`. Examination of the backup revealed confidential hospital database information.

**Proof of exploitation:** Screenshot showing the `/old/` directory and the exposed SQL backup file.

### Finding 4: Employee Salary and Personal Information Exposure

**Description:** The exposed SQL backup contained a `staff` table with employee names, job titles, departments, contact details, national identification fields, and monthly salary information.

**Proof of exploitation:** Screenshot showing the `staff` table structure and database records.

### Finding 5: Hospital Shareholder Information Exposure

**Description:** The database backup also contained a `shareholders` table with shareholder names, share percentages, number of shares held, and share classifications.

**Proof of exploitation:** Screenshot showing the `shareholders` table structure and records.

## 🧮 Risk Rating

### Risk Evaluation Criteria

| Likelihood ↓ / Impact → | Low Impact | Medium Impact | High Impact |
|---|:---:|:---:|:---:|
| **High Likelihood** | Medium | High | 🔴 **Critical** |
| **Medium Likelihood** | Low | Medium | High |
| **Low Likelihood** | Note | Low | Medium |


### Risk Summary Table

| # | Risk / Finding | Evidence / Observation | Potential Impact | Risk Level |
|---|---|---|---|:---:|
| 1 | Exposed Patient Portal Directory | Directory listing revealed `login.php`, `portal.php`, `download.php`, `reports/`, `error_log` | Attackers could map application structure and locate additional sensitive files | Medium |
| 2 | Weak PDF Report Passwords | Three PDFs protected with `123456`, `password`, and `!@#$%^&` — all cracked via dictionary attack in seconds | Confidential patient pathology data exposed to anyone who obtains the file | High |
| 3 | Exposed SQL Database Backup | `/old/` directory listing exposed `mediroza_db_backup_2019.sql` with no authentication | Full compromise of confidential hospital database content | **Critical** |
| 4 | Employee Salary & Personal Info Exposure | `staff` table with national ID, contact details, and salary (ZAR) fields | Identity fraud, social engineering, financial scams, employee profiling | High |
| 5 | Shareholder Information Exposure | `shareholders` table with names, share percentage, shares held, share class | Fraud, impersonation, business intelligence misuse | High |
| 6 | DNSSEC Not Enabled | WHOIS reported DNSSEC as unsigned | Increased exposure to DNS spoofing / cache-poisoning risk | Medium |
| 7 | Technology/Version Disclosure | WhatWeb identified LiteSpeed, custom "Mediroza CMS" v1.4.2 | Assists attacker reconnaissance and targeted exploit research | Low |

## ✅ Recommendations and Remediation

The following actions are recommended to address the identified vulnerabilities:

1. **Disable directory listing:** Configure the web server to prevent public browsing of directory contents.
2. **Secure the patient portal:** Implement strong authentication, proper session management, and server-side access controls.
3. **Protect PDF reports:** Restrict report downloads to authorised users, enforce strong unique passwords instead of dictionary-guessable ones, and enforce appropriate document access controls.
4. **Secure database backups:** Remove SQL backup files from publicly accessible directories and store them outside the web root.
5. **Protect employee information:** Restrict access to staff records, salary information, and personal identifiers.
6. **Protect shareholder records:** Apply role-based access controls and encryption to confidential ownership information.
7. **Review server logs:** Investigate access to exposed directories and backup files to identify possible unauthorised access.
8. **Enable DNSSEC** to provide cryptographic validation of DNS responses and improve DNS security.
9. **Regular security assessments:** Conduct periodic vulnerability assessments and authorised network/web scans to identify security weaknesses on an ongoing basis.
---


## Author

**Sayid Ahmed Mohamed Ali**  
Cybersecurity Intern – Networkwalks
**Internship:** Networkwalks  
**Program/Batch:** B084-Networkwalks  
**Domain:** Cybersecurity  
**Week:** 04  
