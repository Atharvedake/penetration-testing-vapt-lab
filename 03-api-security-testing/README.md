# Module 03: REST API Security Testing (OWASP API Top 10)

## Objective
Perform a targeted REST API Security Assessment against the **OWASP Juice Shop API** (`http://127.0.0.1:3000`) mapped to **OWASP API Security Top 10 (2023)** — validating Mass Assignment, BOLA/IDOR, JWT security hygiene, and Rate Limiting.

---

## Findings Summary

| ID | Vulnerability | OWASP API Top 10 (2023) | Severity | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **API-F01** | Mass Assignment Privilege Escalation (`"role":"admin"`) | API3:2023 – BOPLA | **Critical** | [Mass Assignment PoC](./screenshots/02-api-mass-assignment.png) |
| **API-F02** | Broken Object Level Authorization (`/rest/basket/1`) | API1:2023 – BOLA | **High** | [BOLA / IDOR PoC](./screenshots/03-api-bola-idor.png) |
| **API-F03** | JWT Sensitive Data Exposure (`password` hash) & No `exp` | API2:2023 – Broken Auth | **Medium** | [JWT & Rate Limit](./screenshots/04-jwt-and-rate-limit.png) |
| **API-F04** | Missing Rate Limiting on `/rest/user/login` | API4:2023 – Resource Consumption | **Medium** | [JWT & Rate Limit](./screenshots/04-jwt-and-rate-limit.png) |

---

## Step-by-Step Evidence Gallery

1. **API Health Check:** Verifying `/api/Products` JSON response — [01-api-target-healthcheck.png](./screenshots/01-api-target-healthcheck.png)
2. **Mass Assignment (API3):** Injecting `"role":"admin"` during registration — [02-api-mass-assignment.png](./screenshots/02-api-mass-assignment.png)
3. **BOLA / IDOR (API1):** Accessing `UserId: 1` basket using `customer1@test.com` JWT — [03-api-bola-idor.png](./screenshots/03-api-bola-idor.png)
4. **JWT & Rate Limit Audit (API2 & API4):** Decoded JWT payload & 10x `HTTP 401` responses — [04-jwt-and-rate-limit.png](./screenshots/04-jwt-and-rate-limit.png)

---

## Formal Deliverable
- 📄 **[VAPT-003: REST API Security Assessment Report](./reports/VAPT-003-REST-API-Security.md)**
