# Target Template

Copy this folder for each new engagement:

```bash
cp -r targets/TEMPLATE targets/{TARGET-ID}
```

## Folder Structure

```
{TARGET-ID}/
├── scope.md           # CMDR creates - Rules of engagement
├── recon.md           # RECON creates - Enumeration findings
├── scan.md            # HUNTER creates - Vulnerability scan
├── exploits.md        # HUNTER creates - Exploitation log
├── post-exploit.md    # GHOST creates - Post-exp activities
├── report.md          # SCRIBE creates - Final report
├── engagement.log     # All bots append - Activity log
├── loot/
│   ├── creds.md       # Credentials found
│   ├── hashes.txt     # Raw hashes
│   └── flags/         # CTF flags
└── evidence/
    ├── screenshots/   # Visual proof
    └── raw_output/    # Tool outputs
```

## Quick Start

1. Copy template: `cp -r TEMPLATE {TARGET-ID}`
2. CMDR creates scope.md
3. Bots execute phases in order
4. SCRIBE generates final report
