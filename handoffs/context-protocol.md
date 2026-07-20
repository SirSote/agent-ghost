---
created: 2026-02-05
updated: 2026-02-05
type: protocol
status: active
tags: [pentest, handoff, context, protocol]
owner: SirSote
---

# Context Sharing Protocol

> How bots share state, pass information, and coordinate.

---

## Core Principle

**All bots communicate through FILES, not direct messages.**

This ensures:
- Persistence (survives bot restarts)
- Auditability (everything logged)
- Asynchronous operation (bots don't need to be concurrent)
- Human readability (operator can inspect at any time)

---

## Target Folder Structure

Every engagement creates a folder:

```
targets/
└── {TARGET-ID}/
    ├── scope.md           # CMDR writes, all read
    ├── recon.md           # RECON writes, HUNTER reads
    ├── scan.md            # HUNTER writes, SCRIBE reads
    ├── exploits.md        # HUNTER writes, GHOST reads
    ├── post-exploit.md    # GHOST writes, SCRIBE reads
    ├── report.md          # SCRIBE writes, Operator reads
    ├── engagement.log     # CMDR writes, all append
    ├── loot/
    │   ├── creds.md       # GHOST writes
    │   ├── hashes.txt     # GHOST writes
    │   └── flags/         # GHOST writes
    └── evidence/
        ├── screenshots/   # All bots contribute
        └── raw_output/    # All bots contribute
```

---

## File Ownership

| File | Writer | Readers |
|------|--------|---------|
| `scope.md` | CMDR | All |
| `recon.md` | RECON | HUNTER, SCRIBE |
| `scan.md` | HUNTER | SCRIBE |
| `exploits.md` | HUNTER | GHOST, SCRIBE |
| `post-exploit.md` | GHOST | SCRIBE |
| `report.md` | SCRIBE | Operator |
| `engagement.log` | CMDR | All (append only) |
| `loot/*` | GHOST | SCRIBE |
| `evidence/*` | All | SCRIBE |

---

## Handoff Signal Protocol

Bots signal handoffs by appending to `engagement.log`:

### Signal Format
```
[{BOT}] {TIMESTAMP} | {SIGNAL_TYPE} | {MESSAGE}
```

### Signal Types

| Signal | Meaning |
|--------|---------|
| `INIT` | Bot starting work |
| `PROGRESS` | Status update |
| `FINDING` | Important discovery |
| `COMPLETE` | Phase complete |
| `HANDOFF` | Passing to next bot |
| `ERROR` | Problem encountered |
| `ABORT` | Stopping engagement |

### Example Log

```
[CMDR] 2026-02-05 00:30:00 | INIT | Engagement TARGET-001 started
[CMDR] 2026-02-05 00:30:01 | HANDOFF | Delegating to RECON
[RECON] 2026-02-05 00:30:05 | INIT | Starting reconnaissance
[RECON] 2026-02-05 00:35:00 | FINDING | 5 open ports discovered
[RECON] 2026-02-05 00:40:00 | FINDING | Apache 2.4.49 identified (CVE potential)
[RECON] 2026-02-05 00:45:00 | COMPLETE | Reconnaissance finished
[RECON] 2026-02-05 00:45:01 | HANDOFF | Ready for HUNTER
[CMDR] 2026-02-05 00:45:02 | HANDOFF | Delegating to HUNTER
[HUNTER] 2026-02-05 00:45:05 | INIT | Starting vulnerability assessment
[HUNTER] 2026-02-05 00:50:00 | FINDING | CVE-2021-41773 confirmed exploitable
[HUNTER] 2026-02-05 00:55:00 | FINDING | Shell obtained as www-data
[HUNTER] 2026-02-05 00:55:30 | COMPLETE | Exploitation successful
[HUNTER] 2026-02-05 00:55:31 | HANDOFF | Ready for GHOST
[CMDR] 2026-02-05 00:55:32 | HANDOFF | Delegating to GHOST
[GHOST] 2026-02-05 00:55:35 | INIT | Starting post-exploitation
[GHOST] 2026-02-05 01:00:00 | FINDING | SUID binary found: /usr/bin/find
[GHOST] 2026-02-05 01:05:00 | FINDING | Root obtained via SUID abuse
[GHOST] 2026-02-05 01:10:00 | FINDING | Root flag captured
[GHOST] 2026-02-05 01:15:00 | COMPLETE | Post-exploitation finished
[GHOST] 2026-02-05 01:15:01 | HANDOFF | Ready for SCRIBE
[CMDR] 2026-02-05 01:15:02 | HANDOFF | Delegating to SCRIBE
[SCRIBE] 2026-02-05 01:15:05 | INIT | Starting report generation
[SCRIBE] 2026-02-05 01:30:00 | COMPLETE | Report generated
[CMDR] 2026-02-05 01:30:01 | COMPLETE | Engagement TARGET-001 finished
```

---

## Context File Templates

### scope.md (CMDR creates)

```markdown
# Scope — {TARGET-ID}

## Meta
- **Created:** {timestamp}
- **Operator:** {who requested}
- **Engagement ID:** {TARGET-ID}

## Target
- **Primary:** {ip/domain}
- **Type:** {single host / network / web app}
- **Environment:** {production / staging / lab}

## Rules of Engagement
- **Authorized:** {what's allowed}
- **Forbidden:** {what's not allowed}
- **Time Window:** {start} to {end}

## Objectives
1. {primary objective}
2. {secondary objective}

## Credentials (if provided)
| Username | Password | Access |
|----------|----------|--------|
| {user} | {pass} | {what it's for} |

## Notes
{any special instructions}
```

### recon.md (RECON creates)

```markdown
# Recon — {TARGET-ID}

## Meta
- **Bot:** RECON
- **Started:** {timestamp}
- **Completed:** {timestamp}

## Target Summary
| Field | Value |
|-------|-------|
| IP | {ip} |
| Hostname | {hostname} |
| OS | {os guess} |

## Open Ports

| Port | Service | Version | Notes |
|------|---------|---------|-------|
| {port} | {service} | {version} | {notes} |

## Web Enumeration
{if applicable}

## Service Details
{per-service findings}

## Attack Vectors

| Priority | Vector | Service | Notes |
|----------|--------|---------|-------|
| HIGH | {vuln} | {service} | {notes} |

## Recommendations for HUNTER
1. {first thing to try}
2. {second thing}

## Status
**Handoff:** Ready for HUNTER
```

### exploits.md (HUNTER creates)

```markdown
# Exploits — {TARGET-ID}

## Meta
- **Bot:** HUNTER
- **Started:** {timestamp}
- **Completed:** {timestamp}

## Vulnerabilities Confirmed

| ID | Vulnerability | CVSS | Exploited? |
|----|---------------|------|------------|
| V1 | {vuln} | {score} | {yes/no} |

## Exploitation Attempts

### Attempt 1: {name}
- **Time:** {timestamp}
- **Vector:** {what}
- **Tool:** {tool used}
- **Command:** `{command}`
- **Result:** {success/fail}
- **Notes:** {details}

## Access Obtained

| Field | Value |
|-------|-------|
| Method | {how} |
| User | {username} |
| Level | {user/root/system} |
| Shell | {type} |
| Listener | {ip:port} |

## Credentials Found
| Username | Password | Source |
|----------|----------|--------|
| {user} | {pass} | {where} |

## Status
**Handoff:** Ready for GHOST
```

### post-exploit.md (GHOST creates)

```markdown
# Post-Exploitation — {TARGET-ID}

## Meta
- **Bot:** GHOST
- **Started:** {timestamp}
- **Completed:** {timestamp}
- **Initial Access:** {user} via {method}
- **Final Access:** {root/system}

## System Information
| Field | Value |
|-------|-------|
| Hostname | {hostname} |
| OS | {os} |
| Kernel | {kernel} |
| Architecture | {arch} |

## Privilege Escalation

### Vector Used
- **Method:** {how}
- **From:** {initial user}
- **To:** {final user}
- **Command:** `{command}`

## Credentials Harvested
| Username | Credential | Type | Source |
|----------|------------|------|--------|
| {user} | {cred} | {type} | {where} |

## Flags/Objectives
| Objective | Status | Value |
|-----------|--------|-------|
| User flag | ✅ | {flag} |
| Root flag | ✅ | {flag} |

## Network Discovery
| IP | Hostname | Notes |
|----|----------|-------|
| {ip} | {host} | {notes} |

## Persistence (if established)
| Method | Location | Notes |
|--------|----------|-------|
| {method} | {where} | {notes} |

## Status
**Handoff:** Ready for SCRIBE
```

---

## Reading/Writing Rules

### Before Reading
1. Check file exists
2. Check file has content
3. Parse relevant sections

### Before Writing
1. Check you own the file
2. Preserve existing content (append or update)
3. Use consistent formatting
4. Include timestamp

### Conflict Resolution
- If file locked → wait and retry
- If format unexpected → log error, alert CMDR
- If missing required data → request from previous bot

---

## Validation Checks

CMDR validates before each handoff:

### RECON → HUNTER
- [ ] recon.md exists
- [ ] At least 1 port documented
- [ ] At least 1 attack vector listed

### HUNTER → GHOST
- [ ] exploits.md exists
- [ ] Access obtained documented
- [ ] Shell type and listener documented

### GHOST → SCRIBE
- [ ] post-exploit.md exists
- [ ] Final access level documented
- [ ] Objectives addressed

### SCRIBE → Complete
- [ ] report.md exists
- [ ] Executive summary present
- [ ] All findings documented

---

## Task List

- [x] Define folder structure
- [x] Define file ownership
- [x] Define signal protocol
- [x] Create file templates
- [x] Define validation checks
- [ ] Implement file locking mechanism
- [ ] Test context flow
- [ ] Refine based on results

---

*Shared knowledge is multiplied power.*
