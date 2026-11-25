# Subsection 1: ClickBites & CafeClicks AI Front-Desk Chatbots

Two sample brand configurations (*ClickBites* and *CafeClicks*) built on the same reusable **n8n LangChain AI Agent** architecture to answer cafe owner questions about menu photography, posters, Reels, and delivery platform visuals.

> **Sample Configuration:** All brand names, phone numbers, emails, and pricing (`Rs 15,000 setup + Rs 3,000/month`) are sample demo values.

## Architecture

```mermaid
flowchart LR
    A["Chat Trigger\n(Public Webhook / Streaming)"] --> B["AI Agent\n(20-FAQ System Prompt)"]
    C["Google Gemini\n(gemini-3.5-flash-lite)"] -.-> B
    D["Simple Memory\n(10-Message Window)"] -.-> B
    B --> E["Plain-Text Reply\n(2-3 Sentences, No Markdown)"]
```

## Variants Included

| Variant | File | Response Mode | Key Highlight |
| :--- | :--- | :--- | :--- |
| **ClickBites Chatbot** | [`clickbites-chatbot.json`](./clickbites-chatbot.json) | Standard | Strict plain-text guardrail (2–3 sentences, zero markdown/asterisks) |
| **CafeClicks Chatbot** | [`cafeclicks-chatbot.json`](./cafeclicks-chatbot.json) | Streaming | Branded streaming chat UI + lead-capture prompt |
