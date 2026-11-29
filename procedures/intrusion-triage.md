# Procedure: Intrusion triage

Use this procedure when Wazuh, Suricata (IDS/IPS), Sysmon or Windows Defender indicates an authentication attack, scan, or other intrusion attempt. Correlate SIEM, IDS/IPS, EDR and AV events before assigning a classification.

## Classification

| Classification | Meaning |
| --- | --- |
| Potential | Suspicious activity that has not been confirmed as a failed or successful intrusion (for example a single Suricata alert, an unconfirmed encoded-PowerShell event, or an incomplete authentication sequence). |
| Unsuccessful | An intrusion attempt that did not achieve access or execution (for example repeated SSH or RDP failures with no success from the same source — rules 100102 / 100103). |
| Successful | Access or execution was achieved (for example failures followed by a success from the same source — rules 100105 / 100106 — or Defender detection correlated with encoded PowerShell — rule 100108). |
| Not an intrusion | False positive, approved administrative activity, or scanner noise with no unauthorised intent. |

## Triage

1. Identify the firing rule, source IP, target host and account, protocol, and time window.
2. Correlate across sources in Wazuh:
   - Suricata alert plus an SSH authentication event from the same source IP (rule 100107)
   - Windows or Linux authentication failures and any later success from the same source
   - Sysmon process or persistence events and Windows Defender detections on the same host (rule 100108)
3. Enrich the source IP, domains and hashes with `scripts/ioc_enrich.py`.
4. On the endpoint or SIEM, look for follow-on activity: a successful logon, encoded PowerShell (T1059.001), Run-key persistence (T1547.001), or further Suricata alerts.
5. Assign one of the classifications above. Do not treat a failure burst as successful without a matching success event or execution evidence.

## What to document

Record event detail, every correlated source (Wazuh rule IDs, Suricata SIDs, Windows Event IDs, Defender event IDs), the classification and why, IOCs, remediation actions, follow-up, and escalation or close rationale in the [incident ticket](../templates/incident-ticket.md).

## When to escalate

Escalate when the classification is successful or remains potential after correlation; a privileged or service account is involved; more than one host is targeted; or containment cannot be completed with current access.

## Remediation follow-up

Confirm with IT Infra & Ops that any requested source-IP block, account reset or disable, or service restriction (SSH / RDP) has been applied, and that subsequent authentication from that source has stopped.
