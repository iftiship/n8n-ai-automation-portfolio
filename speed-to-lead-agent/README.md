# Speed-to-Lead Agent (Notion + AI)

## Workflow Preview
<img width="1141" height="685" alt="Screenshot 2026-12-05 200249" src="https://github.com/user-attachments/assets/da7b9437-ebeb-44de-bb62-747958047c05" />

> **Design Principle:** Code validates and deduplicates. AI scores intent and drafts the reply. Notion tracks every step, and Telegram alerts you when a hot lead lands or anything breaks.

## The Problem It Solves
Every inbound lead loses value the longer it sits unanswered:
1. **Slow First Response:** *"Who is going to reply to this form submission within 60 seconds?"*
2. **Dropped Follow-ups & Spam Waste:** *"Did we follow up with warm leads, and are we accidentally emailing spam or people who already booked?"*

Doing this manually is slow, and generic auto-responders feel robotic.

I built this **43-node n8n + DeepSeek + Notion + Gmail** agent to automate the entire lifecycle: it validates and deduplicates incoming leads, scores buying intent (`0–100`), sends a personalized **HTML Gmail reply** with a **Book a Call** button in under 10 seconds, runs a **3-step follow-up sequence** for Warm/Hot leads only, and stops automatically on booking, reply, or opt-out.

---

## How It Works
1. **Real-Time Lead Intake & Instant Reply:** Captures leads via `POST /lead-intake` webhook or `Lead Form Trigger`, validates the email, checks Notion for duplicates, scores intent (`0–100`) with DeepSeek, sends a branded HTML email via Gmail, and pings Telegram for Hot leads (`score >= 70`).
2. **Automated Follow-ups + Stop Signals:** Runs hourly (9 AM – 7 PM IST) for Warm/Hot leads (`Intent != Low`), sends up to 3 AI-written follow-ups (Days 1, 3, 7), and listens on `POST /lead-update` (supports Cal.com webhooks) for `booked`, `replied`, or `optout` signals to stop future emails.
3. **Ops, Error Alerts & Daily Report:** Pings Telegram immediately on any workflow error (`errorTrigger`) and sends a daily 9 PM IST summary report (new, contacted, hot, booked, errors) as a heartbeat.

---

## Tech Stack
- **Orchestration:** n8n (43 functional nodes, 3 color-coded stages)
- **AI Scoring & Copywriting:** DeepSeek Chat (`deepseek-v4.1-flash-1017`)
- **CRM & State:** Notion Database (`Speed-to-Lead CRM`)
- **Email & Alerts:** Gmail (responsive HTML templates) + Telegram Bot API

---

## Notion Setup (Required Database & Fields)

| Category | Fields |
|---|---|
| **Lead Info** | `Name` (Title), `Email`, `Phone`, `Source` (`Web Form`, `Instagram`, `Email`, `Telegram`, `Meta Ads`), `Message`, `Lead Key` |
| **AI & Status** | `Status` (`New`, `Contacted`, `Hot`, `Booked`, `Lost`, `Error`), `Score` (Number), `Intent` (`High`, `Medium`, `Low`), `AI Summary` |
| **Follow-up & Ops** | `Follow-up Step` (Number), `Last Contact` (Date), `Next Follow-up` (Date), `Replied` (Checkbox), `Opted Out` (Checkbox), `Error Note` |

## Known Limitations
- **Single-model AI:** Uses DeepSeek Chat with `retryOnFail` and a deterministic fallback template if JSON parsing fails (no secondary LLM provider).
- **Webhook-based stop signals:** Relies on `POST /lead-update` (or Cal.com webhooks) to mark leads as `Booked`, `Replied`, or `Opted Out` rather than polling your Gmail inbox.

## Quick Setup
1. Import [`workflow.json`](./workflow.json) into n8n.
2. Create the Notion database above and connect your **Notion**, **Gmail**, **Telegram**, and **DeepSeek** credentials.
3. Update `YOUR_NOTION_DATABASE_ID`, `YOUR_TELEGRAM_CHAT_ID`, `businessName`, and `bookingLink` in **Normalize Lead** and **Extract Lead Fields**.
