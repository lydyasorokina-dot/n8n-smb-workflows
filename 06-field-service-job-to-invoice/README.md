# Completed Field Job to Invoice Draft

**Category:** Field Service & Trades · **Nodes:** 55 · **Data:** Sanitized example data only

![n8n workflow overview](./workflow.png)

## What this workflow does

Turns a technician's completed job form (hours, materials, notes) into a structured invoice draft in QuickBooks and prepares the customer follow-up.

## Where the human check happens

Invoices are prepared as drafts for verification before final sending when exceptions or custom items are present.

## How to inspect or import in n8n

1. Download [`workflow.json`](./workflow.json).
2. In your n8n instance, open **Workflows -> Add workflow -> Import from File** and select `workflow.json`.
3. Replace the placeholder credentials (`asanaApi`, `gmailOAuth2`, `googleDriveOAuth2Api`, `googleSheetsOAuth2Api`, `quickBooksOAuth2Api`, `slackOAuth2Api`, `twilioApi`) and any `example.com` / `$vars` placeholders with your own test accounts before running.

## Notes

- All credentials, webhook IDs, emails, and store/company references in `workflow.json` are placeholders.
- This template is published for inspection and educational reference; adapt and test on non-production data first.

---

Need a similar workflow adapted to your own CRM, shop, or accounting tools for a fixed price?  
Visit [elivance.eu](https://elivance.eu) or [schedule a free 30-minute intro call](https://cal.com/elivance/intro-call).
