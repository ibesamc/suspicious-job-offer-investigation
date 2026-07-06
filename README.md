# suspicious-job-offer-investigation
Cybersecurity case study documenting analysis of a suspcious job offer using email header review, authentication checks, safe document handling, OSINT techniques and risk assessment practices.

## Overview

This repository documents a real-world cybersecurity investigation involving a suspicious employment offer. The purpose of this project was to practice security analysis techniques including email header review, sender verification, document handling, open-source intelligence (OSINT), and risk assessment.

This investigation was conducted as a cybersecurity learning exercise. The goal was not attribution, but to evaluate available evidence, identify indicators of concern, and determine appropriate security precautions.

---

## Objectives

- Analyze email authenticity using header information
- Review email authentication mechanisms (SPF, DKIM, DMARC)
- Investigate sender legitimacy through OSINT methods
- Safely handle and evaluate a received document
- Identify potential social engineering indicators
- Document findings using an incident response approach

---

## Scenario Summary

An unsolicited employment offer was received after submitting multiple job applications. While the opportunity initially appeared plausible, several factors prompted further investigation:

- Unrecognized recruiting domain
- Limited public information about the recruiter
- Accelerated hiring process
- Request for additional personal information
- Discussion of company-provided equipment funding

Rather than interacting further without verification, I conducted an investigation using basic cybersecurity analysis techniques.

---

## Investigation Process

### 1. Email Header Analysis

Reviewed email metadata to determine:

- Sender domain information
- Authentication status
- Mail routing details
- SPF/DKIM results

Key lesson:

Email authentication can verify that a sender controls a domain, but it does not prove that the sender represents a legitimate organization.

---

### 2. Domain & Identity Verification (OSINT)

Performed open-source research to evaluate:

- Domain legitimacy
- Company association
- Recruiter presence
- Publicly available business information

Findings were compared against common impersonation and recruiting scam techniques.

---

### 3. Document Handling & Review

A Microsoft Word assessment document was received as part of the hiring process.

Safety precautions:

- Avoided opening the document locally
- Used a cloud-based document viewer
- Avoided enabling macros or active content
- Reviewed document content separately

Analysis included:

- Reviewing requested information
- Checking for unusual requirements
- Identifying inconsistencies in the document

---

## Indicators Reviewed

Potential concerns identified:

| Indicator | Security Concern |
|----------|----------------|
| Unknown recruiting domain | Possible impersonation |
| No live interview process | Social engineering indicator |
| Generic hiring workflow | Possible mass-targeting |
| Equipment reimbursement discussion | Common fraud technique |
| Limited recruiter footprint | Verification concern |

---

## Skills Demonstrated

- Email security analysis
- Social engineering awareness
- OSINT investigation
- Threat identification
- Risk assessment
- Documentation practices
- Security-minded decision making

---

## Tools & Concepts Used

- Email header analysis
- SPF/DKIM/DMARC validation
- WHOIS/domain research concepts
- Safe document handling procedures
- Indicators of compromise (IOC) methodology
- Incident documentation practices

---

## Conclusion

This investigation reinforced the importance of verifying unexpected communications, especially when employment opportunities involve sensitive personal information.

Through structured analysis, I was able to evaluate risk, protect personal information, and practice cybersecurity investigation techniques in a real-world scenario.

---

## Disclaimer

This project is for cybersecurity education and professional development purposes only. All personal information has been removed, and this report does not claim malicious intent or attribution toward any individual or organization.
