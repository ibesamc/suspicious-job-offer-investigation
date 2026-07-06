# Investigation Timeline

## Overview

This document outlines the timeline of a suspicious employment communication investigation. The purpose of this timeline is to document the sequence of events, observations, decisions, and security practices used while evaluating the legitimacy of a recruiting interaction.

This investigation was performed as a cybersecurity learning exercise focused on email analysis, social engineering awareness, safe document handling, and verification procedures.

---

# Timeline of Events

## Phase 1 — Initial Contact

### Event

Received an unexpected email regarding a remote IT Support Specialist position during an active job search.

The communication appeared plausible because multiple applications had recently been submitted across various job platforms.

### Initial Observations

The message contained:
- Professional formatting
- A named recruiter
- Company branding
- A technical assessment document
- Employment opportunity details

No immediate action was taken to provide sensitive personal information.

---

## Phase 2 — Initial Legitimacy Review

### Event

Performed initial research into the recruiter, company, and communication method.

### Observations

Items reviewed:

- Recruiter identity
- Company web presence
- Email domain
- Public search results

### Findings

Several inconsistencies required additional verification:

- Limited public information associated with the recruiter identity
- Recruiting email domain differed from the company's primary public domain
- Search results provided limited confirmation of the recruiting process

These findings did not confirm malicious activity but indicated further validation was necessary.

---

## Phase 3 — Email Header Analysis

### Event

Reviewed email headers to evaluate sender authenticity and email authentication results.

### Items Examined

- From address
- Return path
- SPF authentication
- DKIM authentication
- Domain alignment indicators

### Findings

Email authentication showed that the sender controlled the sending domain.

However, analysis determined that:

- Email authentication verifies control of a domain
- Email authentication does not verify that the sender is authorized to represent a specific organization

Additional verification was required.

---

## Phase 4 — Document Handling

### Event

A Microsoft Word document was received as part of the screening process.

### Security Precautions Taken

Instead of downloading and opening the document locally:

1. The file was uploaded directly to a cloud document environment.
2. The document was reviewed without executing local Microsoft Office components.
3. No macros or active content were enabled.
4. The completed document was exported separately.

### Purpose

The goal was to reduce risk while reviewing the contents of an unknown attachment.

---

## Phase 5 — Document Review

### Event

The assessment document was reviewed for suspicious indicators.

### Items Reviewed

- Requested personal information
- Document content
- Position relevance
- Consistency of questions

### Findings

The document requested basic applicant information and technical responses.

No requests were identified for:

- Social Security information
- Banking details
- Identification documents
- Account credentials

Additional inconsistencies were noted between the advertised position and some technical questions.

---

## Phase 6 — Social Engineering Risk Assessment

### Event

The overall recruiting process was evaluated for common employment fraud indicators.

### Indicators Reviewed

- Hiring timeline
- Interview process
- Compensation details
- Equipment purchasing process
- Information requested from applicant

### Findings

Multiple indicators suggested additional caution was appropriate before proceeding.

The decision was made to avoid providing additional personal information until the opportunity could be independently verified.

---

## Phase 7 — Independent Verification

### Event

Prepared communication to contact the organization directly using independently obtained contact information.

### Purpose

To verify:

- Recruiter authorization
- Recruiting domain ownership
- Job posting legitimacy

This followed the security principle of verifying through trusted channels rather than relying solely on provided contact information.

---

# Conclusion

This investigation demonstrated the importance of approaching unexpected opportunities with a security-focused mindset.

Key lessons:

- Legitimate-looking communication still requires verification
- Email authentication does not automatically establish trust
- Unknown attachments should be handled carefully
- Sensitive information should only be provided after verification
- Documentation improves investigation quality

The investigation provided practical experience with cybersecurity concepts including email analysis, OSINT, risk assessment, and social engineering awareness.
