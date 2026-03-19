# Web Application Penetration Testing Lab — DVWA (OWASP Top 10)

<div align="center">

![Security](https://img.shields.io/badge/Focus-Web%20Application%20Security-red?style=for-the-badge&logo=owasp)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Tool](https://img.shields.io/badge/Tool-Burp%20Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![Docker](https://img.shields.io/badge/Environment-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![OWASP](https://img.shields.io/badge/Standard-OWASP%20Top%2010-000000?style=for-the-badge)

_A hands-on penetration testing lab simulating real-world web application vulnerabilities in a safe, controlled environment._

</div>

---

## Project Overview

This project demonstrates a **practical, end-to-end Web Application Penetration Testing** workflow performed on the **Damn Vulnerable Web Application (DVWA)** — a deliberately insecure web application designed for security training — deployed inside an isolated Docker-based lab on Kali Linux.

The goal was to simulate a professional vulnerability assessment by **identifying, exploiting, and documenting** critical OWASP Top 10 vulnerabilities using both manual techniques and industry-standard security tools. Every step mirrors real-world penetration testing methodology: from environment setup and reconnaissance to exploitation, proof-of-concept documentation, and mitigation recommendations.

> **Disclaimer:** All testing was performed exclusively in an isolated, controlled lab environment for educational purposes only. No real systems were targeted or harmed.

---

## Project Objectives

- Set up a safe, reproducible, and resettable penetration testing lab using **Docker inside a Kali Linux VM**
- Understand how **improper input validation** leads to critical, exploitable vulnerabilities
- Perform **manual exploitation** of common web application security flaws
- **Intercept, analyze, and manipulate** HTTP requests and responses using proxy tools
- Professionally **document vulnerabilities** alongside actionable mitigation strategies

---

## Lab Environment

| Component              | Details                                |
| ---------------------- | -------------------------------------- |
| **Virtualization**     | Oracle VirtualBox                      |
| **Operating System**   | Kali Linux                             |
| **Containerization**   | Docker                                 |
| **Target Application** | DVWA (Damn Vulnerable Web Application) |
| **Browser**            | Mozilla Firefox                        |

DVWA was deployed using **Docker** to ensure the lab environment was safe, isolated, easily reproducible, and instantly resettable between tests — mimicking how real penetration testers manage their environments.

> All setup commands are documented in [`setup-commands.md`](setup-commands.md)

---

## Tools & Technologies Used

| Tool                 | Purpose                                                                             |
| -------------------- | ----------------------------------------------------------------------------------- |
| **Burp Suite**       | Interception, manipulation, and replay of HTTP requests (Proxy, Repeater, Intruder) |
| **OWASP ZAP**        | Automated vulnerability scanning and passive/active analysis                        |
| **Browser DevTools** | Traffic monitoring, debugging, and DOM inspection                                   |

---

## Vulnerabilities Identified & Exploited

> All payloads used during testing are documented in [`payloads.md`](payloads.md)

---

### 1. SQL Injection (SQLi)

**What it is:** SQL Injection allows an attacker to manipulate backend database queries by injecting malicious SQL syntax through user-input fields. This can lead to unauthorized data extraction, authentication bypass, and full database compromise.

**How it was exploited:** Crafted SQL payloads were submitted via input fields, and **Burp Suite Repeater** was used to intercept, modify, and resend HTTP requests — enabling extraction of sensitive database records including hashed credentials that should have been inaccessible.

**Risk Level:** 🔴 Critical &nbsp;|&nbsp; **OWASP:** A03 — Injection

<br>

![SQL Injection Result](screenshots/sql-injection/sqli-result.svg)

<br>

---

### 2. Cross-Site Scripting (XSS)

**What it is:** XSS enables an attacker to inject malicious client-side scripts into web pages viewed by other users, potentially leading to session hijacking, credential theft, or malicious redirects.

**How it was exploited:** JavaScript payloads were injected through input fields and observed executing in the browser session. **Burp Suite Proxy** was used to intercept and analyze how the application failed to sanitize and encode user input before rendering it back to the page.

**Risk Level:** 🔴 High &nbsp;|&nbsp; **OWASP:** A03 — Cross-Site Scripting

<br>

![XSS Alert](screenshots/xss/xss-alert.svg)

<br>

---

### 3. Command Injection

**What it is:** Command Injection occurs when an application passes unsafe user-supplied data directly to a system shell. An attacker can execute arbitrary OS-level commands on the web server, potentially achieving full system compromise.

**How it was exploited:** Crafted inputs containing shell command separators (e.g., `; cat /etc/passwd`) were submitted through the DVWA ping module. The server response confirmed successful execution of injected OS commands, exposing system-level user data.

**Risk Level:** 🔴 Critical &nbsp;|&nbsp; **OWASP:** A03 — Injection

<br>

![Command Injection Result](screenshots/command-injection/cmdi-result.svg)

<br>

---

### 4. File Upload Vulnerability

**What it is:** Applications that accept file uploads without proper validation can be exploited to upload malicious files — such as PHP web shells — which can then be executed on the server to gain unauthorized remote access.

**How it was exploited:** A PHP webshell (`shell.php`) was uploaded through the DVWA file upload module. The absence of file-type validation allowed the malicious file to be stored and accessed directly through the browser URL, confirming Remote Code Execution (RCE) — enabling OS command execution, directory traversal, and database credential extraction.

**Risk Level:** 🔴 Critical &nbsp;|&nbsp; **OWASP:** A04 — Insecure Design

<br>

![File Upload RCE](screenshots/file-upload/fileupload-rce.svg)

<br>

---

### 5. Brute Force / Weak Authentication

**What it is:** Applications that fail to implement rate limiting, account lockout, or CAPTCHA mechanisms are vulnerable to automated credential stuffing and brute-force attacks that systematically guess valid credentials.

**How it was exploited:** **Burp Suite Intruder** was configured to automate login attempts with a password wordlist, and **Hydra** was used to simulate a full dictionary attack against the login form. Valid credentials (`admin / password`) were discovered within seconds, demonstrating the complete absence of account protection mechanisms.

**Risk Level:** 🟠 High &nbsp;|&nbsp; **OWASP:** A07 — Identification and Authentication Failures

<br>

![Brute Force Result](screenshots/brute-force/bruteforce-result.svg)

<br>

---

## Key Learning Outcomes

Working through this project provided concrete, practical exposure to the full penetration testing lifecycle:

**Security Skills** — Gained hands-on proficiency in identifying and exploiting the most critical and commonly occurring web application vulnerabilities, moving beyond theoretical understanding to actual exploitation.

**Tooling Proficiency** — Developed practical fluency with industry-standard tools including Burp Suite (Proxy, Repeater, Intruder), OWASP ZAP, and Hydra — tools actively used by professional penetration testers and red teamers.

**HTTP & Web Internals** — Built a deep understanding of how HTTP requests and responses work, and how attackers leverage gaps in this layer to compromise applications.

**Secure Coding Awareness** — Understood exactly _why_ insecure coding patterns are dangerous, which directly informs how to design and review code defensively.

**DevOps for Security** — Gained practical experience setting up and managing Docker-based cybersecurity lab environments, a skill increasingly valued in modern security roles.

---

## Future Improvements

- Automate exploitation workflows using tools like **sqlmap** for deeper SQL injection analysis
- Apply and validate the recommended **security hardening** techniques on a patched version of DVWA
- Expand coverage to include remaining **OWASP Top 10** vulnerabilities not yet tested
- Deploy and test additional intentionally vulnerable applications (e.g., **WebGoat**, **OWASP Juice Shop**)
- Develop a formal **penetration testing report** in professional PDF format

---

## Repository Structure

```
📦 dvwa-pentest-lab/
├── 📄 README.md                             # Project documentation (this file)
├── 📄 setup-commands.md                     # Full lab setup and Docker deployment commands
├── 📄 payloads.md                           # All payloads used during vulnerability testing
│
├── 📁 vulnerabilities/                      # Individual finding reports with proof-of-concept
│   ├── 📁 01-sql-injection/
│   │   ├── 📄 finding.md                    # Vulnerability description, payload, impact & fix
│   │                                         # UNION-based credential extraction screenshot
│   ├── 📁 02-xss/
│   │   ├── 📄 finding.md                    # Vulnerability description, payload, impact & fix
│   │                                         # Reflected XSS script execution screenshot
│   ├── 📁 03-command-injection/
│   │   ├── 📄 finding.md                    # Vulnerability description, payload, impact & fix
│   │                                         # OS command execution (/etc/passwd) screenshot
│   ├── 📁 04-file-upload/
│   │   ├── 📄 finding.md                    # Vulnerability description, payload, impact & fix
│   │                                         # PHP webshell upload + RCE screenshot
│   └── 📁 05-brute-force/
│       ├── 📄 finding.md                    # Vulnerability description, payload, impact & fix
│                                             # Burp Intruder + Hydra login attack screenshot
│
└── 📁 screenshots/                          # All proof-of-exploitation screenshots in one place
    ├── 📁 sql-injection/
    │   └── sqli-result.svg
    ├── 📁 xss/
    │   └── xss-alert.svg
    ├── 📁 command-injection/
    │   └── cmdi-result.svg
    ├── 📁 file-upload/
    │   └── fileupload-rce.svg
    └── 📁 brute-force/
        └── bruteforce-result.svg
---

## References & Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — The definitive standard for web application security risks
- [DVWA GitHub Repository](https://github.com/digininja/DVWA) — Official DVWA source
- [Burp Suite Documentation](https://portswigger.net/burp/documentation) — PortSwigger's official Burp Suite docs
- [Kali Linux Tools](https://www.kali.org/tools/) — Full list of tools available in Kali Linux

---

<div align="center">

**Made with 🔐 by Hariom Bhatt**

_B.Tech CSE | Cybersecurity Enthusiast_

</div>
```
