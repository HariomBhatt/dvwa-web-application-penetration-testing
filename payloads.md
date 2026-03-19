# DVWA Payload Collection — Annotated Reference

<div align="center">

![SQL Injection](https://img.shields.io/badge/SQL_Injection-9_Payloads-red?style=for-the-badge)
![XSS](https://img.shields.io/badge/XSS-10_Payloads-orange?style=for-the-badge)
![Command Injection](https://img.shields.io/badge/Command_Injection-8_Payloads-yellow?style=for-the-badge)
![File Upload](https://img.shields.io/badge/File_Upload-9_Payloads-blue?style=for-the-badge)
![Brute Force](https://img.shields.io/badge/Brute_Force-10_Credentials-purple?style=for-the-badge)

_A fully documented, categorized collection of exploitation payloads used during DVWA penetration testing — with explanations of how and why each payload works._

</div>

---

## About This Document

This file documents every payload used during the DVWA penetration testing lab, organized by vulnerability type. Rather than treating these as a simple list of strings to copy-paste, each payload is explained in terms of **what it does**, **why it works**, and **what it demonstrates** about the underlying vulnerability.

Understanding payloads at this level is what separates someone who can _run a tool_ from someone who can _think like an attacker_ — and ultimately, think like a defender too.

> **Disclaimer:** All payloads in this document were used exclusively within an isolated, controlled DVWA lab environment for educational purposes. Using these against any real system without explicit written permission is illegal and unethical.

---

## I. 💉 SQL Injection Payloads

### How SQL Injection Works

SQL Injection exploits the fact that many web applications construct database queries by directly concatenating user input into a SQL string, without first validating or sanitizing it. When a login form runs a query like:

```sql
SELECT * FROM users WHERE username = '[INPUT]' AND password = '[INPUT]'
```

...an attacker can break out of the intended string context by injecting SQL syntax, effectively rewriting the query to do something the developer never intended — such as returning all rows, bypassing authentication, or dumping the entire database.

---

### Authentication Bypass Payloads

These payloads target login forms where the application compares user input directly against database values without parameterization.

```sql
' OR '1'='1
```

The injected `OR '1'='1'` condition is always true, causing the WHERE clause to match every row in the table. If the application logs in whoever matches the query, this bypasses the password check entirely.

```sql
' OR 1=1 --
```

Functionally identical to the above, but uses an integer comparison (`1=1`) instead of a string one. The `--` is a SQL comment, which tells the database engine to ignore everything after it — effectively deleting the rest of the original query, including any trailing password check.

```sql
admin' --
```

A more targeted bypass. This logs in as a _specific user_ (`admin`) without knowing their password. The `--` comments out the `AND password = '...'` part of the query entirely. This is a cleaner, more realistic attack than a blanket bypass.

```sql
' OR 'a'='a
```

Another always-true condition using character comparison. Useful when numeric comparisons (`1=1`) are filtered by a WAF (Web Application Firewall) but string comparisons are not.

```sql
1' OR '1'='1' #
```

Identical logic to the first payload, but uses `#` as the comment character instead of `--`. MySQL accepts both, but some databases only recognize one — so testing both reveals which comment syntax the backend supports.

---

### Enumeration & Data Extraction Payloads

Once basic injection is confirmed, these payloads extract structural information about the database before going after the actual data.

```sql
' UNION SELECT null,null --
```

The `UNION` operator appends an additional SELECT query to the original one, allowing retrieval of data from completely different tables. The `null,null` values are used to match the number of columns in the original query — a process called _column count enumeration_. Getting this right is a prerequisite for successful UNION-based extraction.

```sql
' UNION SELECT user(), database() --
```

Once the column count is known, this payload replaces the `null` values with MySQL built-in functions: `user()` returns the current database user (e.g., `dvwa@localhost`), and `database()` returns the active database name. This is reconnaissance — mapping the environment before extracting sensitive tables.

---

### Blind & Time-Based Payloads

These payloads work even when the application doesn't display query results directly on the page.

```sql
1' AND SLEEP(5)--
```

If the page takes exactly 5 seconds to load after injecting this, it confirms that the database executed the injected `SLEEP(5)` command — meaning the application is vulnerable to **time-based blind SQLi**. This is crucial when the application silently swallows query results rather than displaying them.

```sql
1' ORDER BY 3 --
```

This payload sorts the results by the 3rd column. If it returns an error, the query has fewer than 3 columns — so you decrement and try `ORDER BY 2`. This binary-style search efficiently determines the exact column count needed for UNION attacks.

---

## II. Cross-Site Scripting (XSS) Payloads

### How XSS Works

XSS occurs when an application takes user-supplied input and renders it back in the browser as HTML/JavaScript without encoding it. Instead of treating the input as _data_, the browser treats it as _executable code_. The real-world impact goes far beyond a simple `alert()` box — attackers use XSS to steal session cookies, redirect users to phishing pages, log keystrokes, or silently perform actions on the victim's behalf.

---

### Basic Script Injection

```html
<script>
  alert(1);
</script>
<script>
  alert("XSS");
</script>
```

The most fundamental XSS test. If the browser executes this and shows an alert dialog, the application is reflecting user input back without any HTML encoding — meaning a real attacker could replace `alert(1)` with anything: cookie theft, credential harvesting, or malware delivery.

```html
<script>
  alert(document.cookie);
</script>
```

A step beyond the basic proof-of-concept. This payload extracts the victim's session cookie and displays it in the alert. In a real attack, instead of displaying the cookie, an attacker would send it silently to a remote server they control — which would allow them to impersonate the victim without ever knowing their password.

---

### Filter Bypass Payloads

Many applications attempt to block XSS by filtering `<script>` tags. These payloads demonstrate that such blocklists are incomplete and easily bypassed:

```html
<img src="x" onerror="alert(1)" />
```

This payload doesn't use a `<script>` tag at all. Instead, it creates an `<img>` element with an invalid `src` attribute (`x` is not a real image). The browser tries to load it, fails, and then fires the `onerror` event — which executes the JavaScript. This bypasses any filter that only blocks `<script>`.

```html
<body onload="alert(1)"></body>
```

Uses the `onload` event of a `<body>` tag to trigger execution as soon as the page loads. Useful when the injection point is inside the page body rather than within a specific HTML element.

```html
<svg onload="alert(1)"></svg>
```

SVG (Scalable Vector Graphics) elements are valid HTML5 and support event handlers. This bypasses filters that only check for `<script>`, `<img>`, or `<body>` tags, demonstrating why allowlist-based filtering (only permitting known-safe tags) is always safer than blocklist-based filtering.

```html
">
<script>
  alert(1);
</script>
'><img src="x" onerror="alert(1)" />
```

These payloads _break out_ of an HTML attribute context first. Imagine the application renders your input inside a value attribute like `value="[INPUT]"`. The `"` in the payload closes that attribute, and the `>` closes the tag itself — dropping you back into the HTML body where a `<script>` tag can be freely injected. The second variant does the same thing but starts with a single quote to handle `value='[INPUT]'` contexts.

```html
<script>
  confirm(1);
</script>
<script>
  prompt(1);
</script>
```

Functional alternatives to `alert()`. Some WAFs and browser extensions specifically block `alert()` as a known XSS signal. Using `confirm()` or `prompt()` — which trigger different browser dialogs — bypasses these detection heuristics while still proving JavaScript execution.

---

## III. Command Injection Payloads

### How Command Injection Works

Command Injection occurs when a web application passes user-supplied input to a system shell function (like `exec()`, `system()`, or `shell_exec()` in PHP) without properly sanitizing it. The attacker can use _shell metacharacters_ — special characters that the operating system interprets as command separators — to chain their own arbitrary OS commands onto the intended one.

DVWA's ping module is the classic example: it takes an IP address and passes it to the system's `ping` command. Without sanitization, the application runs whatever you type as a shell command.

---

### Command Chaining Payloads

Each payload below uses a different shell metacharacter — understanding the difference matters, because different characters behave differently and some may be filtered while others are not:

```bash
127.0.0.1; ls
```

The semicolon (`;`) runs both commands sequentially, regardless of whether the first one succeeds. `ls` lists the contents of the current working directory — immediately revealing the web application's file structure.

```bash
127.0.0.1 && whoami
```

The double ampersand (`&&`) is a logical AND — the second command only runs _if the first succeeds_. Since `127.0.0.1` is a valid loopback address and ping should succeed, `whoami` will execute and reveal which OS user the web server process is running as. In many misconfigured setups, this returns `www-data` or even `root`.

```bash
127.0.0.1 | pwd
```

The pipe (`|`) takes the _output_ of the first command and passes it as _input_ to the second. Here, `pwd` prints the present working directory — telling the attacker exactly where on the server the web application's files are located, which is valuable for navigating the filesystem.

```bash
127.0.0.1; uname -a
```

`uname -a` prints full OS information: the kernel version, system architecture, hostname, and more. This is reconnaissance — an attacker uses this to identify which kernel exploits might apply for privilege escalation.

```bash
127.0.0.1; cat /etc/passwd
```

`/etc/passwd` contains a list of all user accounts on the Linux system, including their home directories and default shells. While modern systems store password hashes in `/etc/shadow` (which is protected), `/etc/passwd` still reveals usernames that can be targeted for further attacks.

```bash
127.0.0.1; id
127.0.0.1; ps
127.0.0.1; netstat -an
```

These three payloads escalate the reconnaissance further. `id` confirms user privileges (and whether the attacker has root access). `ps` lists all running processes, revealing what services are active on the server. `netstat -an` shows all open network connections and listening ports — exposing the internal network topology.

---

## IV. File Upload Payloads

### How File Upload Attacks Work

A file upload vulnerability exists when an application allows users to upload files but fails to validate what type of file is actually being uploaded. A secure implementation would verify both the file extension _and_ the MIME type (and ideally use a server-side content inspection library too). A vulnerable application trusts the filename or MIME type provided by the client — which an attacker can trivially manipulate.

The end goal is uploading a **web shell**: a file containing server-side code (typically PHP) that, once uploaded to the server's web-accessible directory, can be accessed via a browser URL and used to execute arbitrary OS commands remotely.

---

### Web Shell Filenames

```
shell.php
cmd.php
webshell.php
backdoor.php
```

These are direct PHP web shells with standard `.php` extensions. They work against applications with no file type validation whatsoever. The filenames themselves are meaningless — only the file's _content_ and _extension_ matter. A minimal PHP web shell might look like: `<?php system($_GET['cmd']); ?>` — a single line that, once uploaded, gives full command execution through a URL parameter.

---

### Extension Bypass Filenames

```
shell.phtml
shell.php5
```

Many applications block `.php` but forget that PHP is also executed by Apache when the file ends in `.phtml` or `.php5`. These are legitimate PHP execution extensions — a blocklist that only filters `.php` will let these through entirely.

```
shell.php.jpg
image.php.png
```

These filenames exploit how some applications extract the extension: they take the _last_ extension only (`.jpg` or `.png`), see an image file, and allow the upload. However, on some Apache server configurations with a misconfigured `mod_mime` directive, Apache looks at _all_ extensions in the filename and will execute the file as PHP because `.php` appears in the name — even if it's not the final extension.

> **Key insight for interviewers:** The reason there are so many bypass variants is that a blocklist approach (blocking known bad extensions) is fundamentally flawed — there will always be edge cases and obscure extensions the developer forgot. The correct fix is an allowlist approach: only permit `.jpg`, `.png`, `.gif`, and validate the actual file content using server-side MIME detection.

---

## V. Brute Force Attack Credentials

### How Brute Force Attacks Work

A brute force attack systematically tries a large number of username/password combinations against a login form until one works. The attack is only possible when the application fails to implement protections like account lockout after N failed attempts, CAPTCHA verification, login attempt rate limiting, or IP-based throttling.

These credentials come from real-world leaked password databases (like the famous `rockyou.txt` wordlist containing over 14 million passwords). They represent the most commonly used passwords globally — meaning any application that uses them is trivially crackable.

---

### Credential Wordlist

```
admin:admin
admin:password
admin:123456
admin:12345
admin:qwerty
admin:letmein
admin:welcome
admin:admin123
root:toor
test:test
```

The pattern here is deliberate — all of these target the `admin` account because DVWA (and countless real applications) default to `admin` as the username. Notice that `admin:password` — the literal default DVWA credential — appears second on this list. This is not a coincidence: default credentials are always tested first in a real assessment because they are shockingly common.

The credential `root:toor` (`toor` is `root` backwards) targets systems where a Unix superuser account has been exposed through the web application. The `test:test` credential targets development or staging environments where placeholder accounts are left active in production — a mistake far more common than most developers realize.

> **Key insight for interviewers:** Tools like **Hydra** and **Burp Suite Intruder** can test hundreds of these combinations per second. Without rate limiting, an attacker can exhaust a wordlist like this in under a minute. The fix is multi-layered: enforce account lockout, implement CAPTCHA for repeated failures, add multi-factor authentication, and monitor for abnormal login attempt spikes.

---

## Payload → Vulnerability Reference

This table maps each payload category to its corresponding OWASP Top 10 classification and the primary tool used to deliver it during testing, giving a quick reference for the full attack surface covered in this project.

| Category          | OWASP Classification  | Primary Tool          | Impact                         |
| ----------------- | --------------------- | --------------------- | ------------------------------ |
| SQL Injection     | A03 — Injection       | Burp Suite Repeater   | Data exfiltration, auth bypass |
| XSS               | A03 — Injection       | Browser + Burp Proxy  | Session hijacking, phishing    |
| Command Injection | A03 — Injection       | DVWA UI + Burp        | Full server compromise         |
| File Upload       | A04 — Insecure Design | Browser + Burp        | Remote Code Execution          |
| Brute Force       | A07 — Auth Failures   | Hydra + Burp Intruder | Unauthorized access            |

---

## Related Files

| File                                       | Description                                                                          |
| ------------------------------------------ | ------------------------------------------------------------------------------------ |
| [`README.md`](./README.md)                 | Full project overview — vulnerabilities, methodology, and exploitation documentation |
| [`setup-commands.md`](./setup-commands.md) | Complete lab environment setup and Docker deployment guide                           |
| [`screenshots/`](./screenshots/)           | Proof-of-exploitation screenshots for each vulnerability                             |

---

<div align="center">

**Part of the DVWA Penetration Testing Lab Project**

_By Hariom Bhatt — B.Tech CSE | Cybersecurity Enthusiast_

</div>
