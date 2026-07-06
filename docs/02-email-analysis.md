# Email Header Analysis

## Overview

This document reviews the email analysis process performed during the investigation of a suspicious recruiting communication.

The objective was to determine whether available email metadata could help verify sender legitimacy, identify signs of impersonation, and evaluate potential social engineering indicators.

All personal information and sensitive identifiers have been removed.

---

# Investigation Objectives

The analysis focused on answering the following questions:

- Did the email originate from the displayed sender domain?
- Were email authentication controls properly configured?
- Was there evidence of spoofing?
- Did technical validation prove organizational legitimacy?

---

# Header Fields Reviewed

The following email header components were examined:

| Header Field | Purpose |
|---|---|
| From Address | Identifies displayed sender |
| Return-Path | Shows bounce/reply handling domain |
| SPF | Determines whether sending servers are authorized |
| DKIM | Validates message integrity and domain ownership |
| DMARC | Evaluates domain authentication alignment |

---

# Sender Domain Review

## Observation

The sender used a recruiting-related domain separate from the organization's publicly known domain.

Example:

primary-company-domain.com 
vs.
company-careers-domain.com


## Analysis

Separate recruiting domains are not automatically malicious. Some organizations use third-party recruiting systems or dedicated hiring platforms.

However, newly observed or unverified domains require additional validation because attackers commonly register lookalike domains for impersonation.

---

# SPF Analysis

## Result Observed

SPF:PermError

## Meaning

Sender Policy Framework (SPF) is designed to specify which mail servers are authorized to send email for a domain.

A PermError indicates a permanent problem processing the SPF record.

Possible causes include:

- Incorrect DNS configuration
- Invalid SPF syntax
- Misconfigured email infrastructure

## Security Interpretation

An SPF failure or error does not automatically prove malicious activity.

However, properly managed organizations typically maintain valid SPF records, especially for external communication.

---

# DKIM Analysis

## Result Observed

DKIM: Pass

## Meaning

DomainKeys Identified Mail (DKIM) verifies that:

- The message was signed by the sending domain
- The message was not modified after signing

## Security Interpretation

A DKIM pass confirms the sender controlled the signing domain.

Important limitation:

DKIM does not prove the sender is authorized to represent another company or organization.

A malicious actor can register a domain and configure valid DKIM authentication.

---

# Authentication vs Trust

One of the most important findings from this investigation:

Successful email authentication does not automatically equal legitimacy.

Email security checks answer:

"Did this email come from the domain it claims?"

They do not answer:

"Can this domain be trusted?"

Additional verification is required.

---

# Social Engineering Indicators Reviewed

Technical findings were combined with behavioral indicators:

| Indicator | Risk Consideration |
|---|---|
| Unknown recruiting domain | Required verification |
| Limited recruiter presence | Required verification |
| Fast hiring process | Increased concern |
| Equipment reimbursement discussion | Known fraud pattern |

---

# Conclusion

The email analysis did not identify direct evidence of email spoofing.

However, authentication results only verified technical domain control, not the legitimacy of the recruiting process.

Based on the combined technical and behavioral indicators, independent verification through official company channels was determined to be the appropriate next step.

---

# Skills Demonstrated

- Email header analysis
- SPF review
- DKIM interpretation
- Authentication troubleshooting
- Social engineering awareness
- Risk assessment
- Security documentation
