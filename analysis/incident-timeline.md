# Incident Timeline

## Overview

The following timeline documents the major events identified during the simulated phishing investigation.

| Time / Stage | Event |
|---|---|
| 09:14 AM | First batch of 8 phishing emails was delivered to employee inboxes. |
| 09:19 AM | `microsoft-account-security.com` was added to the malicious URL reputation database. |
| 09:22 AM | The next 29 phishing messages were automatically detected and quarantined. |
| Investigation | An Accounting employee reported the suspicious Microsoft 365 email. |
| Investigation | Initial triage identified a typosquatted sender domain, urgency language, and a suspicious Microsoft-lookalike URL. |
| Investigation | Header analysis identified SPF failure, no DKIM signature, DMARC failure, and a suspicious Reply-To domain. |
| Investigation | URL and domain analysis identified a recently registered, non-Microsoft domain hosting a fake Microsoft 365 credential portal. |
| Investigation | IOC enrichment and correlation connected the identified infrastructure with the phishing campaign. |
| Investigation | Organization-wide searches identified 37 targeted employees, 8 delivered messages, and 1 user who clicked the URL. |
| User Investigation | The employee who clicked the URL was investigated for credential submission, downloads, MFA approval, suspicious authentication, and malicious endpoint activity. |
| User Investigation | No credential submission, malware activity, or account compromise was identified. |
| Containment | Delivered phishing messages were removed and confirmed malicious indicators were blocked. |
| Closure | The incident was classified as confirmed credential phishing with Medium severity. |

## Campaign Scope

| Finding | Count |
|---|---:|
| Employees Targeted | 37 |
| Messages Quarantined | 29 |
| Messages Delivered | 8 |
| Users Who Clicked | 1 |
| Credentials Submitted | 0 |
| Confirmed Account Compromises | 0 |

## Detection Gap

The first eight messages were delivered at approximately **09:14 AM**, before the phishing domain was known to the URL reputation system.

At **09:19 AM**, the malicious domain was added to the reputation database.

When the campaign continued at approximately **09:22 AM**, the following 29 messages were automatically detected and quarantined.

This sequence demonstrated a temporary detection gap:

**New malicious infrastructure → Initial delivery → Threat identified → Reputation updated → Subsequent messages blocked**

## Timeline Accuracy

Exact timestamps were not available for every investigative action in this simulated case.

Events without verified timestamps are therefore documented by investigation stage rather than assigning fabricated times.
