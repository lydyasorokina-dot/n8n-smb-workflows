# Personal PDF Report by Email

**Category:** Marketing & Lead Generation · **Nodes:** 13 · **Data:** Sanitized example data only

![n8n workflow overview](./workflow.png)

## What this workflow does

Someone finishes a quiz or a self-assessment on your site. Within a minute they receive an email with the PDF report that matches their result. The reports are PDFs you prepare in advance; the workflow picks the right one, without AI. One email per address per day, failed sends are retried up to 3 times.

## Where the human check happens

You write and approve every report and every line of the email in advance. An unknown result key is never guessed: the request is marked as an error and nothing is sent.

## How to inspect or import in n8n

1. Download [`workflow.json`](./workflow.json).
2. In your n8n instance, open **Workflows -> Add workflow -> Import from File** and select `workflow.json`.
3. Create the table below in Postgres and add **Postgres** and **SMTP** credentials.
4. Open **Settings** and set the folder URL with your PDFs, the sender and the signature.
5. Edit the list of reports at the top of the **Write the email** node.


```sql
create table report_requests (
  id         uuid primary key default gen_random_uuid(),
  email      text        not null,
  name       text,
  result_key text        not null,
  status     text        not null default 'new',
  attempts   int         not null default 0,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

## Notes

- This is a simplified, English version of a workflow we run ourselves, rebuilt on common tools so it can be adapted. It contains no production data or credentials.
- Test on non-production data before enabling the trigger.

---

Need a similar workflow adapted to your own CRM, shop, or accounting tools for a fixed price?
Visit [elivance.eu](https://elivance.eu) or [schedule a free 30-minute intro call](https://cal.com/elivance/intro-call).
