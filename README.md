# Offensive Security & VAPT Home Lab Portfolio

**Author:** Atharv Edake  
**Role Focus:** Junior Penetration Tester | VAPT Consultant | Application Security (AppSec)  
**LinkedIn:** [linkedin.com/in/atharv-edake-1929am](https://www.linkedin.com/in/atharv-edake-1929am)  

---

## Lab Architecture Overview

An isolated, authorized offensive security and Vulnerability Assessment & Penetration Testing (VAPT) home lab built on **Bare-Metal Kali Linux**, **Docker**, and **VirtualBox** (`Host-Only Isolated Network`). All testing is performed strictly against intentionally vulnerable targets and self-hosted lab environments following **PTES**, **OWASP WSTG**, **OWASP Top 10 / API Top 10**, and **CVSS v3.1** standards.

```text
[ Attacker: Bare-Metal Kali Linux Host ]
   │  (Nmap, Burp Suite, FFUF, SQLmap, Nuclei, Trivy, Semgrep, Python)
   │
   ├──► [ Docker Isolated Targets (127.0.0.1) ]
   │       ├──► OWASP Juice Shop (127.0.0.1:3000) — Web & REST API VAPT
   │       └──► Vulnerable Containers — Trivy & DevSecOps Audit
   │
   └──► [ VirtualBox Host-Only Network (vboxnet0 / Isolated) ]
           └──► Target Linux VM (Metasploitable / VulnHub) — Network & PrivEsc VAPT
```

---

## Project Modules & Evidence

| # | Module | Key Tools & Methodology | Status |
| :--- | :--- | :--- | :--- |
| 01 | [Web Application VAPT (OWASP Juice Shop)](./01-web-app-vapt-juiceshop/README.md) | OWASP WSTG, Nmap, FFUF, Burp Suite, SQLi, XSS, Broken Access Control, Formal VAPT Report | ✅ Completed |
| 02 | [Network & Linux Infrastructure Pentest](./02-network-infra-pentest/README.md) | PTES, Nmap, Service Enumeration, CVE Validation, LinPEAS Privilege Escalation, Network Report | ⏳ Planned |
| 03 | [REST API Security Assessment (OWASP API Top 10)](./03-api-security-testing/README.md) | BOLA/IDOR, JWT & Auth Testing, Mass Assignment, Burp Repeater, Python PoC | ⏳ Planned |
| 04 | [Container & Secure Code Audit (DevSecOps)](./04-container-devsecops-audit/README.md) | Trivy, Semgrep SAST, Dockerfile Hardening, Before/After Remediation | ⏳ Planned |
| 05 | [Offensive Recon & Triage Automation](./05-pentest-automation-tooling/README.md) | Python / Bash Automated Recon, Security Header & TLS Audit Tooling | ⏳ Planned |

---

## Key Deliverables (Target Structure)

- **Formal VAPT Reports:** Executive Summary, Scope & Rules of Engagement, CVSS v3.1 Scoring, CWE/OWASP Mapping, Technical Evidence, and Actionable Remediation.
- **Tool Artifacts & Evidence:** Raw Nmap XML/text outputs, FFUF results, Burp Suite HTTP Request/Response captures, and Python PoCs.
- **Verified Lab Screenshots:** Annotated/clear terminal, Burp Suite, and browser PoC screenshots stored in each module's `screenshots/` directory.
