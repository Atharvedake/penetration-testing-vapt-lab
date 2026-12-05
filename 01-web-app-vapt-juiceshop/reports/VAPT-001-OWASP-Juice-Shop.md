# Web Application Penetration Testing (VAPT) Report

**Report ID:** VAPT-001  
**Target Application:** OWASP Juice Shop (`http://127.0.0.1:3000`)  
**Assessment Date:** December 6, 2026  
**Assessor:** Atharv Edake  
**Methodology:** OWASP WSTG v4.2, OWASP Top 10 (2021), PTES  

---

## 1. Executive Summary

An authorized black-box/grey-box Web Application Vulnerability Assessment and Penetration Testing (VAPT) engagement was conducted against a locally hosted instance of **OWASP Juice Shop** (`http://127.0.0.1:3000`). The objective was to identify security weaknesses across authentication, input handling, access control, and server configuration, validate their exploitability safely, and provide actionable remediation guidance.

During the assessment, **4 confirmed vulnerabilities** were identified and validated:
- **1 Critical:** SQL Injection Authentication Bypass leading to Full Admin Panel Takeover (`POST /rest/user/login`)
- **1 High:** DOM-Based Cross-Site Scripting (XSS) in Search Functionality (`/#/search?q=`)
- **1 Medium:** Sensitive Directory Listing & Backup File Exposure (`/ftp`, disclosed via `/robots.txt`)
- **1 Low:** Permissive CORS Policy (`Access-Control-Allow-Origin: *`) & Missing Security Headers (`CSP`, `HSTS`)

Immediate remediation is recommended for the Critical SQL Injection and High DOM XSS findings, as they allow unauthenticated attackers to compromise administrative accounts and execute arbitrary JavaScript in victim browsers.

---

## 2. Engagement Overview

| Field | Details |
| :--- | :--- |
| **Engagement Type** | Web Application VAPT (Authorized Lab Assessment) |
| **Target Environment** | Docker container (`bkimminich/juice-shop`) bound to `127.0.0.1:3000` |
| **Attacker Host** | Bare-metal Kali Linux |
| **Assessment Window** | December 6, 2026 |

---

## 3. Scope and Rules of Engagement

* **In-Scope Assets:** `http://127.0.0.1:3000` (Web UI, REST API endpoints under `/rest/*`, `/api/*`, `/ftp`, `/robots.txt`).
* **Out-of-Scope Assets:** Host OS, external networks, and automated Denial-of-Service (DoS) stress testing.
* **Safety Controls:** Container bound strictly to loopback (`127.0.0.1:3000:3000`) to prevent external network exposure; non-destructive PoC payloads only.

---

## 4. Testing Methodology

1. **Pre-Engagement & Lab Isolation:** Verified Docker container isolation on loopback interface.
2. **Reconnaissance & Service Discovery:** Port/service fingerprinting with `nmap` and HTTP header inspection with `curl`.
3. **Content & Endpoint Discovery:** Automated directory fuzzing with `ffuf` using SPA response-size filtering (`-fs 9984`) to eliminate false positives.
4. **Manual Vulnerability Validation:** Traffic interception and payload testing using Burp Suite Community Edition (Proxy & Repeater) and manual browser verification.
5. **Risk Rating & Reporting:** Findings mapped to OWASP Top 10 (2021), CWE, and CVSS v3.1.

---

## 5. Tools and Technologies

* **Nmap 7.991:** Service/version detection and HTTP header fingerprinting (`-sV -sC`)
* **FFUF v2.3.0:** Directory and endpoint discovery (`/usr/share/wordlists/dirb/common.txt`)
* **Burp Suite Community Edition (v2026.11.2):** HTTP traffic interception and manual request manipulation (Repeater)
* **cURL & Firefox/Chromium:** Header verification and DOM XSS / Admin UI validation

---

## 6. Target Asset Inventory

| Asset / Endpoint | Port / Protocol | Purpose / Observation |
| :--- | :--- | :--- |
| `127.0.0.1:3000` | `3000/tcp` (HTTP) | OWASP Juice Shop Node.js/Express SPA (`Content-Length: 9984`) |
| `/rest/user/login` | HTTP POST | JSON-based user authentication endpoint returning JWT tokens |
| `/#/search?q=` | Client-side Route | Product search interface reflecting query parameter into DOM |
| `/ftp` | HTTP GET (`200 OK`) | Exposed directory listing containing `.bak`, `.md`, `.kdbx`, `.yml` files |
| `/robots.txt` | HTTP GET (`200 OK`) | Explicitly lists `Disallow: /ftp` |
| `/#/administration` | Client-side Route | Administrative panel displaying registered users and customer feedback |

