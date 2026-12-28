# Benix CRM assistant plugins

Plugins that connect Claude and ChatGPT to the Benix CRM through its remote MCP server, `https://api.benixcrm.com/mcp`, with instructions for using it well. You sign in with your own Benix user (OAuth). Each person connects their own assistant.

| Folder | Contents |
|---|---|
| `claude/` | Claude plugin: skills, slash commands, server configuration |
| `chatgpt/` | ChatGPT plugin: manifest, server configuration, skills, review material |
| `.claude-plugin/` | Marketplace catalog for Claude Code |

## Install

Your assistant account must allow custom connectors, and the assistant connection must be available for your company in Benix.

**Claude Code.** From a local copy of this repository:

```
/plugin marketplace add benixcrm/benix-assistant-plugins
/plugin install benix-crm@benix-crm
```

Then run `/mcp`, choose `benix` and sign in.

**Claude apps (web and desktop).** Add a custom connector in the connector settings with the address `https://api.benixcrm.com/mcp` and sign in to Benix. Where your app supports plugins, you can also add the `claude/` plugin for the skills and commands.

**ChatGPT.** Add a custom connector with the same address and sign in to Benix. The `chatgpt/` folder (without `review/`) is the plugin package to upload for review.

On the Benix consent page, choose the companies the assistant may reach, and whether it may record in the CRM and prepare messages.

## What the assistant can do

- Read what you can already see: contacts, conversations, deals and funnels, tasks, calendar, calls, audiences, campaigns, proposals, charges, catalog, forms, automations, AI agents, results, goals and satisfaction.
- With your confirmation: create and update contacts, tags, notes, tasks, deals and internal appointments; take, transfer, pause and resume conversations; save audiences; create funnels; and create campaigns, proposals, forms, AI agents and automations as drafts.
- Prepare messages, which are sent only after you approve them in Benix, under Integrations › Claude and ChatGPT › Messages.

What is available depends on your role and on the areas enabled for the company.

## What it cannot do

Dispatch or schedule campaigns; create, cancel or refund charges; close or reopen conversations; delete records; mark deals won or lost; approve AI agent requests; publish forms, agents or automations; send proposals; change settings or users; work with WhatsApp groups; create appointments that invite a contact; or generate images, audio or video. Do these in the Benix panel.

## Privacy

The assistant uses your access and nothing more. Data it reads or writes is also processed by the company that provides the assistant, under its terms. Each company's data stays separate, and writes are recorded in Benix as made through the assistant. To disconnect, open Integrations › Claude and ChatGPT › Connections in Benix. Access ends immediately, and also ends if you change your password. Privacy policy: https://benixcrm.com/en/privacy-policy. Terms: https://benixcrm.com/en/terms-of-use.

## Support

Documentation: https://docs.benixcrm.com/ai/connect-assistants. Support: https://docs.benixcrm.com.
