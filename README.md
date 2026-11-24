<h1 align="center">Chayan Panchal</h1>
<p align="center"><b>SOC Analyst · Detection Engineering · DFIR</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/HTB-CDSA%20Certified-9FEF00?style=flat-square&logo=hackthebox&logoColor=black" alt="HTB CDSA">
  <img src="https://img.shields.io/badge/SOC%20Analyst%20Path-18%2F18-9FEF00?style=flat-square&logo=hackthebox&logoColor=black" alt="SOC Analyst Path 18/18">
  <img src="https://img.shields.io/badge/Google-Cybersecurity%20Certificate-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google Cybersecurity">
  <a href="https://www.linkedin.com/in/chayanpanchal"><img src="https://img.shields.io/badge/LinkedIn-chayanpanchal-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://academy.hackthebox.com/achievement/badge/de728e19-b659-11f1-82d1-bea50ffe6cb4"><img src="https://img.shields.io/badge/HTB-DarkHexReaper-9FEF00?style=flat-square&logo=hackthebox&logoColor=black" alt="HTB profile"></a>
</p>

<p align="center">
An analyst never watches the attack happen. You arrive afterwards, with fragments,<br>
and work out what the machine was doing when nobody was looking.
</p>

<p align="center">
HTB CDSA–certified, five years of hands-on lab practice, and detections written in<br>
<b>Sigma, KQL, SPL and Suricata</b> — each one shipped with the false positives it will generate.<br>
Open to <b>Tier&nbsp;1 SOC / Blue Team</b> roles in the <b>EU</b> <i>(sponsorship required)</i>, <b>Canada</b> and <b>India</b>.
</p>

<p align="center">
  <a href="https://akatetron.github.io/signal-over-noise/"><b>→ Read the portfolio</b></a>
</p>

---

## 🛡️ Security work