---

## 7. Vulnerability Summary

| Finding ID | Title | Severity | CVSS v3.1 | CWE | OWASP Top 10 (2021) | Retest Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VAPT-F01** | SQL Injection Authentication Bypass & Admin Takeover | **Critical** | 9.8 | CWE-89 | A03:2021 – Injection | Open |
| **VAPT-F02** | DOM-Based Cross-Site Scripting (XSS) in Search | **High** | 7.1 | CWE-79 | A03:2021 – Injection | Open |
| **VAPT-F03** | Sensitive Directory Listing & Backup File Exposure (`/ftp`) | **Medium** | 5.3 | CWE-548 | A01:2021 / A05:2021 | Open |
| **VAPT-F04** | Permissive CORS Policy & Missing Security Headers | **Low** | 3.7 | CWE-942 / CWE-693 | A05:2021 – Security Misconfiguration | Open |

---

## 8. Detailed Vulnerability Findings & Technical Evidence

### [VAPT-F01] SQL Injection Authentication Bypass & Full Admin Takeover
* **Severity:** Critical (CVSS v3.1: `9.8` — `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`)
* **Affected Asset:** `POST http://127.0.0.1:3000/rest/user/login`
* **CWE / OWASP:** CWE-89 (SQL Injection) | OWASP A03:2021 – Injection
* **Description:** The `email` parameter in the JSON login request is concatenated directly into a backend SQLite query without parameterization or input sanitization.
* **Reproduction Conditions & Evidence:**
  1. Submitting a single quote (`"email":"'"`) triggered an `HTTP 500` `SQLITE_ERROR`, confirming unsanitized SQL execution.
  2. Sending `"email":"' OR 1=1--"` with an arbitrary password in Burp Repeater returned `HTTP/1.1 200 OK` with a valid JWT authentication token for `"umail":"admin@juice-sh.op"` (`bid: 1`).
  3. Using the same payload in the browser login form granted full access to `http://127.0.0.1:3000/#/administration`, exposing all registered user emails and customer feedback.
  * **Evidence:** [05-sqli-auth-bypass-burp.png](../screenshots/05-sqli-auth-bypass-burp.png), [07-admin-panel-takeover.png](../screenshots/07-admin-panel-takeover.png)
* **Root Cause:** Dynamic string concatenation in SQL authentication queries instead of prepared statements / parameterized queries.
* **Business Impact:** Complete authentication bypass, unauthorized administrative access, exposure of user PII, and potential data manipulation.
* **Remediation:**
  1. Use parameterized queries / prepared statements (e.g., Sequelize/ORM bind parameters) for all database operations.
  2. Disable verbose database error messages (`SQLITE_ERROR`) in production responses.
* **Retest Status:** Open (Pending Remediation)

---

### [VAPT-F02] DOM-Based Cross-Site Scripting (XSS) in Search Functionality
* **Severity:** High (CVSS v3.1: `7.1` — `AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`)
* **Affected Asset:** `http://127.0.0.1:3000/#/search?q=`
* **CWE / OWASP:** CWE-79 (Improper Neutralization of Input During Web Page Generation) | OWASP A03:2021 – Injection
* **Description:** User-supplied input in the `q` search query parameter is rendered unsafely into the DOM, allowing arbitrary HTML/JavaScript execution in the user's browser context.
* **Reproduction Conditions & Evidence:**
  1. Entered `<iframe src="javascript:alert('SYSTEM BREACHED ⚠️')">` into the search bar.
  2. The application rendered the `<iframe>` and executed the `javascript:` URI, displaying a browser alert dialog on `127.0.0.1:3000`.
  * **Evidence:** [06-dom-xss-poc.png](../screenshots/06-dom-xss-poc.png)
* **Root Cause:** Improper sanitization / bypassing Angular's built-in DOM sanitization when reflecting the `q` search term.
* **Business Impact:** Attackers can craft malicious search URLs to steal session tokens/JWTs, perform unauthorized actions on behalf of victims, or redirect users to phishing sites.
* **Remediation:**
  1. Rely on strict contextual output encoding and avoid `bypassSecurityTrustHtml` / unsafe DOM sinks.
  2. Implement a strict `Content-Security-Policy` (CSP) header blocking inline scripts and `javascript:` URIs.
