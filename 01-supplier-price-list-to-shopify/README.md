# Supplier Price List to Shopify (with Human Approval)

**Category:** E-commerce & Wholesale · **Nodes:** 37 · **Data:** Sanitized example data only

![n8n workflow overview](./workflow.png)

## What this workflow does

Reads supplier CSV/Excel price lists from email or Google Drive, maps columns, calculates markup rules, applies small updates, and routes large price changes or new products for human approval in Slack.

## Where the human check happens

Large price moves, case-quantity changes, and new products wait for Approve / Hold in Slack before going live.

## How to inspect or import in n8n

1. Download [`workflow.json`](./workflow.json).
2. In your n8n instance, open **Workflows -> Add workflow -> Import from File** and select `workflow.json`.
3. Replace the placeholder credentials (`anthropicApi`, `gmailOAuth2`, `googleDriveOAuth2Api`, `googleSheetsOAuth2Api`, `shopifyAccessTokenApi`, `slackOAuth2Api`) and any `example.com` / `$vars` placeholders with your own test accounts before running.

## Notes

- All credentials, webhook IDs, emails, and store/company references in `workflow.json` are placeholders.
- This template is published for inspection and educational reference; adapt and test on non-production data first.

---

Need a similar workflow adapted to your own CRM, shop, or accounting tools for a fixed price?  
Visit [elivance.eu](https://elivance.eu) or [schedule a free 30-minute intro call](https://cal.com/elivance/intro-call).
