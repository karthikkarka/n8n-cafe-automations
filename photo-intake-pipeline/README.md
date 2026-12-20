# Subsection 2: New Dish Photo Check (13-Node Google Sheets Automation)

When a cafe introduces a new dish, staff submit an n8n web form. This 13-node workflow prevents unphotographed items from being forgotten on Zomato or Swiggy.

## Architecture

```mermaid
flowchart TD
    A["Dish Photo Form\n(formTrigger)"] --> B{"Validate Name\nand Price > 0"}
    B -- "Invalid" --> C["Error Response"]
    B -- "Valid" --> D{"Photo Ready?"}
    D -- "No" --> E["Flag for Photo Visit"]
    E --> F["Append Row to Google Sheets"]
    F --> G["Read Waiting Dishes Queue"]
    G --> H["Return Confirmation + Pending Queue"]
    D -- "Yes" --> I["Instant Photo-Ready Confirmation"]
```

## File & Current n8n Cloud Link (Draft)
* [`new-dish-photo-check.json`](./new-dish-photo-check.json) — Exported 13-node n8n workflow (sanitized credential placeholder).
* **Workflow ID:** `z3OC8IsgnxKc9alh` — [Open Workflow](https://karthik069.app.n8n.cloud/workflow/z3OC8IsgnxKc9alh) (Draft)
