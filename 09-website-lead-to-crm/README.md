# Website Lead to CRM, Without Duplicates

**Category:** Sales & CRM · **Nodes:** 11 · **Data:** Sanitized example data only

![n8n workflow overview](./workflow.png)

## What this workflow does

A form submission comes in by webhook. The workflow normalizes the phone and email, searches HubSpot for the same person, then either fills in the empty fields of the existing contact or creates a new one, and assigns a follow-up task.

## Where the human check happens

Contacts are merged only on an exact phone or personal email match. If the phone says one person and the email another, nothing is merged: the lead is stored separately and a person gets a high-priority "check possible duplicate" task.

## How to inspect or import in n8n

1. Download [`workflow.json`](./workflow.json).
2. In your n8n instance, open **Workflows -> Add workflow -> Import from File** and select `workflow.json`.
3. Create a **Header Auth** credential with a HubSpot private app token (`Authorization: Bearer <token>`) and select it in the HubSpot request nodes.
4. Create a second **Header Auth** credential for the webhook and configure your form tool to send it.
5. Send `name`, `email`, `phone` (international format, e.g. `+358401234567`), `company`, `message`. Phones in your CRM should be stored in the same format.


## Notes

- This is a simplified, English version of a workflow we run ourselves, rebuilt on common tools so it can be adapted. It contains no production data or credentials.
- Test on non-production data before enabling the trigger.

---

Need a similar workflow adapted to your own CRM, shop, or accounting tools for a fixed price?
Visit [elivance.eu](https://elivance.eu) or [schedule a free 30-minute intro call](https://cal.com/elivance/intro-call).
