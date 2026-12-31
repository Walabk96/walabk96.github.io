# Windows Endpoint Monitoring & Failed Login Detection with Splunk

## Project overview

This project documents a hands-on, single-endpoint security monitoring lab using Splunk Cloud and Splunk Universal Forwarder on Windows 11. The goal was to collect Windows event logs, verify that they arrived in the SIEM, investigate authentication events, and build a dashboard that summarizes endpoint security activity.

## Lab environment

- **Endpoint:** Windows 11 (64-bit)
- **Log collector:** Splunk Universal Forwarder 10.9.0.3
- **SIEM:** Splunk Cloud
- **Data sources:** Windows Application, System, and Security event logs
- **Host observed in searches:** `Wala1`

## What I implemented

1. Installed Splunk Universal Forwarder and configured its connection to the Splunk Cloud receiving endpoint.
2. Installed the Splunk Cloud Universal Forwarder credentials app and confirmed that the configured forward server was active.
3. Enabled collection for the Windows Application, System, and Security event logs.
4. Generated a controlled Application log test event and confirmed that it appeared in Splunk Cloud.
5. Reviewed Windows authentication events, including Event ID **4624** (successful logon) and Event ID **4625** (failed logon).
6. Built a six-panel dashboard named **Windows SOC Monitoring Dashboard**.

## Dashboard panels

- Failed Login Attempts by Account
- Total Failed Login Attempts
- Failed Login Activity Over Time
- Successful Windows Logins
- Windows Security Events by Event ID
- Failed Login Detection — 3+ Attempts

## Example SPL searches

### Find failed logons

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| table _time host EventCode Account_Name Logon_Type Failure_Reason
| sort -_time
```

### Count failed logons by account

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| stats count as failed_attempts by Account_Name
| sort -failed_attempts
```

### Identify accounts with at least three failed logons in the last 24 hours

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625 earliest=-24h
| stats count as failed_attempts values(Failure_Reason) as failure_reason by host Account_Name
| where failed_attempts >= 3
| sort -failed_attempts
```

The threshold search is a reusable detection query. In the captured 24-hour lab window, no account met the three-attempt threshold, so the project does **not** claim that a threshold alert or confirmed brute-force detection occurred.

## Validation and observations

- Confirmed that Application, System, and Security Windows event sourcetypes were searchable in Splunk Cloud.
- Generated an Application test event and found it in Splunk Cloud.
- Performed controlled failed sign-in tests against a dedicated local lab account and observed Event ID 4625.
- Reviewed the failed-logon event fields, including the target account, logon type, and failure status/substatus.
- Verified that the dashboard panels returned data for the selected search time ranges.

## Scope and limitations

This was a personal lab on one Windows endpoint, not a production SOC deployment. The work demonstrates log forwarding, basic SPL searches, event review, and dashboard construction. Scheduled alerting, multi-endpoint coverage, automated response, and production-scale monitoring were not implemented.

## Skills demonstrated

Splunk Cloud, Splunk Universal Forwarder, Windows Event Logging, SPL, SIEM log ingestion, authentication-event analysis, dashboard development, and basic detection engineering.
