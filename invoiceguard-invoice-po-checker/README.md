# InvoiceGuard: Invoice vs PO Checker

## Workflow Preview
<img width="1661" height="816" alt="IMG_20261130_131543" src="https://github.com/user-attachments/assets/c4e24e87-9bb5-475a-9d56-cde9ad00dd51" />

> **Design Principle:** AI reads the bill. Deterministic code checks the math against the PO. A human approves any mismatch.

## The Problem It Solves
Every week, finance and procurement teams receive vendor invoices (as PDFs or photos) and have to manually verify each one before paying:
1. **Duplicate Bills:** *"Did we already process this exact invoice number?"*
2. **PO Mismatches:** *"Does the vendor, PO number, and billed amount match what we actually ordered?"*

Checking this by hand is slow, and letting a mismatched or duplicate invoice slip through costs real money.

I built this **21-node n8n + OpenAI + Airtable** agent to automate the entire check: it reads incoming PDF or image invoices from Google Drive, compares them line-for-line against Purchase Orders in Airtable, auto-approves clean matches (and closes the PO), and pings a human on **Telegram** with **1-tap `Approve / Reject`** buttons whenever something looks off.

---

## How It Works (In Plain English)

1. **Read the New Bill (`New Invoice in Drive` → `Supported File?` → `Read PDF (AI)` / `Read Image (AI)` → `Clean AI Output`)**
   - Watches a Google Drive intake folder for new vendor bills, filters for supported file types, and downloads the file.
   - Routes PDFs and photos (`Is PDF?`) to the right OpenAI extractor (`Read PDF (AI)` vs `Read Image (AI)`), then standardizes the extracted invoice number, vendor, PO reference, and total amount (`Clean AI Output`).
2. **Check & Auto-Approve (`Find Duplicate` → `Find PO` → `Run Checks` → `All Good?`)**
   - Searches Airtable for duplicate invoice numbers (`Find Duplicate`) and looks up the matching Purchase Order (`Find PO`).
   - `Run Checks` validates vendor, amount, PO existence, and duplicate status deterministically in JavaScript.
   - **Clean match:** Saves the invoice as Approved (`Save as Approved`), writes an audit record (`Audit: Auto`), and marks the PO closed (`Close PO`).
3. **Review Mismatches on Telegram (`Save as Flagged` → `Ask on Telegram` → `Update Decision` → `Close PO (Manual)`)**
   - **Mismatch, missing PO, or duplicate:** Saves the bill as Flagged (`Save as Flagged`) and sends a **1-tap `Approve / Reject`** card to Telegram (`Ask on Telegram`).
   - Records the human decision in Airtable (`Update Decision` + `Audit: Human`) and closes the PO only if approved (`Approved & Has PO?` → `Close PO (Manual)`).

---

## Tech Stack
- **Orchestration:** n8n (21 functional nodes, 3 color-coded stages)
- **Document & Vision AI:** OpenAI (PDF text/vision + image invoice extraction)
- **Database & Audit Trail:** Airtable (Invoices, Purchase Orders, Audit Log)
- **Intake & HITL Approval:** Google Drive + Telegram Bot API (`sendAndWait` approval)

## Quick Setup
1. Import [`workflow.json`](./workflow.json) into n8n.
2. Connect your **Google Drive**, **OpenAI**, **Airtable**, and **Telegram** credentials.
3. Update the Drive folder ID, Airtable Base/Table IDs, and Telegram Chat ID to match your workspace.
