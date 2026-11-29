# SOC Home Lab: Event Correlation & Incident Triage

SOC lab administering Wazuh (SIEM), Sysmon (EDR), Suricata (IDS/IPS) and Windows Defender, correlating events across Windows and Linux hosts to triage alerts, detect anomalies and recognise potential, successful and unsuccessful intrusion attempts.

## Architecture

```mermaid
flowchart LR
    Kali[Kali + Atomic Red Team] -->|attacks| Win[Windows + Sysmon + Defender]
    Kali -->|attacks| Ubu[Ubuntu]
    Kali -->|scans| Sur[Suricata IDS/IPS]
    Win -->|Security, Sysmon, Defender| Mgr[Wazuh manager]
    Ubu -->|auth.log| Mgr
    Sur -->|eve.json| Mgr
    Mgr --> Idx[Wazuh indexer]
    Idx --> Dash[Wazuh dashboard]
```

## Stack

- Wazuh SIEM 4.14.11 (Docker single-node)
- Sysmon on Windows
- Windows Defender (antivirus event channel)
- Ubuntu endpoint (auth logs)
- Suricata IDS/IPS
- Kali Linux and Atomic Red Team
- Python IOC enrichment (VirusTotal, AbuseIPDB)

## Attack scenarios

Eight ATT&CK-mapped scenarios covering phishing, intrusion attempts, endpoint or AV anomalies, and network discovery. Atomic test numbers are from [redcanaryco/atomic-red-team](https://github.com/redcanaryco/atomic-red-team). Rows without an Atomic test are driven from Kali or from a lab mailbox / user report.

| Scenario | ATT&CK | Event sources correlated | Classification focus | Atomic Red Team / source |
| --- | --- | --- | --- | --- |
| User-reported phishing (malicious link) | [T1566.002](https://attack.mitre.org/techniques/T1566/002/), [T1204.001](https://attack.mitre.org/techniques/T1204/001/) | User report, message headers, URL enrichment | Potential, or successful if a click is confirmed | Lab mailbox / user report |
| Phishing with a malicious attachment | [T1566.001](https://attack.mitre.org/techniques/T1566/001/), [T1204.002](https://attack.mitre.org/techniques/T1204/002/) | User report, attachment hash enrichment, Sysmon / Defender if a file ran | Potential, or successful if the attachment executed | Lab mailbox / user report |
| Phishing above L1 (header, redirect or attachment analysis) | [T1566.002](https://attack.mitre.org/techniques/T1566/002/), [T1078](https://attack.mitre.org/techniques/T1078/) | User report, full header / SPF / DKIM / DMARC review, link or attachment inspection, authentication logs if credentials may have been used | Potential or successful, depending on interaction | Lab mailbox / user report |
| Unsuccessful SSH / RDP brute force | [T1110.001](https://attack.mitre.org/techniques/T1110/001/), [T1021.001](https://attack.mitre.org/techniques/T1021/001/) | Wazuh auth failures, Suricata brute-force or scan alerts from the same source IP | Unsuccessful intrusion | Kali (Hydra). T1110.001 has no SSH- or RDP-specific Atomic test. |
| Encoded / malicious PowerShell | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | Sysmon Event ID 1, Wazuh rule 100100, Windows Defender if a detection fires on the same host | Successful or potential intrusion | T1059.001 Atomic Test #15 (EncodedCommand parameter variations) |
| Persistence: Registry Run key | [T1547.001](https://attack.mitre.org/techniques/T1547/001/) | Sysmon Event ID 13, Wazuh rule 100101 | Successful or potential intrusion | T1547.001 Atomic Test #1 (Reg Key Run) |
| Endpoint / AV anomaly (false positive or noisy alert) | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | Sysmon and/or Windows Defender, reviewed against expected admin or signed activity | Not an intrusion (false positive or benign) | Approved lab or admin activity reviewed as a false positive |
| Nmap scan | [T1046](https://attack.mitre.org/techniques/T1046/) | Suricata scan signatures, Wazuh Suricata alerts, endpoint logs if the scan hits a service | Potential or unsuccessful intrusion | T1046 Atomic Test #2 (Port Scan Nmap) |

IOC enrichment for IPs, domains and hashes: `scripts/ioc_enrich.py`. Investigations are documented with [templates/incident-ticket.md](templates/incident-ticket.md).

## Repository

| Path | Contents |
| --- | --- |
| [docker/](docker/) | Pointer to the official Wazuh 4.14.11 single-node Compose stack |
| [wazuh/](wazuh/) | Agent `ossec.conf` snippets and custom correlation rules |
| [sysmon/sysmonconfig.xml](sysmon/sysmonconfig.xml) | Lab Sysmon configuration |
| [suricata/](suricata/) | Local signatures and eve-log / IDS / IPS (NFQ) snippet |
| [scripts/ioc_enrich.py](scripts/ioc_enrich.py) | VirusTotal and AbuseIPDB enrichment |
| [procedures/](procedures/) | Phishing analysis, intrusion triage and endpoint alerts |
| [templates/incident-ticket.md](templates/incident-ticket.md) | Ticket (event detail, correlated events, classification, remediation, follow-up, escalation) |

Wazuh stack: set `vm.max_map_count=262144`, then follow [docker/README.md](docker/README.md). Merge the snippets under [wazuh/](wazuh/) into the manager or agent `ossec.conf` as noted in each file.

MIT License.
