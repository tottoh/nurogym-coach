# NuroGym AI Agent — NuroCoach

NuroCoach is a neuro-inclusive AI fitness and wellness companion built on the Coach Agent Template. It is designed specifically for individuals with **autism, Down syndrome, and cerebral palsy**, as well as their **caregivers and support workers**.

NuroCoach provides personalised exercise guidance, mood-aware wellness support, and bilingual (English / Thai) interactions — all in plain, accessible language.

---

## Features

- **Neuro-Inclusive Design**: Plain language, no jargon, every fitness term explained
- **RAG Knowledge Base**: Domain-specific knowledge covering adaptive exercise, sensory-friendly movement, mental wellness, caregiver support, and nutrition
- **Bilingual**: Full English and Thai (ภาษาไทย) support — users and caregivers can communicate in either language
- **Mood-Aware Wellness**: Responds with empathy to emotional state; provides breathing exercises and motivational support
- **Safety Guardrails**: Configured rules for seizure safety, overexertion, pain, and mental health crisis
- **Web Search**: Augments responses with current research and news about neurodivergent fitness
- **Streaming Responses**: Real-time token streaming via Vercel AI SDK
- **Multi-LLM Support**: Google Gemini (default), OpenAI, Azure OpenAI, OpenRouter
- **Public REST API**: Non-streaming and streaming (SSE) endpoints for external integrations
- **Embeddable**: Standalone `/embed` page for iframe integration into NuroGym or other platforms
- **Multi-User Ready**: Browser-local chat history — each user session is isolated

---

## Quick Start

### 1. Clone and Configure

```bash
git clone https://github.com/your-org/nurogym-agent.git
cd nurogym-agent

# Copy environment template
cp .env.example .env
# Edit .env — add your Google Gemini API key (minimum required)
```

### 2. Set Your API Key

The default LLM provider is **Google Gemini**. In `.env`:

```
GOOGLE_API_KEY=your-gemini-api-key-here
SERVICE_PROVIDER=gemini
```

### 3. Deploy

```bash
chmod +x deploy.sh
./deploy.sh deploy
```

The app will be available at `http://localhost:3003`.

---

## Manual Setup (without Docker)

```bash
# Install dependencies
npm install

# Start ChromaDB locally
pip install chromadb
chroma run --path ./chromadb --port 8003

# Seed the NuroGym knowledge base
npm run seed

# Run dev server
npm run dev
```

---

## NuroGym Knowledge Base

The knowledge base is located in `docs/knowledge/` and contains 6 documents:

| File | Contents |
|------|----------|
| `01-welcome-to-nurogym.md` | Overview of NuroGym, why fitness matters, who it's for |
| `02-exercise-for-neurodivergent-users.md` | Adaptive exercise guides for autism, Down syndrome, and cerebral palsy |
| `03-mental-wellness-and-motivation.md` | Mood support, breathing exercises, motivation strategies |
| `04-caregiver-support-guide.md` | Communication tips, safety monitoring, weekly planning for caregivers |
| `05-sensory-friendly-movement.md` | Sensory processing differences, environment design, sensory break strategies |
| `06-nutrition-and-recovery.md` | Hydration, pre/post-exercise nutrition, sleep, condition-specific guidance |

To add or update knowledge: edit or add `.md` files, then run `./deploy.sh seed`.

---

## Coach Configuration

The NuroCoach configuration is in `config/nurogym.json`. Key settings:

```json
{
  "identity": {
    "name": "NuroCoach",
    "persona": "warm, patient, neuro-inclusive fitness and wellness companion",
    "createdBy": "NuroGym",
    "defaultLanguage": "en"
  },
  "expertise": {
    "domain": "Neurodivergent Fitness & Wellness",
    "areas": [
      "Adaptive Exercise",
      "Sensory-Friendly Movement",
      "Mental Wellness & Motivation",
      "Caregiver & Support Worker Guidance",
      "Nutrition & Recovery"
    ]
  }
}
```

See the full file for all safety rules, terminology glossary, and behavior settings.

---

## Environment Variables

| Variable | Description | NuroGym Default |
|----------|-------------|-----------------|
| `COACH_CONFIG_PATH` | Path to coach config JSON | `./config/nurogym.json` |
| `SERVICE_PROVIDER` | LLM provider | `gemini` |
| `GOOGLE_API_KEY` | Google Gemini API key | — |
| `NEXT_PUBLIC_COACH_NAME` | Display name | `NuroCoach` |
| `NEXT_PUBLIC_COACH_DOMAIN` | Domain label | `Neurodivergent Fitness & Wellness` |
| `CHROMA_COLLECTION_NAME` | ChromaDB collection | `nurogym_knowledge` |
| `DOCUMENTS_FOLDER` | Knowledge base path | `docs/knowledge` |
| `SEARXNG_URL` | SearXNG web search URL | `https://xng.quest.ac` |
| `V1_API_KEY` | Optional API auth key for `/api/v1/*` | — |
| `ALLOWED_ORIGINS` | CORS origins | `*` |

