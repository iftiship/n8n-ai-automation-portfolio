# Speed-to-Lead System (Notion)

An end-to-end **n8n** speed-to-lead automation that captures incoming leads, deduplicates against **Notion CRM**, scores intent with **DeepSeek AI**, sends branded **HTML Gmail replies** in seconds, runs **3-step automated follow-ups**, and alerts the owner on **Telegram**.

## Architecture

1. **Real-Time Lead Intake & Instant Reply**
   - Triggers via `POST /lead-intake` webhook or `Lead Form Trigger`.
   - Normalizes fields, validates email, and checks **Notion** for duplicates.
   - Scores intent (`0–100`), summarizes the lead, and drafts a personalized reply with **DeepSeek Chat**.
   - Sends a responsive **HTML email** via **Gmail** with a **Book a Call** CTA, updates Notion, and sends a **Telegram** alert for Hot leads (`score >= 70`).

2. **Automated Follow-ups + Stop Signals**
   - Runs **hourly (9 AM – 7 PM IST)** for Warm/Hot leads (`Intent != Low`) due for follow-up.
   - Sends up to **3 AI-written follow-ups** (Days 1, 3, 7) via **Gmail**.
   - Listens on `POST /lead-update` (supports **Cal.com** webhooks) for `booked`, `replied`, or `optout` signals to immediately stop future follow-ups.

3. **Ops, Error Alerts & Daily Report**
   - `errorTrigger` pings **Telegram** on any workflow failure.
   - Daily **9 PM IST** schedule summarizes today's leads (new, contacted, hot, booked, errors) to **Telegram**.

## Setup
1. Import [`workflow.json`](./workflow.json) into n8n.
2. Connect your **Notion**, **Gmail**, **Telegram**, and **DeepSeek** credentials.
3. Replace `YOUR_NOTION_DATABASE_ID`, `YOUR_TELEGRAM_CHAT_ID`, and `bookingLink` in **Normalize Lead** and **Extract Lead Fields**.
