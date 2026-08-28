# Phishing Email Investigation Lab

## Project Overview

This project documents a simulated SOC investigation of a Microsoft 365 credential-phishing campaign targeting employees within a fictional organization.

Acting as a Tier 1 SOC Analyst, I investigated a suspicious email reported by an employee and analyzed sender information, email authentication results, malicious URLs, domains, IP infrastructure, and user activity to determine the scope and impact of the campaign.

The investigation identified a confirmed credential-phishing campaign targeting 37 employees. Eight messages initially reached user inboxes and one employee clicked the malicious link; however, no credentials were submitted and no account or endpoint compromise was identified.

## Investigation Workflow

1. Email triage
2. Email header analysis
3. SPF, DKIM, and DMARC analysis
4. URL and domain investigation
5. IOC identification and enrichment
6. IOC correlation
7. Campaign scope analysis
8. User activity investigation
9. Severity determination
10. Root-cause analysis
11. MITRE ATT&CK mapping
12. Containment and recommendations

## Incident Classification

- **Verdict:** Confirmed Malicious
- **Attack Type:** Microsoft 365 Credential Phishing
- **Severity:** Medium
- **Employees Targeted:** 37
- **Messages Quarantined:** 29
- **Messages Delivered:** 8
- **Users Who Clicked:** 1
- **Credentials Submitted:** 0
- **Confirmed Account Compromise:** 0

## Key Findings

- Sender used the typosquatted domain `micros0ft-support.com`, replacing the letter **o** with a **0**.
- Email authentication returned **SPF fail**, **DKIM none**, and **DMARC fail**.
- The Reply-To address used a separate, suspicious Microsoft-lookalike domain.
- The embedded URL used a recently registered, non-Microsoft domain that impersonated a Microsoft 365 login page.
- IOC enrichment connected the email-delivery infrastructure with the phishing campaign.
- Organization-wide scoping found 37 targeted users, 8 delivered messages, and 1 URL click.
- Investigation found no credential submission, suspicious login, malicious download, or endpoint compromise.

## Campaign Scope

| Finding | Count |
|---|---:|
| Employees Targeted | 37 |
| Messages Automatically Quarantined | 29 |
| Messages Delivered | 8 |
| Users Who Clicked | 1 |
| Credentials Submitted | 0 |
| Confirmed Account Compromises | 0 |

## Root Cause

The initial eight phishing messages were delivered during a detection gap. They arrived at approximately **09:14 AM**, before the phishing domain was known to the URL reputation system. At **09:19 AM**, the domain was added to the malicious URL reputation database. At approximately **09:22 AM**, the following 29 messages were automatically detected and quarantined.

This demonstrated a limitation of relying exclusively on known IOC reputation and highlighted the value of behavioral detection and user reporting.

## MITRE ATT&CK Mapping

| Technique | Name | Status | Evidence |
|---|---|---|---|
| T1566.002 | Spearphishing Link | Observed | Employees received phishing emails containing a link to a fake Microsoft 365 login portal. |
| T1056.003 | Web Portal Capture | Attempted | The fake portal requested Microsoft 365 email addresses and passwords, but no credentials were submitted. |

## Response Actions

- Removed delivered phishing messages from affected inboxes.
- Blocked confirmed malicious sender/domain, URL/domain, and associated infrastructure where appropriate.
- Searched organization-wide for matching IOCs.
- Investigated the employee who clicked the phishing URL.
- Reviewed available authentication and endpoint activity for evidence of compromise.
- Documented campaign IOCs for future detection.

## Recommendations

- Correlate multiple suspicious indicators rather than relying only on known-domain reputation.
- Increase scrutiny of newly registered domains used in credential-login links.
- Incorporate SPF/DMARC failures into email risk scoring.
- Detect suspicious sender and Reply-To domain mismatches.
- Use brand-impersonation and behavioral/ML-based email detection.
- Quarantine uncertain high-risk messages for SOC analyst review.
- Continue phishing-awareness training and encourage user reporting.
- Perform organization-wide IOC searches after confirmed phishing detections.

## Repository Structure

```text
Phishing-Email-Investigation-Lab/
├── README.md
├── evidence/
│   ├── suspicious-email.md
│   ├── email-headers.txt
│   └── ioc-table.md
├── analysis/
│   ├── header-analysis.md
│   ├── url-domain-analysis.md
│   ├── incident-timeline.md
│   └── mitre-attack-mapping.md
└── reports/
    └── phishing-incident-report.md
```

## Skills Demonstrated

Phishing triage, email header analysis, SPF/DKIM/DMARC analysis, URL/domain investigation, IOC enrichment and correlation, threat hunting, incident scoping, root-cause analysis, severity determination, MITRE ATT&CK mapping, containment, and SOC incident documentation.

> **Note:** This is a simulated defensive cybersecurity lab. Domains, IP addresses, users, and organizational details are fictional or reserved for documentation/training purposes.
