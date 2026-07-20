---
created: 2026-02-05
updated: 2026-02-05
type: sop
status: active
tags: [pentest, sop, tools, execution]
owner: SirSote
---

# SOP: Tool Execution

> How bots execute tools, parse output, and handle errors.

---

## Core Principle

**Bots don't suggest commands — they EXECUTE them.**

Every tool execution follows this pattern:
1. Select appropriate tool
2. Construct command with context
3. Execute command
4. Capture output
5. Parse results
6. Update context files
7. Decide next action

---

## Execution Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    TOOL EXECUTION FLOW                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│   │  SELECT  │───▶│ CONSTRUCT│───▶│ EXECUTE  │              │
│   │  TOOL    │    │ COMMAND  │    │          │              │
│   └──────────┘    └──────────┘    └────┬─────┘              │
│                                        │                     │
│                                        ▼                     │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│   │  DECIDE  │◀───│  PARSE   │◀───│ CAPTURE  │              │
│   │  NEXT    │    │  OUTPUT  │    │ OUTPUT   │              │
│   └──────────┘    └──────────┘    └──────────┘              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Tool Selection Matrix

### By Phase

| Phase | Primary Tools | Fallback Tools |
|-------|---------------|----------------|
| RECON | nmap, gobuster, enum4linux | rustscan, ffuf, smbclient |
| HUNTER | searchsploit, metasploit, sqlmap | manual exploits, nuclei |
| GHOST | linpeas/winpeas, mimikatz | manual enum, lazagne |

### By Service

| Service | Port | Primary Tool | Command |
|---------|------|--------------|---------|
| HTTP | 80/443 | gobuster | `gobuster dir -u {url} -w {wordlist}` |
| SSH | 22 | nmap scripts | `nmap -p22 --script ssh-* {target}` |
| FTP | 21 | nmap scripts | `nmap -p21 --script ftp-* {target}` |
| SMB | 445 | enum4linux | `enum4linux -a {target}` |
| DNS | 53 | dig | `dig axfr @{target} {domain}` |
| SMTP | 25 | smtp-user-enum | `smtp-user-enum -M VRFY -U users.txt -t {target}` |
| MySQL | 3306 | nmap scripts | `nmap -p3306 --script mysql-* {target}` |
| RDP | 3389 | nmap scripts | `nmap -p3389 --script rdp-* {target}` |
| SNMP | 161 | snmpwalk | `snmpwalk -c public -v1 {target}` |
| LDAP | 389 | ldapsearch | `ldapsearch -x -h {target} -b "dc=domain,dc=com"` |

---

## Command Construction

### Variable Substitution

Commands use these variables:

| Variable | Source | Example |
|----------|--------|---------|
| `{target}` | scope.md | 10.10.10.5 |
| `{domain}` | scope.md | example.com |
| `{url}` | recon.md | http://10.10.10.5 |
| `{port}` | recon.md | 80 |
| `{user}` | loot/creds.md | admin |
| `{pass}` | loot/creds.md | password123 |
| `{wordlist}` | config | /usr/share/wordlists/dirb/common.txt |
| `{lhost}` | config | attacker IP |
| `{lport}` | config | 4444 |

### Command Templates

```python
# Pseudocode for command construction

def construct_command(tool, context):
    template = get_template(tool)
    
    # Substitute variables
    command = template.replace("{target}", context.target)
    command = command.replace("{url}", context.url)
    command = command.replace("{port}", context.port)
    # ... etc
    
    # Add output redirection
    command = f"{command} | tee {context.output_dir}/{tool}_output.txt"
    
    return command

# Example
template = "nmap -sC -sV -p{port} {target}"
context = {target: "10.10.10.5", port: "80,443,22"}
result = "nmap -sC -sV -p80,443,22 10.10.10.5 | tee evidence/raw_output/nmap_output.txt"
```

---

## Execution Methods

### Method 1: Direct Shell