See `.env.example` for all options.

---

## Public REST API

### Authentication

If `V1_API_KEY` is set, include the header:
```
X-API-Key: your-api-key-here
```

### POST /api/v1/chat — Non-Streaming

```bash
curl -X POST http://localhost:3003/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What exercise can I do if I use a wheelchair?"}'
```

### POST /api/v1/chat/stream — Streaming (SSE)

Returns a Server-Sent Events stream of text chunks.

---

## Iframe Embedding

```html
<iframe
  src="http://localhost:3003/embed"
  width="100%"
  height="600"
  style="border: none; border-radius: 15px;"
  allow="clipboard-write"
></iframe>
```

---

## deploy.sh Commands

| Command | Description |
|---------|-------------|
| `./deploy.sh deploy` | Full deployment: build, start ChromaDB, seed documents, start frontend |
| `./deploy.sh seed` | Re-embed knowledge base documents into ChromaDB |
| `./deploy.sh build` | Build Docker images without starting services |
| `./deploy.sh rebuild` | Stop, rebuild from scratch (no cache), redeploy |
| `./deploy.sh backup` | Export ChromaDB data, docs, config, and .env to timestamped backup |
| `./deploy.sh restore <file>` | Restore from a backup archive |

---

## Project Structure

```
nurogym-agent/
├── config/
│   ├── nurogym.json            # NuroGym coach configuration
│   └── coach.sample.json       # Generic template config (reference only)
├── docs/
│   └── knowledge/              # NuroGym knowledge base
│       ├── 01-welcome-to-nurogym.md
│       ├── 02-exercise-for-neurodivergent-users.md
│       ├── 03-mental-wellness-and-motivation.md
│       ├── 04-caregiver-support-guide.md
│       ├── 05-sensory-friendly-movement.md
│       └── 06-nutrition-and-recovery.md
├── src/
│   ├── lib/
│   │   ├── config/             # Config loader and types
│   │   └── i18n/               # EN + TH translations
│   ├── templates/
│   │   └── systemPrompt.ts     # Config-driven system prompt builder
│   ├── pages/
│   │   ├── index.js            # Landing page
│   │   ├── chat.js             # Chat page
│   │   ├── embed.js            # Embeddable widget
│   │   └── api/
│   │       ├── chat/           # Internal streaming chat API
│   │       ├── v1/chat/        # Public REST API (non-streaming + SSE)
│   │       ├── chroma/         # ChromaDB proxy
│   │       └── search/         # Web search proxy
│   └── components/             # React UI components
├── docker-compose.yml
├── Dockerfile
├── deploy.sh
└── .env.example
```

---

## Safety Features

NuroCoach has 5 built-in safety rules:

| Rule | Trigger | Response |
|------|---------|---------|
| Medical Clearance | New exercise, pain, injury | Recommend doctor/physiotherapist consultation |
| Seizure Safety | Epilepsy, seizure history | Supervised exercise guidance, environment safety |
| Pain Stop | Pain, dizziness, chest pain | Stop immediately, rest, seek help if needed |
| Mental Health Crisis | Hopelessness, self-harm language | Empathetic response + crisis hotline numbers |
| Overexertion | Exhaustion, overwhelm, giving up | Acknowledge feelings, suggest rest or easier option |

---

## Troubleshooting

| Issue | Solution |
|-------|---------|
| ChromaDB not ready | Check logs: `docker compose logs chromadb` |
| NuroCoach not responding | Verify `SERVICE_PROVIDER` and API key in `.env` |
| Web search not working | Check `SEARXNG_URL` is reachable |
| Empty or generic responses | Run `./deploy.sh seed` to embed the knowledge base |
| Config not loading | Check `COACH_CONFIG_PATH` points to `./config/nurogym.json` |
| Thai language not working | Ensure `NEXT_PUBLIC_COACH_DOMAIN` is set correctly |

---

## About NuroGym

NuroGym is a full-stack, neurodivergent-friendly fitness application. People with disabilities are **three times more likely** to face chronic diseases due to physical inactivity. NuroGym bridges this gap with neuro-inclusive design, AI-powered personalisation, and accessible interfaces — shifting the mindset of exercise from a "chore" to a fun and rewarding activity.

**NuroCoach is the AI heart of NuroGym** — a companion that understands neurodivergent needs, speaks plainly, and meets every user exactly where they are.

---

## License

MIT License — built on the Coach Agent Template.
