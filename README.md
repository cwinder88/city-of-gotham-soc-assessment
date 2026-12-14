# City of Gotham Cybersecurity Assessment and SOC Proposal

**Author:** Jamal Winder
**Context:** UMGC CTCH 690 — Cybersecurity Technology Capstone (Unit 1 assessment and Unit 7 Project Charter v3, 2026)
**Role:** Project Manager, Cybersecurity Operations

## Overview

This project assesses a fictional municipal government — the City of Gotham — after a pattern of successful intrusions that compromised employee credentials, disrupted essential services, and exposed resident PII. The assessment identifies systemic weaknesses in patch management, network segmentation, identity and access management, security monitoring, incident response, and security awareness, then proposes a standards-aligned program to move the city from a reactive, fragmented posture to a proactive cybersecurity operation centered on a new Security Operations Center (SOC).

Unit 1 is the planning phase: needs assessment, framework alignment, gap analysis, immersive learning design, measurable goals, a phased execution plan, a technology deployment blueprint, and a formal project charter. The planned technical phase uses Nessus and OpenVAS to scan a segmented virtual target environment with intentionally vulnerable systems, then maps findings to prioritized remediation.

## What I did

- Assessed the city's security failures across patching, segmentation, IAM, monitoring, incident response, and awareness training, grounded in real municipal incidents such as the 2018 City of Atlanta ransomware attack.
- Mapped the current posture against the NIST Cybersecurity Framework, CIS Controls v8, and ISO/IEC 27001, rating the city at NIST CSF Implementation Tier 1 (Partial) with specific gap findings.
- Designed four hands-on labs for the security team: vulnerability scanning with Nessus/OpenVAS, phishing response, an incident response tabletop modeled on Atlanta, and firewall/VLAN segmentation configuration.
- Defined five SMART goals, including a 75% reduction in successful intrusions within 12 months, 100% remediation of critical vulnerabilities within 30 days, a fully operational SOC within 6 months, NIST CSF Tier 3 within 18 months, and MFA across 100% of city systems within 90 days.
- Built a four-phase, 12-month execution plan covering assessment, SOC design, implementation, and operationalization, with roles, escalation timelines, and reporting cadences.
- Specified a defense-in-depth technology blueprint: next-generation firewalls, VLAN segmentation and DMZ, IDS/IPS, SIEM (Splunk/QRadar), Nessus/OpenVAS scanning, and EDR.

## Technical evidence (Units 2 and 4, consolidated in Charter v3)

The Unit 7 charter grounds the SOC plan in completed lab work rather than assumptions:

- **Vulnerability scanning baseline (Unit 2):** Nessus Basic Network Scan of three Ubuntu hosts returned 128 findings, concentrated on host 10.11.151.165 (3 Critical, 1 High, 3 Medium, 71 Low). A Nessus Advanced Scan with malware detection materially reclassified severities, and OpenVAS/GVM (70% minimum QoD) returned 23 Medium findings with no Critical on the same host — demonstrating that scan policy and tool choice change risk prioritization. Seven Ubuntu Security Notices were identified, all on .165, led by USN-6474-1 (xrdp, 13 vulnerabilities) and two Linux kernel advisories (14 combined).
- **Confirmed exploitation (Unit 4):** The vsFTPd 2.3.4 backdoor (CVE-2011-2523) on .165 was exploited with Metasploit (`unix/ftp/vsftpd_234_backdoor`), yielding an unauthenticated root shell (UID=0); post-exploitation read `/etc/shadow` in full, exposing root and service-account credential hashes. Anonymous FTP with a writable-root misconfiguration compounded the exposure.
- **Windows host verification:** Nmap NSE scripts confirmed the Windows host was patched against MS17-010 (EternalBlue), MS12-020 was clean, and RDP enforces CredSSP/NLA. Residual issues: SMB signing not required (relay exposure), usernames/RID ranges enumerated via enum4linux, and a legacy HASP License Manager service exposed.
- **Charter response:** 13 SMART objectives including eliminating the compromise chain, rotating all exposed credentials, ≥90% log-source coverage into Splunk, MTTD < 15 minutes / MTTR < 30 minutes, and severity-based remediation SLAs (48 hours Critical, 7 days High), mapped to NIST CSF 2.0, CIS Controls v8, ISO/IEC 27001:2022, and NIST SP 800-53/800-61/800-115.

## Skills demonstrated

