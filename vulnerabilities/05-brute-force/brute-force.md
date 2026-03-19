# Finding 05 — Brute Force / Weak Authentication

<div align="center">

![Severity](https://img.shields.io/badge/Severity-High-orange?style=for-the-badge)
![OWASP](https://img.shields.io/badge/OWASP-A07%3A%20Auth%20Failures-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Exploited-darkred?style=for-the-badge)
![Tool](https://img.shields.io/badge/Tool-Burp%20Intruder%20%2B%20Hydra-FF6633?style=for-the-badge)

</div>

---

## Vulnerability Summary

| Field              | Details                                                  |
| ------------------ | -------------------------------------------------------- |
| **Vulnerability**  | Brute Force — No Rate Limiting or Account Lockout        |
| **Location**       | `http://localhost:8080/dvwa/vulnerabilities/brute/`      |
| **Parameter**      | `username`, `password` (GET parameters)                  |
| **Severity**       | 🟠 High                                                  |
| **OWASP Category** | A07:2021 — Identification and Authentication Failures    |
| **CVSS Score**     | 7.5 (High)                                               |
| **Impact**         | Unauthorized account access, full application compromise |

---

## Description

A brute force vulnerability is not a single flaw in one line of code — it is a **missing protection mechanism** across the entire authentication system. The application accepts username and password credentials, verifies them against the database, and grants access if they match. What it does not do is place any restriction on _how many times_ this check can be attempted in sequence.

This absence of control means an automated tool can submit hundreds or thousands of credential pairs per second, systematically working through a list of common passwords until one succeeds. Since the application never locks the account, throttles requests, or presents a CAPTCHA challenge, there is no practical obstacle to this attack — it is simply a matter of how long the wordlist is.

The reason this vulnerability is taken so seriously is that it is entirely preventable, costs nothing to fix, and yet remains remarkably common in real-world applications — particularly in administrative panels, internal tools, and legacy systems. The credentials discovered through this attack (`admin / password`) are also the default DVWA credentials, which illustrates a second related issue: **default credentials that are never changed**. Both problems fall under the OWASP A07 category: Identification and Authentication Failures.

---

## Exploitation

### Step 1 — Confirm the Attack Surface

Before automating anything, the login form was manually tested to answer two critical questions: Does the application return a different response for a correct versus incorrect password? And is there any evidence of rate limiting — such as the response slowing down after repeated failures, or a lockout message appearing?

A few manual login attempts confirmed that the application returns a consistent, fast response for both correct and incorrect credentials, with no lockout or delay. This is all an attacker needs to know to proceed.

### Step 2 — Configure Burp Suite Intruder

The login request was intercepted in **Burp Suite Proxy**, then sent to **Intruder** — Burp's built-in tool for automated, customized attack payloads. The `password` parameter was marked as the injection point (since the username `admin` was already known), and a password wordlist was loaded as the payload set.

The key to identifying the successful credential in the results is the **response length**. Every failed login returns an identical error message — meaning identical response length. The one successful login returns a different page (the authenticated welcome page), which has a noticeably larger response body. This difference in length makes the successful attempt stand out immediately in the results table.

```
Request #1  →  password: admin123   →  Length: 4891  (failed)
Request #2  →  password: qwerty     →  Length: 4891  (failed)
Request #5  →  password: password   →  Length: 5044  ✔ (SUCCESS — longer response)
```

### Step 3 — Automated Attack with Hydra

The same attack was replicated using **Hydra**, a dedicated command-line brute force tool that sends requests far faster than Burp Intruder's free tier:

```bash
hydra -l admin -P /usr/share/wordlists/rockyou.txt localhost \
  http-get-form "/dvwa/vulnerabilities/brute/:username=^USER^&password=^PASS^&Login=Login:incorrect"
```

Breaking down this command: `-l admin` specifies the known username. `-P /usr/share/wordlists/rockyou.txt` provides the password wordlist. The `http-get-form` module is used because DVWA's brute force page sends credentials via a GET request. The final string tells Hydra the URL path, the parameter format, and the text that appears on a _failed_ login (`incorrect`) — Hydra treats any response that does not contain this text as a success.

**Hydra's output:**

```
[80][http-get-form] host: localhost   login: admin   password: password
1 valid password found.
```

The correct password was found in seconds. With no rate limiting, account lockout, or CAPTCHA in place, the application offered zero resistance.

---

## 📸 Proof of Exploitation

![Brute Force Result](bruteforce1.jpeg)
![Brute Force Result](bruteforce2.jpeg)
![Brute Force Result](bruteforce3.jpeg)

_Burp Suite Intruder results table showing the successful credential (`password`) highlighted in green with a larger response length — standing out clearly from all failed attempts. The Hydra command below confirms the same result from an independent tool._
![burpsuit Result](burpsuit.jpeg)

---

## Mitigation

**Account Lockout Policy**

The most direct fix is to lock an account after a defined number of consecutive failed login attempts — for example, 5 failures within a 10-minute window should trigger a temporary lockout. This does not permanently block legitimate users who mistype their password, but it completely prevents automated tools from running through thousands of attempts. The lockout should be logged and trigger an alert for the security team, since multiple failed attempts followed by a lockout is a strong signal of an active attack.

**Rate Limiting**

Independently of account lockout, the server should impose a per-IP (or per-account) rate limit on authentication requests — for example, no more than 10 login attempts per minute from a single IP address. This slows automated tools enough to make attacks impractical even if they are technically still running.

**CAPTCHA on Repeated Failures**

After 3 or more failed attempts from the same browser session, present a CAPTCHA challenge. This specifically targets automated tools, which cannot solve CAPTCHAs, while adding only a minor inconvenience for legitimate users who have genuinely forgotten their password.

**Multi-Factor Authentication (MFA)**

Even if an attacker successfully guesses or cracks a password, MFA means they still cannot log in without the second factor (a time-based one-time password, a hardware key, etc.). MFA is the single most effective defense against credential-based attacks because it makes stolen or guessed passwords alone insufficient.

**Strong Password Policy and Credential Hygiene**

The application should enforce a minimum password complexity requirement and, critically, should detect and reject common passwords from known breach databases (projects like [HaveIBeenPwned's Pwned Passwords API](https://haveibeenpwned.com/API/v3#PwnedPasswords) provide exactly this). Default credentials like `admin / admin` or `admin / password` should be invalidated on first login, forcing the user to set a new password before proceeding.

---

<div align="center">

_← [Previous: 04 — File Upload](../04-file-upload/finding.md) &nbsp;|&nbsp; [Back to Index](../README.md)_

</div>
