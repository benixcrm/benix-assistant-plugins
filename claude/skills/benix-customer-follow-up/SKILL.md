---
name: benix-customer-follow-up
description: "Use when the person wants to follow up with a specific customer or contact, catch up on a conversation, or write a reply or message to them."
---

# Customer follow-up

Follow `benix-crm-basics`.

## Steps
1. `get_profile`, then `search_contacts` with the name, e-mail or phone. If several match, show them and ask which one.
2. `get_contact` for channels, tags, notes and deals.
3. `list_conversations` with `contact_id`, then `get_conversation` on the relevant one. Use `before_message_id` to read further back. Reading does not mark it as read.
4. Summarize where things stand: last message and who sent it, open questions, related deals or proposals (`search_proposals` with `contact_id`).
5. Draft the message in the customer's language. Use only facts you read or the person gave; never invent dates, values or promises.
6. Show the exact text and the channel, and wait for agreement.
7. Call `request_message` with `conversation_id` and `text`.

## After request_message
Say clearly: **the message has NOT been sent.** It waits for the person to approve it in Benix, under Integrations › Claude and ChatGPT › Messages, and expires in 24 hours. Give the `approve_at` link from the result. Never write "sent". Use `list_message_requests` to check what happened; an uncertain or failed one should be checked in the conversation before preparing it again.

## When it is refused
- `request_message` not available: this connection was not allowed to prepare messages. They can connect again and allow it. Give the draft as text.
- `WINDOW_CLOSED`: on the official WhatsApp, more than 24 hours passed since the customer's last message. They must use an approved template in the Benix panel.
- `MESSAGE_ALREADY_WAITING`: approve or reject the pending one first.
- No open conversation: the person starts it in the panel.

One customer at a time. For many customers, use `benix-campaign-builder`. Offer a `create_task` reminder, confirmed first.
