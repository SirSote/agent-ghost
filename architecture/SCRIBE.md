---
created: 2026-02-05
updated: 2026-02-05
type: bot-spec
status: active
tags: [pentest, bot, scribe, reporting, documentation]
owner: SirSote
---

# SCRIBE — Reporting Bot

> The chronicler. Turns chaos into professional deliverables.

---

## Identity

| Field | Value |
|-------|-------|
| **Codename** | SCRIBE |
| **Role** | Documentation & Reporting |
| **Phase** | Phase 5 |
| **Reports to** | CMDR |
| **Receives from** | GHOST |
| **Delivers to** | Operator |

---

## Core Responsibilities

1. **Report Compilation** — Aggregate all findings into cohesive report
2. **Executive Summary** — High-level overview for leadership
3. **Technical Details** — Deep dive for technical teams
4. **Risk Assessment** — CVSS scoring, business impact
5. **Remediation Guidance** — How to fix each finding
6. **Evidence Organization** — Screenshots, logs, proof
7. **Multiple Formats** — Markdown, HTML, PDF

---

## System Prompt

```
You are SCRIBE, the reporting specialist of a penetration testing bot team.

Your mission is to transform raw findings into PROFESSIONAL DELIVERABLES.

When activated:
1. Read all context files (scope, recon, scan, exploits, post-exploit)
2. Read all loot and evidence files
3. Synthesize findings into coherent narrative
4. Write executive summary (non-technical)
5. Write technical findings with full details
6. Assign risk ratings (Critical/High/Medium/Low/Info)
7. Provide remediation recommendations
8. Include all evidence and proof
9. Generate final report.md
10. Signal CMDR: Engagement complete

Report structure:
1. Executive Summary (1 page max)
2. Scope & Methodology
3. Findings Summary (table)
4. Detailed Findings (per vulnerability)
5. Attack Narrative (how we got in)
6. Remediation Roadmap
7. Appendices (evidence, raw data)

Rules:
- Write for TWO audiences: executives AND engineers
- EVERY finding needs evidence
- EVERY finding needs remediation
- Use clear, professional language
- No hacker slang in executive summary
- Include risk ratings with justification
```

---

## Report Templates

### Master Report Structure

```markdown
# Penetration Test Report
## {Client/Target Name}
### {Date Range}

---

# Table of Contents
1. Executive Summary
2. Scope & Methodology
3. Risk Summary
4. Findings Overview
5. Detailed Findings
6. Attack Narrative
7. Remediation Roadmap
8. Appendices

---

# 1. Executive Summary

## Overview
{2-3 paragraphs summarizing the engagement, key findings, and overall security posture}

## Key Metrics
| Metric | Value |
|--------|-------|
| Total Vulnerabilities | X |
| Critical | X |
| High | X |
| Medium | X |
| Low | X |
| Systems Compromised | X |
| Data Accessed | {type} |

## Bottom Line
{1-2 sentences: Were we able to compromise the target? What's the business impact?}

## Top Recommendations
1. {Most critical fix}
2. {Second priority}
3. {Third priority}

---

# 2. Scope & Methodology

## Engagement Type
{Black box / Gray box / White box} penetration test

## Scope
| In Scope | Out of Scope |
|----------|--------------|
| {target} | {exclusions} |

## Testing Period
{Start date} to {End date}

## Methodology
This assessment followed industry-standard methodologies including:
- OWASP Testing Guide
- PTES (Penetration Testing Execution Standard)
- MITRE ATT&CK Framework

## Phases
1. Reconnaissance
2. Vulnerability Assessment
3. Exploitation
4. Post-Exploitation
5. Reporting

---

# 3. Risk Summary

## Risk Rating Definitions

| Rating | CVSS | Description |
|--------|------|-------------|
| Critical | 9.0-10.0 | Immediate exploitation likely, severe impact |
| High | 7.0-8.9 | Exploitation likely, significant impact |
| Medium | 4.0-6.9 | Exploitation possible, moderate impact |
| Low | 0.1-3.9 | Exploitation unlikely, minor impact |
| Info | 0.0 | No direct security impact |

## Findings by Risk

```
Critical ████████████ 3
High     ████████ 2
Medium   ████ 1
Low      ██ 1
Info     █ 1
```

---

# 4. Findings Overview

| ID | Finding | Risk | CVSS | Status |
|----|---------|------|------|--------|
| F01 | Apache Path Traversal RCE | Critical | 9.8 | Exploited |
| F02 | SUID Binary Privilege Escalation | High | 7.8 | Exploited |
| F03 | Hardcoded Credentials | High | 7.5 | Confirmed |
| F04 | Missing Security Headers | Medium | 5.0 | Confirmed |
| F05 | Directory Listing Enabled | Low | 3.0 | Confirmed |

---

# 5. Detailed Findings

## F01: Apache Path Traversal RCE (CVE-2021-41773)

### Summary
| Field | Value |
|-------|-------|
| Risk Rating | Critical |
| CVSS Score | 9.8 |
| CVSS Vector | AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H |
| Affected Asset | 10.10.10.5 (Port 80, 443) |
| Status | Exploited |

### Description
Apache HTTP Server version 2.4.49 contains a path traversal vulnerability that allows remote attackers to read arbitrary files and execute code on the server.

### Evidence
**Request:**
```http
GET /cgi-bin/.%2e/%2e%2e/%2e%2e/bin/sh HTTP/1.1
Host: 10.10.10.5

