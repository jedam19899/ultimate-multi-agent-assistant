# Agent Specifications

## 📧 Email Agent

**Model**: GPT-5.2-chat-latest  
**Workflow ID**: F1VFjX_1ZLNGx3FVvULip

### Capabilities
| Tool | Function |
|------|----------|
| Send Email | Send new emails with HTML formatting |
| Get Emails | Retrieve emails with filters (sender, limit) |
| Create Draft | Save email drafts |
| Email Reply | Reply to existing threads |
| Get Labels | List Gmail labels |
| Label Emails | Apply labels to messages |
| Mark Unread | Flag emails as unread |

### System Prompt Summary
- Professional HTML email formatting
- Signs off as "Jesse Dampare"
- Chains tools appropriately (Get Emails → then Label/Reply)

---

## 📅 Calendar Agent

**Model**: GPT-4.1-mini  
**Workflow ID**: eBbB4GdGsKMJjkqbasVvv

### Capabilities
| Tool | Function |
|------|----------|
| Create Event | Create solo calendar events |
| Create Event with Attendee | Create events with participants |
| Get Events | Retrieve events in date range |
| Update Event | Modify existing events |
| Delete Event | Remove events |

### System Prompt Summary
- Autonomous operation (no clarification questions)
- Default duration: 1 hour
- Uses correct tool based on attendee presence
- Current datetime awareness

---

## 👥 Contact Agent

**Model**: Uses parent's model (Gemini 2.0 Flash available)  
**Workflow ID**: JUmcWVMAYjcUf1Ix2Y3oR

### Capabilities
| Tool | Function |
|------|----------|
| Get Contacts | Search Airtable for contacts |
| Add or Update Contact | Upsert contacts (match on name) |

### Airtable Schema
| Field | Type |
|-------|------|
| name | String |
| email | String |
| phoneNumber | String |

### System Prompt Summary
- Handles partial information gracefully
- Offers to add contacts if not found
- Updates only mentioned fields

---

## 🗞️ Newsletter Agent

**Model**: GPT-5.2  
**Workflow ID**: 2QQbVAwMeE5SqUl7xNhU1

### Capabilities
| Tool | Source | Content |
|------|--------|---------|
| ai_news | Google News RSS | AI & Technology |
| business_news | Google News RSS | IPOs, Startups, Innovation |
| black_politics_news | Google News RSS | Civil Rights, Politics |
| african_news | Google News RSS | African Developments |
| arxiv_physics | arXiv API | Quantum, Nuclear, Astrophysics |
| arxiv_swipt | arXiv API | SWIPT Research (title search) |

### Output Format
```
MORNING BRIEFING

**AI & TECH**
[1 paragraph] (Source: publication)

**BUSINESS**
[1 paragraph] (Source: publication)

**BLACK POLITICS**
[1 paragraph] (Source: publication)

**AFRICAN NEWS**
[1 paragraph] (Source: Google News)

**PHYSICS**
[1 paragraph] (Source: arXiv)

**SWIPT RESEARCH**
[2 paper summaries] (Source: arXiv)

**FUN FACT: BLACK HISTORY & DIASPORA**
[1 paragraph, rotating daily through regions]
```

### Triggers
- **Scheduled**: Daily at 7:00 AM
- **On-demand**: Via Telegram request

---

## 🤖 Ultimate Assistant (Orchestrator)

**Model**: GPT-5.2  
**Workflow ID**: kbcB-EV0mW3mH6Z4laC8t

### Available Tools
| Tool | Target |
|------|--------|
| emailAgent | Email Agent workflow |
| calendarAgent | Calendar Agent workflow |
| contactAgent | Contact Agent workflow |
| Newsletter | Newsletter Agent workflow |
| Think | Self-reflection tool |
| Calculator | Math operations |
| Tavily | Web search |

### System Prompt Rules
1. Route to correct agent based on intent
2. For emails with names: lookup contact first
3. Always use Think tool to verify actions
4. Current datetime awareness
