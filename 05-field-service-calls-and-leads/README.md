# Calls and Web Leads Answered in a Minute

**Category:** Field Service & Trades · **Nodes:** 51 · **Data:** Sanitized example data only

![n8n workflow overview](./workflow.png)

## What this workflow does

Captures incoming web leads and missed calls, logs them to the tracker, sends a fast acknowledgement with a scheduling link, and alerts the team.

## Where the human check happens

Standard acknowledgements go out automatically within approved templates; follow-up calls and quotes are handled by a person.

## How to inspect or import in n8n

1. Download [`workflow.json`](./workflow.json).
2. In your n8n instance, open **Workflows -> Add workflow -> Import from File** and select `workflow.json`.
3. Replace the placeholder credentials (`anthropicApi`, `gmailOAuth2`, `googleCalendarOAuth2Api`, `googleSheetsOAuth2Api`, `slackOAuth2Api`, `twilioApi`) and any `example.com` / `$vars` placeholders with your own test accounts before running.

## Notes

- All credentials, webhook IDs, emails, and store/company references in `workflow.json` are placeholders.
- This template is published for inspection and educational reference; adapt and test on non-production data first.

---

Need a similar workflow adapted to your own CRM, shop, or accounting tools for a fixed price?  
Visit [elivance.eu](https://elivance.eu) or [schedule a free 30-minute intro call](https://cal.com/elivance/intro-call).
