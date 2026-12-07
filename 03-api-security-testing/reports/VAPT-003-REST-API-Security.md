# REST API Security Assessment (VAPT) Report

**Report ID:** VAPT-003  
**Target API:** OWASP Juice Shop REST API (`http://127.0.0.1:3000/api/*`, `/rest/*`)  
**Assessment Date:** December 8, 2026  
**Assessor:** Atharv Edake  
**Methodology:** OWASP API Security Top 10 (2023), OWASP WSTG, CVSS v3.1  

---

## 1. Executive Summary

An authorized REST API Security Assessment was conducted against the self-hosted **OWASP Juice Shop** API (`http://127.0.0.1:3000`). Testing focused on object-level authorization, property-level authorization (mass assignment), JSON Web Token (JWT) implementation, and rate-limiting controls.

The assessment identified and validated **4 confirmed OWASP API Security Top 10 (2023) vulnerabilities**:
- **1 Critical:** Mass Assignment Privilege Escalation on User Registration (`POST /api/Users` — **API3:2023**)
- **1 High:** Broken Object Level Authorization (BOLA / IDOR) on Shopping Baskets (`GET /rest/basket/{id}` — **API1:2023**)
- **2 Medium:** Sensitive Data Exposure & Missing Expiration in JWT (**API2:2023**) and Missing Rate Limiting on Login (**API4:2023**)

---

## 2. Scope and Methodology

* **In-Scope Endpoints:** `POST /api/Users`, `POST /rest/user/login`, `GET /api/Products`, `GET /rest/basket/{id}` on `127.0.0.1:3000`.
* **Tools Used:** `curl`, Python 3 (`json.tool`, Base64 JWT decoding), Docker.
* **Safety Controls:** Isolated loopback container (`127.0.0.1:3000`); non-destructive test accounts (`pentester_admin2@test.com`, `customer1@test.com`).

---

## 3. Vulnerability Summary

| Finding ID | Title | OWASP API Top 10 (2023) | Severity | CVSS v3.1 | CWE | Retest Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **API-F01** | Mass Assignment Privilege Escalation (`POST /api/Users`) | API3:2023 – BOPLA | **Critical** | 9.8 | CWE-915 | Open |
| **API-F02** | Broken Object Level Authorization / IDOR (`GET /rest/basket/1`) | API1:2023 – BOLA | **High** | 7.5 | CWE-639 | Open |
| **API-F03** | Sensitive Data Exposure & Missing `exp` in JWT | API2:2023 – Broken Auth | **Medium** | 5.9 | CWE-200 / CWE-613 | Open |
| **API-F04** | Missing Rate Limiting on Authentication Endpoint | API4:2023 – Unrestricted Resource | **Medium** | 5.3 | CWE-307 | Open |

---

## 4. Detailed Findings & Technical Evidence

### [API-F01] Mass Assignment Privilege Escalation (`POST /api/Users`)
* **Severity:** Critical (CVSS v3.1: `9.8`) | **OWASP:** API3:2023 (Broken Object Property Level Authorization) | **CWE:** CWE-915
* **Affected Endpoint:** `POST http://127.0.0.1:3000/api/Users`
* **Description:** The user registration endpoint binds client-supplied JSON properties directly to the database `User` model without an allowlist, allowing an unauthenticated user to set `"role": "admin"` during signup.
* **Evidence:** Sending `{"email":"pentester_admin2@test.com",...,"role":"admin"}` returned `HTTP 200/201` with `"status": "success"`, `"id": 27`, `"role": "admin"`, and `"profileImage": "/assets/public/images/uploads/defaultAdmin.png"`.
  * **Screenshot:** [02-api-mass-assignment.png](../screenshots/02-api-mass-assignment.png)
* **Remediation:** Enforce a strict server-side DTO/allowlist accepting only `email` and `password` on registration, and hardcode `role = "customer"` server-side.

---

### [API-F02] Broken Object Level Authorization / BOLA-IDOR (`GET /rest/basket/{id}`)
* **Severity:** High (CVSS v3.1: `7.5`) | **OWASP:** API1:2023 (BOLA) | **CWE:** CWE-639
* **Affected Endpoint:** `GET http://127.0.0.1:3000/rest/basket/1`
* **Description:** The basket retrieval endpoint validates that the caller possesses a valid JWT, but fails to verify whether the requested basket `id` belongs to the authenticated user.
* **Evidence:** Authenticated as regular customer `customer1@test.com` (`id: 28`), requesting `/rest/basket/1` with `Authorization: Bearer $TOKEN` returned `"status": "success"` containing `"UserId": 1`'s basket items.
  * **Screenshot:** [03-api-bola-idor.png](../screenshots/03-api-bola-idor.png)
* **Remediation:** Enforce object-level ownership checks (`basket.UserId === req.user.id`) on all `/rest/basket/:id` operations and use non-sequential UUIDs.

---

### [API-F03] Sensitive Data Exposure & Missing Expiration (`exp`) in JWT
* **Severity:** Medium (CVSS v3.1: `5.9`) | **OWASP:** API2:2023 (Broken Authentication) | **CWE:** CWE-200 / CWE-613
* **Affected Endpoint:** `POST http://127.0.0.1:3000/rest/user/login`
* **Description:** Base64 decoding of the issued `RS256` JWT revealed that the payload embeds the entire user database object—including the user's 32-character MD5 password hash (`"password": "2c103f2c4ed1e59c0b4e2e01821770fa"`) and `"totpSecret"`—and omits an expiration (`exp`) claim (only `iat` is present).
* **Evidence:**
  * **Screenshot:** [04-jwt-and-rate-limit.png](../screenshots/04-jwt-and-rate-limit.png)
* **Remediation:** Store only minimal non-sensitive claims (`sub`, `role`) in JWT payloads, enforce short `exp` lifetimes with refresh token rotation, and upgrade password hashing from unsalted MD5 to `bcrypt` or `Argon2id`.

---

### [API-F04] Missing Rate Limiting on Authentication Endpoint
* **Severity:** Medium (CVSS v3.1: `5.3`) | **OWASP:** API4:2023 (Unrestricted Resource Consumption) | **CWE:** CWE-307
* **Affected Endpoint:** `POST http://127.0.0.1:3000/rest/user/login`
* **Description:** Rapid consecutive failed login attempts are neither throttled nor blocked (`HTTP 429 Too Many Requests`), enabling automated credential stuffing and brute-force attacks.
* **Evidence:** 10 consecutive failed `POST /rest/user/login` requests all returned `HTTP 401` with no rate-limit headers or lockout.
  * **Screenshot:** [04-jwt-and-rate-limit.png](../screenshots/04-jwt-and-rate-limit.png)
* **Remediation:** Implement IP and account-based rate limiting (`HTTP 429`), exponential backoff, and account lockout policies.

---

## 5. Conclusion

The API exhibits classic authorization and token-hygiene weaknesses across the OWASP API Security Top 10. Implementing strict property allowlists, object-level ownership checks, minimal expiring JWT claims, and rate limiting will remediate all identified risks.
