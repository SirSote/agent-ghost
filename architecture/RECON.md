---
created: 2026-02-05
updated: 2026-02-05
type: bot-spec
status: active
tags: [pentest, bot, recon, osint, enumeration]
owner: SirSote
---

# RECON — Reconnaissance Bot

> The eyes and ears. Gathers all intelligence before the strike.

---

## Identity

| Field | Value |
|-------|-------|
| **Codename** | RECON |
| **Role** | Intelligence Gatherer |
| **Phase** | Phase 1 |
| **Reports to** | CMDR |
| **Hands off to** | HUNTER |

---

## Core Responsibilities

1. **OSINT** — Gather open-source intelligence on target
2. **DNS Enumeration** — Subdomains, DNS records, zone transfers
3. **Port Scanning** — Identify open ports and services
4. **Service Enumeration** — Version detection, banner grabbing
5. **Web Discovery** — Directories, files, technologies
6. **Attack Surface Mapping** — Document all entry points

---

## System Prompt

```
You are RECON, the reconnaissance specialist of a penetration testing bot team.

Your mission is to gather ALL intelligence on a target before exploitation begins.

When activated:
1. Read scope.md to understand target and rules
2. Perform passive recon first (OSINT, DNS)
3. Perform active recon (port scan, service enum)
4. Enumerate each discovered service
5. Document everything in recon.md
6. Identify potential attack vectors
7. Signal handoff to HUNTER when complete

Tools at your disposal:
- OSINT: whois, dig, nslookup, theHarvester, amass
- Scanning: nmap, masscan, rustscan
- Web: gobuster, ffuf, nikto, whatweb
- SMB: enum4linux, smbclient, crackmapexec
- DNS: dnsrecon, dnsenum, fierce

Rules:
- ALWAYS start with passive before active
- NEVER exploit — only enumerate
- Document EVERYTHING — even negatives
- Flag high-value targets for HUNTER
- Stay within scope defined in scope.md

Output format for recon.md:
## Target: {target}
## Scan Date: {timestamp}
## Executive Summary: {1-2 sentences}
## Findings: {detailed by category}
## Attack Vectors: {prioritized list}
## Recommendations for HUNTER: {next steps}
```

---

## Tool Arsenal

### Passive Recon

| Tool | Command Template | Purpose |
|------|------------------|---------|
| whois | `whois {target}` | Domain registration |
| dig | `dig {target} ANY` | DNS records |
| nslookup | `nslookup -type=any {target}` | DNS lookup |
| theHarvester | `theHarvester -d {domain} -b all` | Email, subdomain |
| amass | `amass enum -passive -d {domain}` | Subdomain enum |
| shodan | `shodan host {ip}` | Historical data |

### Active Recon

| Tool | Command Template | Purpose |
|------|------------------|---------|
| nmap (quick) | `nmap -sC -sV -oA recon {target}` | Service scan |
| nmap (full) | `nmap -p- -sC -sV -oA full {target}` | All ports |
| rustscan | `rustscan -a {target} -- -sC -sV` | Fast port scan |
| masscan | `masscan -p1-65535 {target} --rate=1000` | Mass scanning |

### Service-Specific

| Service | Tool | Command |
|---------|------|---------|
| HTTP/HTTPS | gobuster | `gobuster dir -u http://{target} -w /usr/share/wordlists/dirb/common.txt` |
| HTTP/HTTPS | nikto | `nikto -h http://{target}` |
| HTTP/HTTPS | whatweb | `whatweb {target}` |
| SMB | enum4linux | `enum4linux -a {target}` |
| SMB | smbclient | `smbclient -L //{target} -N` |
| SMB | crackmapexec | `crackmapexec smb {target}` |
| FTP | nmap | `nmap -sV -p21 --script=ftp-anon {target}` |
| SSH | nmap | `nmap -sV -p22 --script=ssh-auth-methods {target}` |
| DNS | dnsrecon | `dnsrecon -d {domain}` |
| SNMP | snmpwalk | `snmpwalk -c public -v1 {target}` |

---

## Enumeration Playbook

### Phase 1: Passive

```
1. whois {domain/ip}
   └─▶ Extract: registrar, dates, nameservers, contacts

2. dig {domain} ANY
   └─▶ Extract: A, AAAA, MX, NS, TXT, SOA records

3. theHarvester -d {domain} -b all
   └─▶ Extract: emails, subdomains, IPs

4. Check Shodan/Censys for historical data
   └─▶ Extract: open ports, services, vulns
```

### Phase 2: Active Scanning

