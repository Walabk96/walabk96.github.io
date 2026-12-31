# Windows Endpoint Security Monitoring & Failed Login Detection with Splunk Cloud

## Project overview

Built a lightweight Windows endpoint monitoring lab using Splunk Universal Forwarder and Splunk Cloud. The lab collects Windows Application, System, and Security event logs, validates ingestion, investigates authentication events, and presents results in a six-panel SOC monitoring dashboard.

**Project type:** Personal hands-on cybersecurity lab  
**Environment:** Windows 11 endpoint, Splunk Universal Forwarder 10.9.0.3, Splunk Cloud  
**Primary focus:** Windows log collection, SIEM search, authentication monitoring, and basic detection engineering

## Objectives

- Configure a Windows endpoint to forward event logs to Splunk Cloud.
- Confirm end-to-end ingestion using a generated test event.
- Investigate successful and failed Windows logon events.
- Write SPL searches to summarize authentication activity.
- Build a dashboard for routine security monitoring.
- Define a threshold-based detection for repeated failed logins.

## Architecture

```text
Windows 11 endpoint
  ├── Application event log
  ├── System event log
  └── Security event log
          |
          v
Splunk Universal Forwarder
          |
       TLS / 9997
          |
          v
Splunk Cloud
  ├── SPL searches
  └── Windows SOC Monitoring Dashboard
```

## Configuration

The Universal Forwarder was configured to collect these Windows event channels in `inputs.conf`:

```ini
[WinEventLog://Application]
disabled = 0

[WinEventLog://System]
disabled = 0

[WinEventLog://Security]
disabled = 0
```

The configuration was validated with the Universal Forwarder's `btool inputs list --debug` command. The Windows Event Log modular input was active, and the three event sourcetypes were visible in Splunk Cloud.

A controlled Application log test event was generated to verify the full forwarding path:

```powershell
eventcreate /T INFORMATION /ID 100 /L APPLICATION /SO SplunkLab /D "Splunk Windows Event Collection Test"
```

## Investigations and event IDs

- **4624 — Successful logon:** reviewed to understand successful Windows authentication activity.
- **4625 — Failed logon:** reviewed to investigate incorrect-credential attempts.
- Additional Security event IDs were grouped to understand the endpoint's event distribution.

A controlled local lab account was used to generate failed-logon test data. No real attack was conducted.

## Dashboard panels and SPL

### 1. Failed Login Attempts by Account

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| stats count as failed_attempts by Account_Name
| sort -failed_attempts
```

### 2. Total Failed Login Attempts

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| stats count as total_failed_logins
```

### 3. Failed Login Activity Over Time

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| timechart span=5m count as failed_login_attempts
```

### 4. Successful Windows Logins

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4624
| table _time host Account_Name Logon_Type
| sort -_time
```

### 5. Windows Security Events by Event ID

```spl
index=* sourcetype="WinEventLog:Security"
| stats count by EventCode
| sort -count
```

### 6. Failed Login Detection — 3+ Attempts

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625 earliest=-24h
| stats count as failed_attempts values(Failure_Reason) as failure_reason by host Account_Name
| where failed_attempts >= 3
| sort -failed_attempts
```

The threshold search returned no matching rows in the captured 24-hour window. This is documented as **no threshold match observed**, not as a confirmed brute-force detection or alert. A production detection should be tuned for the environment, account type, time window, and expected authentication behavior.

## Results

- Confirmed that Application, System, and Security Windows event channels were being collected.
- Confirmed that a generated Application test event arrived in Splunk Cloud.
- Found and reviewed Windows 4624 and 4625 authentication events.
- Built a dashboard containing six monitoring and investigation panels.
- Implemented a reusable SPL threshold query for identifying accounts with three or more failed logons in the selected period.

## Skills demonstrated

Splunk Cloud · Splunk Universal Forwarder · Windows Event Logs · SPL · SIEM log ingestion · Authentication monitoring · Security event investigation · Dashboard development · Basic detection engineering

## Limitations and next steps

- The lab uses a single Windows endpoint and controlled test activity.
- The 3+ failed-login threshold did not match any account in the captured 24-hour period.
- The dashboard is a lab monitoring view, not a production SOC deployment.
- Future improvements could include a scheduled alert, enrichment with asset criticality, and a documented triage playbook.

## Evidence

Dashboard screenshots are included in the project evidence package. Before publishing them publicly, ensure personal account names and endpoint identifiers are fully sanitized. Never include credentials, tokens, private keys, or sensitive data.
