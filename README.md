# Wala Benkhalifa | SOC Analyst Portfolio

Wala Benkhalifa is an IT professional with an information technology and software-development foundation, professional experience in technical and service operations, and graduate cybersecurity study at the University of the Pacific. This portfolio documents practical labs, academic projects, and developing skills for an entry-level SOC Analyst / Security Operations role.

> Portfolio status: 2026 project inventory. Each project page distinguishes completed, partial, and research/coursework activities. Evidence is sanitized before publication.

## Focus areas
- Security operations concepts: monitoring, indicators of compromise (IOCs), alert triage, incident classification, escalation, and response lifecycle
- Vulnerability assessment and risk-based remediation
- Linux security controls and authentication-abuse monitoring
- Application security testing (DAST/SAST)
- Digital forensics fundamentals and evidence integrity

## Featured projects

### 1. OpenVAS vulnerability assessment — completed lab
Configured a Kali Linux and Metasploitable2 lab in VMware, completed a Greenbone/OpenVAS Full and Fast scan, and analyzed the resulting findings. The recorded scan reported 70 findings: 13 critical, 11 high, 40 medium, and 6 low. The work included reviewing severity, patch status, CWE, and exploit references and identifying remediation priorities.

[Project details](projects/01-openvas-vulnerability-assessment/README.md)

### 2. Secure PII/PFI Vault — academic group project
Contributed the Python Tkinter GUI and its integration with a Flask backend over HTTPS, configured and demonstrated Fail2ban against simulated failed-login events, and performed initial OWASP ZAP assessment and Bandit SAST analysis. Also contributed HITRUST CSF and SOC 2 research. Backend/database/encryption and UFW work are attributed to the project partner where applicable. This was a local academic prototype using synthetic data.

[Project details](projects/02-secure-pii-pfi-vault/README.md)

### 3. EPSS and vulnerability prioritization — research/presentation
Created a six-slide presentation explaining EPSS, its relationship to CVSS and OWASP risk assessment, and how exploitation likelihood can inform remediation prioritization alongside asset exposure and business impact.

[Project details](projects/03-epss-vulnerability-prioritization/README.md)

### 4. SOC operations and incident response — coursework/research
Studied SOC roles, SIEM log collection and correlation, IOCs, incident classification, escalation, and the incident-response lifecycle. This section is currently coursework/research, not a claim of production SIEM monitoring experience.

[Project details](projects/04-soc-incident-response-research/README.md)

### 5. Digital forensics — coursework/lab exploration
Explored digital-forensics concepts and Autopsy workflows, including evidence handling and integrity. Add case-specific findings only when the original lab evidence is available.

[Project details](projects/05-digital-forensics/README.md)

### 6. Windows Endpoint Security Monitoring & Failed Login Detection — completed hands-on lab
Configured Splunk Universal Forwarder to collect Windows Application, System, and Security logs and forward them to Splunk Cloud. Verified ingestion with a generated test event, investigated Windows logon Events 4624 and 4625, and built a six-panel monitoring dashboard with SPL searches and a 3+ failed-login threshold query. The threshold query returned no matches in the captured 24-hour window; no confirmed brute-force detection is claimed.

[Project details and dashboard evidence](projects/06-windows-soc-monitoring-splunk/README.md)

## Tools and technologies
Kali Linux · VMware · OpenVAS/Greenbone · Splunk Cloud · Splunk Universal Forwarder · Windows Event Logs · SPL · OWASP ZAP · Bandit · Fail2ban · nftables · Python · Tkinter · Flask · Git · Autopsy

## Current development priorities
1. Add a scheduled detection alert and a short triage playbook to the Windows SIEM lab.
2. Publish an incident investigation write-up with timeline, evidence, severity, containment, and lessons learned.

## Contact
- LinkedIn: https://www.linkedin.com/in/wala-benkhalifa-5a9b9b31a
- Email: walabenkhalifa96@gmail.com
- GitHub: https://github.com/Walabk96

All screenshots and sample data must be sanitized. Never publish credentials, private keys, session tokens, real personal information, or confidential employer data.
