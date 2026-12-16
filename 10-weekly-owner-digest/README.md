# Weekly Owner Digest: CRM to Telegram and Email

**Category:** Sales & CRM · **Nodes:** 11 · **Data:** Sanitized example data only

![n8n workflow overview](./workflow.png)

## What this workflow does

Every Monday at 9:00 the owner gets one short message: new leads, new deals, deals won and tasks that are past their date. It arrives in Telegram and by email; if one channel fails, the other still sends.

## Where the human check happens

The workflow is read-only: it changes nothing in the CRM and reads counts only. What to do about the numbers is the owner's call.

## How to inspect or import in n8n

1. Download [`workflow.json`](./workflow.json).
2. In your n8n instance, open **Workflows -> Add workflow -> Import from File** and select `workflow.json`.
3. Open **Settings** and set the company name, Telegram chat id and email addresses.
4. Add three credentials: **Header Auth** with a HubSpot private app token, **Telegram** bot token, **SMTP**.
5. Check the timezone in the workflow settings, so 9:00 is your 9:00.


## Notes

- This is a simplified, English version of a workflow we run ourselves, rebuilt on common tools so it can be adapted. It contains no production data or credentials.
- Test on non-production data before enabling the trigger.

---

Need a similar workflow adapted to your own CRM, shop, or accounting tools for a fixed price?
Visit [elivance.eu](https://elivance.eu) or [schedule a free 30-minute intro call](https://cal.com/elivance/intro-call).
