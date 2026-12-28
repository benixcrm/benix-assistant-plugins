---
name: benix-campaign-builder
description: "Use when the person wants to reach many customers at once: build an audience or segment, prepare a campaign or broadcast, or review campaign results."
---

# Campaign builder

Follow `benix-crm-basics`. Audiences and campaigns require the person to be allowed to send campaigns.

## Steps
1. `get_profile`. Confirm the company.
2. Agree in plain words who should be included and what the message is for.
3. `list_segment_options` for each field used (tags, funnels, stages, owners, products, campaigns received, reasons, custom fields, origin) to get real ids. Never invent them.
4. `preview_audience` with the `segment`. Report `can_receive` and `asked_not_to_receive`. Adjust with the person until it looks right.
5. Show the rules and the size, get agreement, then `create_audience`. The audience keeps following the rules: contacts enter and leave on their own. Check `list_audiences` first to reuse one that already exists.
6. `list_campaign_channels`. Text channels take `text`. The official WhatsApp takes an approved `template_id` with `template_variables` in order.
7. Show name, channel, audience and exact content, get agreement, then `create_campaign_draft`. Allowed text variables: `{{contato.primeiro_nome}}`, `{{contato.nome}}`, `{{contato.empresa}}`, `{{saudacao}}`. A contact missing the value does not receive the message.

## Always say
**Nothing was sent or scheduled.** The person reviews, schedules and dispatches the draft in the Benix panel, at the `review_at` link. Mention anything listed in `to_complete_in_panel`.

Never imitate a campaign by calling `request_message` for one customer after another.

## Results
`list_campaigns`, then `get_campaign_results`: delivered, read, replied, failed, asked to stop, and main failure reasons. Do not promise results for a future campaign.
