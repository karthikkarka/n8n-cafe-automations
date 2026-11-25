# Subsection 3: Form-to-Email Notification Pipeline

A minimal n8n automation connecting a public web form trigger (`n8n-nodes-base.formTrigger`) directly to Gmail OAuth2 (`n8n-nodes-base.gmail`) for instant email alerts on new form submissions.

```mermaid
flowchart LR
    A["On Form Submission\n(formTrigger)"] --> B["Send Email Alert\n(Gmail OAuth2)"]
```

## File
* [`form-to-email.json`](./form-to-email.json) — Sanitized workflow JSON (`recipient@example.com` placeholder).
