# Procedure: Endpoint alerts

Use this procedure for Sysmon, Windows Defender and related Wazuh endpoint alerts (encoded PowerShell, Run-key persistence, Defender detections, and correlated AV + process events).

## Triage

1. Identify the host, user, parent and child process, full command line, file path, hashes, and any Defender threat name or action (Event IDs 1006 / 1116 and follow-on action events).
2. Check for a correlated pair: Defender detection plus encoded PowerShell on the same host (rule 100108), or a Run / RunOnce change (rule 100101) shortly after process creation.
3. Enrich file hashes and any related IPs or domains with `scripts/ioc_enrich.py`.
4. Classify:
   - **True positive / successful or potential** — unauthorised or unexpected execution, encoded or obfuscated PowerShell (T1059.001 / T1027), unauthorised persistence (T1547.001), or a Defender detection that matches a suspicious process.
   - **False positive / not an intrusion** — approved administrative script, installer, or signed binary with a clean enrichment result, an expected parent process, and no unauthorised persistence or outbound activity.
   - **Noisy / benign** — a recurring expected event (for example a known management script) that does not require containment. Record it as not an intrusion and note any rule-tuning follow-up.
5. Check for follow-on activity: further process creation, network connections, and registry or scheduled-task persistence.

## What to document

Record event detail, correlated SIEM / EDR / AV events, classification, hashes and enrichment, containment steps, follow-up, and escalation or close rationale in the [incident ticket](../templates/incident-ticket.md). Preserve the binary path, hashes, command line and Event IDs. Do not execute the sample again on a production-like host.

## When to escalate

Escalate when the file or command line is unknown and enrichment is inconclusive or malicious; persistence, credential access or lateral movement is present; more than one endpoint is involved; or the binary cannot be quarantined with current access.

## Remediation follow-up

Confirm with IT Infra & Ops that the host isolation or process stop requested in the ticket was completed, the file was quarantined or removed if required, and any unauthorised Run key or other persistence was removed after evidence was recorded.
