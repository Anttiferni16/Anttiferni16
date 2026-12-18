# 🛡️ Anouar Tiferni — Security tooling & Cyberdefense

> Master's student in **Cyberdefense** (École 18.06, France) with a software-engineering
> background and API-security research experience. I build security tools that don't just
> *find* issues — they **prove** them, fix them, and re-test to confirm. Below are the
> projects I'm building; the flagship is **Cyber-General**.

---

## 📌 Summary
- [🧪 Featured — Cyber-General](#-featured--cyber-general)
- [🗂️ More projects](#️-more-projects)
- [🛠️ Tech & tools](#️-tech--tools)
- [📐 Standards & methodologies](#-standards--methodologies)
- [📫 Contact](#-contact)

---

## 🧪 Featured — Cyber-General

### 🛡️ Cyber-General — an evidence-driven security audit platform
A desktop platform that automates the full security-audit life-cycle across five domains
(**API, Web, Network, Cloud, Code**). Its core idea: a finding is only worth reporting if
it can be **proven** — so every result carries an explicit level of evidence, and nothing
is reported as confirmed unless it was directly observed or actively verified.

- **Anti-false-positive by design** — version banners lie (backported patches); they're
  labelled as *leads*, not confirmed vulnerabilities.
- **One pipeline** — tools → normalized `audit.json` → bilingual (FR/EN) Word reports,
  scored with **CVSS v3.1**, classified by **CWE**.
- **Life-cycle** — find → prove it's real → recommend a fix → re-scan to confirm.
- **Guardrails built in** — mandatory authorization, enforced exclusion list, bounded
  rate, no DoS / exploitation / mass brute-force.

![Cyber-General running an audit against a lab target (synthetic data)](assets/cyber-general-demo.svg)

**Architecture**

```mermaid
flowchart LR
  A["Security tools<br/>nmap · testssl.sh · ssh-audit"] --> B["Adapter<br/>normalize + dedupe"]
  B --> C[("audit.json<br/>single source of truth")]
  C --> D["Evidence engine<br/>E0 → E4"]
  D --> E["Report engine<br/>bilingual FR + EN Word"]
```

**Evidence model (the heart of the project)**

| Level | Meaning | How it's reached |
|------|---------|------------------|
| **E0** | Observed | An informational fact (open port, banner) |
| **E1** | Lead / to verify | Heuristic match — e.g. version-from-banner (false-positive-prone) |
| **E2** | Corroborated | Confirmed by more than one signal |
| **E3** | **Verified** | Weakness *directly observed* (real TLS/SSH handshake) or authenticated read |
| **E4** | Independently validated | Human confirmation / proof-of-exploit |

**Modules**

| Module | Scope | Status |
|--------|-------|--------|
| 🔌 **API** | OWASP API Security Top 10 (2023), proof-of-exploit, secret redaction | ✅ Built |
| 🌐 **Network** | Discovery, ports, services + TLS/SSH enumeration | 🚧 In progress |
| 🕸️ **Web** | OWASP Web Top 10, crawling & active checks | 🗺️ Roadmap |
| ☁️ **Cloud** | CIS Benchmarks, posture (IAM, exposure, logging) | 🗺️ Roadmap |
| 🧬 **Code** | SAST, secret scanning, dependency / SCA | 🗺️ Roadmap |

**Network module — current focus:** drives **nmap** (safe NSE only), then **testssl.sh**
(weak TLS → `NET-03`, E3) and **ssh-audit** (weak SSH algorithms → `NET-05`, E3) for
*direct* evidence. Next: SMB + SNMP, then authenticated scanning.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Qt](https://img.shields.io/badge/PySide6_(Qt)-41CD52?style=flat-square&logo=qt&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square)
![testssl.sh](https://img.shields.io/badge/testssl.sh-2C3E50?style=flat-square)
![ssh-audit](https://img.shields.io/badge/ssh--audit-2C3E50?style=flat-square)
![OWASP](https://img.shields.io/badge/OWASP_API_Top_10-000000?style=flat-square&logo=owasp&logoColor=white)
![CVSS](https://img.shields.io/badge/CVSS_v3.1-A32D2D?style=flat-square)

> 🔒 *Closed-source during active development — architecture, sanitized sample reports and demos on request.*

---

## 🗂️ More projects

### 🏨 ASYA Concierge — from guest chat to hotel operations

Guests scan a QR code in their room to ask questions or request help in their preferred language. Staff can follow each request from the first message to resolution.

- **Hotel knowledge** — staff publish approved answers about services, opening hours and policies.
- **Guest recovery** — ASYA flags complaints for human follow-up, even when the guest hasn't explicitly asked for help.
- **Accountability** — the dashboard records who changed a request’s status or assigned team.

![ASYA hotel operations dashboard with four sample requests and room QR activity](assets/asya-concierge.png)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)

> 🔒 *Private source code · Dashboard shown with demo data.*

---

### 🪪 Nexora CardIntel — from business cards to searchable contacts

I built Nexora for teams that return from trade shows with stacks of business cards and need to decide which suppliers to follow up with.

- **Card capture** — Gemini extracts names, roles, companies and contact details from a photo.
- **Company research** — Google Search adds context about each company to help classify suppliers.
- **Source verification** — teams can check extracted details against the original card image stored in GridFS.

![Nexora CardIntel landing page introducing business card scanning and supplier research](assets/nexora-cardintel.png)

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-00684A?style=flat-square&logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)

> 🔒 *Private source code.*

<!--
  ADD A PROJECT: copy the template below, fill it in, drop a screenshot in assets/,
  and point the badges at the real tech. Keep the format consistent with Cyber-General.

  ### 🔎 Project name — one-line tagline
  Short description of what it does and why it matters.
  - **Key point** — detail
  - **Key point** — detail
  ![Short alt text describing the screenshot](assets/project-screenshot.png)
  ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
  ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
  [🔗 Repository](https://github.com/Anttiferni16/REPO)
-->

---

## 🛠️ Tech & tools

**Security**
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square)
![Suricata](https://img.shields.io/badge/Suricata-DE352E?style=flat-square)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP-000000?style=flat-square&logo=owasp&logoColor=white)

**Languages & frameworks**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Systems & tools**
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

---

## 📐 Standards & methodologies
![OWASP](https://img.shields.io/badge/OWASP_API_&_Web_Top_10-000000?style=flat-square&logo=owasp&logoColor=white)
![NIST](https://img.shields.io/badge/NIST_SP_800--115-005288?style=flat-square)
![PTES](https://img.shields.io/badge/PTES-444444?style=flat-square)
![CIS](https://img.shields.io/badge/CIS_Controls_v8-7A1FA2?style=flat-square)
![ISO](https://img.shields.io/badge/ISO_27001:2022-EE0000?style=flat-square)
![CVSS](https://img.shields.io/badge/CVSS_v3.1-A32D2D?style=flat-square)

---

## 📫 Contact
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/anouar-tiferni-a32361348)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:anouar.tif@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Anttiferni16)
