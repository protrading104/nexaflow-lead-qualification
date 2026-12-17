# NexaFlow — AI Lead Capture & Qualification

An n8n automation that turns inbound web-form leads into qualified, CRM-logged, follow-up-ready records — with a **Claude** agent doing the scoring and writing the reply. Built for a fictional B2B SaaS ("NexaFlow").

> 💼 **Available for hire — [see my services on Fiverr →](https://www.fiverr.com/protrading104)**

## What it does

1. 📝 **Capture** — a hosted web form collects consultation requests (name, work email, company, team size, needs, budget).
2. 🧠 **Qualify** — Claude scores the lead **Hot / Warm / Cold**, picks a recommended action, and drafts a personalized reply email referencing the lead's specific needs.
3. 🗂️ **Log to CRM** — appends the lead + AI verdict to a Google Sheets CRM.
4. ✉️ **Draft reply** — creates a ready-to-send Gmail draft (human reviews, then sends).
5. 🔔 **Notify** — pings the sales manager on Telegram with a formatted lead summary.

## Architecture

![NexaFlow architecture](diagram/architecture.png)

```
Web form (n8n Form Trigger)
      │
      ▼
  Qualify lead  ── Claude Sonnet ──►  JSON verdict
      │   (score, action, summary, email subject + body)
      ▼
  Parse AI response (Code node)
      ├──► Save to CRM      (Google Sheets)
      ├──► Draft email reply (Gmail draft)
      └──► Notify manager    (Telegram)
```

The AI returns a strict JSON object; a Code node parses it (with a safe fallback) and fans out to the three downstream actions in parallel.

## Demo

| The workflow in n8n | Result — form → CRM + Telegram |
|---|---|
| ![n8n workflow](screenshots/01-n8n-workflow.png) | ![Result](screenshots/02-result-sheet-telegram.png) |

### ▶️ Video walkthrough

https://github.com/user-attachments/assets/ce4691b7-eebf-40b1-98cd-616614e55e9b

Submit the lead form → within ~10 seconds a CRM row, a Gmail draft and a Telegram alert all appear. _(Full-length file: [media/demo.mp4](media/demo.mp4).)_

## Stack

- **n8n** (workflow automation)
- **Claude Sonnet** via LangChain agent node
- **n8n Form Trigger** (hosted lead form)
- **Google Sheets** (CRM)
- **Gmail** (draft replies)
- **Telegram** (manager notifications)

## Run the workflow

1. In n8n: **Workflows → Import from File** → [`workflow/nexaflow-lead-qualification.json`](workflow/nexaflow-lead-qualification.json).
2. Connect your own credentials (Anthropic, Google Sheets, Gmail, Telegram).
3. Replace the placeholders:
   - `REPLACE_SHEET_ID` → your Google Sheet ID (tab: `Leads`)
   - `REPLACE_TELEGRAM_CHAT_ID` → the manager's Telegram chat ID
4. Activate — the form URL from the trigger node is your live lead form.

> The exported JSON is **sanitized**: real sheet IDs, chat IDs and credentials are replaced with placeholders.

---
_Portfolio demo. "NexaFlow" is fictional; all data is sample data._
_Need an automation like this? → [My Fiverr profile](https://www.fiverr.com/protrading104)_
