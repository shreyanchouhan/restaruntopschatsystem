# RestaurantOps Chat System

An AI agent that lets restaurant staff create, update, and query operational
tasks through natural-language chat — built as part of the
**Restops.ai** automation stack.

## What it does

Replaces a traditional task-tracker UI with a conversational interface:

- *"Add a task for Ravi: clean the cold-storage by 6 PM."*
- *"What's pending for the kitchen team today?"*
- *"Mark inventory restock as done."*

The agent parses the intent, updates the underlying task store, and
replies with a confirmation or summary.

## Scope

Built for the Restops.ai restaurant-management platform (Bengaluru, 2026).
Covers the **task-management** module — sibling modules handle employees,
inventory, menu, waste, and POS integrations.

## Status

Work in progress — repo will be filled in as the chat agent and backing
store stabilize. The companion Google Ads / DoorDash / Uber Eats automation
lives in [`restops-chain-ads`](https://github.com/shreyanchouhan/restops-chain-ads).
