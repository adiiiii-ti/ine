# 🔐 INE Security Labs — Walkthrough Hub

Welcome to my personal **INE Security Lab Tracker**! Here I document every lab I've completed across INE's certification paths, including eJPT, eCPPT, eWPT, and more.

> 📌 Each walkthrough includes enumeration steps, exploitation techniques, screenshots, and key takeaways.

---

## 📂 Lab Categories

| Folder | Description |
|:-------|:------------|
| **eJPT** | Labs from the eJPT (Junior Penetration Tester) certification path |
| **eCPPT** | Labs from the eCPPT (Certified Professional Penetration Tester) path |
| **eWPT** | Labs from the eWPT (Web Application Penetration Tester) path |
| **eMAPT** | Labs from the eMAPT (Mobile Application Penetration Tester) path |
| **WAPT** | Web Application Penetration Testing labs |
| **Network Security** | Standalone network security labs |
| **Web Application Security** | Web app security labs |
| **Penetration Testing** | General penetration testing labs |
| **Exploit Development** | Buffer overflows, shellcoding & exploit labs |
| **Active Directory** | AD attacks, lateral movement, and domain privilege escalation |

---

## 📊 Progress Tracker

Track completion across all INE certification categories:

- [x] **eJPT** — Junior Penetration Tester (13/?)
- [x] **eCPPT** — Certified Professional Penetration Tester (2/?)
- [x] **eWPT** — Web Application Penetration Tester (1/?)
- [ ] **eMAPT** — Mobile Application Penetration Tester (0/?)
- [ ] **WAPT** — Web Application Penetration Testing (0/?)
- [ ] **Network Security** (0/?)
- [ ] **Web Application Security** (0/?)
- [ ] **Penetration Testing** (0/?)
- [ ] **Exploit Development** (0/?)
- [ ] **Active Directory** (0/?)

---

## 🏆 Completed Labs

