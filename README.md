<img src="assets/banner.png" alt="Jeremiah Asagba: Security Analyst, Cloud Investigations, Detection and Response" width="100%" />

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jeremiahasagba)
[![Security+](https://img.shields.io/badge/-Security%2B-FF0000?&style=for-the-badge&logo=CompTIA&logoColor=white)](https://www.credly.com/badges/a2a432e5-1960-4a1f-8a1d-f4bb2b2ca0f3/public_url)
[![Network+](https://img.shields.io/badge/-Network%2B-007ACC?&style=for-the-badge&logo=CompTIA&logoColor=white)](https://www.credly.com/badges/c79e1864-4509-4c1d-94c4-495220623525/public_url)

I'm a security analyst based in Manchester, UK, working toward a Tier 1 SOC role.

Most of what's here is documentation rather than code. I investigate things in live cloud environments and write up how I did it, including the parts that went wrong. I hold an MSc in Cybersecurity Management, Security+ and Network+, and two years of IT support experience before this.

Currently working through a 10-week cloud security track. Nine investigations published so far, with the capstone breach investigation up next.

---

## Cloud Security Investigations

Documented investigations in a live multi-user Azure tenant. Each one covers method, evidence and severity-ranked remediation.
**[→ security-portfolio](https://github.com/Fynnesse/security-portfolio)**

| # | Investigation | Focus |
|---|---|---|
| 1 | [Tracing a Non-Compliant Azure Deployment to an Audit-Only Policy](https://github.com/Fynnesse/security-portfolio/blob/main/01-operation-dead-deploy.md) | Governance forensics, Azure Policy, deployment audit trail |
| 2 | [Reconstructing an OAuth Consent-Phishing Kill Chain](https://github.com/Fynnesse/security-portfolio/blob/main/02-The-Stolen-Identity.md) | Entra ID, app registrations, OAuth consent abuse |
| 3 | [Auditing Azure RBAC Four Ways: What Each Method Cannot See](https://github.com/Fynnesse/security-portfolio/blob/main/03-Privilege-Audit.md) | Azure RBAC, PIM, Resource Graph with KQL, least privilege |
| 4 | [Reviewing a Friday Deploy Against a Production Baseline](https://github.com/Fynnesse/security-portfolio/blob/main/04-Spin-Up-and-Lock-Down.md) | Pre-production review, public storage exposure, NSG rules, managed identity |
| 5 | [Tracing Private Storage Traffic Past a Forced Tunnel](https://github.com/Fynnesse/security-portfolio/blob/main/05-Network-the-Operative.md) | Private endpoints, private DNS, NSG and route table precedence |
| 6 | [Following a Secret to Its Data, and the Copy Nobody Locked](https://github.com/Fynnesse/security-portfolio/blob/main/06-Bucket-Looting.md) | Storage exposure, Key Vault secret retrieval, anonymous blob access |
| 7 | [Sixty Guesses, One Success, and Why Nobody Was Paged](https://github.com/Fynnesse/security-portfolio/blob/main/07-Find-the-Anomaly.md) | KQL threat hunting, Log Analytics, alert threshold audit, diagnostic settings |
| 8 | [A Stolen Login, a Quiet Beacon, and the Hunt That Found the Real Scope](https://github.com/Fynnesse/security-portfolio/blob/main/08-Hunt-the-Threat.md) | Microsoft Sentinel, incident triage, ASIM, threat hunting, detection engineering |
| 9 | [A Warning Signed Away, and the Malware That Came Through the Gap](https://github.com/Fynnesse/security-portfolio/blob/main/09-Score-the-Tenant.md) | Defender for Cloud, CSPM vs CWPP, exemption governance, post-incident review |

## Lab Builds

| Project | What I built | Tools |
|---|---|---|
| [SOC Automation Lab](https://github.com/Fynnesse/SOC-Automation-Lab) | Detection rules for credential-dumping activity and an end-to-end SOAR pipeline from alert to case creation | Wazuh, Shuffle, TheHive, VirusTotal |
| [Active Directory Lab](https://github.com/Fynnesse/Active-Directory-Lab) | A virtualised AD environment with centralised logging, attacked and then detected | Windows Server, Splunk, Sysmon, Atomic Red Team, Hydra |
| [Malware Analysis Lab](https://github.com/Fynnesse/Malware-Analysis-w-REMnux-Lab) | Static analysis of a malicious document, from the hidden exploit object to the payload's download chain | REMnux, rtfdump, oletools, scdbg, VirusTotal |
| [Network Analysis Lab](https://github.com/Fynnesse/Network-Analysis-Lab) | Reconstructed a web server compromise from a packet capture, from port scan to reverse shell | Wireshark |

## Tools I've actually used

Nothing listed here that isn't behind a project above.

| Area | Tools |
|---|---|
| **Cloud & identity** | Azure · Entra ID · Conditional Access · Azure Policy · Microsoft Graph · RBAC · Active Directory · Key Vault · Resource Graph |
| **Networking** | VNet · NSG · Route tables · Private Link · Private DNS |
| **Detection & response** | Microsoft Sentinel · Microsoft Defender XDR · Microsoft Defender for Cloud · Defender for Storage · Log Analytics · Azure Monitor · Splunk · Wazuh · TheHive · Shuffle · Sysmon · VirusTotal |
| **Analysis & forensics** | REMnux · Wireshark · KQL · PowerShell |
| **Frameworks** | MITRE ATT&CK |

## Certifications & education

| | | |
|---|---|---|
| **CompTIA Security+** | Renewed 2026 | [Verify](https://www.credly.com/badges/a2a432e5-1960-4a1f-8a1d-f4bb2b2ca0f3/public_url) |
| **CompTIA Network+** | Renewed 2026 | [Verify](https://www.credly.com/badges/c79e1864-4509-4c1d-94c4-495220623525/public_url) |
| **CompTIA CySA+** | Expected February 2027 | |
| **TryHackMe SAL1** | Expected March 2027 | |
| **MSc Cybersecurity Management** | University of Law, Manchester · 2025 | |
| **BSc Computer Science** | Babcock University, Nigeria · 2021 | |
