---
name: benix-pipeline-review
description: "Use when the person asks to review a sales funnel or pipeline, find stalled or forgotten deals, see deals by stage, or decide the next step for open deals."
---

# Pipeline review

Follow `benix-crm-basics`.

## Steps
1. `get_profile`, then `list_pipelines`. With more than one funnel, ask which one or offer all.
2. `search_opportunities` with `pipeline_id` and `status: "open"`. Page with `page` until `has_more` is false. Results come with the most recently changed first.
3. Group by stage in funnel order: count and sum of `amountCents`, shown as money.
4. For stalled deals, call `search_opportunities` with `inactive_days` (7, or the limit the person gave): open deals without changes for that long, oldest first. Also flag an expected date (`dueDate`) in the past.
5. For the most relevant stalled deals (highest amount first, up to about ten), call `get_opportunity` to read notes. When the history matters, use `list_conversations` with `contact_id`, then `get_conversation`.

## Answer
- A table by stage.
- A list of stalled deals: title, contact, stage, amount, responsible, days without change, and one concrete next step grounded in what you read. If there is nothing to ground it on, say so.

## Follow through
Offer tasks for the next steps. Show title, day, time and linked deal for each, and wait for agreement before calling `create_task` (`kind` follow_up or call, `opportunity_id`). Tasks are created for the person only.

On request and after confirmation you may also use `add_opportunity_note` or `move_opportunity` (open stages only). Marking a deal won or lost is done by the person in the Benix panel.
