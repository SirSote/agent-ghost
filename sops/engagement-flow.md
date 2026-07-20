---
created: 2026-02-05
updated: 2026-02-05
type: sop
status: active
tags: [pentest, sop, engagement, workflow]
owner: SirSote
---

# SOP: Engagement Flow

> Standard Operating Procedure for executing a pentest engagement with the bot army.

---

## Overview

This SOP defines the complete workflow from target acquisition to final report delivery.

---

## Engagement Phases

```
┌─────────────────────────────────────────────────────────────────┐
│                      ENGAGEMENT LIFECYCLE                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────┐    ┌───────┐    ┌────────┐    ┌───────┐    ┌──────┐ │
│   │SCOPE │───▶│ RECON │───▶│ HUNTER │───▶│ GHOST │───▶│SCRIBE│ │
│   │      │    │       │    │        │    │       │    │      │ │
│   │ CMDR │    │Phase 1│    │Phase 2-3│   │Phase 4│    │Phase5│ │
│   └──────┘    └───────┘    └────────┘    └───────┘    └──────┘ │
│                                                                  │
│   Define      Enumerate    Exploit       Post-Exp     Report    │
│   Rules       Target       Vulns         & Loot       Findings  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Phase 0: Scope Definition

**Owner:** CMDR + Operator
**Duration:** Before engagement starts

### Inputs
- Target (IP, domain, range)
- Rules of engagement
- Time constraints
- Special instructions

### Process

1. **Operator provides target:**
   ```
   Target: 10.10.10.5
   Type: Single host, black box
   Rules: No DoS, no data destruction
   Time: 4 hours max
   Goal: Obtain root access
   ```

2. **CMDR creates scope.md:**
   ```markdown
   # Scope — TARGET-001
   
   ## Target
   - Primary: 10.10.10.5
   - Type: Single Linux host
   
   ## Rules
   - Authorized: All non-destructive techniques
   - Forbidden: DoS, data destruction, lateral (single host)
   
   ## Objectives
   1. Obtain user-level access
   2. Escalate to root
   3. Capture flags
   
   ## Constraints
   - Time limit: 4 hours
   - Stealth: Not required
   ```

3. **CMDR initializes target folder:**
   ```
   targets/TARGET-001/
   ├── scope.md ✓
   ├── recon.md (empty)
   ├── scan.md (empty)
   ├── exploits.md (empty)
   ├── post-exploit.md (empty)
   ├── loot/
   ├── evidence/
   └── report.md (empty)
   ```

### Output
- `scope.md` created
- Target folder initialized
- RECON activated

---

## Phase 1: Reconnaissance

**Owner:** RECON
**Duration:** 15-30 minutes (typical)

### Inputs
- `scope.md`

### Process

1. **RECON reads scope.md**

2. **Passive reconnaissance:**
   - whois lookup
   - DNS enumeration
   - OSINT gathering

3. **Active reconnaissance:**
   - Port scanning (nmap)
   - Service enumeration
   - Version detection

4. **Service-specific enumeration:**
   - Web: directories, technologies
   - SMB: shares, users
   - FTP: anonymous access
   - etc.

5. **Document findings in recon.md**

6. **Identify attack vectors**

7. **Signal handoff to HUNTER**

### Handoff Criteria
- [ ] All in-scope services enumerated
- [ ] Versions identified where possible
- [ ] At least one potential attack vector identified
- [ ] recon.md completed

### Output
- `recon.md` populated
- Attack vectors prioritized
- HUNTER activated

---

## Phase 2-3: Vulnerability Assessment & Exploitation

**Owner:** HUNTER
**Duration:** 30-60 minutes (typical)

### Inputs
- `scope.md`
- `recon.md`

### Process

1. **HUNTER reads recon.md and scope.md**

2. **Vulnerability research:**
   - searchsploit for versions found
   - CVE database lookup
   - Metasploit module search

3. **Document vulnerabilities in scan.md**

4. **Prioritize by:**
   - Exploitability (public exploit available?)
   - Impact (RCE > SQLi > XSS)
   - Complexity (low effort first)

5. **Exploitation attempts:**
   - Set up listeners if needed
   - Execute exploits methodically
   - Document every attempt

6. **Upon successful exploitation:**
   - Stabilize shell
   - Verify access level
   - Document in exploits.md

7. **Signal handoff to GHOST**

### Handoff Criteria
- [ ] At least one shell obtained OR all vectors exhausted
- [ ] Shell stabilized (if obtained)
- [ ] Access level documented
- [ ] exploits.md completed

### Output
- `scan.md` populated
- `exploits.md` populated
- Shell access (if successful)
- GHOST activated

---

## Phase 4: Post-Exploitation

**Owner:** GHOST
**Duration:** 30-60 minutes (typical)

### Inputs
- `scope.md`
- `exploits.md`
- Active shell session

### Process

1. **GHOST reads exploits.md and scope.md**

2. **Shell stabilization:**
   - Upgrade to full TTY
   - Transfer enumeration tools

3. **Local enumeration:**
   - System info
   - Users and groups
   - Network info
   - Running processes

4. **Privilege escalation:**
   - Run linpeas/winpeas
   - Check common vectors
   - Attempt exploitation

5. **Upon root/SYSTEM:**
   - Capture flags
   - Harvest credentials
   - Screenshot evidence

6. **Lateral movement (if scoped):**
   - Network enumeration
   - Credential reuse testing
   - Pivot to new targets

7. **Document everything in post-exploit.md**

8. **Organize loot in loot/ folder**

9. **Signal handoff to SCRIBE**

### Handoff Criteria
- [ ] Privilege escalation attempted (success or documented failure)
- [ ] All objectives addressed
- [ ] Credentials harvested
- [ ] Evidence collected
- [ ] post-exploit.md completed
- [ ] loot/ organized

### Output
- `post-exploit.md` populated
- `loot/` folder with credentials, flags
- `evidence/` folder with screenshots
- SCRIBE activated

---

## Phase 5: Reporting

**Owner:** SCRIBE
**Duration:** 30-45 minutes (typical)

### Inputs
- All context files
- All loot and evidence

### Process

1. **SCRIBE reads all context files**

2. **Synthesize findings:**
   - Parse each finding
   - Assign risk ratings
   - Determine business impact

3. **Write executive summary:**
   - Non-technical overview
   - Key metrics
   - Top recommendations

4. **Write technical details:**
   - Each finding with evidence
   - Remediation guidance
   - References

5. **Construct attack narrative:**
   - Timeline
   - Attack path visualization

6. **Create remediation roadmap:**
   - Prioritized by risk and effort

7. **Compile appendices:**
   - Raw data
   - Evidence files
   - Methodology

8. **Generate report.md**

9. **Signal CMDR: Engagement complete**

### Completion Criteria
- [ ] Executive summary written
- [ ] All findings documented with evidence
- [ ] Risk ratings assigned
- [ ] Remediation provided
- [ ] Attack narrative complete
- [ ] report.md generated

### Output
- `report.md` (final deliverable)
- Engagement complete signal

---

## Engagement Closure

**Owner:** CMDR
**Duration:** 5 minutes

### Process

1. **CMDR verifies report.md exists and is complete**

2. **CMDR logs engagement completion:**
   ```
   [CMDR] Engagement TARGET-001 complete
   [CMDR] Duration: 2h 15m
   [CMDR] Result: Root obtained
   [CMDR] Report: targets/TARGET-001/report.md
   ```

3. **Cleanup:**
   - Remove persistence (if ethical/required)
   - Close any active sessions
   - Archive engagement folder

4. **Notify Operator:**
   ```
   Engagement Complete: TARGET-001
   Status: SUCCESS - Root obtained
   Report: targets/TARGET-001/report.md
   Duration: 2h 15m
   Findings: 5 (3 Critical, 2 High)
   ```

---

## Timing Guidelines

| Phase | Typical Duration | Max Duration |
|-------|------------------|--------------|
| Scope | 5 min | 15 min |
| Recon | 15-30 min | 1 hour |
| Hunt | 30-60 min | 2 hours |
| Ghost | 30-60 min | 2 hours |
| Scribe | 30-45 min | 1 hour |
| **Total** | **2-3 hours** | **6 hours** |

---

## Failure Handling

### No vulnerabilities found
```
HUNTER exhausts all vectors
    ↓
HUNTER writes "No exploitable vulnerabilities found" in exploits.md
    ↓
CMDR skips GHOST, goes directly to SCRIBE
    ↓
SCRIBE writes "secure" report with recommendations
```

### Exploitation fails
```
HUNTER finds vulns but cannot exploit
    ↓
HUNTER documents attempts in exploits.md
    ↓
CMDR decides: retry, skip, or manual intervention
    ↓
Continue or write partial report
```

### Privesc fails
```
GHOST has user access but cannot escalate
    ↓
GHOST documents attempts and findings
    ↓
GHOST proceeds to SCRIBE with partial access
    ↓
SCRIBE documents as "user access only"
```

---

## Task List

- [x] Document complete engagement flow
- [x] Define phase transitions
- [x] Define handoff criteria
- [x] Define timing guidelines
- [x] Define failure handling
- [ ] Create engagement checklist template
- [ ] Test with live engagement
- [ ] Refine based on results

---

*Flow like water, strike like lightning.*