```bash
# Bot constructs and executes directly
nmap -sC -sV 10.10.10.5 -oA targets/TARGET-001/evidence/nmap
```

### Method 2: Script Wrapper

```bash
#!/bin/bash
# run_tool.sh - Wrapper for consistent execution

TOOL=$1
TARGET=$2
OUTPUT_DIR=$3

case $TOOL in
  nmap)
    nmap -sC -sV $TARGET -oA $OUTPUT_DIR/nmap
    ;;
  gobuster)
    gobuster dir -u http://$TARGET -w /usr/share/wordlists/dirb/common.txt -o $OUTPUT_DIR/gobuster.txt
    ;;
  *)
    echo "Unknown tool: $TOOL"
    exit 1
    ;;
esac
```

### Method 3: Python Subprocess

```python
import subprocess

def execute_tool(command, output_file):
    """Execute tool and capture output"""
    try:
        result = subprocess.run(
            command,
            shell=True,
            capture_output=True,
            text=True,
            timeout=300  # 5 min timeout
        )
        
        # Save output
        with open(output_file, 'w') as f:
            f.write(result.stdout)
            if result.stderr:
                f.write("\n--- STDERR ---\n")
                f.write(result.stderr)
        
        return {
            'success': result.returncode == 0,
            'output': result.stdout,
            'error': result.stderr,
            'code': result.returncode
        }
        
    except subprocess.TimeoutExpired:
        return {'success': False, 'error': 'Timeout'}
    except Exception as e:
        return {'success': False, 'error': str(e)}
```

---

## Output Parsing

### Nmap Output Parsing

```python
def parse_nmap(output):
    """Extract open ports and services from nmap output"""
    findings = []
    
    for line in output.split('\n'):
        # Match: 22/tcp open ssh OpenSSH 8.2p1
        if '/tcp' in line and 'open' in line:
            parts = line.split()
            port = parts[0].split('/')[0]
            service = parts[2] if len(parts) > 2 else 'unknown'
            version = ' '.join(parts[3:]) if len(parts) > 3 else ''
            
            findings.append({
                'port': port,
                'service': service,
                'version': version
            })
    
    return findings

# Example output:
# [{'port': '22', 'service': 'ssh', 'version': 'OpenSSH 8.2p1'},
#  {'port': '80', 'service': 'http', 'version': 'Apache 2.4.49'}]
```

### Gobuster Output Parsing

```python
def parse_gobuster(output):
    """Extract discovered paths from gobuster output"""
    paths = []
    
    for line in output.split('\n'):
        # Match: /admin (Status: 200) [Size: 1234]
        if '(Status:' in line:
            path = line.split()[0]
            status = line.split('Status: ')[1].split(')')[0]
            
            paths.append({
                'path': path,
                'status': status
            })
    
    return paths
```

### LinPEAS Output Parsing

```python
def parse_linpeas(output):
    """Extract high-value findings from linpeas"""
    findings = {
        'suid': [],
        'sudo': [],
        'creds': [],
        'writable': []
    }
    
    current_section = None
    
    for line in output.split('\n'):
        # Track sections
        if 'SUID' in line:
            current_section = 'suid'
        elif 'Sudo' in line:
            current_section = 'sudo'
        elif 'password' in line.lower():
            findings['creds'].append(line.strip())
        
        # Capture highlighted findings (linpeas uses colors)
        if '99%' in line or 'PE' in line:  # High probability privesc
            if current_section:
                findings[current_section].append(line.strip())
    
    return findings
```

---

## Error Handling

### Error Types

| Error | Cause | Response |
|-------|-------|----------|
| `Command not found` | Tool not installed | Log, try alternative |
| `Connection refused` | Port closed/filtered | Log, continue |
| `Permission denied` | Need root/sudo | Escalate or skip |
| `Timeout` | Target slow/down | Retry with longer timeout |
| `No route to host` | Network issue | Check scope, retry |

### Error Handling Logic

