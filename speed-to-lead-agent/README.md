# Speed-to-Lead Agent (Notion + AI)

## Workflow Preview
<img width="1141" height="685" alt="Screenshot 2026-12-05 200249" src="https://github.com/user-attachments/assets/da7b9437-ebeb-44de-bb62-747958047c05" />

> **Design Principle:** Reply to every real lead in under 10 seconds, chase only Warm/Hot prospects, and stop the instant they book or reply.

## The Problem It Solves
Most inbound leads go cold because nobody replies fast enough:
1. **Slow First Reply:** Taking hours to reply kills conversion rates — prospects move on to competitors.
2. **Manual Follow-up Chaos:** Sales teams either forget to follow up with warm leads, or waste time chasing spam and people who already booked a call.

### Clear ROI
- **Under 10-second response time** (24/7) instead of hours of waiting.
- **Zero wasted emails or AI credits** — Cold/spam leads (`score < 40`) never enter the follow-up sequence, and booked/replied leads stop automatically.
- **100% CRM visibility** — Every lead is scored, summarized, and logged in Notion with instant Telegram alerts only for Hot buyers (`score >= 70`).

---

## How It Works
1. **Instant Intake & First Reply:** Captures leads from a webhook or form, skips duplicates, scores buying intent (`0–100`) with AI, sends a clean HTML email via Gmail with a **Book a Call** button, and pings Telegram if it's a Hot lead.
2. **Smart Follow-ups + Auto-Stop:** Checks Notion every hour (9 AM – 7 PM IST) and sends up to 3 tailored follow-ups (Days 1, 3, 7) to Warm/Hot leads — stopping automatically the moment they book (Cal.com), reply, or opt out.
3. **24/7 Ops & Daily Heartbeat:** Sends an instant Telegram alert if anything breaks, plus a daily 9 PM summary of new, hot, and booked leads.

---

## Tech Stack
- **Orchestration:** n8n (44 nodes, 3 color-coded stages)
- **AI Scoring & Writing:** DeepSeek Chat (`deepseek-v4.1-flash-1017`)
- **CRM & Tracking:** Notion Database (`Speed-to-Lead CRM`)
- **Email & Alerts:** Gmail (HTML templates) + Telegram Bot API

---

## Notion Setup (Required Database & Fields)

| Category | Fields |
|---|---|
| **Lead Info** | `Name` (Title), `Email`, `Phone`, `Source` (`Web Form`, `Instagram`, `Email`, `Telegram`, `Meta Ads`), `Message`, `Lead Key` |
| **AI & Status** | `Status` (`New`, `Contacted`, `Hot`, `Booked`, `Lost`, `Error`), `Score` (Number), `Intent` (`High`, `Medium`, `Low`), `AI Summary` |
| **Follow-up & Ops** | `Follow-up Step` (Number), `Last Contact` (Date), `Next Follow-up` (Date), `Replied` (Checkbox), `Opted Out` (Checkbox), `Error Note` |

## Known Limitations
- **Single-model AI:** Uses DeepSeek Chat with `retryOnFail` and a safe fallback email template if AI output fails to parse.
- **Webhook-based stop signals:** Relies on `POST /lead-update` (or Cal.com webhooks) to mark leads as `Booked`, `Replied`, or `Opted Out` rather than polling your inbox.

## Quick Setup
1. Import [`workflow.json`](./workflow.json) into n8n.
2. Create the Notion database above and connect your **Notion**, **Gmail**, **Telegram**, and **DeepSeek** credentials.
3. Replace `YOUR_NOTION_DATABASE_ID`, `YOUR_TELEGRAM_CHAT_ID`, `businessName`, and `bookingLink` in **Normalize Lead** and **Extract Lead Fields**.