### [signal › over › noise](https://github.com/akatetron/signal-over-noise) · [live site](https://akatetron.github.io/signal-over-noise/)
[![Validate detections](https://github.com/akatetron/signal-over-noise/actions/workflows/validate-detections.yml/badge.svg)](https://github.com/akatetron/signal-over-noise/actions/workflows/validate-detections.yml)

The portfolio. **10 detection rules** across Sigma, KQL, SPL and Suricata mapped to **12 MITRE ATT&CK techniques**, each with its false positives, tuning notes and escalation criteria. A **five-stage intrusion reconstructed** from raw Sysmon and Windows Security logs with no alert to start from, a **Tier 1 triage shift** with a written disposition for all seven findings, and **26 lab write-ups**. Rules are validated in CI on every push.

### [ad-detection-lab](https://github.com/akatetron/ad-detection-lab)
[![detection-tests](https://github.com/akatetron/ad-detection-lab/actions/workflows/tests.yml/badge.svg)](https://github.com/akatetron/ad-detection-lab/actions/workflows/tests.yml)

One **Active Directory attack chain** end to end — credential theft through to lateral movement. **Six Sigma rules** with Microsoft Sentinel **KQL** and Splunk **SPL** conversions, plus a pytest harness in CI.

**Five of the six fire on real captured attack telemetry** (public OTRF Security-Datasets), not synthetic fixtures. The LSASS rule fired on the Mimikatz access and **stayed quiet on 271 other LSASS opens in the same capture** — the false-positive number most rule repositories never publish.

---

## 🔧 Software I've shipped

Built solo, end to end. The thread running through them: keep the user's data on the user's machine.

Two are commercial or still in build, so their source is private — I am glad to walk through the code in a meeting.

| Project | What it is |
|---|---|
| **Aurum Jewelry Manager** *(private source)* | Offline Windows desktop app for goldsmith workshops — gold and money ledgers, karigar job-workers, bag register, hallmark stamping, P&L and year-end. Exact decimal arithmetic throughout; ships as a signed installer with its own licence key-maker |
| [**Flybook**](https://github.com/akatetron/flybook) · [flybookapp.in](https://flybookapp.in/) | Turn any PDF into an audiobook with neural voices, highlights and notes — models run **on the device**, no account, nothing uploaded. 45 unit + 18 browser tests |
| [**Mr. Todo**](https://github.com/akatetron/mrtodo) | A "Personal Manager" task marketplace — one Expo / React Native codebase shipping to iOS, Android and web, with a Vite admin dashboard and Supabase row-level security |
| **Studio** *(private source)* | Local-first AI video production and repurposing — all processing on your own machine. *Early development, and the repo says so plainly* |
| [**QBOFlow**](https://github.com/akatetron/QBOFlow) · [app](https://akatetron.github.io/QBOFlow/) | Convert bank-statement CSVs to QuickBooks `.QBO` files 100% in the browser — zero uploads, no backend |

---

## 🎮 Games

Two published games, each with a written case study covering the design rationale, the bugs found and fixed, and the publishing strategy.

| Game | Play | What it is |
|---|---|---|
| [**DEEPCORE — Drill to the Core**](https://github.com/akatetron/deepcore-block-breaker) | [▶ itch.io](https://akatetron.itch.io/deepcore) | A block-breaking roguelite in the Ballz / Holedown lineage: aim, release a stream of drones, drill as deep as you can before the strata reach the floor. Built with a dedicated debug pass and a real regression suite — [case study](https://github.com/akatetron/deepcore-block-breaker/blob/main/DEEPCORE-Case-Study.pdf) |
| [**Karat — An Idle Goldsmith**](https://github.com/akatetron/karat-idle-goldsmith) | [▶ itch.io](https://akatetron.itch.io/karat) | A self-contained HTML5 idle game: strike gold at the bench, hire artisans, reforge the workshop for permanent progress. Reskins the genre around a craft I grew up around — [case study](https://github.com/akatetron/karat-idle-goldsmith/blob/main/Karat-Case-Study.pdf) |

---

## 🧰 Tools & frameworks

![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Elastic](https://img.shields.io/badge/Elastic-005571?style=flat-square&logo=elastic&logoColor=white)
![Microsoft Sentinel](https://img.shields.io/badge/Microsoft%20Sentinel-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-005C8A?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata%20%2F%20Snort%203-E4002B?style=flat-square)
![Zeek](https://img.shields.io/badge/Zeek-4B6B8C?style=flat-square)
![Sigma](https://img.shields.io/badge/Sigma-Detection%20as%20Code-f29111?style=flat-square)
![YARA](https://img.shields.io/badge/YARA-00599C?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-C8102E?style=flat-square)
![Sysmon](https://img.shields.io/badge/Sysmon-Windows%20Telemetry-0078D6?style=flat-square&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

---

## 🎓 Certifications

| Credential | Status |
|---|---|
| **HTB Certified Defensive Security Analyst (CDSA)** | ✅ Certified **22 Sep 2026** · `HTBCERT-88304FEA1D` |
| **HTB SOC Analyst job-role path** | ✅ Completed **18 / 18 modules** |
| **Google Cybersecurity Professional Certificate** | ✅ Certified **Mar 2026** · `GBEGPUJOSIJ7` |
| Blue Team Level 1 (BTL1) | 📅 Planned next |

Five years on Hack The Box since 2021, verified by the **Half-Decade Hacksmith** badge. Academy profile [DarkHexReaper](https://academy.hackthebox.com/achievement/badge/de728e19-b659-11f1-82d1-bea50ffe6cb4) — Level 36, rank Skilled.

---

# 🔵 Cybersecurity Labs &amp; Writeups

This repo is also my working lab archive. Every lab ships with a designed **walkthrough PDF** (dark theme, its own accent color), a full write-up in the folder's `README.md`, and — where the lab provided one — the original **source files** (pcaps, worksheets, spreadsheets, diagrams) untouched.

> 🔒 **Masking policy:** graded flags / single "correct" answers are shown partially masked (first · middle · last character) — enough to prove the work without leaking answers to a currently-active HTB module.

## 📂 HackTheBox Academy

Blue team / DFIR work — SIEM triage, threat hunting, incident handling, malware and network traffic analysis, IDS/IPS tuning, Windows detection engineering. Several labs share the same fictional `EAGLE.LOCAL` AD environment and account set (`svc-sql1`, `bonni`) — findings cross-reference across folders.

| # | Folder | Topics Covered |
|---|---|---|
| 01 | [Security Monitoring & SIEM Fundamentals](./htb-academy/security-monitoring-siem-fundamentals) | SIEM data flow, log triage, escalation decisions |
| 02 | [JavaScript Deobfuscation](./htb-academy/javascript-deobfuscation) | Obfuscation types, manual deobfuscation, payload recovery |
| 03 | [Incident Handling Process](./htb-academy/incident-handling-process) | NIST IH lifecycle, Cyber Kill Chain, Pyramid of Pain, TheHive |
| 04 | [Threat Hunting with Elastic](./htb-academy/threat-hunting-with-elastic) | Hypothesis-driven hunting, Elastic Stack |
| 05 | [Working with IDS/IPS](./htb-academy/working-with-ids-ips) | Suricata/Snort rules vs. Empire, Covenant, Sliver, Cerber, Patchwork APT |
| 06 | [Intro to Network Traffic Analysis](./htb-academy/intro-to-network-traffic-analysis) | Wireshark, tcpdump, pcap analysis, live capture |
| 07 | [Introduction to Malware Analysis](./htb-academy/introduction-to-malware-analysis) | Static/behavioral analysis — entropy, imphash, persistence |
| 08 | [Splunk for Security Analysts](./htb-academy/splunk-for-security-analysts) | SPL, LSASS dumping + C2 detection via Sysmon |
| 09 | [Windows Attacks & Defense](./htb-academy/windows-attacks-and-defense) | AD credential hunting, DCSync attack/detection |
| 10 | [Windows Event Logs & Finding Evil](./htb-academy/windows-event-logs-finding-evil) | Full attack chain from raw Event Logs + Sysmon |
| 11 | [CDSA Capstone Incident Report](./htb-academy/cdsa-capstone-incident-report) | Full intrusion — initial access to domain compromise |

## 📂 Google Cybersecurity Certificate Labs

Worksheet-style exercises from "Assets, Threats, and Vulnerabilities" and "Detection and Response" — access control, cryptography, Linux permissions, SQL filtering, threat modeling, vulnerability assessment, packet analysis, incident response.

| # | Folder | Topics Covered |
|---|---|---|
| 01 | [Security Audits](./google-cybersecurity-certificate/security-audits) | NIST CSF, compliance, risk assessment |
| 02 | [Network Traffic Analysis](./google-cybersecurity-certificate/network-traffic-analysis) | DNS, ICMP, UDP, HTTP |
| 03 | [Wireshark Labs](./google-cybersecurity-certificate/wireshark-labs) | Packet analysis, filtering, TCP/HTTP |
| 04 | [tcpdump Labs](./google-cybersecurity-certificate/tcpdump-labs) | Traffic capture, log analysis |
| 05 | [Incident Response](./google-cybersecurity-certificate/incident-response) | NIST IR lifecycle, journals, ransomware |
| 06 | [Linux File Permissions](./google-cybersecurity-certificate/linux-file-permissions) | chmod, ls -la, permission strings |
| 07 | [SQL Security](./google-cybersecurity-certificate/sql-security) | Filtering, AND/OR/NOT, LIKE |
| 08 | [Cryptography](./google-cybersecurity-certificate/cryptography) | Hashing, SHA-256, Caesar cipher, OpenSSL |
| 09 | [Threat Modeling — PASTA](./google-cybersecurity-certificate/threat-modeling-pasta) | PASTA framework, attack trees |
| 10 | [Vulnerability Assessment](./google-cybersecurity-certificate/vulnerability-assessment) | NIST SP 800-30, risk scoring |
| 11 | [Risk Management](./google-cybersecurity-certificate/risk-management) | Risk register, asset inventory |
| 12 | [Access Control](./google-cybersecurity-certificate/access-control) | Least privilege, IAM, data leaks |
| 13 | [Network Hardening](./google-cybersecurity-certificate/network-hardening) | MFA, firewalls, patch management |
| 14 | [Social Engineering](./google-cybersecurity-certificate/social-engineering) | USB baiting, phishing, physical security |
| 15 | [Brute Force Attacks](./google-cybersecurity-certificate/brute-force-attacks) | Attack types, prevention, tools |

## ✍️ Handwritten Study Notes

| # | Folder | Contents |
|---|---|---|
| 01 | [Handwritten Notes](./handwritten-notes) | Personal notes from each Google Cybersecurity Certificate course |

---

<p align="center">
  <b>Open to SOC Analyst / Blue Team roles</b><br>
  EU <i>(sponsorship required)</i> · Canada · India &nbsp;·&nbsp; available immediately
</p>
<p align="center">
  <a href="https://akatetron.github.io/signal-over-noise/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/chayanpanchal">LinkedIn</a> ·
  <a href="https://academy.hackthebox.com/achievement/badge/de728e19-b659-11f1-82d1-bea50ffe6cb4">Hack The Box</a> ·
  <a href="mailto:chayanpanchal11@gmail.com">chayanpanchal11@gmail.com</a>
</p>
