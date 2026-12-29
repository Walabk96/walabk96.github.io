# Secure PII/PFI Vault — GUI and Defensive Controls

**Type:** Academic group project; individual contributions documented separately  
**Environment:** Kali Linux, Python, Tkinter, Flask, Requests, OWASP ZAP, Bandit, Fail2ban, nftables

## Objective
Contribute to a local prototype for managing synthetic personal and financial information, with authenticated workflows and security testing.

## My documented contributions
- Developed/integrated the Python Tkinter desktop GUI with the Flask backend over HTTPS.
- Supported login, authenticated dashboard, record entry, and stored-record viewing workflows.
- Configured Fail2ban to monitor application failed-login events and validated a custom filter/jail using synthetic log entries.
- Documented a demonstration in which five simulated failed-login events caused a reserved documentation IP to be registered as banned; the corresponding nftables set and rejection rule were observed.
- Used OWASP ZAP for initial dynamic application security assessment and Bandit for Python static analysis.
- Researched HITRUST CSF and SOC 2 control themes.

## Attribution
The project partner primarily implemented the database, core backend, encryption, and UFW firewall configuration. Integration and final testing were collaborative. Do not attribute those partner-owned components solely to me.

## Testing status and limitations
The GUI's authenticated synthetic-data workflow was demonstrated. The initial ZAP assessment and SAST analysis should be described only to the extent supported by the final reports and screenshots. Earlier documentation records limitations with ZAP proxy certificate verification and incomplete authenticated automated scanning; do not claim a fully completed ZAP scan unless later evidence confirms it. The Fail2ban demonstration used synthetic log entries and a reserved documentation IP, not a real remote-client block test.

## Evidence to add
- [ ] Sanitized GUI login/dashboard/record workflow screenshots
- [ ] Fail2ban filter and jail configuration (secrets removed)
- [ ] Fail2ban status and nftables evidence
- [ ] Bandit report and triage notes
- [ ] ZAP report and validated finding/remediation notes
- [ ] Final individual contribution report

## Security note
Academic prototype only. Synthetic data was used. Do not deploy as-is or publish real PII/PFI, credentials, tokens, private keys, or environment secrets.