```python
def handle_error(error, tool, context):
    """Determine how to handle tool execution errors"""
    
    if 'not found' in error:
        # Tool not installed
        alt_tool = get_alternative(tool)
        if alt_tool:
            return {'action': 'retry', 'tool': alt_tool}
        else:
            return {'action': 'skip', 'reason': 'No alternative available'}
    
    elif 'Connection refused' in error:
        # Port not open
        return {'action': 'skip', 'reason': 'Port closed'}
    
    elif 'Permission denied' in error:
        # Need elevated privs
        return {'action': 'escalate', 'reason': 'Needs root'}
    
    elif 'timed out' in error.lower():
        # Timeout - retry with longer timeout
        return {'action': 'retry', 'timeout': context.timeout * 2}
    
    else:
        # Unknown error
        return {'action': 'log', 'error': error}
```

### Retry Logic

```python
def execute_with_retry(command, max_retries=3):
    """Execute command with automatic retry"""
    
    for attempt in range(max_retries):
        result = execute_tool(command)
        
        if result['success']:
            return result
        
        # Exponential backoff
        wait_time = 2 ** attempt
        time.sleep(wait_time)
        
        log(f"Retry {attempt + 1}/{max_retries} after {wait_time}s")
    
    return {'success': False, 'error': 'Max retries exceeded'}
```

---

## Output Management

### File Naming Convention

```
evidence/raw_output/
├── {tool}_{timestamp}.txt       # Raw output
├── {tool}_{timestamp}_parsed.md # Parsed findings
└── {tool}_{timestamp}_error.txt # Errors (if any)

Example:
├── nmap_20260205_003000.txt
├── nmap_20260205_003000_parsed.md
├── gobuster_20260205_003500.txt
└── gobuster_20260205_003500_parsed.md
```

### Output Template

```markdown
# Tool Output: {tool}

## Execution Details
- **Command:** `{command}`
- **Timestamp:** {timestamp}
- **Duration:** {duration}
- **Exit Code:** {code}

## Raw Output
```
{raw_output}
```

## Parsed Findings
{parsed_findings}

## Errors
{errors_if_any}
```

---

## Tool Chains

### Web Enumeration Chain

```
whatweb → gobuster → nikto → nuclei
   │          │         │        │
   ▼          ▼         ▼        ▼
Tech stack  Dirs    Vulns    CVEs
```

**Execution:**
```bash
# 1. Identify technology
whatweb $URL | tee evidence/whatweb.txt

# 2. Directory brute force
gobuster dir -u $URL -w /usr/share/wordlists/dirb/common.txt -o evidence/gobuster.txt

# 3. Vulnerability scan
nikto -h $URL -o evidence/nikto.txt

# 4. CVE detection
nuclei -u $URL -t cves/ -o evidence/nuclei.txt
```

### SMB Enumeration Chain

```
crackmapexec → enum4linux → smbclient → smbmap
      │             │            │          │
      ▼             ▼            ▼          ▼
  Version      Users/Shares   List files  Permissions
```

### Full Port Scan Chain

```
rustscan (fast) → nmap (detailed) → service-specific
       │                │                  │
       ▼                ▼                  ▼
   Open ports      Versions           Deep enum
```

---

## Timeouts

| Tool | Default Timeout | Max Timeout |
|------|-----------------|-------------|
| nmap (quick) | 5 min | 15 min |
| nmap (full) | 30 min | 2 hours |
| gobuster | 10 min | 30 min |
| nikto | 15 min | 45 min |
| sqlmap | 20 min | 1 hour |
| hydra | 30 min | 2 hours |

---

## Task List

- [x] Define execution flow
- [x] Create tool selection matrix
- [x] Document command construction
- [x] Define output parsing
- [x] Document error handling
- [x] Define tool chains
- [ ] Implement Python execution wrapper
- [ ] Create parser for each major tool
- [ ] Test with real tool outputs

---

*Execute with precision.*
