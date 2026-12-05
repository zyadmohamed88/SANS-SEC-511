<div align="center">

# SANS SEC511 — Continuous Monitoring & Security Operations

**GIAC GMON Study Archive · Split Course Books, Workbook & Bilingual Visual Playbooks**

> *"Prevention is ideal, but detection is a must."*

![Track](https://img.shields.io/badge/SANS-SEC511-0D1321?style=flat-square)
![Certification](https://img.shields.io/badge/GIAC-GMON-12B5A6?style=flat-square)
![Books](https://img.shields.io/badge/Course_Books-5_%2B_Workbook-3D5AFE?style=flat-square)
![Playbooks](https://img.shields.io/badge/Study_Notes-213_Formatted_Pages-FF9F1C?style=flat-square)
![Notes](https://img.shields.io/badge/Visual_Notes-362_Captures_(EN%2FAR)-161E33?style=flat-square)

</div>

---

## Overview

A structured study repository for **SANS SEC511: Continuous Monitoring and Security Operations (GIAC GMON)**, organizing the full curriculum into modular directories:

- **Course Books (`SEC511.1` – `SEC511.5`)** — Individual PDF books split by domain (`962` pages total).
- **Lab Workbook & Course Index** — Dedicated reference volume (`390`-page Workbook + `17`-page Index).
- **Study Playbooks (`SANS_SEC_511.X_Notes.pdf`)** — Custom A4 study guides (`213` pages total) featuring cover summaries, module syllabi, embedded PDF bookmarks, course slide captures, architecture diagrams, and bilingual Arabic/English explanations.
- **Source Word Notebooks (`SANS_SEC_511.X_Notes.docx`)** — Original editable `.docx` study files (`362` total visuals).

---

## Course Books & Study Notes

| # | Domain | Course Book (PDF) | Study Playbook (PDF) | Word Notes (`.docx`) | Coverage |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **01** | **Current State Assessment & Security Architecture** | [SEC511.1 PDF](01_Current_State_Assessment_and_Security_Architecture/SEC511.1_Current_State_Assessment_and_Security_Architecture.pdf) *(186 pp · 14.84 MB)* | [Notes PDF](01_Current_State_Assessment_and_Security_Architecture/SANS_SEC_511.1_Notes.pdf) *(29 pp · 2.89 MB)* | [Notes DOCX](01_Current_State_Assessment_and_Security_Architecture/SANS_SEC_511.1_Notes.docx) *(3.64 MB)* | 15 Modules · 54 Visuals |
| **02** | **Network Security Architecture** | [SEC511.2 PDF](02_Network_Security_Architecture/SEC511.2_Network_Security_Architecture.pdf) *(171 pp · 9.48 MB)* | [Notes PDF](02_Network_Security_Architecture/SANS_SEC_511.2_Notes.pdf) *(88 pp · 5.01 MB)* | [Notes DOCX](02_Network_Security_Architecture/SANS_SEC_511.2_Notes.docx) *(6.02 MB)* | 16 Modules · 153 Visuals |
| **03** | **Network Security Monitoring** | [SEC511.3 PDF](03_Network_Security_Monitoring/SEC511.3_Network_Security_Monitoring.pdf) *(202 pp · 13.85 MB)* | [Notes PDF](03_Network_Security_Monitoring/SANS_SEC_511.3_Notes.pdf) *(39 pp · 3.64 MB)* | [Notes DOCX](03_Network_Security_Monitoring/SANS_SEC_511.3_Notes.docx) *(4.16 MB)* | 14 Modules · 56 Visuals |
| **04** | **Endpoint Security Architecture** | [SEC511.4 PDF](04_Endpoint_Security_Architecture/SEC511.4_Endpoint_Security_Architecture.pdf) *(209 pp · 7.98 MB)* | [Notes PDF](04_Endpoint_Security_Architecture/SANS_SEC_511.4_Notes.pdf) *(40 pp · 4.02 MB)* | [Notes DOCX](04_Endpoint_Security_Architecture/SANS_SEC_511.4_Notes.docx) *(4.55 MB)* | 12 Modules · 79 Visuals |
| **05** | **Automation & Continuous Security Monitoring** | [SEC511.5 PDF](05_Automation_and_Continuous_Security_Monitoring/SEC511.5_Automation_and_Continuous_Security_Monitoring.pdf) *(194 pp · 17.30 MB)* | [Notes PDF](05_Automation_and_Continuous_Security_Monitoring/SANS_SEC_511.5_Notes.pdf) *(17 pp · 1.31 MB)* | [Notes DOCX](05_Automation_and_Continuous_Security_Monitoring/SANS_SEC_511.5_Notes.docx) *(1.39 MB)* | 10 Modules · 20 Visuals |
| **06** | **Workbook & Index** | [Workbook PDF](06_Workbook_and_Index/SEC511.W_Workbook.pdf) *(390 pp · 22.87 MB)* | [Course Index PDF](06_Workbook_and_Index/SEC511_Index.pdf) *(17 pp · 0.68 MB)* | — | Hands-on Labs & Index |

---

## Syllabus Breakdown

<details>
<summary><strong>Book 01 — Current State Assessment & Security Architecture</strong> (15 Modules · 186 Pages)</summary>

1. Course Overview
2. Current State Assessment
3. Adversarial Dominance
4. Traditional Attack Techniques
5. Traditional Cyber Defense
6. **LAB:** Detecting Traditional Attack Techniques
7. Modern Attack Techniques
8. Post-Exploitation
9. Modern Cyber Defense Principles
10. **LAB:** Detecting Modern Attack Techniques
11. Threat Informed Defense
12. Cloud Security Stack
13. MITRE ATT&CK Cloud Security Mappings
14. AWS Security Stack
15. 511.1 Summary & Elastic Stack Egress Lab

</details>

<details>
<summary><strong>Book 02 — Network Security Architecture</strong> (16 Modules · 171 Pages)</summary>

1. Network Security Architecture
2. Edge Security Services
3. Routers and L3 Boundary Protection
4. L3/4 Firewalls and Network Protection
5. Web Application Firewalls & ModSecurity Lab
6. Encryption and TLS Inspection
7. **LAB:** Decrypting TLS with Wireshark
8. Secure Web Gateways
9. Network Intrusion Detection Systems
10. Network Intrusion Prevention Systems
11. Layer 7 and Next-Generation Firewalls
12. **LAB:** Protocol Inspection & Malware Detonation
13. Adversary Deception Devices
14. Switches / (P)VLAN Security
15. DNS Architecture and Encryption
16. Section 2 Review & Honeytokens Lab

</details>

<details>
<summary><strong>Book 03 — Network Security Monitoring</strong> (14 Modules · 202 Pages)</summary>

1. Network Security Monitoring Overview
2. The NSM Toolbox
3. SIEM + Elastic Stack
4. **LAB:** Pcap Strings and Carving with Zeek
5. NIDS Design & NSM Data Sources
6. Cloud NSM: Network Visibility
7. **LAB:** Security Onion Service-Side Analysis
8. Practical NSM Issues
9. Entropy and `freq.py`
10. Tracking `.EXEs` & Wireshark Merlin Lab
11. Identifying Command and Control Traffic
12. Tracking User Agents
13. C2 via HTTPS & TLS Certificates
14. Cobalt Strike & Certificate Analysis Lab

</details>

<details>
<summary><strong>Book 04 — Endpoint Security Architecture</strong> (12 Modules · 209 Pages)</summary>

1. Endpoint Security Architecture Overview
2. Microsoft Defender for Cloud & Servers
3. Endpoint Protection Platforms (EPP) & EDR
4. Microsoft Defender for Endpoint
5. Endpoint Monitoring and Sysmon + Lab
6. Application Control & AppLocker Lab
7. Defending Identity and Access & Autoruns Lab
8. Privilege Monitoring & Privilege Reduction
9. Legacy Authentication & AuthN / Azure AD
10. Advanced Authentication Attacks
11. Secure Baseline & Cloud Config Management
12. Section 4 Summary & Merlin Sysmon Lab

</details>

<details>
<summary><strong>Book 05 — Automation & Continuous Security Monitoring</strong> (10 Modules · 194 Pages)</summary>

1. Continuous Security Monitoring Overview
2. Winning CSM Techniques
3. Host and Service Discovery & Inventory Lab
4. Passive OS Detection & Vulnerability Scanning
5. Monitoring Patching & Service Logs
6. Monitoring Change to Devices & Firewall Logs
7. Number Six vs. GALACTICA & Event Logs Lab
8. Detecting Lateral Movement
9. Scripting and Automation
10. Security Operations Center & DoH Lab

</details>

---

## Repository Structure

```text
SANS-SEC-511/
├── 01_Current_State_Assessment_and_Security_Architecture/
│   ├── SEC511.1_Current_State_Assessment_and_Security_Architecture.pdf
│   ├── SANS_SEC_511.1_Notes.pdf
│   └── SANS_SEC_511.1_Notes.docx
├── 02_Network_Security_Architecture/
│   ├── SEC511.2_Network_Security_Architecture.pdf
│   ├── SANS_SEC_511.2_Notes.pdf
│   └── SANS_SEC_511.2_Notes.docx
├── 03_Network_Security_Monitoring/
│   ├── SEC511.3_Network_Security_Monitoring.pdf
│   ├── SANS_SEC_511.3_Notes.pdf
│   └── SANS_SEC_511.3_Notes.docx
├── 04_Endpoint_Security_Architecture/
│   ├── SEC511.4_Endpoint_Security_Architecture.pdf
│   ├── SANS_SEC_511.4_Notes.pdf
│   └── SANS_SEC_511.4_Notes.docx
├── 05_Automation_and_Continuous_Security_Monitoring/
│   ├── SEC511.5_Automation_and_Continuous_Security_Monitoring.pdf
│   ├── SANS_SEC_511.5_Notes.pdf
│   └── SANS_SEC_511.5_Notes.docx
├── 06_Workbook_and_Index/
│   ├── SEC511.W_Workbook.pdf
│   └── SEC511_Index.pdf
├── .gitattributes
├── .gitignore
└── README.md
```
