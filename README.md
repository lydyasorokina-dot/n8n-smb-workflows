# n8n SMB Workflows (Sanitized Examples)

Practical **n8n** workflow templates for small and mid-sized businesses (10-100 people) - covering e-commerce, wholesale, accounting checks, field service operations, sales and CRM.

Every workflow in this repository is built around the same principles used at [**Elivance**](https://elivance.eu):
- **Human-in-the-loop** - AI and automation prepare drafts and handle routine steps; a person approves exceptions and high-impact actions.
- **Zero personal or client data** - All credentials, webhook IDs, emails, and domains are anonymized placeholders for safe public inspection.
- **Visual overview included** - Each folder includes a full canvas diagram (`workflow.png`) so you can inspect the logic directly on GitHub before importing `workflow.json`.

## Workflows in this repository

| Workflow | Category | Nodes |
| :--- | :--- | :---: |
| [Supplier Price List to Shopify (with Human Approval)](./01-supplier-price-list-to-shopify/) | E-commerce & Wholesale | 37 |
| [Low-Stock Detection and Supplier PO Approval](./02-stock-reorder-approval/) | E-commerce & Wholesale | 27 |
| [Shopify Orders and Payouts to QuickBooks Nightly Check](./03-shopify-orders-to-quickbooks-check/) | Finance & Accounting | 30 |
| [Supplier Invoice Verification](./04-supplier-invoice-check/) | Finance & Accounting | 27 |
| [Calls and Web Leads Answered in a Minute](./05-field-service-calls-and-leads/) | Field Service & Trades | 51 |
| [Completed Field Job to Invoice Draft](./06-field-service-job-to-invoice/) | Field Service & Trades | 55 |
| [Field Service Route Planning and Timesheet](./07-field-service-routes-and-timesheet/) | Field Service & Trades | 57 |
| [Order Email to QuickBooks Draft (with Approval)](./08-email-order-to-quickbooks-draft/) | E-commerce & Wholesale | 29 |
| [Website Lead to CRM, Without Duplicates](./09-website-lead-to-crm/) | Sales & CRM | 11 |
| [Weekly Owner Digest: CRM to Telegram and Email](./10-weekly-owner-digest/) | Sales & CRM | 11 |
| [Personal PDF Report by Email](./11-personal-pdf-report-by-email/) | Marketing & Lead Generation | 13 |

## How to use

1. Open any workflow folder above to inspect the visual diagram (`workflow.png`) and logic summary.
2. Import `workflow.json` into your own n8n instance (**Workflows -> Import from File**).
3. Connect your own credentials and test on sample data before enabling any schedule or webhook trigger.

## Disclaimer

These workflows are sanitized demo templates provided as-is under the MIT License. They do not include customer data, live keys, or legal/tax/compliance guarantees.

---

Built by **Lidia Sorokina** at [**Elivance**](https://elivance.eu) (Elivance Tmi, Lappeenranta, Finland).  
[Website](https://elivance.eu) · [Schedule a free 30-minute call](https://cal.com/elivance/intro-call) · [LinkedIn](https://www.linkedin.com/in/ai-adoption-advisor) · [hello@elivance.eu](mailto:hello@elivance.eu)
