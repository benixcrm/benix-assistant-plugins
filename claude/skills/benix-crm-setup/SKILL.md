---
name: benix-crm-setup
description: "Use when the person wants to set up Benix from scratch or create a sales funnel, a lead capture form, an AI agent or a chatbot automation."
---

# CRM setup

Follow `benix-crm-basics`. Funnels need a manager, administrator or owner; forms, AI agents and automations need an administrator or owner.

## Before creating
Ask about the business: what is sold, the steps of a sale, what to collect from leads, how to talk to customers, when a human takes over. Check what exists with `list_pipelines`, `list_forms`, `list_ai_agents`, `list_automations`, `list_team` and `list_tags`, so nothing is duplicated.

## Order
Show each item in full and get agreement before creating it.
1. **Funnel:** `create_pipeline` with `department_id` from `list_team`, open stages in order, plus `won_stage` and `lost_stage` names. It is ready to use once created.
2. **Form:** `create_form_draft`. It needs an e-mail or phone field so answers become contacts.
3. **AI agent:** `create_ai_agent_draft` with instructions written in the customers' language: role, tone, limits, when to hand over. Include only facts the person gave.
4. **Automation:** `create_automation_draft` with blocks and steps. Tags come from `list_tags`, departments from `list_team`, agents from `list_ai_agents`. It can only hand over to an AI agent that is already published, so ask the person to publish the agent first, or say so before creating.

A created automation draft cannot be changed from here; the person edits it in the builder. If `INVALID_AUTOMATION` returns, nothing was created: fix the listed problems.

## Always say
Forms, agents and automations are **drafts**. They do not answer, run or receive anything until the person reviews and publishes them in the Benix panel. Never say a draft is working. Finish with a checklist of what was created and what the person still has to review, test and publish.
