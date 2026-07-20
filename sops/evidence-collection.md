---
created: 2026-02-05
updated: 2026-02-05
type: sop
status: active
tags: [pentest, sop, evidence, documentation]
owner: SirSote
---

# SOP: Evidence Collection

> How to capture, organize, and preserve evidence during engagements.

---

## Core Principle

**If it's not documented, it didn't happen.**

Every finding needs:
1. Timestamp
2. Command/action taken
3. Output/result
4. Screenshot (where applicable)
5. Impact statement

---

## Evidence Types

| Type | Format | When to Capture |
|------|--------|-----------------|
| **Screenshots** | PNG | Visual proof of access, findings |
| **Command Output** | TXT | Every tool execution |
| **Parsed Findings** | MD | Significant discoveries |
| **Credentials** | MD (encrypted) | Any passwords/hashes found |
| **Files** | Original | Sensitive files extracted |
| **Network Captures** | PCAP | Traffic analysis |
| **Logs** | TXT | Activity logs |

---

## Folder Structure

```
targets/{TARGET-ID}/
├── evidence/
│   ├── screenshots/
│   │   ├── 001_initial_access.png
│   │   ├── 002_privesc_suid.png
│   │   ├── 003_root_shell.png
│   │   └── 004_root_flag.png
│   │
│   ├── raw_output/
│   │   ├── nmap_initial.txt
│   │   ├── nmap_full.txt
│   │   ├── gobuster.txt
│   │   ├── linpeas.txt
│   │   └── exploit_output.txt
│   │
│   ├── pcaps/
│   │   └── session_capture.pcap
│   │
│   └── files/
│       ├── wp-config.php
│       └── shadow_copy.txt
│
└── loot/
    ├── creds.md
    ├── hashes.txt
    └── flags/
        ├── user.txt
        └── root.txt
```

---

## Screenshot Standards

### When to Screenshot

| Event | Required? | Filename Pattern |
|-------|-----------|------------------|
| Initial shell obtained | ✅ Yes | `initial_access_{user}.png` |
| Privilege escalation | ✅ Yes | `privesc_{method}.png` |
| Root/SYSTEM access | ✅ Yes | `root_shell.png` |
| Flag capture | ✅ Yes | `flag_{user/root}.png` |
| Sensitive data found | ✅ Yes | `finding_{description}.png` |
| Interesting errors | Optional | `error_{description}.png` |

### Screenshot Content

Every screenshot should show:
1. **Terminal prompt** (proving access level)
2. **Command executed**
3. **Output/result**
4. **Timestamp visible** (if possible)

### Example Good Screenshot

```
┌─[www-data@victim]─[/var/www/html]
└──╼ $ cat /etc/passwd | head -5
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
```

### Taking Screenshots

**Linux (CLI):**
```bash
# Full screen
scrot evidence/screenshots/001_finding.png

# Select area
scrot -s evidence/screenshots/001_finding.png

# Delayed (3 sec)
scrot -d 3 evidence/screenshots/001_finding.png
```

**With timestamp overlay:**
```bash
scrot 'evidence/screenshots/%Y%m%d_%H%M%S_finding.png'
```

---

## Command Output Standards

### Capture Everything

```bash
# Always tee output to file
nmap -sC -sV 10.10.10.5 | tee evidence/raw_output/nmap_initial.txt

# Or redirect
nmap -sC -sV 10.10.10.5 > evidence/raw_output/nmap_initial.txt 2>&1
```

### Output File Header

Every output file should start with:

```
===============================================
Tool: nmap
Command: nmap -sC -sV 10.10.10.5
Target: 10.10.10.5
Date: 2026-02-05 00:30:00
Operator: RECON Bot
===============================================

[actual output below]
```

### Script for Capturing

```bash
#!/bin/bash
# capture_output.sh - Wrapper for evidence capture

TOOL=$1
shift
COMMAND="$TOOL $@"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
OUTPUT_FILE="evidence/raw_output/${TOOL}_${TIMESTAMP}.txt"

echo "===============================================" > $OUTPUT_FILE
echo "Tool: $TOOL" >> $OUTPUT_FILE
echo "Command: $COMMAND" >> $OUTPUT_FILE
echo "Date: $(date)" >> $OUTPUT_FILE
echo "===============================================" >> $OUTPUT_FILE
echo "" >> $OUTPUT_FILE

$COMMAND 2>&1 | tee -a $OUTPUT_FILE

echo ""
echo "[+] Output saved to: $OUTPUT_FILE"
```

---

## Credential Documentation

### creds.md Template