* **Retest Status:** Open (Pending Remediation)

---

### [VAPT-F03] Sensitive Directory Listing & Backup File Exposure (`/ftp`)
* **Severity:** Medium (CVSS v3.1: `5.3` — `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`)
* **Affected Asset:** `http://127.0.0.1:3000/ftp` (also referenced in `/robots.txt`)
* **CWE / OWASP:** CWE-548 (Exposure of Information Through Directory Listing) | OWASP A01:2021 / A05:2021
* **Description:** Directory fuzzing (`ffuf`) and `robots.txt` inspection revealed an unauthenticated, browsable `/ftp` directory containing sensitive internal and backup files.
* **Reproduction Conditions & Evidence:**
  1. `curl -s http://127.0.0.1:3000/robots.txt` returned `Disallow: /ftp`.
  2. `ffuf` with `-fs 9984` identified `/ftp` (`HTTP 200`, `11327` bytes).
  3. Browsing `http://127.0.0.1:3000/ftp` exposed files including `acquisitions.md`, `coupons_2013.md.bak`, `incident-support.kdbx`, `package.json.bak`, `package-lock.json.bak`, `encrypt.pyc`, `suspicious_errors.yml`, and `quarantine/`.
  * **Evidence:** [fuff-dirs.txt](../scans/fuff-dirs.txt), [03-ffuf-endpoint-discovery.png](../screenshots/03-ffuf-endpoint-discovery.png), [04a-sensitive-dir-ftp-robots.png](../screenshots/04a-sensitive-dir-ftp-robots.png), [04b-ftp-directory-listing-browser.png](../screenshots/04b-ftp-directory-listing-browser.png)
* **Root Cause:** Directory indexing enabled on a publicly accessible route without authentication or access controls, combined with storing backup/credential files in the web root.
* **Business Impact:** Information disclosure (dependency versions, internal M&A notes, password database `.kdbx`, coupon backups) aiding further targeted attacks.
* **Remediation:**
  1. Disable directory listing on web servers and remove `/ftp` from public web roots.
  2. Remove `.bak`, `.kdbx`, and internal `.md`/`.yml` files from production deployments and enforce authentication on internal file endpoints.
* **Retest Status:** Open (Pending Remediation)

---

### [VAPT-F04] Permissive CORS Policy & Missing Security Headers
* **Severity:** Low (CVSS v3.1: `3.7` — `AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:N`)
* **Affected Asset:** `http://127.0.0.1:3000` (All HTTP responses)
* **CWE / OWASP:** CWE-942 (Permissive Cross-domain Policy) / CWE-693 (Protection Mechanism Failure) | OWASP A05:2021
* **Description:** Nmap and `curl -I` inspection showed the server returns `Access-Control-Allow-Origin: *` (with `GET,HEAD,PUT,PATCH,POST,DELETE` on `OPTIONS`) and lacks `Content-Security-Policy` (CSP) and `Strict-Transport-Security` (HSTS) headers, while serving traffic over unencrypted HTTP.
* **Reproduction Conditions & Evidence:**
  * Inspected HTTP response headers via `nmap -sV -sC -p 3000 127.0.0.1` and `curl -I http://127.0.0.1:3000`.
  * **Evidence:** [nmap-initial.txt](../scans/nmap-initial.txt), [02-nmap-recon.png](../screenshots/02-nmap-recon.png)
* **Root Cause:** Default/permissive Express CORS configuration and missing HTTP hardening middleware (e.g., Helmet).
* **Business Impact:** Increases exposure to cross-origin data reads and weakens defense-in-depth against XSS and MITM downgrade attacks.
* **Remediation:**
  1. Restrict `Access-Control-Allow-Origin` to an explicit allowlist of trusted origins.
  2. Enforce HTTPS with HSTS (`Strict-Transport-Security`) and configure a strict `Content-Security-Policy` header.
* **Retest Status:** Open (Pending Remediation)

---

## 9. Conclusion

The assessment demonstrated that chaining recon discoveries (`/robots.txt`, `/ftp`) with manual input validation testing (SQLi in `/rest/user/login` and DOM XSS in `/#/search`) leads to complete administrative compromise of the application. Implementing parameterized SQL queries, strict output encoding/CSP, and proper access controls on `/ftp` will significantly harden the application's security posture.
