# Subsection 4: Agency — Urgent Gmail to Google Sheets Logger

A 7-node n8n automation (`[Agency] Gmail - Log Urgent Emails to Google Sheets`) that polls Gmail every 5 minutes for unread emails with `urgent` in the subject, logs them to Google Sheets with retry-on-fail, marks each processed email as read, and sends an error alert email via a same-workflow Error Trigger if any step fails.

> **Sanitized Export:** All credential IDs, the recipient email (`YOUR_EMAIL@example.com`), and the Google Sheet ID (`REPLACE_WITH_YOUR_SHEET_ID`) have been replaced with safe placeholders.

---

## Architecture

```mermaid
flowchart LR
    A["Watch Urgent Emails\n(Gmail Trigger: subject:urgent, unread, every 5 min)"] --> B["Format Email Fields\n(Message ID, Received At, From, Subject, Snippet, Thread ID)"]
    B --> C["Upsert Email Row\n(Google Sheets, retry 3x)"]
    C --> D["Mark Email Read\n(Gmail, retry 3x)"]

    E["On Workflow Error\n(Error Trigger)"] --> F["Send Error Alert\n(Gmail)"]
```

---

## Nodes Breakdown (7 Nodes)

| Node Name | Type | Key Configuration |
| :--- | :--- | :--- |
| **Watch Urgent Emails (Gmail)** | `n8n-nodes-base.gmailTrigger` | Polls every 5 minutes with filter `q: "subject:urgent"`, `readStatus: "unread"` |
| **Format Email Fields** | `n8n-nodes-base.set` | Maps `Message ID`, `Received At` (ISO), `From`, `Subject`, `Snippet`, `Thread ID` |
| **Upsert Email Row (Google Sheets)** | `n8n-nodes-base.googleSheets` | Appends row to Sheet1 (`autoMapInputData`, `retryOnFail: true`, `maxTries: 3`) |
| **Mark Email Read (Gmail)** | `n8n-nodes-base.gmail` | Marks handled message as read (`retryOnFail: true`, `maxTries: 3`) so it isn't logged twice |
| **On Workflow Error** | `n8n-nodes-base.errorTrigger` | Catches runtime errors in the same workflow |
| **Send Error Alert (Gmail)** | `n8n-nodes-base.gmail` | Sends alert email with workflow name, failed node, error message, and execution URL |
| **Sticky Note a837c912** | `n8n-nodes-base.stickyNote` | Canvas documentation card |

---

## Setup After Importing

1. Import [`gmail-urgent-to-sheets.json`](./gmail-urgent-to-sheets.json) into n8n.
2. Attach your **Gmail OAuth2** credential on `Watch Urgent Emails (Gmail)`, `Mark Email Read (Gmail)`, and `Send Error Alert (Gmail)`.
3. Attach your **Google Sheets OAuth2** credential on `Upsert Email Row (Google Sheets)` and select your own spreadsheet & tab (`Sheet1`) with columns: `Message ID`, `Received At`, `From`, `Subject`, `Snippet`, `Thread ID`.
4. Replace `YOUR_EMAIL@example.com` in `Send Error Alert (Gmail)` with your alert address.
5. Toggle **Active / Publish** ON to begin polling every 5 minutes.

## Current n8n Cloud Link (Draft)
* **Workflow ID:** `sLP7FWdCZV1MoLOK` — [Open Workflow](https://karthik069.app.n8n.cloud/workflow/sLP7FWdCZV1MoLOK)