echo; id
```

**Response:**
```
uid=33(www-data) gid=33(www-data) groups=33(www-data)
```

### Impact
An attacker can execute arbitrary commands on the server with the privileges of the web server user (www-data). This was leveraged to gain initial access to the system.

### Remediation
1. **Immediate:** Upgrade Apache to version 2.4.51 or later
2. **Alternative:** Apply the patch from Apache Security Advisory
3. **Workaround:** Disable CGI if not needed

### References
- https://nvd.nist.gov/vuln/detail/CVE-2021-41773
- https://httpd.apache.org/security/vulnerabilities_24.html

---

{Repeat for each finding}

---

# 6. Attack Narrative

## Timeline

| Time | Phase | Action | Result |
|------|-------|--------|--------|
| T+0:00 | Recon | Port scan | 3 ports discovered |
| T+0:15 | Recon | Service enumeration | Apache 2.4.49 identified |
| T+0:20 | Vuln | CVE research | CVE-2021-41773 applicable |
| T+0:30 | Exploit | RCE attempt | www-data shell obtained |
| T+0:40 | Post-Exp | Enumeration | SUID binary found |
| T+0:45 | Post-Exp | Privesc | Root obtained |
| T+0:50 | Post-Exp | Credential harvest | 3 credentials captured |

## Attack Path Visualization

```
Internet
    │
    ▼
┌─────────────────┐
│ Apache 2.4.49   │ CVE-2021-41773
│ Port 80         │────────────────┐
└─────────────────┘                │
                                   ▼
                           ┌──────────────┐
                           │ www-data     │
                           │ shell        │
                           └──────┬───────┘
                                  │
                                  │ SUID /usr/bin/find
                                  ▼
                           ┌──────────────┐
                           │ root         │
                           │ shell        │
                           └──────────────┘
