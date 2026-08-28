# Phishing Incident Report

## Incident Summary

A simulated Microsoft 365 credential-phishing campaign targeted 37 employees within the fictional Northstar Financial environment.

The campaign impersonated Microsoft and attempted to direct employees to a fake Microsoft 365 login portal designed to capture email addresses and passwords.

Eight phishing messages initially reached employee inboxes before the malicious URL was added to the organization's reputation-based detection system. After the indicator was identified, the remaining 29 messages were automatically detected and quarantined.

One employee clicked the malicious URL. Investigation found no evidence that credentials were submitted, MFA prompts were approved, malicious files were downloaded, or the employee's account or endpoint was compromised.

---

## Incident Classification

| Attribute | Assessment |
|---|---|
| Incident Type | Credential Phishing |
| Verdict | Confirmed Malicious |
| Severity | Medium |
| Employees Targeted | 37 |
| Messages Delivered | 8 |
| Messages Quarantined | 29 |
| Users Who Clicked | 1 |
| Credentials Submitted | 0 |
| Account Compromises | 0 |
| Endpoint Compromises | 0 |

## Initial Detection

The investigation began after an Accounting employee reported an email claiming to be from the Microsoft Account Team.

Initial triage identified several suspicious indicators:

- Typosquatted Microsoft sender domain
- Urgent account-disablement language
- Microsoft-lookalike URL
- Non-Microsoft sender infrastructure
- Suspicious Reply-To domain

These indicators justified further investigation but were correlated with additional evidence before the final malicious verdict was assigned.

## Email Authentication Analysis

Email header analysis identified:

- **SPF:** Fail
- **DKIM:** None
- **DMARC:** Fail

The SPF failure indicated that the sending infrastructure was not authorized according to the sender domain's SPF policy.

No DKIM signature was present on the analyzed message.

DMARC failed because the message did not achieve a properly aligned SPF or DKIM authentication result.

The Reply-To address also used a different non-Microsoft domain:

`accountverify@outlook-security-help.com`

While a different Reply-To domain alone is not proof of malicious activity, it increased suspicion when correlated with the other indicators.

## URL and Domain Investigation

The phishing email contained the following defanged URL:

`hxxps://microsoft-account-security[.]com/login`

Investigation determined that:

- The domain was approximately three days old.
- The domain was not owned by Microsoft.
- The page impersonated Microsoft 365.
- The page requested an email address and password.
- The infrastructure was associated with the phishing campaign.

The URL was therefore classified as a malicious credential-harvesting page.

## Campaign Scope

An organization-wide search using the identified indicators determined that 37 employees were targeted.

Of those messages:

- 29 were automatically quarantined.
- 8 initially reached employee inboxes.
- 1 employee clicked the malicious URL.
- 0 employees submitted credentials.
- 0 confirmed account compromises occurred.

## User Investigation

The employee who clicked the phishing URL was investigated to determine whether the interaction resulted in compromise.

The investigation reviewed:

- Credential submission
- Authentication activity
- MFA activity
- File downloads
- Browser activity
- Endpoint activity

No evidence of credential theft, unauthorized authentication, malicious downloads, or endpoint compromise was identified.

## Root Cause and Detection Gap

The investigation determined that the first eight messages were delivered before the malicious URL had been added to the reputation-based detection system.

The observed sequence was:

**09:14 AM** — Initial eight phishing messages delivered

**09:19 AM** — Malicious URL reputation updated

**09:22 AM** — Remaining 29 phishing messages automatically quarantined

The incident therefore demonstrated a temporary detection gap associated with previously unknown malicious infrastructure rather than evidence that the first eight employees had weaker security controls.

## MITRE ATT&CK Mapping

| Technique | Name | Assessment |
|---|---|---|
| T1566.002 | Spearphishing Link | Observed |
| T1056.003 | Web Portal Capture | Attempted |

T1566.002 was observed because employees received phishing emails containing a malicious link.

T1056.003 was classified as attempted because the fake login portal was designed to capture credentials, but no employees submitted credentials.

## Containment and Response

The following response actions were performed or recommended:

- Removed delivered phishing messages from employee inboxes.
- Quarantined additional campaign messages.
- Blocked confirmed malicious sender infrastructure.
- Blocked the phishing domain and URL.
- Added identified IOCs to applicable security controls.
- Investigated the employee who clicked the malicious link.
- Reviewed authentication activity for unauthorized access.
- Confirmed that no account or endpoint compromise was identified.
- Documented campaign indicators for future detection and threat hunting.

## Security Recommendations

Future detection could be improved by combining reputation-based controls with additional behavioral indicators, including:

- Newly registered domains
- Brand impersonation
- SPF and DMARC failures
- Suspicious sender and Reply-To relationships
- Credential-login URLs
- Social-engineering language
- Organization-wide IOC correlation

High-risk messages containing multiple suspicious indicators should be considered for quarantine or SOC analyst review even when the URL or domain has not yet developed a known malicious reputation.

## Final Assessment

The investigation confirmed a Microsoft 365 credential-phishing campaign targeting 37 employees.

Although eight messages initially reached employee inboxes and one employee clicked the phishing URL, no credentials were submitted and no account or endpoint compromise was identified.

The incident was therefore classified as:

**Confirmed Malicious — Credential Phishing — Medium Severity**

The investigation demonstrated the complete SOC workflow of identifying suspicious activity, analyzing evidence, enriching and correlating IOCs, determining campaign scope, assessing user impact, containing malicious infrastructure, and documenting findings.
