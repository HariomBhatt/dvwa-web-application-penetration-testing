# Finding 02 — Cross-Site Scripting (XSS)

<div align="center">

![Severity](https://img.shields.io/badge/Severity-High-orange?style=for-the-badge)
![OWASP](https://img.shields.io/badge/OWASP-A03%3A%20Injection-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Exploited-darkred?style=for-the-badge)
![Tool](https://img.shields.io/badge/Tool-Burp%20Suite%20Proxy-FF6633?style=for-the-badge)

</div>

---

## 📋 Vulnerability Summary

| Field              | Details                                                         |
| ------------------ | --------------------------------------------------------------- |
| **Vulnerability**  | Reflected Cross-Site Scripting (XSS)                            |
| **Location**       | `http://localhost:8080/dvwa/vulnerabilities/xss_r/`             |
| **Parameter**      | `name` (GET parameter)                                          |
| **Severity**       | 🔴 High                                                         |
| **OWASP Category** | A03:2021 — Injection                                            |
| **CVSS Score**     | 7.4 (High)                                                      |
| **Impact**         | Session hijacking, credential theft, phishing, malware delivery |

---

## Description

Cross-Site Scripting (XSS) occurs when a web application takes user-supplied input and **renders it back in the browser as executable HTML or JavaScript** — without first encoding it. The browser has no way to distinguish between scripts that are part of the legitimate page and scripts that were injected by an attacker. It simply executes whatever it receives.

A common misconception is that XSS is a "minor" vulnerability because the classic proof-of-concept only produces an `alert()` dialog. In reality, the `alert()` box is just the smoke detector — it signals that the conditions for a _far more damaging_ attack exist. In a real exploitation scenario, the injected script wouldn't display a dialog at all. It would silently steal the victim's session cookie, send it to the attacker's server, and allow them to impersonate the victim without ever knowing their password.

### Types of XSS

**Reflected XSS** (exploited here) means the malicious script is embedded in a URL. The victim must be tricked into clicking the crafted link — at which point the server reflects the script back in the HTML response and the browser executes it.

**Stored XSS** is more severe — the payload is saved into the database and served to _every_ user who visits the affected page, without any phishing link required.

**DOM-based XSS** occurs entirely in the browser when JavaScript on the page insecurely writes user-controlled data into the DOM.

---

## Exploitation

### Step 1 — Identify the Reflection Point

The application accepts a `name` parameter and displays it back on the page inside the HTML response, like this:

```html
Hello <b>Hariom</b>
```

This confirms the input is being reflected. The next question is: does the application HTML-encode the output, or does it render it raw?

### Step 2 — Test for Encoding

Submitting `<b>test</b>` reveals the answer immediately. If the page renders the word "**test**" in bold, the application is inserting raw HTML — meaning it will also execute `<script>` tags.

### Step 3 — Basic Proof-of-Concept

```html
<script>
  alert("XSS");
</script>
```

The browser executes the injected script and displays the alert dialog, confirming Reflected XSS. This payload is delivered via the URL:

```
http://localhost:8080/dvwa/vulnerabilities/xss_r/?name=<script>alert('XSS')</script>
```

### Step 4 — Cookie Extraction

The real-world impact becomes clear with this payload, which reads the session cookie and would — in a real attack — send it to the attacker's server:

```html
<script>
  alert(document.cookie);
</script>
```

The alert displays the victim's live session cookie (`PHPSESSID=...`). An attacker would replace `alert()` with a fetch request to their own server, making the theft completely invisible to the victim.

### Step 5 — Filter Bypass Payloads

Many developers attempt to block XSS by filtering `<script>` tags. These payloads demonstrate why blocklist-based filtering always fails:

```html
<!-- Bypasses <script> filters entirely — uses image error event -->
<img src="x" onerror="alert(1)" />

<!-- Uses SVG element — valid HTML5, supports event handlers -->
<svg onload="alert(1)">
  <!-- Breaks out of an attribute context first, then injects script -->
  ">
  <script>
    alert(1);
  </script>
</svg>
```

The existence of multiple bypass vectors illustrates a fundamental security principle: **you cannot build a complete blocklist**. There will always be a vector the developer forgot.

---

## 📸 Proof of Exploitation

![XSS Alert Execution](XSS1.jpeg)
![XSS Alert Execution](XSS2.jpeg)

_Browser rendering the injected `<script>alert('XSS')</script>` payload — the alert dialog confirms JavaScript execution in the victim's browser session without any encoding or sanitization._

---

## Mitigation

**Primary Fix — Output Encoding**

The root cause is that the application renders user input as raw HTML. The correct fix is to HTML-encode all user-supplied data before inserting it into the page. Encoding converts dangerous characters (`<`, `>`, `"`, `'`, `&`) into their safe HTML entity equivalents, so the browser displays them as literal text instead of interpreting them as markup:

**Additional Hardening Measures**

Implement a **Content Security Policy (CSP)** header on all responses. CSP is a browser-enforced allowlist that tells the browser which script sources are trusted — effectively neutralizing injected inline scripts even if encoding is missed somewhere. Implement the `HttpOnly` flag on session cookies, which prevents JavaScript from reading the `document.cookie` value — eliminating the most common XSS payload objective. Use a battle-tested web framework that performs automatic output encoding by default (e.g., React's JSX, Django templates, Angular) rather than manually concatenating HTML strings.

---

<div align="center">

_← [Previous: 01 — SQL Injection](../01-sql-injection/finding.md) &nbsp;|&nbsp; [Back to Index](../README.md) &nbsp;|&nbsp; [Next: 03 — Command Injection →](../03-command-injection/finding.md)_

</div>
