# Subsection 5: Gadget & More — Customer Support RAG Drafts

A 21-node n8n RAG automation (`[Gadget & More] Gmail - Customer Support Drafts`) that indexes FAQ and policy knowledge into n8n's Simple Vector Store, monitors Gmail for incoming customer support emails (ignoring automated/no-reply senders), searches policy similarity scores, drafts grounded replies via a Gemini AI Agent (or creates a research fallback draft when no policy matches), labels drafted messages, and sends Gmail alerts on workflow errors.

> **Sanitized Export & No PDFs Included:** Credential IDs and personal email addresses have been replaced with safe placeholders. Reference FAQ/policy PDFs are intentionally **not** uploaded to this repo — supply your own store policies/FAQs inside `Prepare Policy Documents`.

---

## Architecture

```mermaid
flowchart TD
    subgraph INGEST["1. Policy Knowledge Ingestion (Manual)"]
        M1["Load Policy Knowledge\n(Manual Trigger)"] --> M2["Prepare Policy Documents\n(Code)"]
        M2 --> M3["Insert Policies into Vector Store\n(Simple Vector Store)"]
        M4["Gemini Embeddings (Insert)"] -.-> M3
        M5["Policy Document Loader"] -.-> M3
    end

    subgraph TRIAGE["2. Support Email Triage & Draft Creation"]
        T1["Watch Support Emails\n(Gmail Trigger)"] --> T2["Filter Out Automated & No-Reply"]
        T2 --> T3["Get Policy Similarity Scores\n(Vector Store Search)"]
        T3 --> T4{"Has Policy Match?"}
        T4 -- "Yes" --> T5["Support AI Agent (RAG)\n(Gemini + Vector Search + Structured Output)"]
        T5 --> T6{"Should Draft Reply?"}
        T6 -- "Yes" --> T7["Create Gmail Draft"]
        T4 -- "No" --> T8["Set Fallback Research Draft"]
        T8 --> T7
        T7 --> T9["Add 'Support-Drafted' Label\n(Gmail)"]
    end

    subgraph ERR["3. Error Handling"]
        E1["On Workflow Error\n(Error Trigger)"] --> E2["Send Error Alert\n(Gmail)"]
    end
```

---

## Nodes Breakdown (21 Nodes)

### Ingestion Pipeline (5 nodes)
| Node Name | Type | Role |
| :--- | :--- | :--- |
| **Load Policy Knowledge (Manual)** | `n8n-nodes-base.manualTrigger` | Manual trigger to re-index FAQs/policies anytime |
| **Prepare Policy Documents** | `n8n-nodes-base.code` | Prepares policy text chunks for vector ingestion |
| **Insert Policies into Vector Store** | `@n8n/n8n-nodes-langchain.vectorStoreInMemory` | Loads documents into n8n Simple Vector Store |
| **Gemini Embeddings (Insert)** | `@n8n/n8n-nodes-langchain.embeddingsGoogleGemini` | Generates embeddings via Gateway Credits / Gemini |
| **Policy Document Loader** | `@n8n/n8n-nodes-langchain.documentDefaultDataLoader` | Default document loader subnode |

### Support Triage & RAG Drafting (13 nodes)
| Node Name | Type | Role |
| :--- | :--- | :--- |
| **Watch Support Emails (Gmail)** | `n8n-nodes-base.gmailTrigger` | Monitors Gmail for unread customer support messages |
| **Filter Out Automated & No-Reply** | `n8n-nodes-base.filter` | Drops automated / `no-reply` notifications |
| **Get Policy Similarity Scores** | `@n8n/n8n-nodes-langchain.vectorStoreInMemory` | Checks policy similarity before invoking the agent |
| **Has Policy Match?** | `n8n-nodes-base.if` | Routes matched emails to RAG Agent; unmatched to fallback |
| **Support AI Agent (RAG)** | `@n8n/n8n-nodes-langchain.agent` | Drafts grounded replies strictly from indexed policies |
| **Google Gemini Chat Model** | `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` | Gemini LLM subnode (Gateway Credits) |
| **Search Policy Vector Store** | `@n8n/n8n-nodes-langchain.vectorStoreInMemory` | Agent tool querying indexed policy chunks |
| **Gemini Embeddings (Search)** | `@n8n/n8n-nodes-langchain.embeddingsGoogleGemini` | Query embedding subnode |
| **Structured Output Parser** | `@n8n/n8n-nodes-langchain.outputParserStructured` | Enforces structured reply output |
| **Should Draft Reply?** | `n8n-nodes-base.if` | Gates draft creation based on agent decision |
| **Set Fallback Research Draft** | `n8n-nodes-base.set` | Builds a safe "needs human review" draft when unmatched |
| **Create Gmail Draft** | `n8n-nodes-base.gmail` | Saves reply as a Gmail draft (never auto-sends) |
| **Add 'Support-Drafted' Label** | `n8n-nodes-base.gmail` | Labels handled messages to prevent duplicate drafts |

### Error Handling & Docs (3 nodes)
| Node Name | Type | Role |
| :--- | :--- | :--- |
| **On Workflow Error** | `n8n-nodes-base.errorTrigger` | Catches runtime errors inside this workflow |
| **Send Error Alert (Gmail)** | `n8n-nodes-base.gmail` | Sends alert email with error details |
| **Sticky Note 3188cdb1** | `n8n-nodes-base.stickyNote` | Canvas documentation card |

---

## Setup After Importing

1. Import [`gadget-more-customer-support-drafts.json`](./gadget-more-customer-support-drafts.json) into n8n.
2. Attach your **Gmail OAuth2** credential to all Gmail nodes (`Watch Support Emails`, `Create Gmail Draft`, `Add 'Support-Drafted' Label`, `Send Error Alert`).
3. Ensure **n8n Gateway Credits** or your own **Google Gemini API** credential is connected on the Gemini Chat & Embeddings nodes.
4. Put your own FAQ/policy content into `Prepare Policy Documents` and run `Load Policy Knowledge (Manual)` once to populate the vector store.
5. Replace `YOUR_EMAIL@example.com` in `Send Error Alert (Gmail)` with your alert email.
6. Create a Gmail label named `Support-Drafted` (or pick your preferred label ID in `Add 'Support-Drafted' Label`).
7. Toggle **Active / Publish** ON.

## Current n8n Cloud Link (Draft)
* **Workflow ID:** `Awnc9KfWRLgvpHDB` — [Open Workflow](https://karthik069.app.n8n.cloud/workflow/Awnc9KfWRLgvpHDB)
