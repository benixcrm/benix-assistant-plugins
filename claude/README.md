# Benix CRM plugin

Connects Claude to your Benix CRM and teaches it how to work with it safely. You sign in with your own Benix user, and the assistant sees only what you see.

## Commands

- `/benix-crm:briefing`: your tasks, appointments, conversations and stalled deals
- `/benix-crm:pipeline`: funnel review with a next step per deal
- `/benix-crm:follow-up [contact name]`: history and a message you approve
- `/benix-crm:report [period]`: results, goals, service and satisfaction

Skills also cover campaign drafts and CRM setup. Messages are never sent without your approval in Benix, and campaigns are dispatched by you in the panel.

## Install

```
/plugin marketplace add benixcrm/benix-assistant-plugins
/plugin install benix-crm@benix-crm
```

Then run `/mcp`, choose `benix` and sign in. You need a Benix CRM account, and the assistant connection must be available for your company.

## What it connects to and the data it sends

The plugin has no code that runs on your machine: it is made of instructions (skills and commands) and the address of one remote server, `https://api.benixcrm.com/mcp`, operated by Benix.

- **Sign-in.** OAuth with your Benix user. On the consent page you choose the companies the assistant may reach, and whether it may record in the CRM and prepare messages.
- **What is sent to Benix.** The tool calls Claude makes for you: what to look up (for example a contact name or a period) and, with your confirmation, what to record (a note, a task, a deal change, a draft).
- **What comes back to Claude.** CRM data you can already see in Benix, such as contacts, conversations, deals, tasks, appointments and results. It is processed by Claude under your Claude account's terms.
- **Nothing else.** No analytics, no telemetry, and no data sent to any other address.

Writes are recorded in Benix as made through the assistant. To disconnect, open Integrations › Claude and ChatGPT › Connections in Benix; access ends immediately.

## Links

- Documentation: https://docs.benixcrm.com/ai/connect-assistants
- Privacy policy: https://benixcrm.com/en/privacy-policy
- Terms of use: https://benixcrm.com/en/terms-of-use

## License

MIT. See the `LICENSE` file at the root of the repository.
