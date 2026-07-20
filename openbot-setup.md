---
created: 2026-02-04
updated: 2026-02-04
type: guide
status: active
tags: [openbot, ai-agent, setup, enterprise, python]
owner: SirSote
---

# OpenBot Setup Guide

> Complete guide to setting up OpenBot - low-code AI agent development platform.
> **GitHub:** https://github.com/openbot-chat/openbot-server

---

## What is OpenBot?

OpenBot is an enterprise-grade AI agent platform that:
- Visual drag-and-drop workflow designer
- Supports GPT, Claude, Llama3, Grok, DeepSeek
- Enterprise-ready RAG pipelines
- Multi-modal (text, voice, images, video)
- Private model deployment via Kubernetes

**Best for:** Business chatbots, customer service, enterprise deployments

---

## System Requirements

| Requirement | Value |
|-------------|-------|
| **Python** | 3.8 or higher |
| **Package Manager** | Poetry |
| **Docker** | Optional but recommended |
| **Database** | PostgreSQL (via Alembic) |

---

## Installation Steps

### Step 1: Clone Repository

```bash
cd ~/Projects
git clone https://github.com/openbot-chat/openbot-server.git
cd openbot-server
```

### Step 2: Install Dependencies

```bash
# Install Poetry if not installed
curl -sSL https://install.python-poetry.org | python3 -

# Install project dependencies
poetry install
poetry shell
```

### Step 3: Set Up Database

```bash
# Run migrations
alembic upgrade head

# Create new migration (if needed)
alembic revision -m "init"
```

### Step 4: Configure Environment

Create `.env` file:

```bash
# AI Provider Keys
ANTHROPIC_API_KEY=sk-ant-api03-your-key-here
OPENAI_API_KEY=sk-your-key-here

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/openbot

# Optional: HuggingFace for private models
HUGGINGFACE_TOKEN=hf_your_token_here
```

### Step 5: Start Application

```bash
cd app
python3 main.py
```

### Step 6: Start Celery Worker (Background Tasks)

```bash
poetry run celery -A tasks.celery_worker worker -l info -Q tasks-load-datasource
```

---

## Docker Deployment

### Build Images

```bash
# Build API server
docker buildx build --platform linux/amd64 -t openbot-api .

# Build Celery worker
docker build -f celery.Dockerfile -t openbot-celery-worker .
```

### Docker Compose

```yaml
version: '3.8'
services:
  api:
    image: openbot-api
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/openbot
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
    depends_on:
      - db
      - redis

  celery:
    image: openbot-celery-worker
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/openbot
    depends_on:
      - db
      - redis

  db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=openbot
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7

volumes:
  postgres_data:
```

Run:

```bash
docker-compose up -d
```

---

## Key Features

### 1. Multi-Model Support

| Model | Provider | Config |
|-------|----------|--------|
| GPT-4 | OpenAI | `openai/gpt-4` |
| Claude | Anthropic | `anthropic/claude-3-opus` |
| Llama 3 | HuggingFace | `meta-llama/llama-3-70b` |
| Grok | xAI | `xai/grok-1` |
| DeepSeek | DeepSeek | `deepseek/deepseek-v2` |

### 2. RAG Pipeline

Automated document processing:
- PDF crawling and parsing
- HTML extraction
- Vector database storage
- Semantic search

### 3. Visual Workflow Designer

- 200+ pre-built templates (coming soon)
- Drag-and-drop interface
- Conditional logic
- API integrations

### 4. Multi-Channel Publishing

| Channel | Integration |
|---------|-------------|
| Web | iframe, Web Components |
| Telegram | Bot API |
| Discord | Bot API |
| WeChat | Official Account |
| WhatsApp | Business API |
| DingTalk | Robot |
| Lark | Bot |

### 5. Enterprise Observability

- Real-time latency monitoring (<200ms avg)
- Token consumption analytics
- Error tracking
- A/B testing dashboard

---

## API Endpoints

Base URL: `http://localhost:8000`

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/chat` | POST | Send message to agent |
| `/api/agents` | GET | List all agents |
| `/api/agents/{id}` | GET | Get agent details |
| `/api/workflows` | GET | List workflows |

### Example: Chat with Agent

```bash
curl -X POST http://localhost:8000/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "agent_id": "your-agent-id",
    "message": "Hello, how can you help me?",
    "session_id": "user-123"
  }'
```

---

## Creating Your First Agent

### Via API

```python
import requests

agent_config = {
    "name": "Customer Support Bot",
    "model": "anthropic/claude-3-opus",
    "system_prompt": """You are a helpful customer support agent.
    Be friendly, professional, and resolve issues efficiently.""",
    "temperature": 0.7,
    "max_tokens": 1000
}

response = requests.post(
    "http://localhost:8000/api/agents",
    json=agent_config
)

print(response.json())
```

### Via Web UI

1. Open `http://localhost:8000` in browser
2. Click "Create Agent"
3. Fill in name, model, system prompt
4. Save and test

---

## Connecting to Telegram

1. Create bot with @BotFather
2. Get bot token
3. Configure in OpenBot:

```python
channel_config = {
    "type": "telegram",
    "token": "YOUR_BOT_TOKEN",
    "agent_id": "your-agent-id"
}

requests.post(
    "http://localhost:8000/api/channels",
    json=channel_config
)
```

4. Message your bot to test

---

## Kubernetes Deployment

For private model hosting:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openbot-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: openbot-api
  template:
    spec:
      containers:
      - name: api
        image: openbot-api:latest
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: openbot-secrets
              key: database-url
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Poetry not found | `curl -sSL https://install.python-poetry.org \| python3 -` |
| Database connection error | Check DATABASE_URL, ensure PostgreSQL running |
| Celery not processing | Check Redis is running |
| Model API error | Verify API keys in .env |

### Check Logs

```bash
# API logs
docker logs openbot-api

# Celery logs
docker logs openbot-celery-worker
```

---

## Related Files

- [[ai-agents-overview]] - Compare all options
- [[openclaw-setup]] - OpenClaw setup guide
- [[python-agent-script]] - Python examples
- [[workflows-and-options]] - Workflow templates

---

## Resources

- **GitHub:** https://github.com/openbot-chat/openbot-server
- **License:** MIT

---

*Created: 2026-02-04*
