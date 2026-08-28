# Indicators of Compromise (IOC) Analysis

## Overview

The following indicators were identified during the simulated Microsoft 365 phishing investigation.

Each indicator was evaluated individually and then correlated with the other evidence before the final malicious verdict was assigned.

## IOC Table

| Type | Indicator | Classification | Reason |
|---|---|---|---|
| Sender Email | `security@micros0ft-support.com` | Malicious | Used a typosquatted Microsoft-lookalike domain to deliver the phishing email. |
| Sender Domain | `micros0ft-support.com` | Malicious | Replaced the letter "o" with the number "0" and impersonated Microsoft. |
| Reply-To Email | `accountverify@outlook-security-help.com` | Suspicious | Used a different, non-Microsoft domain for replies. |
| Reply-To Domain | `outlook-security-help.com` | Suspicious | Microsoft-themed domain not identified as an official Microsoft domain. |
| URL | `hxxps://microsoft-account-security[.]com/login` | Malicious | Directed users to a fake Microsoft 365 credential-login page. |
| URL Domain | `microsoft-account-security.com` | Malicious | Recently registered non-Microsoft domain hosting the credential-harvesting page. |
| Source IP | `203.0.113.77` | Malicious Infrastructure | Correlated with infrastructure used to deliver the confirmed phishing campaign. |

## IOC Correlation

The indicators were not evaluated in isolation.

The investigation established the following relationship:

`203.0.113.77`

↓

`micros0ft-support.com`

↓

**Phishing Email**

↓

`microsoft-account-security.com`

↓

**Fake Microsoft 365 Login Portal**

↓

**Attempted Credential Harvesting**

Multiple independent indicators supported the conclusion that the email was part of a credential-phishing campaign.

## IP Address Assessment

The source IP address was initially treated as **Unknown** because the presence of an IP address in an email header alone does not prove malicious activity.

After additional investigation associated the infrastructure with the confirmed phishing campaign, the IP was reclassified as **Malicious Infrastructure**.

This demonstrates the importance of using evidence correlation rather than assigning a malicious verdict based on a single indicator.

## Final IOC Assessment

The strongest indicators included:

- Microsoft typosquatting
- SPF authentication failure
- DMARC authentication failure
- Suspicious Reply-To domain
- Recently registered phishing domain
- Microsoft brand impersonation
- Fake credential-login portal
- Infrastructure correlated with the phishing campaign

The combined evidence supported a final verdict of **Confirmed Malicious Credential Phishing**.
