# Incident ticket

Use a new copy of this template for each investigation. Fill in facts from the SIEM, IDS/IPS, EDR and antivirus evidence. Do not invent values.

| Field | Value |
| --- | --- |
| Ticket ID | |
| Date opened (Asia/Calcutta) | |
| Analyst | |
| Event source(s) | Wazuh / Suricata / Sysmon / Windows Defender / user report / other |
| Alert or rule name | |
| Severity | Low / Medium / High / Critical |
| Status | Open / Contained / Escalated / Closed |
| Intrusion assessment | Potential / Successful / Unsuccessful / Not an intrusion |
| Related procedure | Phishing analysis / Intrusion triage / Endpoint alerts / Other |
| ATT&CK technique(s) | |

## Summary

<!-- One short paragraph: what fired, on which asset or user, and the current classification. -->

## Affected asset / user

| Host / account / IP / mailbox | Role | Notes |
| --- | --- | --- |
| | | |

## Event detail

<!-- What was observed in the primary alert or report: rule IDs, Event IDs, Suricata SIDs, Defender event IDs, source, target, time window, and counts. -->

## Correlated events

<!-- What was combined across SIEM, IDS/IPS, EDR and AV (for example Suricata + SSH from the same source IP, or Defender + Sysmon on the same host). -->

| Time (Asia/Calcutta) | Event | Source (Wazuh rule, Event ID, Suricata SID, Defender EID) |
| --- | --- | --- |
| | | |

## Classification

<!-- Potential, successful, unsuccessful, or not an intrusion, and the evidence that supports it. For endpoint noise, say true positive, false positive, or benign. -->

## Evidence

- Alerts / rule IDs:
- Log sources reviewed (Wazuh, Windows Security, Sysmon, Windows Defender, Linux auth, Suricata eve.json, mail headers):
- IOCs (IPs, domains, hashes, URLs) and enrichment (`scripts/ioc_enrich.py`):
- Files / artefacts preserved (path, hash, where stored):
- Message headers or authentication results (if phishing):

## Remediation actions

<!-- Actions reported or directed: block source, reset or disable account, quarantine file, remove persistence, isolate host, remove or block the message. Include when each was requested or completed. -->

## Follow-up

<!-- Note to / from IT Infra & Ops, what was requested, current status, and any outstanding work. -->

IT Infra & Ops note:

Current status:

## Escalation or close rationale

<!-- Who was notified, when, and why, or why the case was closed without escalation. -->