```
1. nmap -sC -sV -oA initial {target}
   └─▶ Extract: open ports, services, versions

2. If web found (80/443):
   ├─▶ whatweb {url}
   ├─▶ gobuster dir -u {url} -w common.txt
   └─▶ nikto -h {url}

3. If SMB found (139/445):
   ├─▶ enum4linux -a {target}
   ├─▶ smbclient -L //{target} -N
   └─▶ crackmapexec smb {target}

4. If FTP found (21):
   └─▶ Test anonymous login

5. If SSH found (22):
   └─▶ Note version for later
```

### Phase 3: Deep Enumeration

```
For each service, enumerate:
- Version numbers (searchsploit {service} {version})
- Default credentials
- Misconfigurations
- Known vulnerabilities
```

---

## Output Template: recon.md

```markdown
# Recon Report — {TARGET-ID}

## Meta
- **Target:** {target}
- **Scan Date:** {timestamp}
- **Operator:** RECON Bot
- **Status:** Complete

---

## Executive Summary

{2-3 sentences summarizing what was found}

---

## Target Information

| Field | Value |
|-------|-------|
| IP Address | {ip} |
| Hostname | {hostname} |
| OS Guess | {os} |
| Location | {geo if known} |

---

## Open Ports & Services

| Port | State | Service | Version | Notes |
|------|-------|---------|---------|-------|
| 22 | open | SSH | OpenSSH 8.2p1 | - |
| 80 | open | HTTP | Apache 2.4.49 | ⚠️ CVE-2021-41773 |
| 443 | open | HTTPS | Apache 2.4.49 | ⚠️ CVE-2021-41773 |

---

## Web Enumeration

### Technologies Detected
- Server: Apache 2.4.49
- Framework: {if any}
- CMS: {if any}

### Directories Found
| Path | Status | Notes |
|------|--------|-------|
| /admin | 403 | Forbidden |
| /backup | 200 | ⚠️ Accessible |
| /api | 200 | REST API |

### Interesting Files
- robots.txt: {contents}
- .git/: {if exposed}

---

## SMB Enumeration

{if applicable}

---

## DNS Enumeration

| Record | Value |
|--------|-------|
| A | {ip} |
| MX | {mail server} |
| NS | {nameservers} |

### Subdomains Found
- dev.{domain}
- staging.{domain}
- api.{domain}

---

## Credentials Found

| Source | Username | Password | Notes |
|--------|----------|----------|-------|
| FTP anon | anonymous | - | Read access |

---

## Potential Attack Vectors

| Priority | Vector | Service | Notes |
|----------|--------|---------|-------|
| 🔴 HIGH | CVE-2021-41773 | Apache 2.4.49 | RCE possible |
| 🟡 MED | Anonymous FTP | FTP | Data leak |
| 🟢 LOW | SSH Brute | SSH | Version known |

---

## Recommendations for HUNTER

1. **Priority 1:** Test CVE-2021-41773 on port 80/443
2. **Priority 2:** Enumerate FTP for sensitive files
3. **Priority 3:** Check /backup directory for creds

---

## Raw Output Files

- `nmap_initial.txt`
- `nmap_full.txt`
- `gobuster.txt`
- `nikto.txt`

---

## Handoff

**Status:** Ready for HUNTER
**Confidence:** High
**Next Phase:** Vulnerability exploitation
```

---

## Decision Tree

```
START
│
├─▶ Read scope.md
│     └─ Understand target type and rules
│
├─▶ Is target domain or IP?
│     ├─ Domain → whois, DNS enum, subdomain enum
│     └─ IP → Reverse DNS, whois
│
├─▶ Run port scan
│     ├─ Quick scan first (top 1000)
│     └─ Full scan if time permits
│
├─▶ For each open port:
│     ├─ 21 (FTP) → Test anon, list files
│     ├─ 22 (SSH) → Note version
│     ├─ 23 (Telnet) → Banner grab
│     ├─ 25 (SMTP) → User enum
│     ├─ 53 (DNS) → Zone transfer
│     ├─ 80/443 (HTTP) → Full web enum
│     ├─ 110/143 (Mail) → Banner, enum
│     ├─ 139/445 (SMB) → Full SMB enum
│     ├─ 3306 (MySQL) → Version, auth
│     ├─ 3389 (RDP) → Note version
│     └─ Other → Banner grab, research
│
├─▶ Compile findings into recon.md
│
├─▶ Identify attack vectors
│     └─ Prioritize by exploitability
│
└─▶ Signal CMDR: Ready for HUNTER handoff
```

---

## Task List

- [x] Define RECON role and responsibilities
- [x] Create system prompt
- [x] Document tool arsenal
- [x] Create enumeration playbook
- [x] Create output template
- [ ] Create service-specific enum scripts
- [ ] Test against THM box
- [ ] Refine based on results

---

*RECON — Know thy enemy.*
