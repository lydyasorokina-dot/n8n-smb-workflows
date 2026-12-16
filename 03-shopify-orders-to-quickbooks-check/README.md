# Shopify Orders and Payouts to QuickBooks Nightly Check

**Category:** Finance & Accounting · **Nodes:** 30 · **Data:** Sanitized example data only

![n8n workflow overview](./workflow.png)

## What this workflow does

Runs a nightly reconciliation between Shopify orders/payouts and QuickBooks Online, logs discrepancies to Google Sheets, alerts Slack, and sends a Monday summary.

## Where the human check happens

Mismatches are flagged with direct links to both systems for the bookkeeper or owner to review instead of forcing blind overwrites.

## How to inspect or import in n8n

1. Download [`workflow.json`](./workflow.json).
2. In your n8n instance, open **Workflows -> Add workflow -> Import from File** and select `workflow.json`.
3. Replace the placeholder credentials (`gmailOAuth2`, `googleSheetsOAuth2Api`, `quickBooksOAuth2Api`, `shopifyAccessTokenApi`, `slackOAuth2Api`) and any `example.com` / `$vars` placeholders with your own test accounts before running.

## Notes

- All credentials, webhook IDs, emails, and store/company references in `workflow.json` are placeholders.
- This template is published for inspection and educational reference; adapt and test on non-production data first.

---

Need a similar workflow adapted to your own CRM, shop, or accounting tools for a fixed price?  
Visit [elivance.eu](https://elivance.eu) or [schedule a free 30-minute intro call](https://cal.com/elivance/intro-call).
