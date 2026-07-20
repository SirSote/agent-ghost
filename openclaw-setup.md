---
created: 2026-02-04
updated: 2026-02-04
type: guide
status: active
tags: [openclaw, ai-agent, setup, personal-assistant]
owner: SirSote
---

# OpenClaw Setup Guide

> Complete guide to setting up OpenClaw - the viral open-source AI agent of 2026.
> **GitHub:** https://github.com/openclaw/openclaw
> **Docs:** https://docs.openclaw.ai

---

## What is OpenClaw?

OpenClaw is a personal AI assistant that:
- Runs locally on your devices (privacy-focused)
- Connects to WhatsApp, Telegram, Discord, Slack, Signal
- Can browse the web, fill forms, extract data
- Reads/writes files, runs shell commands
- Has voice support (ElevenLabs integration)

**Stats:** 145,000+ GitHub stars, 20,000+ forks

---

## System Requirements

| Requirement | Value |
|-------------|-------|
| **OS** | macOS, Linux, Windows (WSL2) |
| **Node.js** | Version 22 or higher |
| **Package Manager** | npm or pnpm (recommended) |

### Windows Users
WSL2 is **strongly recommended**. Native Windows is untested and problematic.

```bash
# Install WSL2 first, then run Linux steps inside WSL
wsl --install
```

---

## Installation Methods

### Method 1: One-Liner (Easiest)

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

This installs Node.js and everything automatically.

### Method 2: npm/pnpm Global Install

```bash
# Using npm
npm install -g openclaw@latest

# Using pnpm (recommended)
pnpm add -g openclaw@latest
```

### Method 3: From Source (Development)

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
pnpm ui:build
pnpm build
```

---

## Setup Steps

### Step 1: Run Onboarding Wizard

```bash
openclaw onboard --install-daemon
```

This wizard will configure:
- Gateway settings (local or remote)
- Authentication (API keys for Claude/GPT)
- Chat channels (WhatsApp, Telegram, etc.)
- Background daemon service

### Step 2: Add Your API Keys

You'll need at least one AI provider:

| Provider | Get Key At | Recommended Model |
|----------|------------|-------------------|
| **Anthropic** | console.anthropic.com | claude-opus-4-5 |
| **OpenAI** | platform.openai.com | gpt-4 |

### Step 3: Configure Channels

Choose which messaging platforms to connect:
- WhatsApp (scan QR code)
- Telegram (bot token)
- Discord (bot token)
- Slack (OAuth)
- Signal (signal-cli)

### Step 4: Start the Gateway

```bash
# Check status
openclaw gateway status

# Start manually if needed
openclaw gateway --port 18789 --verbose
```

Access dashboard at: `http://127.0.0.1:18789/`

---

## Configuration File

Location: `~/.openclaw/openclaw.json`

### Minimal Config

```json
{
  "agent": {
    "model": "anthropic/claude-opus-4-5"
  }
}
```

### Full Config Example

```json
{
  "agent": {
    "model": "anthropic/claude-opus-4-5",
    "workspace": "~/.openclaw/workspace"
  },
  "gateway": {
    "bind": "127.0.0.1",
    "port": 18789,
    "auth": {
      "mode": "password"
    }
  },
  "channels": {
    "whatsapp": {
      "enabled": true,
      "dm": {
        "policy": "pairing"
      }
    },
    "telegram": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN"
    }
  }
}
```

---

## CLI Commands

### Core Commands

| Command | Description |
|---------|-------------|
| `openclaw onboard` | Setup wizard |
| `openclaw gateway` | Start control plane |
| `openclaw agent --message "..."` | Direct agent invocation |
| `openclaw status` | Check status |
| `openclaw doctor` | Diagnostic checks |
| `openclaw update` | Update to latest version |

### Messaging Commands

```bash
# Send a message
openclaw message send --to +1234567890 --message "Hello!"

# Approve pairing request
openclaw pairing approve <channel> <code>
```

### In-Chat Commands (WhatsApp/Telegram)

| Command | What it does |
|---------|--------------|
| `/status` | Show session info |
| `/new` or `/reset` | Reset session |
| `/compact` | Summarize context |
| `/think high` | Set thinking depth |
| `/verbose on` | Toggle verbose output |

---

## Connecting WhatsApp

1. Start the gateway: `openclaw gateway`
2. Open WhatsApp on your phone
3. Go to Settings → Linked Devices → Link a Device
4. Scan the QR code shown in terminal
5. Test by sending yourself a message

**Note:** Use Node.js, not Bun. Bun has issues with WhatsApp.

---

## Connecting Telegram

1. Create a bot with @BotFather on Telegram
2. Get your bot token
3. Add token to config:

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN_HERE"
    }
  }
}
```

4. Restart gateway
5. Message your bot to test

---

## Security Settings

### DM Pairing Mode (Recommended)

Unknown senders must provide a pairing code before messages are processed:

```bash
# Approve a pairing request
openclaw pairing approve telegram ABC123
```

### Sandbox Mode

For group chats, run in Docker sandbox:

```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main"
      }
    }
  }
}
```

---

## Troubleshooting

### Check Health

```bash
openclaw doctor
openclaw health
```

### Common Issues

| Issue | Solution |
|-------|----------|
| WhatsApp not connecting | Use Node.js, not Bun |
| Gateway won't start | Check port 18789 is free |
| API key errors | Verify key in `~/.openclaw/` |
| Permission denied | Check Node.js version ≥22 |

### Logs

```bash
# View gateway logs
openclaw gateway --verbose

# Check daemon logs
journalctl -u openclaw  # Linux with systemd
```

---

## Next Steps

1. Connect your first channel (WhatsApp or Telegram)
2. Send a test message
3. Explore the `/help` command in chat
4. Set up voice with ElevenLabs (optional)
5. Create custom skills

---

## Related Files

- [[ai-agents-overview]] - Compare all options
- [[workflows-and-options]] - Workflow templates
- [[python-agent-script]] - Python examples

---

## Resources

- **GitHub:** https://github.com/openclaw/openclaw
- **Docs:** https://docs.openclaw.ai
- **Discord:** discord.gg/clawd
- **Website:** https://openclaw.ai

---

*Created: 2026-02-04*
