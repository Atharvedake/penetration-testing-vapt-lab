# Module 01: Web Application VAPT (OWASP Juice Shop)

## Objective
Perform a structured, authorized Web Application Vulnerability Assessment and Penetration Test (VAPT) against **OWASP Juice Shop** (`http://127.0.0.1:3000`) following **OWASP WSTG** and **OWASP Top 10 (2021)** methodologies, and deliver a formal VAPT report with reproducible evidence.

---

## Lab Environment
- **Target:** `bkimminich/juice-shop` Docker container bound strictly to `127.0.0.1:3000`
- **Attacker:** Bare-metal Kali Linux
- **Tools Used:** `nmap`, `ffuf`, `curl`, Burp Suite Community Edition (Proxy & Repeater)

---

## Findings Summary

| ID | Vulnerability | Severity | OWASP / CWE | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **VAPT-F01** | SQL Injection Authentication Bypass & Admin Takeover | **Critical** | A03:2021 / CWE-89 | [Burp PoC](./screenshots/05-sqli-auth-bypass-burp.png) · [Admin Panel](./screenshots/07-admin-panel-takeover.png) |
| **VAPT-F02** | DOM-Based Cross-Site Scripting (XSS) in Search | **High** | A03:2021 / CWE-79 | [XSS PoC](./screenshots/06-dom-xss-poc.png) |
| **VAPT-F03** | Sensitive Directory Listing & Backup Exposure (`/ftp`) | **Medium** | A01/A05:2021 / CWE-548 | [FFUF Scan](./scans/fuff-dirs.txt) · [Browser Listing](./screenshots/04b-ftp-directory-listing-browser.png) |
| **VAPT-F04** | Permissive CORS (`*`) & Missing Security Headers | **Low** | A05:2021 / CWE-942 | [Nmap Output](./scans/nmap-initial.txt) · [Nmap Screenshot](./screenshots/02-nmap-recon.png) |

---

## Step-by-Step Evidence Gallery

1. **Isolated Lab Setup:** Docker container bound to `127.0.0.1:3000` — [01-lab-setup-docker.png](./screenshots/01-lab-setup-docker.png)
2. **Service & Header Recon:** `nmap -sV -sC -p 3000 127.0.0.1` — [02-nmap-recon.png](./screenshots/02-nmap-recon.png)
3. **Endpoint Discovery (SPA Filtered):** `ffuf` with `-fs 9984` to eliminate SPA `200 OK` false positives — [03-ffuf-endpoint-discovery.png](./screenshots/03-ffuf-endpoint-discovery.png)
4. **Sensitive Path Verification:** `robots.txt` (`Disallow: /ftp`) & `/ftp` directory listing — [04a-sensitive-dir-ftp-robots.png](./screenshots/04a-sensitive-dir-ftp-robots.png) & [04b-ftp-directory-listing-browser.png](./screenshots/04b-ftp-directory-listing-browser.png)
5. **SQLi Auth Bypass (Burp Repeater):** `' OR 1=1--` returning `admin@juice-sh.op` JWT token — [05-sqli-auth-bypass-burp.png](./screenshots/05-sqli-auth-bypass-burp.png) · [Raw Request/Response](./burp-evidence/sqli-auth-bypass.txt)
6. **DOM XSS Execution:** `<iframe src="javascript:alert(...)">` in `/#/search?q=` — [06-dom-xss-poc.png](./screenshots/06-dom-xss-poc.png)
7. **Admin Panel Takeover:** Accessing `/#/administration` via SQLi session — [07-admin-panel-takeover.png](./screenshots/07-admin-panel-takeover.png)

---

## Formal Deliverable
- 📄 **[VAPT-001: OWASP Juice Shop Penetration Testing Report](./reports/VAPT-001-OWASP-Juice-Shop.md)**