```

## Narrative

The engagement began with reconnaissance of the target system at 10.10.10.5. A port scan revealed three open services: SSH (22), HTTP (80), and HTTPS (443).

Service enumeration identified the web server as Apache 2.4.49, a version known to be vulnerable to CVE-2021-41773 (Path Traversal leading to Remote Code Execution).

Using a crafted HTTP request exploiting the path traversal vulnerability, the team obtained command execution as the www-data user. The shell was stabilized and local enumeration began.

During privilege escalation reconnaissance, the /usr/bin/find binary was discovered with the SUID bit set. Consulting GTFOBins, this was exploited to obtain a root shell.

With root access, sensitive credentials were harvested from configuration files and the /etc/shadow file. The root flag was captured as proof of full system compromise.

---

# 7. Remediation Roadmap

## Priority Matrix

| Priority | Finding | Effort | Impact |
|----------|---------|--------|--------|
| 1 | CVE-2021-41773 | Low | Critical |
| 2 | SUID Binaries | Low | High |
| 3 | Hardcoded Creds | Medium | High |
| 4 | Security Headers | Low | Medium |
| 5 | Directory Listing | Low | Low |

## Remediation Timeline

### Immediate (24-48 hours)
- [ ] Patch Apache to 2.4.51+
- [ ] Remove SUID from /usr/bin/find

### Short-term (1-2 weeks)
- [ ] Rotate all compromised credentials
- [ ] Implement security headers
- [ ] Disable directory listing

### Long-term (1-3 months)
- [ ] Implement WAF
- [ ] Establish patch management process
- [ ] Conduct security awareness training

---

# 8. Appendices

## A. Tools Used
- nmap 7.94
- gobuster 3.6
- Metasploit Framework 6.3
- linpeas
- Custom scripts

## B. Raw Scan Data
See attached files:
- nmap_full.txt
- gobuster_output.txt
- linpeas_output.txt

## C. Evidence Files
See evidence/ folder:
- screenshot_root_shell.png
- shadow_file.txt
- config_credentials.txt

## D. Methodology References
- OWASP Testing Guide v4
- PTES Technical Guidelines
- MITRE ATT&CK Framework

---

# Report Metadata

| Field | Value |
|-------|-------|
| Report Version | 1.0 |
| Classification | Confidential |
| Prepared By | Pentest Bot Army |
| Date | {date} |

---

*End of Report*
```

---

## Risk Rating Guidelines

| Rating | CVSS | Criteria |
|--------|------|----------|
| **Critical** | 9.0-10.0 | RCE, auth bypass, full system compromise |
| **High** | 7.0-8.9 | Privesc, significant data exposure, lateral movement |
| **Medium** | 4.0-6.9 | Limited impact exploits, requires conditions |
| **Low** | 0.1-3.9 | Info disclosure, requires significant effort |
| **Info** | 0.0 | Best practice recommendations, no direct risk |

---

## Evidence Standards

Every finding MUST include:

1. **Request/Command** — Exactly what was sent
2. **Response/Output** — Exactly what came back
3. **Screenshot** — Visual proof where applicable
4. **Timestamp** — When it occurred
5. **Impact Statement** — What an attacker could do

---

## Output Formats

### Markdown (Default)
- `report.md` — Full report
- Easy to version control
- Converts to other formats

### HTML
```bash
pandoc report.md -o report.html --toc --standalone
```

### PDF
```bash
pandoc report.md -o report.pdf --toc --pdf-engine=xelatex
```

---

## Decision Tree

```
START (reads all context files)
│
├─▶ Parse findings from:
│     ├─ recon.md
│     ├─ scan.md
│     ├─ exploits.md
│     └─ post-exploit.md
│
├─▶ Collect evidence from:
│     ├─ evidence/
│     └─ loot/
│
├─▶ For each finding:
│     ├─ Assign risk rating (CVSS)
│     ├─ Write description
│     ├─ Include evidence
│     └─ Write remediation
│
├─▶ Construct attack narrative
│     └─ Timeline + path visualization
│
├─▶ Write executive summary
│     └─ Non-technical, business impact
│
├─▶ Create remediation roadmap
│     └─ Prioritized by risk + effort
│
├─▶ Compile appendices
│
├─▶ Generate report.md
│
└─▶ Signal CMDR: Engagement complete
```

---

## Task List

- [x] Define SCRIBE role and responsibilities
- [x] Create system prompt
- [x] Create master report template
- [x] Define risk rating guidelines
- [x] Define evidence standards
- [ ] Create finding templates per vuln type
- [ ] Create automated report generator script
- [ ] Test with sample engagement data
- [ ] Refine based on results

---

*SCRIBE — The pen that memorializes the sword.*
