# 🛡️ Cyber-General — an evidence-driven security audit platform

> I'm **Anouar Tiferni**, a Master's student in Cyberdefense (École 18.06, France).
> This profile is built around the project I'm pouring my practice into:
> **Cyber-General** — a platform that doesn't just *find* vulnerabilities, it
> **proves** them, fixes them, and re-tests to confirm. Targeting a working
> end-to-end release by **March / April 2026**.

---

## 🎯 The problem I'm solving

Most scanners flood you with findings — half of them false positives from version
banners that lie (backported patches, custom builds). An auditor then burns hours
separating real issues from noise. **Cyber-General is built to kill that noise:**
every finding carries an explicit level of *proof*, and nothing is reported as
confirmed unless it was directly observed or actively verified.

The whole platform follows one discipline:

> **find → prove it's real (not a false positive) → recommend a fix → re-scan to confirm it's resolved**

---

## 🧭 Architecture

One pipeline, shared by every module:

```mermaid
flowchart LR
  A["Security tools<br/>nmap · testssl.sh · ssh-audit"] --> B["Adapter<br/>normalize + dedupe"]
  B --> C[("audit.json<br/>single source of truth")]
  C --> D["Evidence engine<br/>E0 → E4"]
  D --> E["Report engine<br/>bilingual FR + EN Word"]
```

- **Tools** produce raw output (nmap XML, testssl JSON, ssh-audit JSON).
- An **adapter** normalizes everything into a single `audit.json`.
- The **evidence engine** grades each finding and reconciles it against the raw data.
- The **report engine** renders professional, bilingual reports scored with
  **CVSS v3.1** and classified by **CWE**.

---

## 🔬 The evidence model (E0 → E4)

The heart of the project. Every finding is tagged, so a reader instantly knows how
much to trust it.

| Level | Meaning | How it's reached |
|------|---------|------------------|
| **E0** | Observed | An informational fact (open port, banner) |
| **E1** | Lead / to verify | Heuristic match — e.g. version-from-banner (false-positive-prone) |
| **E2** | Corroborated | Confirmed by more than one signal |
| **E3** | **Verified** | Weakness *directly observed* (real TLS/SSH handshake) or authenticated read |
| **E4** | Independently validated | Human confirmation / proof-of-exploit |

> Example: nmap reporting "OpenSSH 6.6" → **E1** (a lead). ssh-audit negotiating a
> weak algorithm with the live service → **E3** (verified). The difference is the
> whole point.

---

## 🧩 Modules

| Module | Scope | Status |
|--------|-------|--------|
| 🔌 **API** | OWASP API Security Top 10 (2023), real proof-of-exploit, secret redaction | ✅ Built |
| 🌐 **Network** | Discovery, ports, services + TLS/SSH enumeration | 🚧 In progress |
| 🕸️ **Web** | OWASP Web Top 10, crawling & active checks | 🗺️ Roadmap |
| ☁️ **Cloud** | CIS Benchmarks, posture (IAM, exposure, logging) | 🗺️ Roadmap |
| 🧬 **Code** | SAST, secret scanning, dependency / SCA | 🗺️ Roadmap |

---

## 🛰️ Network module — deep dive (current focus)

- **Discovery & services** — drives **nmap** (`-sT/-sV`), with safe NSE scripts only
  (DoS / exploit / brute-force categories excluded *by construction*).
- **TLS/SSL** — **testssl.sh** negotiates real handshakes → weak protocols and
  ciphers reported as **E3** (verified), not guessed. → `NET-03`
- **SSH** — **ssh-audit** flags weak kex/cipher/MAC algorithms actually offered by
  the live service. → `NET-05`
- **Cleartext & version leads** — `NET-01` (cleartext services, E3), `NET-02`
  (outdated version — honestly labelled **E1**, a lead to confirm).
- **Next up:** SMB (nmap NSE + enum4linux-ng) and SNMP (onesixtyone, snmp-check),
  then authenticated scanning to eliminate version-based false positives.

### 🚧 Guardrails (built in, non-negotiable)
`✓ mandatory authorization` · `✓ enforced exclusion list` · `✓ bounded scan rate`
· `✗ no DoS` · `✗ no exploitation` · `✗ no mass brute-force`

---

## 🛠️ Built with

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Qt](https://img.shields.io/badge/PySide6_(Qt)-41CD52?style=flat-square&logo=qt&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square)
![testssl.sh](https://img.shields.io/badge/testssl.sh-2C3E50?style=flat-square)
![ssh-audit](https://img.shields.io/badge/ssh--audit-2C3E50?style=flat-square)
![YAML](https://img.shields.io/badge/PyYAML-CB171E?style=flat-square&logo=yaml&logoColor=white)
![Word](https://img.shields.io/badge/python--docx-2B579A?style=flat-square&logo=microsoftword&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## 📐 Standards & methodologies
![OWASP](https://img.shields.io/badge/OWASP_API_&_Web_Top_10-000000?style=flat-square&logo=owasp&logoColor=white)
![NIST](https://img.shields.io/badge/NIST_SP_800--115-005288?style=flat-square)
![PTES](https://img.shields.io/badge/PTES-444444?style=flat-square)
![CIS](https://img.shields.io/badge/CIS_Controls_v8-7A1FA2?style=flat-square)
![ISO](https://img.shields.io/badge/ISO_27001:2022-EE0000?style=flat-square)
![CVSS](https://img.shields.io/badge/CVSS_v3.1-A32D2D?style=flat-square)
![ANSSI](https://img.shields.io/badge/ANSSI-0055A4?style=flat-square)

---

## 🗺️ Roadmap
- [x] API module — evidence model, proof-of-exploit, secret redaction
- [x] Network core — nmap → `audit.json` → bilingual report
- [x] TLS & SSH enumerators (E3 direct evidence)
- [ ] SMB + SNMP enumeration
- [ ] CVE correlation & prioritization (NVD · CISA KEV · FIRST EPSS)
- [ ] Web, Cloud and Code modules
- [ ] 🎯 End-to-end release — **March / April 2026**

---

## 📫 Contact
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/anouar-tiferni-a32361348)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:anouar.tif@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Anttiferni16)

> 🔒 *Cyber-General is closed-source during active development. Architecture,
> sample (sanitized) reports and demos available on request.*
