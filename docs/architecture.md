# System Architecture

## Overview

This Multi-Agent System (MAS) implements a **parent-child agent architecture** where a central orchestrator routes user requests to specialized child agents.

---

## Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    1. USER INPUT                                │
│              (Telegram text or voice message)                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    2. INPUT PROCESSING                          │
│                                                                 │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────┐ │
│   │   Telegram   │ ───► │   Switch     │ ───► │   Set Text   │ │
│   │   Trigger    │      │  (Voice/Text)│      │              │ │
│   └──────────────┘      └──────────────┘      └──────────────┘ │
│                                │                                │
│                                ▼ (if voice)                     │
│                       ┌──────────────┐                          │
│                       │  Transcribe  │                          │
│                       │    Audio     │                          │
│                       └──────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                 3. ULTIMATE ASSISTANT                           │
│                   (Orchestrator Agent)                          │
│                                                                 │
│   Model: GPT-5.2                                                │
│   Role: Analyze intent → Route to correct child agent           │
│                                                                 │
│   Available Tools:                                              │
│   • emailAgent    - Email operations                            │
│   • calendarAgent - Calendar operations                         │
│   • contactAgent  - Contact management                          │
│   • Newsletter    - Daily briefing                              │
│   • Think         - Self-reflection                             │
│   • Calculator    - Math operations                             │
│   • Tavily        - Web search                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│  CHILD AGENT 1   │ │  CHILD AGENT 2   │ │  CHILD AGENT N   │
│  (Email Agent)   │ │ (Calendar Agent) │ │    (etc...)      │
│                  │ │                  │ │                  │
│  Has own tools   │ │  Has own tools   │ │  Has own tools   │
│  (Gmail API)     │ │  (Calendar API)  │ │  (Various)       │
└──────────────────┘ └──────────────────┘ └──────────────────┘
          │                   │                   │
          └───────────────────┼───────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    4. RESPONSE HANDLING                         │
│                                                                 │
│   ┌──────────────┐      ┌──────────────┐                       │
│   │  Split Long  │ ───► │   Telegram   │ ───► User             │
│   │    Texts     │      │   Response   │                       │
│   └──────────────┘      └──────────────┘                       │
│                                                                 │
│   Handles Telegram's 4096 character limit by splitting         │
│   long messages into multiple parts.                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Design Decisions

### 1. Parent-Child Architecture
- **Parent (Orchestrator)**: Single entry point for all requests
- **Children (Specialists)**: Each agent focuses on one domain
- **Benefits**: Separation of concerns, easier maintenance, scalable

### 2. Model Selection Strategy
| Agent Type | Model | Rationale |
|------------|-------|-----------|
| Orchestrator | GPT-5.2 | Complex routing decisions |
| Email/Newsletter | GPT-5.2 | Quality writing needed |
| Calendar/Contact | GPT-4.1-mini | Simple tool routing |

### 3. Error Handling
- All agents use `onError: "continueErrorOutput"`
- Prevents single failures from crashing the entire workflow
- Graceful degradation with user-friendly error messages

### 4. Token Optimization
- System prompts are concise but comprehensive
- Mini models for simple routing tasks
- Large models reserved for synthesis/writing

---

## Data Flow Example

**User Request**: "Email John about the meeting tomorrow and add it to my calendar"

```
1. Telegram Trigger receives message
2. Ultimate Assistant parses intent:
   - Needs: Contact lookup + Email + Calendar
3. Calls contactAgent: "Find John's email"
   - Returns: john@example.com
4. Calls emailAgent: "Send email to john@example.com about meeting"
   - Returns: Email sent successfully
5. Calls calendarAgent: "Create meeting tomorrow"
   - Returns: Event created
6. Ultimate Assistant composes final response
7. Split Long Texts ensures Telegram limit
8. Response sent to user
```


