# 🤖 Ultimate Multi-Agent Assistant

A production-ready **Multi-Agent System** built with n8n that orchestrates specialized AI agents for personal productivity. This system demonstrates advanced AI agent design, workflow orchestration, and real-world integrations.

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--5.2-green)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20Integration-blue)

---

## 🎯 What It Does

Send a message via Telegram, and the system intelligently routes your request to the right specialist agent:

```
"Send an email to John about tomorrow's meeting and add it to my calendar"
```

The system will:
1. Look up John's email in Contacts
2. Draft and send a professional email
3. Create a calendar event
4. Confirm everything via Telegram

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         TELEGRAM                                │
│                      (User Interface)                           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ULTIMATE ASSISTANT                           │
│              (GPT-5.2 Orchestrator Agent)                       │
│                                                                 │
│   • Analyzes user intent                                        │
│   • Routes to specialized agents                                │
│   • Coordinates multi-step tasks                                │
└─────────────────────────────────────────────────────────────────┘
          │           │           │           │
          ▼           ▼           ▼           ▼
   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
   │  📧      │ │  📅      │ │  👥      │ │  🗞️     │
   │  EMAIL   │ │ CALENDAR │ │ CONTACT  │ │NEWSLETTER│
   │  AGENT   │ │  AGENT   │ │  AGENT   │ │  AGENT   │
   └──────────┘ └──────────┘ └──────────┘ └──────────┘
        │            │            │            │
        ▼            ▼            ▼            ▼
   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
   │  Gmail   │ │  Google  │ │ Airtable │ │ RSS/arXiv│
   │   API    │ │ Calendar │ │   CRM    │ │   APIs   │
   └──────────┘ └──────────┘ └──────────┘ └──────────┘
```

---

## 🤖 Agent Capabilities

| Agent | Model | Capabilities |
|-------|-------|--------------|
| **Ultimate Assistant** | GPT-5.2 | Intent routing, multi-step coordination |
| **Email Agent** | GPT-5.2-chat | Send, draft, reply, label, retrieve emails |
| **Calendar Agent** | GPT-4.1-mini | Create, update, delete events with attendees |
| **Contact Agent** | Gemini 2.0 Flash | Search, add, update contacts in Airtable |
| **Newsletter Agent** | GPT-5.2 | Daily briefing: AI, Business, Politics, Physics, SWIPT research |

---

## 📁 Repository Structure

```
ultimate-multi-agent-assistant/
├── workflows/                 # n8n workflow JSON files
│   ├── Multi Agent System Benefits.json
│   ├── 🤖Email Agent.json
│   ├── 🤖Calendar Agent.json
│   ├── 🤖Contact Agent.json
│   └── 🗞️Newsletter Agent.json
├── docs/
│   ├── architecture.md        # Detailed system design
│   └── agents.md              # Agent specifications
├── .env.example               # Required credentials template
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites
- [n8n](https://n8n.io/) (Cloud or self-hosted)
- OpenAI API key
- Gmail OAuth2 credentials
- Google Calendar OAuth2 credentials
- Airtable API token
- Telegram Bot token

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/jedam19899/ultimate-multi-agent-assistant.git
   ```

2. **Import workflows into n8n**
   - Open n8n
   - Go to Workflows → Import from File
   - Import each JSON from `workflows/`

3. **Configure credentials**
   - Set up OAuth2 for Gmail and Google Calendar
   - Add OpenAI API key
   - Configure Telegram bot
   - Connect Airtable base

4. **Publish the main workflow**
   - Enable "Multi Agent System Benefits"
   - Send a message to your Telegram bot!

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Avg. response time (simple) | ~5-10 seconds |
| Avg. response time (multi-agent) | ~15-30 seconds |
| Newsletter generation | ~60 seconds |
| Telegram message limit handling | ✅ Auto-split for long messages |

---

## 🛠️ Technical Highlights

- **Multi-agent orchestration** with parent/child workflow architecture
- **Model optimization** - Mini models for routing, large models for synthesis
- **Error handling** - Graceful degradation with `continueErrorOutput`
- **Token efficiency** - Optimized prompts for cost/speed balance
- **Message chunking** - Auto-splits long responses for Telegram's 4096 char limit

---

## 📄 License

MIT License - Feel free to use and modify for your own projects.

---

## 👤 Author

Built by **Jesse Dampare** as a demonstration of AI agent architecture and workflow automation.

[LinkedIn](https://www.linkedin.com/in/jesse-dampare-330866120) | [Email](mailto:damparejesse@gmail.com)
