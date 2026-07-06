# Investigation Resources

## Purpose

This directory documents tools, commands, and references used during this cybersecurity investigation.

The goal is to track the investigation process and create repeatable procedures for future analysis.

---

## Tools Used

### Email Analysis

Tools and concepts:

- Email header review
- SPF validation
- DKIM validation
- DMARC review
- Sender verification

---

### OSINT Research

Research areas:

- Domain information
- Public company records
- Recruiter verification
- Web presence analysis

---

### Document Analysis

Static analysis concepts:

- File metadata review
- Macro inspection
- Embedded content review
- Link extraction

Potential tools:

- exiftool
- oletools
- strings
- VirusTotal

---

## Investigation Commands

Example commands:

```bash
exiftool filename.docx

olevba filename.docx

strings filename.docx
