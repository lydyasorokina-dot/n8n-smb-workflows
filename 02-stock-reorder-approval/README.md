# Low-Stock Detection and Supplier PO Approval

**Category:** E-commerce & Wholesale · **Nodes:** 27 · **Data:** Sanitized example data only

![n8n workflow overview](./workflow.png)

## What this workflow does

Checks store inventory against reorder thresholds, drafts supplier purchase orders, and sends each draft for human approval before emailing the supplier.

## Where the human check happens

Purchasing manager approves or holds every purchase order draft in Slack before any email is sent to a supplier.

## How to inspect or import in n8n

1. Download [`workflow.json`](./workflow.json).
2. In your n8n instance, open **Workflows -> Add workflow -> Import from File** and select `workflow.json`.
3. Replace the placeholder credentials (`gmailOAuth2`, `googleSheetsOAuth2Api`, `shopifyAccessTokenApi`, `slackOAuth2Api`) and any `example.com` / `$vars` placeholders with your own test accounts before running.

## Notes

- All credentials, webhook IDs, emails, and store/company references in `workflow.json` are placeholders.
- This template is published for inspection and educational reference; adapt and test on non-production data first.

---

Need a similar workflow adapted to your own CRM, shop, or accounting tools for a fixed price?  
Visit [elivance.eu](https://elivance.eu) or [schedule a free 30-minute intro call](https://cal.com/elivance/intro-call).
