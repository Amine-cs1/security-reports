# Reflected Cross-Site Scripting (XSS) Vulnerability

**Author:** Amine-sec  
**Category:** Web Application Security   
**Vulnerability Type:** Reflected XSS   
**Severity:** Medium

## Description
A Reflected Cross-Site Scripting (XSS) vulnerability was identified in the search functionality of the web application.
The application reflects user-supplied input directly in the HTTP response without proper input validation or output encoding.
This allows an attacker to inject and execute arbitrary JavaScript code in the victim's browser.

---

## Vulnerable Endpoint
/search.php

## HTTP Method
GET

## Vulnerable Parameter
q

---

## Proof of Concept (PoC)

### Payload Used
<script>alert('XSS')</script>

---

## Steps to Reproduce
1. Navigate to the vulnerable search page (`/search.php`).
2. Enter the following payload into the search input field:
   <script>alert('XSS')</script>
3. Submit the request.
4. Observe the browser behavior.

---

## Expected Result
The application should properly sanitize or encode user input and display it as plain text without executing any JavaScript code.

---

## Actual Result
The injected JavaScript payload is executed in the victim’s browser, resulting in a JavaScript alert box being displayed.

---

## Impact
If exploited, this vulnerability may allow an attacker to:
- Steal user session cookies
- Hijack authenticated user sessions
- Perform phishing attacks
- Deface the web page
- Execute malicious actions on behalf of the victim

---

## Severity
Medium

---

## Mitigation
To remediate this vulnerability, the following actions are recommended:
- Implement strict server-side input validation
- Encode user input before rendering it in HTML responses
- Apply a strong Content Security Policy (CSP)
- Avoid reflecting raw user input in responses

---

## References
- https://owasp.org/www-community/attacks/xss/

---
© Amine-sec


