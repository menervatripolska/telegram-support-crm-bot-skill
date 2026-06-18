---
name: telegram-support-crm-bot
description: Build Telegram support, lead capture, ticketing, CRM, operator handoff, and service workflow bots. Use when Codex needs to design bots that collect requests, classify leads, assign managers, create tickets, sync CRM records, notify teams, and track customer support status.
---

# Telegram Support CRM Bot

## Purpose

Use this skill for bots that turn Telegram conversations into structured support or sales operations.

## Core Flows

- Lead intake: name, phone, need, budget, urgency, source.
- Support ticket: category, priority, attachments, status, owner.
- Operator handoff: assign manager, notify group, preserve context.
- CRM sync: create/update contact, deal, task, note.
- Status updates: user sees ticket/deal progress.
- Admin controls: queue, close, reopen, reassign, export.

## Data Model

Use:

`user | contact | conversation | ticket/lead | status | owner | source | timestamps | notes`

Protect personal contact data and avoid dumping PII into public groups.

## Output

Use:

`flow | user step | bot response | data captured | operator action | integration | failure handling`

## Rules

- Ask consent before storing contact details.
- Route sensitive data security to `$telegram-bot-security`.
- Route state and database design to `$telegram-bot-database-state`.
- Keep admin commands restricted by Telegram user id or role.
