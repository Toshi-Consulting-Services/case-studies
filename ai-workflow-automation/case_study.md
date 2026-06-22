# AI & Workflow Automation — AI voice agents and a WhatsApp bot, orchestrated on self-hosted n8n

## Overview

This suite is a collection of production n8n workflows that put conversational AI on the two channels customers actually use: live phone calls and WhatsApp. Everything runs on a self-hosted n8n instance on a VPS, so credentials, chat memory, and lead data stay on infrastructure we control rather than a third-party SaaS.

The workflows combine several models and integrations, each chosen per task:

- **LLMs** — Groq (`lmChatGroq`) powers the low-latency WhatsApp assistant; OpenAI (`lmChatOpenAi`, `embeddingsOpenAi`) powers the sales agent, the calendar/helper agents, and the lead-summary pipeline.
- **Voice** — Vapi drives outbound and inbound phone calls, with n8n webhooks exposed as Vapi tool endpoints (invoice lookup, calendar booking) and the Phone Agent placing calls via the Vapi API.
- **Messaging** — WhatsApp Business Cloud (trigger + send), plus Facebook and Instagram webhook channels in the larger sales agent.
- **Data & memory** — Google Sheets and Airtable for logging/CRM, Postgres-backed and window-buffer chat memory, and a Supabase vector store for a sales-technique knowledge base.
- **MCP** — the sales agent exposes Airtable through MCP client tools (`mcpClientTool`) for list/read/execute operations.

## Problem Statement

Inbound leads decay fast, and most small businesses cannot staff a phone line and a chat inbox around the clock. The result is missed calls, slow replies, and bookings that never happen.

- **Speed-to-lead.** A lead that fills in a web form expects a near-instant response; a human callback hours later usually arrives after the prospect has moved on. [NEEDS CONFIRMATION]
- **24/7 coverage.** Calls and WhatsApp messages arrive outside business hours, when no agent is available to answer. [NEEDS CONFIRMATION]
- **Appointment booking friction.** Turning interest into a confirmed consultation requires checking a calendar and writing the lead into a CRM — manual steps that get skipped under load. [NEEDS CONFIRMATION]
- **The answer-rate problem.** With outbound voice, most dials go unanswered, so the automation has to be cheap and persistent enough to be worthwhile. [NEEDS CONFIRMATION]

These workflows address that by answering instantly on every channel, qualifying the lead, and writing it straight into the system of record.

## Case Study

### WhatsApp AI Bot

A focused 7-node workflow that gives a business a conversational WhatsApp presence:

1. **WhatsApp Trigger** (`whatsAppTrigger`) — fires on each inbound WhatsApp message.
2. **AI Agent** (`langchain.agent`) — the brain. Its system prompt casts it as a concise, WhatsApp-style assistant for **Toshi Consulting Services**, told to stay polite, offer a human handoff when unsure, and never invent prices, dates, or commitments.
3. **Groq Chat Model** (`lmChatGroq`) — the language model feeding the agent, chosen for fast responses.
4. **Conversation Memory** (`memoryBufferWindow`) — a sliding window so the agent remembers the recent thread.
5. **Get row(s) in sheet** (`googleSheetsTool`) — wired as an `ai_tool`, letting the agent read from a Google Sheet during a conversation.
6. **Send WhatsApp Reply** (`whatsApp`) — sends the agent's response back to the user.
7. **Log to Google Sheet** (`googleSheets`, append) — records every exchange with `timestamp`, `sender_number`, `sender_name`, `message_in`, and `ai_reply`.

The path is linear and auditable: trigger → agent (model + memory + sheet tool) → reply → log.

### Vapi Voice Agents

**Phone Agent** (10 nodes) is an outbound-call lead engine. A **Form Trigger** ("Contact form") collects Name, Phone number, "How can we help you", and a Website URL. The flow then enriches and dials:

- **Scrape website URL** → **Markdown** → **Find Linkedin URL** (Tavily search API) build context on the lead.
- A **Lead summary Agent** (OpenAI) condenses the enquiry, the result is written to **Airtable**, then an OpenAI step **Simplifies enquiry** and another **Formats the phone number**.
- An **HTTP Request** to `https://api.vapi.ai/call/phone` launches the Vapi voice call to the lead.

**Sales Agent w MCP** (63 nodes) is the flagship omnichannel agent for an auto-detailing business (PPF, ceramic coating, window tint). Highlights grounded in the export:

- **Multi-channel intake** — WhatsApp trigger plus Facebook and Instagram webhooks (with echo-filtering `If` nodes and a `Switch` to route message types), each paired with `respondToWebhook` responders.
- **Core AI Agent** on an OpenAI chat model, backed by **Postgres chat memory** and a **Supabase vector store** ("sales_technique_knowledge") for retrieval-augmented sales guidance.
- **Sub-agents as tools** (`toolWorkflow`) — a **Calendar Agent** ("schedule a consultation appointment… provide the attendee's email") and a **CRM Agent** ("take any action from CRM") that the main agent calls when it needs to book or update records.
- **Airtable CRM** via both native Airtable nodes (Get Lead, Create Contact) and **MCP client tools** (List/Read/Execute resources).

Supporting these are two dedicated **Vapi tool endpoints**: **Vapi Calendar** (webhook `smartpulse-agency-receptionist` → a Calendar Agent with Google Calendar Book/Update/Get/Cancel tools, a helper agent, and a calculator) and **Vapi Invoice** (webhook `smartpulse-smartInvoice` → HTTP call to a LeadConnector hook → respond), which the voice agent invokes mid-call.

## Screenshots

![WhatsApp bot workflow canvas](screenshots/01-whatsapp-bot-canvas.png)

![Sales Agent (Vapi voice) workflow canvas](screenshots/02-sales-agent-vapi-canvas.png)

![Phone agent workflow canvas](screenshots/03-phone-agent-canvas.png)