```markdown
# Credentials — {TARGET-ID}

## Summary
| Total Creds | Plaintext | Hashes | Keys |
|-------------|-----------|--------|------|
| X | X | X | X |

---

## Plaintext Credentials

| Username | Password | Source | Access Level | Verified |
|----------|----------|--------|--------------|----------|
| admin | admin123 | /var/www/config.php | Web admin | ✅ |
| root | toor | .bash_history | System | ✅ |
| dbuser | db_p@ss! | wp-config.php | Database | ❌ |

---

## Password Hashes

| Username | Hash | Type | Cracked? | Plaintext |
|----------|------|------|----------|-----------|
| root | $6$xyz... | SHA-512 | ✅ | password123 |
| user | $6$abc... | SHA-512 | ❌ | - |

### Raw Hashes (for cracking)
```
root:$6$xyz...:19000:0:99999:7:::
user:$6$abc...:19000:0:99999:7:::
```

---

## SSH Keys

| User | Key Type | Location | Passphrase |
|------|----------|----------|------------|
| root | RSA 2048 | /root/.ssh/id_rsa | None |

### Private Keys
```
-----BEGIN RSA PRIVATE KEY-----
[key content]
-----END RSA PRIVATE KEY-----
```

---

## API Keys / Tokens

| Service | Key | Location |
|---------|-----|----------|
| AWS | AKIA... | /var/www/.env |
| Stripe | sk_live_... | config.php |

---

## Notes

- All credentials found during engagement
- Verified = confirmed working
- Store securely, delete after engagement
```

---

## Flag Documentation

### CTF Flags

```markdown
# Flags — {TARGET-ID}

## User Flag
- **Location:** /home/user/user.txt
- **Value:** `THM{user_flag_value_here}`
- **Obtained:** 2026-02-05 00:45:00
- **Method:** Initial access via CVE-2021-41773
- **Screenshot:** evidence/screenshots/flag_user.png

## Root Flag
- **Location:** /root/root.txt
- **Value:** `THM{root_flag_value_here}`
- **Obtained:** 2026-02-05 01:00:00
- **Method:** SUID binary abuse (/usr/bin/find)
- **Screenshot:** evidence/screenshots/flag_root.png
```

---

## Evidence Logging

### engagement.log Entries

Every evidence capture should be logged:

```
[RECON] 2026-02-05 00:30:00 | EVIDENCE | Screenshot: initial_nmap.png
[HUNTER] 2026-02-05 00:45:00 | EVIDENCE | Output: exploit_attempt.txt
[HUNTER] 2026-02-05 00:46:00 | EVIDENCE | Screenshot: shell_obtained.png
[GHOST] 2026-02-05 01:00:00 | EVIDENCE | Creds: admin:password123 from config.php
[GHOST] 2026-02-05 01:05:00 | EVIDENCE | Screenshot: root_shell.png
[GHOST] 2026-02-05 01:06:00 | EVIDENCE | Flag: root flag captured
```

---

## Evidence Checklist

### Per Finding

- [ ] Timestamp recorded
- [ ] Command/method documented
- [ ] Output captured
- [ ] Screenshot taken (if visual)
- [ ] Impact statement written
- [ ] Logged in engagement.log

### Per Engagement

- [ ] All tool outputs saved
- [ ] All credentials documented
- [ ] All flags captured (if CTF)
- [ ] Screenshots for key moments
- [ ] Evidence folder organized
- [ ] Nothing sensitive left on target

---

## Chain of Custody

### For Professional Engagements

```markdown
# Evidence Chain of Custody — {TARGET-ID}

| Item | Hash (SHA256) | Collected | By | Storage |
|------|---------------|-----------|----|---------| 
| nmap_full.txt | abc123... | 2026-02-05 00:30 | RECON | Local |
| shadow_copy.txt | def456... | 2026-02-05 01:00 | GHOST | Local |
| session.pcap | ghi789... | 2026-02-05 01:30 | GHOST | Local |
```

### Hash Evidence Files

```bash
# Hash all evidence
find evidence/ -type f -exec sha256sum {} \; > evidence_hashes.txt
```

---

## Cleanup Checklist

### After Engagement

- [ ] Remove any tools uploaded to target
- [ ] Remove any persistence (if ethical)
- [ ] Remove any temp files
- [ ] Document what was left (if anything)
- [ ] Secure local evidence
- [ ] Delete after report delivery (per policy)

### Target Cleanup Script

```bash
#!/bin/bash
# cleanup.sh - Run on target before exit

# Remove uploaded tools
rm -f /tmp/linpeas.sh
rm -f /tmp/pspy64
rm -f /dev/shm/*

# Remove shell history
history -c
cat /dev/null > ~/.bash_history

# Remove any persistence
# crontab -r
# rm /etc/cron.d/backdoor

echo "[+] Cleanup complete"
```

---

## Quick Reference

### Evidence Commands

```bash
# Screenshot
scrot evidence/screenshots/$(date +%Y%m%d_%H%M%S)_description.png

# Capture command output
command | tee evidence/raw_output/tool_output.txt

# Copy file from target
scp user@target:/path/file evidence/files/

# Hash evidence
sha256sum evidence/files/* > evidence/hashes.txt

# Archive evidence
tar -czvf evidence_TARGET-001.tar.gz evidence/
```

### Naming Convention

```
{sequence}_{description}_{detail}.{ext}

Examples:
001_initial_access_wwwdata.png
002_privesc_suid_find.png
003_root_shell.png
004_flag_root.png
nmap_initial_20260205.txt
gobuster_dirs_20260205.txt
```

---

## Task List

- [x] Define evidence types
- [x] Create folder structure
- [x] Define screenshot standards
- [x] Create credential template
- [x] Define logging requirements
- [x] Create cleanup checklist
- [ ] Create automated evidence collection script
- [ ] Test evidence workflow

---

*Document everything. Prove everything.*