| Date | Certification / Course | Lab Name | Difficulty | Key Learnings | Link to Writeup |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-10-14 | eJPT | WordPress Enumeration | Easy | Robots leakage, CMS generator fingerprinting, directory listing, backup file fuzzing (.bak), HTTrack mirroring | [Walkthrough](./eJPT/Assessment-Methodologies/WordPress-Enumeration/README.md) |
| 2026-10-14 | eJPT | Assessment Methodologies: Footprinting & Scanning CTF 1 | Easy | HTTP Server header analysis, robots.txt directory discovery, anonymous vsFTPd login, credential reuse & MySQL database enumeration | [Walkthrough](./eJPT/Assessment-Methodologies/Footprinting-and-Scanning-CTF-1/README.md) |
| 2026-10-16 | eJPT | Assessment Methodologies: Enumeration CTF 1 | Easy-Med | Non-browseable SMB share fuzzing, Metasploit SMB login attack, non-standard FTP port discovery (5554), Hydra password cracking, SSH pre-auth warning banner | [Walkthrough](./eJPT/Assessment-Methodologies/Enumeration-CTF-1/README.md) |
| 2026-10-16 | eJPT | Assessment Methodologies: Vulnerability Assessment CTF 1 | Easy | Exposed .git repo directory indexing, unauthenticated phpMyAdmin database inspection, phpinfo() directive leakage, robots.txt sensitive path exposure | [Walkthrough](./eJPT/Assessment-Methodologies/Vulnerability-Assessment-CTF-1/README.md) |
| 2026-10-28 | eJPT | Host & Network Pentesting: System/Host-Based Attacks CTF 2 | Medium | Shellshock via CGI User-Agent (CVE-2014-6271), libssh Auth Bypass (CVE-2018-10933), SUID binary relative path hijack for root privesc | [Walkthrough](./eJPT/Host-and-Network-Penetration-Testing/System-Host-Based-Attacks-CTF-2/README.md) |
| 2026-11-09 | eJPT | Host & Network Pentesting: System/Host-Based Attacks CTF 1 | Easy-Med | HTTP Basic Auth brute force (Hydra), WebDAV ASP webshell upload (Cadaver) & RCE, Metasploit SMB login cracking, Windows C$ administrative share access | [Walkthrough](./eJPT/Host-and-Network-Penetration-Testing/System-Host-Based-Attacks-CTF-1/README.md) |
| 2026-11-12 | eJPT | Host & Network Pentesting: Network-Based Attacks CTF 1 | Easy-Med | Source-port 53 filtering bypass (Ncat), SNMP brute-force & MIB extend enumeration, anonymous SMB shares, Hydra SMB cracking, SSH pivoting & internal lateral movement | [Walkthrough](./eJPT/Host-and-Network-Penetration-Testing/Network-Based-Attacks-CTF-1/README.md) |
| 2026-11-12 | eJPT | Host & Network Pentesting: The Metasploit Framework CTF 1 | Easy-Med | MSSQL exploitation with x64 Meterpreter payload, getsystem via PrintSpooler named pipe impersonation, Windows System32 config & drivers enumeration | [Walkthrough](./eJPT/Host-and-Network-Penetration-Testing/The-Metasploit-Framework-CTF-1/README.md) |
| 2026-11-13 | eJPT | Host & Network Pentesting: The Metasploit Framework CTF 2 | Easy-Med | Unauthenticated RSYNC module enumeration & banner disclosure, Metasploit Roxy-WI command injection RCE (CVE-2022-31137), cron job token extraction | [Walkthrough](./eJPT/Host-and-Network-Penetration-Testing/The-Metasploit-Framework-CTF-2/README.md) |
| 2026-11-18 | eJPT | Host & Network Pentesting: Exploitation CTF 1 | Easy-Med | FlatCore CMS 2.0.7 Authenticated RCE (CVE-2021-39608), Hydra SSH brute force, WP Duplicator traversal (CVE-2020-11738), unauthenticated SSH access | [Walkthrough](./eJPT/Host-and-Network-Penetration-Testing/Exploitation-CTF-1/README.md) |
| 2026-11-18 | eJPT | Host & Network Pentesting: Exploitation CTF 2 | Easy-Med | Metasploit SMB login brute force (tom), NTLM Pass-the-Hash (nancy), FTP credential hint reuse (david), IIS ASPX web shell upload & reverse Meterpreter RCE | [Walkthrough](./eJPT/Host-and-Network-Penetration-Testing/Exploitation-CTF-2/README.md) |
| 2026-11-20 | eJPT | Host & Network Pentesting: Exploitation CTF 3 | Easy-Med | ProFTPD 1.3.5 mod_copy RCE (CVE-2015-3306), internal localhost daemon interaction, anonymous SMB webshell upload, SUID find privilege escalation | [Walkthrough](./eJPT/Host-and-Network-Penetration-Testing/Exploitation-CTF-3/README.md) |
| 2026-11-20 | eJPT | Web Application Penetration Testing CTF 1 | Easy-Med | Local File Inclusion / Path Traversal (/flag.txt), Dirb directory enumeration & JSON data exposure (/secured/), Hydra HTTP POST form brute-force, SQL injection login bypass (admin'--) | [Walkthrough](./eJPT/Web-Application-Penetration-Testing/Web-Application-Penetration-Testing-CTF-1/README.md) |
| 2026-11-23 | eWPT | Introduction to Web Application Security Testing CTF 1 | Easy | Robots.txt sensitive path disclosure, unreferenced backup config leakage (.bak), HTTP custom response header inspection, REST API HTTP method tampering (DELETE), SQLite search SQL injection (' OR 1=1 --) | [Walkthrough](./eWPT/Introduction-to-Web-Application-Security-Testing/Introduction-to-Web-Application-Security-Testing-CTF-1/README.md) |
| 2026-12-11 | eCPPT | Web Application Penetration Testing CTF 1 | Easy | Dirb & Gobuster endpoint discovery, robots.txt & sitemap.xml comment leakage, unvalidated /view_file parameter access (secret.txt), hidden /special directory, Path Traversal (/etc/passwd) | [Walkthrough](./eCPPT/Web-Application-Penetration-Testing/Web-Application-Penetration-Testing-CTF-1/README.md) |
| 2026-12-11 | eCPPT | Web Application Penetration Testing CTF 2 | Easy-Med | Client-side eval() source inspection, /search SQL injection (admin' or 2 LIKE 2--), hidden user enumeration, IDOR on /profile/<id> | [Walkthrough](./eCPPT/Web-Application-Penetration-Testing/Web-Application-Penetration-Testing-CTF-2/README.md) |

---

## 📁 Structure

```
ine/
├── README.md              ← This file — progress tracker
├── template.md            ← Copy this when starting a new lab
├── eJPT/
│   └── Lab_Name.md
├── eCPPT/
│   └── Lab_Name.md
├── eWPT/
│   └── Lab_Name.md
├── WAPT/
│   └── Lab_Name.md
├── Network Security/
├── Web Application Security/
├── Penetration Testing/
├── Exploit Development/
└── Active Directory/
```

---

## 🚀 How to Use

1. Start a new lab on INE Security.
2. Copy `template.md` into the relevant category folder as `Lab_Name.md`.
3. Take notes, paste commands, and add screenshots as you go.
4. On completion, fill in flags/objectives and key learnings.
5. Update the **Completed Labs** table above with a link to your writeup.
6. Push to GitHub!

---

*Built with 🧠 — documenting every step of the INE learning path.*
