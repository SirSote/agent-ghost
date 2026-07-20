---
created: 2026-02-05
updated: 2026-02-05
type: tracker
status: active
tags: [pentest, tasks, roadmap]
owner: SirSote
---

# Pentest Army — Master Task List

> Everything that needs to be done to make the bot army operational.

---

## Progress Overview

```
Architecture    ████████████████████░░░░░░░░░░  65%
SOPs            ████████████░░░░░░░░░░░░░░░░░░  40%
Tools           ████████░░░░░░░░░░░░░░░░░░░░░░  25%
Testing         ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   0%
Integration     ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   0%
```

---

## P0 — Critical (Bot Army Foundation)

### Architecture [5/5 Complete] ✅
- [x] Create MASTER-ARCHITECTURE.md
- [x] Create CMDR bot spec
- [x] Create RECON bot spec
- [x] Create HUNTER bot spec
- [x] Create GHOST bot spec
- [x] Create SCRIBE bot spec

### SOPs [2/4 Complete]
- [x] Create engagement-flow.md
- [x] Create context-protocol.md
- [ ] Create tool-execution.md
- [ ] Create evidence-collection.md

### Tools [1/3 Complete]
- [x] Create arsenal.md
- [ ] Create tool-specific runbooks
- [ ] Document output parsing rules

---

## P1 — Required (Operational Capability)

### Bot Implementation
- [ ] Implement CMDR coordination logic
- [ ] Implement RECON enumeration flow
- [ ] Implement HUNTER exploitation flow
- [ ] Implement GHOST post-exp flow
- [ ] Implement SCRIBE report generation

### Integration
- [ ] Define how bots are invoked (CLI? API? Agent?)
- [ ] Build context file reader/writer
- [ ] Build handoff signal system
- [ ] Build engagement log system

### Knowledge Base Integration
- [ ] Link kali/ docs to bot contexts
- [ ] Create tool → command mapping
- [ ] Create service → enumeration mapping
- [ ] Create vuln → exploit mapping

---

## P2 — Validation (Prove It Works)

### Testing Targets
- [ ] Test against THM easy box
- [ ] Test against THM medium box
- [ ] Test against HTB easy box
- [ ] Document lessons learned
- [ ] Refine based on results

### Metrics to Track
- [ ] Time per phase
- [ ] Success rate
- [ ] Findings accuracy
- [ ] Report quality

---

## P3 — Enhancement (Make It Better)

### Advanced Features
- [ ] Add AI-powered decision making
- [ ] Add parallel bot execution
- [ ] Add automatic tool selection
- [ ] Add learning from past engagements

### Reporting
- [ ] HTML report template
- [ ] PDF generation
- [ ] Finding database for trends

### Operations
- [ ] Engagement scheduling
- [ ] Multi-target campaigns
- [ ] Team dashboard

---

## Completed

### 2026-02-05
- [x] Created pentest-army folder structure
- [x] Created MASTER-ARCHITECTURE.md
- [x] Created 5 bot specs (CMDR, RECON, HUNTER, GHOST, SCRIBE)
- [x] Created engagement-flow.md SOP
- [x] Created context-protocol.md
- [x] Created arsenal.md tool inventory
- [x] Created this task tracker

---

## Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-02-05 | 5-bot architecture | Matches pentest phases |
| 2026-02-05 | File-based context sharing | Persistence, auditability |
| 2026-02-05 | Markdown for all docs | Human readable, version control |

---

## Open Questions

1. **How are bots invoked?**
   - Option A: Each bot is a separate agent session
   - Option B: Single agent with mode switching
   - Option C: Automated pipeline (no human in loop)

2. **Where does execution happen?**
   - Option A: Local Kali machine
   - Option B: Dedicated pentest VM
   - Option C: Cloud-based (for scaling)

3. **How do bots run tools?**
   - Option A: Direct shell execution
   - Option B: Abstraction layer
   - Option C: Containerized per-tool

---

## Next Actions

| Priority | Task | Owner | ETA |
|----------|------|-------|-----|
| 🔴 NOW | Create tool-execution.md | Echo Zero | Today |
| 🔴 NOW | Create evidence-collection.md | Echo Zero | Today |
| 🟡 NEXT | Test RECON flow manually | SirSote | This week |
| 🟡 NEXT | Define bot invocation method | Both | This week |
| 🟢 THEN | First full engagement test | Both | Next week |

---

## Files Created

| File | Size | Status |
|------|------|--------|
| `MASTER-ARCHITECTURE.md` | 8KB | ✅ |
| `architecture/CMDR.md` | 6KB | ✅ |
| `architecture/RECON.md` | 8KB | ✅ |
| `architecture/HUNTER.md` | 9KB | ✅ |
| `architecture/GHOST.md` | 11KB | ✅ |
| `architecture/SCRIBE.md` | 11KB | ✅ |
| `sops/engagement-flow.md` | 9KB | ✅ |
| `handoffs/context-protocol.md` | 8KB | ✅ |
| `tools/arsenal.md` | 7KB | ✅ |
| `TASKS.md` | This file | ✅ |

**Total Architecture Docs:** ~77KB

---

*Track the mission. Own the outcome.*
