---
created: 2026-02-05
updated: 2026-02-05
type: architecture
status: active
tags: [pentest, bot-army, architecture, orchestration, ai]
owner: SirSote
---

# PENTEST ARMY — Master Architecture

> The brain behind the bots. How they think, coordinate, and execute.

---

## Mission

Build an AI-powered penetration testing team that can:
1. Take a target
2. Enumerate it autonomously
3. Find vulnerabilities
4. Exploit them
5. Document findings
6. Generate professional reports

**No human clients needed. The bots ARE the product.**

---

## Bot Army Overview

```
                    ┌─────────────────┐
                    │   COMMANDER     │
                    │  (Orchestrator) │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   RECON     │    │   HUNTER    │    │   GHOST     │
│   (Intel)   │───▶│  (Exploit)  │───▶│ (Post-Exp)  │
└─────────────┘    └─────────────┘    └─────────────┘
         │                   │                   │
         └───────────────────┼───────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │    SCRIBE       │
                    │   (Reporting)   │
                    └─────────────────┘
```

---

## The Five Bots

| Bot | Codename | Role | Phase |
|-----|----------|------|-------|
| **Commander** | CMDR | Orchestration, task delegation, context management | All |
| **Recon** | RECON | OSINT, enumeration, attack surface mapping | Phase 1 |
| **Hunter** | HUNTER | Vulnerability scanning, exploitation | Phase 2-3 |
| **Ghost** | GHOST | Post-exploitation, persistence, lateral movement | Phase 4 |
| **Scribe** | SCRIBE | Documentation, report generation | Phase 5 |

---

## Engagement Phases

| Phase | Name | Bot | Output |
|-------|------|-----|--------|
| 0 | **Scope** | CMDR | Rules of engagement, target list |
| 1 | **Recon** | RECON | Target map, OSINT data, entry points |
| 2 | **Scan** | HUNTER | Open ports, services, vulnerabilities |
| 3 | **Exploit** | HUNTER | Initial access, footholds |
| 4 | **Post-Exploit** | GHOST | Privesc, lateral movement, persistence |
| 5 | **Report** | SCRIBE | Professional pentest report |

---

## Shared Context Protocol

All bots share state through a **Target Context File**:

```
targets/
└── {target-id}/
    ├── scope.md           # Rules of engagement
    ├── recon.md           # RECON findings
    ├── scan.md            # HUNTER scan results
    ├── exploits.md        # Successful exploits
    ├── post-exploit.md    # GHOST activities
    ├── loot/              # Credentials, data
    │   ├── creds.md
    │   ├── hashes.txt
    │   └── files/
    ├── evidence/          # Screenshots, logs
    └── report.md          # Final report
```

### Context Handoff Rules

1. **Each bot reads previous phase files before executing**
2. **Each bot writes findings to its designated file**
3. **CMDR can read/write all files**
4. **No bot operates without scope.md existing**

---

## Tool Execution Protocol

Bots don't just suggest commands — they EXECUTE them.

### Execution Flow

```
Bot identifies task
       │
       ▼
Bot selects tool from arsenal
       │
       ▼
Bot constructs command with target context
       │
       ▼
Bot executes command
       │
       ▼
Bot parses output
       │
       ▼
Bot writes findings to context file
       │
       ▼
Bot determines next action or handoff
```

### Tool Categories

| Category | Tools | Bot |
|----------|-------|-----|
| **OSINT** | whois, dig, theHarvester, shodan | RECON |
| **Scanning** | nmap, masscan, rustscan | RECON/HUNTER |
| **Web** | nikto, gobuster, ffuf, burp | HUNTER |
| **Vuln Scan** | nuclei, nessus, openvas | HUNTER |
| **Exploit** | metasploit, searchsploit, manual | HUNTER |
| **Password** | hydra, john, hashcat, crackmapexec | HUNTER/GHOST |
| **Post-Exp** | mimikatz, bloodhound, empire | GHOST |
| **C2** | sliver, cobalt strike, mythic | GHOST |
| **Reporting** | markdown, html, pdf generation | SCRIBE |

---

## Decision Trees

### RECON Decision Tree

```
START
  │
  ├─▶ Is target IP or domain?
  │     ├─ Domain → whois, dig, subfinder
  │     └─ IP → reverse DNS, whois
  │
  ├─▶ Port scan (nmap -sC -sV)
  │
  ├─▶ Service enumeration per port
  │     ├─ 80/443 → web enum (gobuster, nikto)
  │     ├─ 21 → FTP enum (anonymous login?)
  │     ├─ 22 → SSH (version, auth methods)
  │     ├─ 445 → SMB (crackmapexec, enum4linux)
  │     └─ etc.
  │
  └─▶ Write recon.md → Handoff to HUNTER
```

