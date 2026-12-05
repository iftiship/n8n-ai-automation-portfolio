# Speed-to-Lead Agent (Notion + AI)

## Workflow Preview
<img width="1141" height="685" alt="Screenshot 2026-12-05 200249" src="https://github.com/user-attachments/assets/da7b9437-ebeb-44de-bb62-747958047c05" />

> **Design Principle:** Reply to every valid lead in under 10 seconds, chase only Warm/Hot prospects, and stop when they book, reply, or opt out.

## The Problem It Solves
Most inbound leads go cold because nobody replies fast enough:
1. **Slow First Reply:** Taking hours to reply kills conversion rates — prospects move on to competitors.
2. **Manual Follow-up Chaos:** Sales teams either forget to follow up with warm leads, or waste time chasing spam and people who already booked a call.

### Clear ROI
- **Under 10-second response time** (24/7) instead of hours of waiting.
- **No follow-ups or follow-up AI credits spent on cold leads** (`score < 40`), and follow-ups stop once a lead is marked booked, replied, or opted out.
- **Every valid lead is scored, summarized, and logged in Notion** with instant Hot-lead alerts on Telegram (`score >= 70`).

---

## How It Works
1. **Instant Intake & First Reply:** Captures leads from a webhook or form, skips invalid emails and duplicates, scores buying intent (`0–100`) with AI, sends a clean HTML email via Gmail with a **Book a Call** button, and sends an instant Hot-lead alert on Telegram.
2. **Smart Follow-ups + Stop Webhook:** Checks Notion every hour (9 AM – 7 PM IST) and sends up to 3 tailored follow-ups (Days 1, 3, 7) to Warm/Hot leads — stopping when `POST /lead-update` (or a Cal.com booking webhook with a matching email) marks them as booked, replied, or opted out.
3. **24/7 Ops & Daily Heartbeat:** Sends an instant Telegram alert on workflow errors (`errorTrigger`), plus a daily 9 PM summary of new, hot, and booked leads.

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
- **Webhook-based stop signals:** Replies aren't detected automatically — nothing watches your inbox, so `POST /lead-update` must be called (and Cal.com booking matching requires the booker's email to match the lead's form email).

## Quick Setup
1. Import [`workflow.json`](./workflow.json) into n8n.
2. Create the Notion database above, **share it with your n8n Notion connection**, and set `YOUR_NOTION_DATABASE_ID` in the **Notion nodes**.
3. Connect your **Notion**, **Gmail**, **Telegram**, and **DeepSeek** credentials.
4. Set `YOUR_TELEGRAM_CHAT_ID`, `businessName`, and `bookingLink` in **Normalize Lead** and **Extract Lead Fields**, plus `YOUR_TELEGRAM_CHAT_ID` in both **Ops Telegram nodes** (`Alert Owner - System Error` and `Send Daily Report`).
5. **Publish** the workflow so webhooks, scheduled follow-ups, error alerts, and the daily report run live.
