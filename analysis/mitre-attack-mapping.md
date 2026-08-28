# MITRE ATT&CK Mapping

## Overview

The phishing campaign was mapped to the MITRE ATT&CK framework based on attacker behaviors supported by evidence from the investigation.

## ATT&CK Techniques

| Technique ID | Technique | Status | Evidence |
|---|---|---|---|
| T1566.002 | Spearphishing Link | Observed | Employees received phishing emails containing a malicious link to a fake Microsoft 365 login portal. |
| T1056.003 | Web Portal Capture | Attempted | The fake Microsoft 365 login page was designed to capture employee email addresses and passwords. |

## T1566.002 — Spearphishing Link

The threat actor sent phishing emails containing a link that directed employees to a fake Microsoft 365 login page.

This technique was classified as **Observed** because the investigation confirmed that:

- The phishing campaign was sent to 37 employees.
- Eight messages reached employee inboxes.
- The email contained the malicious credential-phishing URL.
- One employee clicked the link.

## T1056.003 — Web Portal Capture

The phishing URL directed victims to a fake Microsoft 365 login portal requesting:

- Email address
- Password

The purpose of the portal was to capture credentials entered by victims.

This technique was classified as **Attempted** rather than successfully completed because the investigation found that no employees submitted credentials.

## Analyst Assessment

The ATT&CK mapping distinguishes between attacker behavior that was actually observed and behavior that was attempted but unsuccessful.

**Observed:**

`T1566.002 — Spearphishing Link`

**Attempted:**

`T1056.003 — Web Portal Capture`

The investigation did not identify evidence of successful credential theft, unauthorized account access, persistence, lateral movement, or endpoint compromise.

Additional ATT&CK techniques were therefore not assigned without supporting evidence.
