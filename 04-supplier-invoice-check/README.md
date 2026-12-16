# Supplier Invoice Verification

**Category:** Finance & Accounting · **Nodes:** 27 · **Data:** Sanitized example data only

![n8n workflow overview](./workflow.png)

## What this workflow does

Reads incoming supplier invoices, extracts line items, compares prices and quantities against purchase orders or expected rates, and routes exceptions for review.

## Where the human check happens

Any price or quantity variance is flagged for a person before approval or posting into accounting.

## How to inspect or import in n8n

1. Download [`workflow.json`](./workflow.json).
2. In your n8n instance, open **Workflows -> Add workflow -> Import from File** and select `workflow.json`.
3. Replace the placeholder credentials (`anthropicApi`, `gmailOAuth2`, `googleDriveOAuth2Api`, `googleSheetsOAuth2Api`, `quickBooksOAuth2Api`, `slackOAuth2Api`) and any `example.com` / `$vars` placeholders with your own test accounts before running.

## Notes

- All credentials, webhook IDs, emails, and store/company references in `workflow.json` are placeholders.
- This template is published for inspection and educational reference; adapt and test on non-production data first.

---

Need a similar workflow adapted to your own CRM, shop, or accounting tools for a fixed price?  
Visit [elivance.eu](https://elivance.eu) or [schedule a free 30-minute intro call](https://cal.com/elivance/intro-call).