Security assessment and gap analysis · NIST CSF / CIS Controls v8 / ISO 27001 alignment · SOC design and operations planning · Vulnerability management planning (Nessus, OpenVAS, CVSS) · Incident response planning (NIST SP 800-61) · IAM and MFA strategy · Network segmentation design · Risk management and compliance (FISMA, NIST SP 800-53/800-171) · Security metrics (time-to-detect, time-to-respond, remediation rates) · Project planning and stakeholder communication

## Deliverables

- [Unit 1 Comprehensive Assessment and Proposal (PDF)](City-of-Gotham-SOC-Assessment-Unit-1.pdf) — 34 pages, including the Appendix A project charter. Contact details have been redacted for public sharing.
- [Project Charter v3 — Unit 7, Project 4 Part A (PDF)](CTCH690-Project-Charter-v3.pdf) — 22 pages consolidating the Unit 2 scanning baseline and Unit 4 exploitation evidence into objectives, scope, risks, controls mapping, and communication/escalation plans. Contact details and internal submission notes have been removed for public sharing.
- [Appendix A — Detailed Project Plan v2 (PDF)](CTCH690-Appendix-A-Detailed-Project-Plan-v2.pdf) — 20-page task-level WBS with owners, dependencies, effort estimates, critical path, phase gates, and a monitoring/evaluation framework (schedule, risk, and outcome metrics tied to the charter objectives). Internal author notes removed for public sharing.
- [Unit 5 Project 3 Part A — IoA/IoC Investigation Plan (PDF)](CTCH690-Unit5-IOA-IOC-Investigation-Plan.pdf) — 36-page plan for Indicator of Attack / Indicator of Compromise investigation: needs assessment, NIST CSF 2.0 and RMF alignment, threat intelligence integration, and a Kali-vs-Windows-10 simulated attacker environment as the practical testbed for standing up Gotham's SOC.
- [Unit 6 Attack Lifecycle Labs (PDF)](CTCH690-Unit6-Attack-Lifecycle-Labs.pdf) — 30 pages, 16 screenshots: full simulated attack lifecycle — msfvenom Meterpreter payload generation, unauthenticated HTTP delivery, C2 session with Administrator access, Mimikatz/SharpHound post-exploitation staging, masqueraded binaries, VirusTotal-confirmed IoCs, live netstat C2 evidence, and ATT&CK/kill-chain mapping, including the finding that Defender reported "No threats" with three malicious binaries on disk.
- [Unit 8 Project 4 Part B — Grey Box Hands-on Exercises (PDF)](CTCH690-Unit8-Grey-Box-Exercises.pdf) — 17 pages, four exercises with screenshots and captured flags: banner grabbing (Nmap/Netcat service enumeration), anonymous FTP exploitation and cleartext capture, web application source-code analysis for hidden secrets, and encoding vs. encryption analysis; each with commands, logs, and secure-deletion steps.
- [Unit 2 Project 1 Part B — Conducting a Security Assessment (PDF)](CTCH690-Unit2-Security-Assessment.pdf) — 24 pages with 20 screenshots: uncredentialed Nessus Basic Network Scan of three Ubuntu hosts (128 findings; host .165 carrying 3 Critical and all seven Ubuntu Security Notices, led by USN-6474-1 xrdp), Nessus Advanced Scan comparison, and Greenbone OpenVAS/GVM cross-tool analysis showing how scan policy changes severity prioritization.
- [Unit 3 Project 2 Part A — Planning a Penetration Test (PDF)](CTCH690-Unit3-Penetration-Test-Planning.pdf) — 9-page applied research paper: needs assessment, Purple Team framework connecting red-team assessment to blue-team SOC engineering, and alignment to NIST SP 800-115, PTES, OWASP Testing Guide, and ISO/IEC 27001:2022.
- [Unit 4 Lab Report — Network Reconnaissance and Exploitation (PDF)](CTCH690-Unit4-Recon-Exploitation-Lab-Report.pdf) — 26 pages with 24 screenshots: host discovery, Nmap service enumeration of Ubuntu and Windows targets, anonymous FTP test, enum4linux SMB/user enumeration, searchsploit research (EternalBlue, SMBGhost, BlueKeep), NSE script verification (MS17-010 patched, MS12-020 clean, RDP NLA enforced), and Metasploit exploitation of the vsFTPd 2.3.4 backdoor (CVE-2011-2523) to an unauthenticated root shell with post-exploitation verification. Raw Kali terminal transcripts (ping, Nmap, enum4linux, searchsploit, Metasploit) are preserved in `CTCH690-Unit4-Terminal-Transcripts.docx` as supporting evidence.

## Notes

The City of Gotham and CyberGuard Inc. are fictional scenario organizations from the UMGC applied project. All assessment targets are virtual lab systems; no production systems were tested.
