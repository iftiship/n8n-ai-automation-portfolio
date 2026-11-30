# InvoiceGuard: Invoice vs PO Checker

## Workflow Preview
<img width="1661" height="816" alt="IMG_20261130_131543" src="https://github.com/user-attachments/assets/c4e24e87-9bb5-475a-9d56-cde9ad00dd51" />

> **Design Principle:** AI reads the bill. Deterministic code checks the math against the PO. A human approves any mismatch.

## The Problem It Solves
Every week, finance and CA teams receive vendor invoices (as PDFs or photos) and have to verify each one before paying:
1. **Duplicate Bills:** *"Did we already process this exact invoice number?"*
2. **PO & GST Mismatches:** *"Do the vendor, taxable amount, GST rate/amount, and invoice total actually match the PO?"*

Checking this by hand is slow, and missing a duplicate bill or wrong GST calculation leaks money and causes compliance headaches.

I built this **21-node n8n + OpenAI + Airtable** agent to automate the check: it reads PDF or image invoices from Google Drive, compares **amount, GST, and vendor** against Purchase Orders in Airtable, verifies GST math (GST = taxable value × PO GST rate, and taxable + GST = total), auto-approves clean matches, and pings a human on **Telegram** with **1-tap `Approve / Reject`** buttons for any mismatch.

---

## How It Works
1. **Read the New Bill:** Watches Google Drive for PDF or photo invoices, extracts GST/PO fields with OpenAI, and normalizes the JSON.
2. **Check & Auto-Approve:** Checks Airtable for duplicates, validates vendor, amount (1% tolerance), and GST math against the PO, auto-approves clean matches, logs an audit trail, and closes the PO.
3. **Review Mismatches on Telegram:** Logs flagged bills, sends a 1-tap `Approve / Reject` card on Telegram, records the human decision in Airtable, and closes the PO if approved.

---

## Tech Stack
- **Orchestration:** n8n (21 functional nodes, 3 color-coded stages)
- **Document & Vision AI:** OpenAI (PDF & image Indian GST invoice extraction)
- **Database & Audit Trail:** Airtable (Invoices, Purchase Orders, Audit Log)
- **Intake & HITL Approval:** Google Drive + Telegram Bot API (`sendAndWait` approval)

---

## Airtable Setup (Required Tables & Fields)

| Table | Key Fields |
|---|---|
| **Purchase Orders** | `PO Number`, `Vendor`, `Amount`, `GST Rate`, `Status` (`Open` / `Closed`) |
| **Invoices** | `Invoice Number`, `Vendor`, `PO Number`, `Invoice Date`, `Taxable Value`, `GST Amount`, `Total Amount`, `Match Status`, `Flags`, `Reason`, `File Link`, `Decision`, `Received At`, `Decided At` |
| **Audit Log** | `Invoice Number`, `Action`, `Decision`, `Reason`, `Timestamp` |

## Known Limitations
- **Header-level PO matching:** Validates against one PO total (`Amount`) and `GST Rate`, not individual line-item SKUs.
- **Single-model extraction:** Uses OpenAI (`gpt-4o-mini`) with 2x retry (`retryOnFail`) and no secondary LLM fallback.
- **24-hour HITL timeout:** Telegram approval prompts auto-mark as `Expired` if unanswered after 24 hours.

## Quick Setup
1. Import [`workflow.json`](./workflow.json) into n8n.
2. Create the 3 Airtable tables above and connect your **Google Drive**, **OpenAI**, **Airtable**, and **Telegram** credentials.
3. Update the Drive folder ID, Airtable Base/Table IDs, and Telegram Chat ID to match your workspace.
