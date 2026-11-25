# n8n AI Chatbots & Cafe Automations

[![n8n](https://img.shields.io/badge/n8n-Cloud_Workflows-EA4B71?style=flat&logo=n8n&logoColor=white)](https://n8n.io/)
[![Gemini AI](https://img.shields.io/badge/LLM-Gemini_3.5_Flash_Lite-4285F4?style=flat&logo=google&logoColor=white)](https://ai.google.dev/)
[![Google Sheets](https://img.shields.io/badge/Integration-Google_Sheets_&_Gmail-34A853?style=flat&logo=googlesheets&logoColor=white)](https://workspace.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

A collection of **n8n AI chatbots and business workflow automations** built to automate front-desk customer Q&A, new-dish photography intake, and email notifications for small cafes and restaurants.

> **Note:** All business names (*ClickBites*, *CafeClicks*), contact numbers, emails, and pricing inside these workflows and `faq-knowledge-base.txt` are **sample demonstration configurations**. Credential IDs have been sanitized for safe import into any n8n instance.

---

## Subsections

### 1. [ClickBites & CafeClicks AI Front-Desk Chatbots](./chatbots/README.md)
* **Files:** [`chatbots/clickbites-chatbot.json`](./chatbots/clickbites-chatbot.json) & [`chatbots/cafeclicks-chatbot.json`](./chatbots/cafeclicks-chatbot.json)
* **What It Does:** Public customer-facing **n8n LangChain AI Agent** chatbots powered by `gemini-3.5-flash-lite` and a 10-message conversation memory window (`memoryBufferWindow`). Built from a single reusable 20-question FAQ knowledge base (`faq-knowledge-base.txt`), deployed across two sample brand variants (*ClickBites* standard chat & *CafeClicks* real-time streaming chat).

### 2. [New Dish Photo Check — 13-Node Intake & Google Sheets Pipeline](./photo-intake-pipeline/README.md)
* **File:** [`photo-intake-pipeline/new-dish-photo-check.json`](./photo-intake-pipeline/new-dish-photo-check.json)
* **What It Does:** A 13-node n8n web-form automation for cafe managers adding new menu items. Validates dish name & price, checks photo readiness, logs unphotographed dishes to Google Sheets, and dynamically reads back the waiting photoshoot queue.

### 3. [Form-to-Email Notification Pipeline](./notifications/README.md)
* **File:** [`notifications/form-to-email.json`](./notifications/form-to-email.json)
* **What It Does:** Lightweight trigger-to-action workflow connecting an n8n `formTrigger` directly to a Gmail OAuth2 dispatch node for instant lead/submission alerts.

---

## How to Import Into Your Own n8n Instance

1. Open n8n → **Workflows** → **Import from File**.
2. Select any `.json` file from `chatbots/`, `photo-intake-pipeline/`, or `notifications/`.
3. Attach your own **Google Gemini**, **Google Sheets OAuth2**, or **Gmail OAuth2** credentials in the flagged nodes.

---

## Related Repository

* **Menu Photo Board (Next.js + Supabase App):** [karthikkarka/menu-photo-board](https://github.com/karthikkarka/menu-photo-board)
* **PlateAndPost Platform:** [karthikkarka/PlateAndPost](https://github.com/karthikkarka/PlateAndPost)

---

## License

MIT License — Copyright (c) 2026 Karthik Karka. See [LICENSE](./LICENSE).
