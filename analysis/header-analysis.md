# Email Header Analysis

## Overview

The suspicious email headers were analyzed to determine whether the message was legitimately associated with Microsoft and to identify additional indicators of phishing activity.

## Header Evidence

Return-Path: security@micros0ft-support.com

Received from:
mail.micros0ft-support.com
203.0.113.77

From:
Microsoft Account Team
security@micros0ft-support.com

Reply-To:
accountverify@outlook-security-help.com

Authentication Results:
- SPF: Fail
- DKIM: None
- DMARC: Fail

## SPF Analysis

SPF returned a **Fail** result.

This indicates that the sending infrastructure was not authorized by the domain's SPF policy to send the message.

This increased suspicion that the message was not coming from legitimate or expected mail infrastructure.

## DKIM Analysis

DKIM returned **None**.

This means that the analyzed message did not contain a DKIM signature that could be used to verify the integrity and authenticity of the message.

A DKIM result of "None" does not necessarily mean that the domain has no DKIM keys configured. It means that this specific message did not contain a DKIM signature.

## DMARC Analysis

DMARC returned a **Fail** result.

DMARC evaluates SPF and/or DKIM authentication while also checking domain alignment.

The message did not achieve a properly aligned SPF or DKIM result, causing DMARC authentication to fail.

## Sender Analysis

The sender used:

security@micros0ft-support.com

The domain uses the number **0** in place of the letter **o** in "Microsoft."

This is consistent with **typosquatting**, where an attacker registers a domain designed to visually resemble a legitimate organization's domain.

The domain was not an official Microsoft domain.

## Reply-To Analysis

The Reply-To address was:

accountverify@outlook-security-help.com

This domain differed from the sender domain and was also not an official Microsoft domain.

A different Reply-To domain is not automatically malicious because legitimate organizations may use separate systems for replies.

However, when correlated with the typosquatted sender, authentication failures, malicious URL, and Microsoft impersonation, the mismatch represented another suspicious indicator.

## Analyst Assessment

The email header analysis strongly supported the phishing classification because multiple independent indicators were present:

- Typosquatted sender domain
- SPF authentication failure
- No DKIM signature
- DMARC authentication failure
- Sender and Reply-To domain mismatch
- Microsoft brand impersonation

These findings were correlated with URL, domain, and campaign analysis before the email was classified as confirmed malicious.
