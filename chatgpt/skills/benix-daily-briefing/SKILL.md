---
name: benix-daily-briefing
description: "Use when the person asks for a daily briefing, a morning summary, what is on their plate today, what needs attention now, or how their day looks in Benix."
---

# Daily briefing

Read only. Follow `benix-crm-basics`.

## Steps
1. `get_profile`. Settle the company. If the person wants several companies, run the steps once per company and keep separate sections.
2. `list_my_tasks` with `within_days: 0`. It returns late and due-today tasks, follow-ups and calls, oldest first. Separate late from today.
3. `list_appointments` with `from` and `to` set to today in the company time zone, `mine: true`.
4. `list_conversations` with `assigned_to_me: true` and `order: "sla"`. It returns the conversations assigned to the person or directed to them and waiting. Keep the open ones.
5. `search_opportunities` with `inactive_days: 7` (or the number the person gave). It returns only open deals without changes for that long, oldest first. Customer messages do not count as a change.

If a step is refused because an area is not enabled or not allowed, note it in one line and continue.

## Answer
One compact summary, headed by the company name:
- **Now:** late tasks and conversations closest to their deadline.
- **Today:** appointments in time order, then tasks.
- **Waiting on you:** open conversations with unread messages, with the last message in a few words.
- **Deals without movement:** title, stage, amount, days since the last change.

End with up to three suggested next actions. "Without movement" means the deal record was not changed, which is not the same as no contact with the customer; say this if it matters. Do not create or change anything unless the person asks and then confirms.
