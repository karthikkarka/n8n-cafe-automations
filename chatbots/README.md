# Subsection 1: CafeClicks AI Front-Desk Chatbot

A reusable **n8n LangChain AI Agent** front-desk chatbot configured for *CafeClicks* to answer cafe owner questions about menu photography, posters, Reels, and delivery platform visuals.

> **Sample Configuration:** All brand names, phone numbers, emails, and pricing (`Rs 15,000 setup + Rs 3,000/month`) are sample demo values.

## Architecture

```mermaid
flowchart LR
    A["Chat Trigger\n(Public Hosted Chat, lastNode)"] --> B["AI Agent\n(20-FAQ System Prompt)"]
    C["Google Gemini\n(gemini-2.5-flash)"] -.-> B
    D["Simple Memory\n(5-Message Window)"] -.-> B
    B --> E["Plain-Text Reply\n(2-3 Sentences)"]
```

## Workflow Included

| Name | File | Workflow ID | Response Mode | Key Highlight |
| :--- | :--- | :--- | :--- | :--- |
| **CafeClicks Chatbot** | [`cafeclicks-chatbot.json`](./cafeclicks-chatbot.json) | `41mPufEMbcowN2vS` | `lastNode` | Branded hosted chat UI + 20-FAQ prompt + lead-capture fallback |

## Current n8n Cloud Link (Draft)
* **CafeClicks Chatbot:** [Open Workflow](https://karthik069.app.n8n.cloud/workflow/41mPufEMbcowN2vS)

> **Note:** Uses `models/gemini-2.5-flash` via **n8n Gateway Credits** (no API key stored in JSON) and is saved as a draft ready to publish.