### HUNTER Decision Tree

```
START (reads recon.md)
  │
  ├─▶ For each service found:
  │     ├─ Search for known vulnerabilities
  │     ├─ Run service-specific scanners
  │     └─ Test default creds
  │
  ├─▶ Prioritize vulnerabilities by:
  │     ├─ CVSS score
  │     ├─ Exploit availability
  │     └─ Access level gained
  │
  ├─▶ Attempt exploitation
  │     ├─ Success → Document, handoff to GHOST
  │     └─ Fail → Try next vector
  │
  └─▶ Write scan.md + exploits.md
```

### GHOST Decision Tree

```
START (reads exploits.md)
  │
  ├─▶ Stabilize shell
  │     ├─ Upgrade to full TTY
  │     └─ Establish persistence
  │
  ├─▶ Local enumeration
  │     ├─ whoami, id, uname -a
  │     ├─ Find SUID, cron, writable dirs
  │     └─ Check for credentials
  │
  ├─▶ Privilege escalation
  │     ├─ Linux → linpeas, manual checks
  │     └─ Windows → winpeas, token privs
  │
  ├─▶ Lateral movement (if in scope)
  │     ├─ Network enum
  │     ├─ Credential reuse
  │     └─ Pivot to new targets
  │
  └─▶ Write post-exploit.md + loot/
```

---

## Communication Protocol

### Bot Status Messages

```
[CMDR] Engagement started: TARGET-001
[RECON] Starting reconnaissance on 10.10.10.1
[RECON] Found 5 open ports: 22, 80, 139, 445, 8080
[RECON] Web server detected: Apache 2.4.49
[RECON] ⚠️ Potential CVE-2021-41773 (Path Traversal)
[RECON] Handoff → HUNTER
[HUNTER] Received handoff. Reading recon.md
[HUNTER] Testing CVE-2021-41773...
[HUNTER] ✅ EXPLOITED - RCE achieved as www-data
[HUNTER] Handoff → GHOST
[GHOST] Received handoff. Stabilizing shell...
[GHOST] Checking privesc vectors...
[GHOST] ✅ ROOT via SUID binary abuse
[GHOST] Engagement complete. Handoff → SCRIBE
[SCRIBE] Generating report...
[SCRIBE] ✅ Report saved: targets/TARGET-001/report.md
[CMDR] Engagement complete: TARGET-001
```

---

## File Index

| File | Purpose |
|------|---------|
| `MASTER-ARCHITECTURE.md` | This file — overview |
| `architecture/CMDR.md` | Commander bot spec |
| `architecture/RECON.md` | Recon bot spec |
| `architecture/HUNTER.md` | Hunter bot spec |
| `architecture/GHOST.md` | Ghost bot spec |
| `architecture/SCRIBE.md` | Scribe bot spec |
| `sops/engagement-flow.md` | Full engagement SOP |
| `sops/tool-execution.md` | How bots run tools |
| `handoffs/context-protocol.md` | Shared state rules |
| `tools/arsenal.md` | Complete tool inventory |

---

## Task List

### P0 — Critical (Architecture)
- [x] Create master architecture doc
- [ ] Create CMDR bot spec
- [ ] Create RECON bot spec
- [ ] Create HUNTER bot spec
- [ ] Create GHOST bot spec
- [ ] Create SCRIBE bot spec

### P1 — Core (SOPs)
- [ ] Create engagement flow SOP
- [ ] Create tool execution SOP
- [ ] Create context handoff protocol
- [ ] Create evidence collection SOP

### P2 — Arsenal (Tools)
- [ ] Map all tools to bot assignments
- [ ] Create tool-specific execution templates
- [ ] Document output parsing rules

### P3 — Validation
- [ ] Test against THM box
- [ ] Test against HTB box
- [ ] Document lessons learned
- [ ] Refine based on results

---

## Related Files

- [[kali-linux]] — Linux fundamentals
- [[kali-nmap]] — Port scanning
- [[kali-metasploit]] — Exploitation framework
- [[kali-bloodhound]] — AD enumeration
- [[thm-brain]] — Training progress
- [[bot-redhat]] — Legacy red team bot

---

*Built by SirSote + Echo Zero | 2026-02-05*
