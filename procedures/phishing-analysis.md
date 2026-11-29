# Procedure: Phishing analysis

Use this procedure for user-reported or observed suspicious email, including cases that need analysis above a first-pass L1 review (T1566.001, T1566.002, T1204.001, T1204.002).

## When it goes above L1

Treat the case as above L1 when any of the following is true. Otherwise complete a first-pass review and close or escalate on the evidence you have.

- Headers are incomplete, conflicting, or spoofed in a way that needs a full Received-chain and SPF / DKIM / DMARC review
- The lure uses a lookalike domain, URL redirect chain, or QR / HTML smuggling that a quick link check cannot resolve
- An attachment needs hash enrichment, sandbox or isolated detonation, or macro / archive inspection
- The user may have clicked, opened an attachment, or entered credentials
- The same lure appears in more than one mailbox

## Triage

1. Preserve the message (headers and body). Do not open attachments or links on an analyst workstation without a sandbox or isolated view.
2. Review From / Return-Path / Reply-To alignment, the Received chain, and SPF, DKIM and DMARC results.
3. Extract URLs and attachment hashes. Enrich IPs, domains and hashes with `scripts/ioc_enrich.py`.
4. Determine user interaction: opened, clicked, downloaded, executed, or submitted credentials. Check the related endpoint in Wazuh (Sysmon, Defender, authentication) if interaction is possible.
5. Classify the intrusion or abuse:
   - **Not an intrusion** — expected internal mail, aligned authentication, and a clean URL / attachment result (false positive or spam with no payload).
   - **Potential** — suspicious sender or content, no confirmed click, credential entry, or execution.
   - **Successful** — confirmed click, credential submission, or payload execution.
   - **Unsuccessful** — malicious lure that was blocked, quarantined, or not acted on.

## What to document

Record event detail, correlated events (mail plus any endpoint or authentication activity), classification, IOCs and enrichment, user interaction, remediation actions, follow-up, and escalation or close rationale in the [incident ticket](../templates/incident-ticket.md).

## When to escalate

Escalate when a user clicked, opened an attachment, or submitted credentials; the lure reached more than one mailbox; endpoint execution or persistence is present; or header and intel review is inconclusive and impact is possible.

## Remediation follow-up

Confirm with IT Infra & Ops that the message was removed or quarantined, related sender / URL / hash blocks are in place, and any credential reset or host isolation requested in the ticket has been completed.
