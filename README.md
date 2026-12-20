# n8n AI Chatbots & Cafe Automations

[![n8n](https://img.shields.io/badge/n8n-Cloud_Workflows-EA4B71?style=flat&logo=n8n&logoColor=white)](https://n8n.io/)
[![Gemini AI](https://img.shields.io/badge/LLM-Gemini_2.5_Flash-4285F4?style=flat&logo=google&logoColor=white)](https://ai.google.dev/)
[![Google Sheets](https://img.shields.io/badge/Integration-Google_Sheets_&_Gmail-34A853?style=flat&logo=googlesheets&logoColor=white)](https://workspace.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

A collection of **n8n AI chatbots and business workflow automations** built to automate front-desk customer Q&A, new-dish photography intake, urgent inbox triage, RAG-based customer support drafting, and email notifications.

> **Note:** All business names (*CafeClicks*, *Gadget & More*, *Agency*), contact numbers, emails, sheet IDs, and pricing inside these workflows and `faq-knowledge-base.txt` are **sample demonstration configurations**. Credential IDs, personal emails, and sheet IDs have been sanitized for safe public import into any n8n instance.

---

## Subsections

### 1. [CafeClicks AI Front-Desk Chatbot](./chatbots/README.md)
* **File:** [`chatbots/cafeclicks-chatbot.json`](./chatbots/cafeclicks-chatbot.json)
* **What It Does:** Public customer-facing **n8n LangChain AI Agent** chatbot powered by `models/gemini-2.5-flash` (n8n Gateway Credits) and a 5-message conversation memory window (`memoryBufferWindow`), using `lastNode` response mode and a 20-question FAQ knowledge base (`faq-knowledge-base.txt`).

### 2. [New Dish Photo Check — 13-Node Intake & Google Sheets Pipeline](./photo-intake-pipeline/README.md)
* **File:** [`photo-intake-pipeline/new-dish-photo-check.json`](./photo-intake-pipeline/new-dish-photo-check.json)
* **What It Does:** A 13-node n8n web-form automation for cafe managers adding new menu items. Validates dish name & price, checks photo readiness, logs unphotographed dishes to Google Sheets, and dynamically reads back the waiting photoshoot queue.

### 3. [Form-to-Email Notification Pipeline](./notifications/README.md)
* **File:** [`notifications/form-to-email.json`](./notifications/form-to-email.json)
* **What It Does:** Lightweight trigger-to-action workflow connecting an n8n `formTrigger` directly to a Gmail OAuth2 dispatch node for instant lead/submission alerts.

### 4. [Agency Urgent Gmail → Google Sheets Logger](./gmail-urgent-to-sheets/README.md)
* **File:** [`gmail-urgent-to-sheets/gmail-urgent-to-sheets.json`](./gmail-urgent-to-sheets/gmail-urgent-to-sheets.json)
* **What It Does:** Polls Gmail every 5 minutes for unread emails matching `subject:urgent`, formats metadata, appends rows to Google Sheets (retry 3×), marks each email as read, and includes a same-workflow Error Trigger alert to Gmail.

### 5. [Gadget & More — Customer Support RAG Drafts](./customer-support-drafts/README.md)
* **File:** [`customer-support-drafts/gadget-more-customer-support-drafts.json`](./customer-support-drafts/gadget-more-customer-support-drafts.json)
* **What It Does:** A 21-node RAG support automation that indexes FAQ/policy text into n8n's Simple Vector Store, monitors Gmail for customer support inquiries (filtering automated/no-reply senders), drafts grounded replies via a Gemini AI Agent (or a research fallback when no policy matches), labels drafted messages, and sends Gmail alerts on errors.

---

## How to Import Into Your Own n8n Instance

1. Open n8n → **Workflows** → **Import from File**.
2. Select any `.json` file from `chatbots/`, `photo-intake-pipeline/`, `notifications/`, `gmail-urgent-to-sheets/`, or `customer-support-drafts/`.
3. Replace sanitized placeholders (`REPLACE_WITH_YOUR_CREDENTIAL_ID`, `REPLACE_WITH_YOUR_SHEET_ID`, `YOUR_EMAIL@example.com`) with your own **Google Gemini** (or Gateway Credits), **Google Sheets OAuth2**, or **Gmail OAuth2** credentials and targets.

---

## Related Repositories

* **Menu Photo Board (Next.js + Supabase App):** [karthikkarka/menu-photo-board](https://github.com/karthikkarka/menu-photo-board)
* **PlateAndPost Platform:** [karthikkarka/PlateAndPost](https://github.com/karthikkarka/PlateAndPost)
* **AI Solution Engineering Portfolio:** [karthikkarka/ai-solution-engineering-portfolio](https://github.com/karthikkarka/ai-solution-engineering-portfolio)

---

## License

MIT License — Copyright (c) 2026 Karthik Karka. See [LICENSE](./LICENSE).
