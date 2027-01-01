# FinaSec Cybersecurity Home Lab

**Francisca Tupkeyi | Windows hardening, security auditing, and vulnerability assessment**

## Overview

I maintain a Windows 11 ARM virtual lab for endpoint hardening and security monitoring. This repository records the configuration baseline, validation evidence, and related authorized security assessments performed in a separate training environment.

## FinaSec Lab 001 — Investigating Suspicious Login Attempts

[**Watch the full technical walkthrough on LinkedIn**](https://www.linkedin.com/feed/update/urn:li:activity:7544586593169321984/) · 6:08

This video explains an authentication-monitoring workflow using Windows 11 Security Event IDs 4624 (successful logon) and 4625 (failed logon), account lockout controls, Splunk search concepts, and SOC triage considerations. It builds on the documented Windows hardening baseline. The walkthrough explains the investigation process; captured authentication-event evidence and Splunk test results are a planned extension of the lab.

## Start here

| Work | Focus | Documentation |
| --- | --- | --- |
| Windows 11 hardening | Logon auditing and account lockout configuration | [Hardening walkthrough](windows-hardening/README.md) |
| Windows 7 vulnerability assessment | Nessus results and MS17-010 finding review | [Assessment walkthrough](labs/windows7-security/03-nessus-assessment/README.md) |
| SMB security validation | Controlled SMB testing and session validation | [Testing walkthrough](labs/windows7-security/04-exploitation-testing/README.md) |
| Firewall control validation | Firewall rules and scan comparison | [Firewall walkthrough](labs/windows7-security/06-firewall-validation/README.md) |
| Network discovery and asset inventory | Host discovery, Nmap scan comparison, and topology mapping | [Part 1 walkthrough](labs/network-discovery/part-1/README.md) |
| Proxmox backup and recovery | Ubuntu VM backup, restore, and snapshot rollback | [Proxmox recovery project](https://github.com/FinaSec/proxmox-backup-and-recovery) |

[Windows 7 lab collection](labs/windows7-security/README.md)

## Windows 11 home lab

| Component | Configuration |
| --- | --- |
| Host | MacBook Air, Apple M3, 24 GB RAM |
| Host operating system | macOS Sequoia |
| Virtualization | VMware Fusion 25H2 for Apple Silicon |
| Guest | Windows 11 Pro ARM |
| Guest hostname | WIN11-LAB1 |

### Documented progress

- Installed Windows 11 and reached the desktop.
- Configured account lockout after five failed attempts, with a 15-minute lockout duration and a 15-minute counter reset.
- Enabled auditing of successful and failed logon attempts.

[Windows desktop evidence](screenshots/windows11-desktop.png) · [Account lockout evidence](screenshots/account-lockout-policy.png) · [Logon auditing evidence](screenshots/audit-logon-success-failure-enabled.png)

### Planned extensions

Use the configured auditing to review authentication events, test detection use cases, and practice incident investigations. These are development goals; completed work is linked above.

## Controlled legacy Windows security assessments

The Kali Linux and Windows 7 walkthroughs describe a separate training environment from the Windows 11 ARM setup. Each walkthrough records its observations, screenshots, and limitations.

## Cross-platform assessment index

The following linked evidence covers Linux, web application, and Windows security assessments. Original folder numbering is retained for traceability.

| Lab | Walkthrough |
| --- | --- |
| 1 | [Samba exploitation](https://github.com/FinaSec/Metasploitable-Vulnerability-Assessment/tree/main/labs/01-samba-exploitation) |
| 2 | [Session and password auditing](https://github.com/FinaSec/Metasploitable-Vulnerability-Assessment/tree/main/labs/02-session-password-auditing) |
| 3 | [Windows 7 Nessus assessment](labs/windows7-security/03-nessus-assessment/README.md) |
| 4 | [Windows 7 exploitation testing](labs/windows7-security/04-exploitation-testing/README.md) |
| 5 | [Nikto and DVWA web scanning](https://github.com/FinaSec/Metasploitable-Vulnerability-Assessment/tree/main/labs/05-web-scanning-information-exposure) |
| 6 | [Windows Firewall validation](labs/windows7-security/06-firewall-validation/README.md) |

## Skills demonstrated

- Virtual machine setup and Windows security configuration
- Authentication policy and logon auditing
- Vulnerability finding review
- Controlled security testing and session validation
- Firewall rule validation through scan comparisons
- Technical documentation with supporting evidence

## Reading resources

- [Verizon 2022 Data Breach Investigations Report](resources/verizon-2022-dbir/README.md) — external reference published by Verizon.
