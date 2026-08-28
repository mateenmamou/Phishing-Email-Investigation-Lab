# URL and Domain Analysis

## Suspicious URL

The phishing email contained the following defanged URL:

`hxxps://microsoft-account-security[.]com/login`

Defanging prevents accidental navigation to a potentially malicious website. The original URL used HTTPS, but HTTPS alone does not establish that a website is legitimate.

## Domain Investigation

The domain associated with the phishing URL was:

`microsoft-account-security.com`

Investigation produced the following findings:

| Attribute | Finding |
|---|---|
| Domain Age | 3 days |
| Microsoft Owned | No |
| Reputation | Suspicious |
| Page Type | Credential Login |
| Impersonated Brand | Microsoft 365 |

## Analysis

The domain name was designed to appear related to Microsoft account security but was not owned by Microsoft.

The domain had also been registered only three days before the investigation. A newly registered domain is not automatically malicious, but its age increased suspicion when combined with Microsoft impersonation and the credential-login page.

The website requested:

- Email address
- Password

The combination of a recently registered non-Microsoft domain, Microsoft 365 branding, and a credential-entry form strongly indicated that the page was designed to harvest user credentials.

## Classification

**URL Verdict:** Malicious

**Attack Purpose:** Credential Harvesting

The phishing URL was therefore treated as a malicious indicator and included in the organization-wide investigation of the campaign.
