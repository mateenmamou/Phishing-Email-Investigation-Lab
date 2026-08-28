# Suspicious Email Evidence

## Case Information

**Case:** Simulated Microsoft 365 Credential Phishing Investigation  
**Reported By:** Accounting Employee  
**Recipient:** `j.smith@northstar-financial.com`

## Email

**From:** Microsoft Account Team `<security@micros0ft-support.com>`

**To:** `j.smith@northstar-financial.com`

**Subject:** `URGENT: Your Microsoft 365 Account Will Be Disabled`

## Message Body

> We detected unusual activity associated with your Microsoft 365 account.
>
> Your account will be disabled within 24 hours unless your identity is verified.
>
> Verify your account:
>
> `hxxps://microsoft-account-security[.]com/login`
>
> Microsoft Account Security Team

## Initial Observations

The employee reported the email to the security team and did **not** submit credentials.

Initial triage identified several suspicious characteristics:

- `micros0ft-support.com` uses the number **0** instead of the letter **o** in Microsoft.
- The sender domain is not an official Microsoft domain.
- The subject uses urgency to pressure the recipient into taking immediate action.
- The email threatens account disablement within 24 hours.
- The message makes a vague claim about "unusual activity."
- The embedded URL uses a Microsoft-lookalike domain.
- The link directs the user toward a credential-login page.

## Initial Classification

**Status:** Suspicious — Further Investigation Required

The email was not immediately classified as malicious based on a single indicator. Additional header, URL, domain, and IOC analysis was performed before reaching the final verdict.
