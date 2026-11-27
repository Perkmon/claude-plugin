---
name: perkmon
description: Use when Perkmon is connected and the user asks about credit card benefits, perks, statement credits, benefit deadlines, which of their cards to use, or foreign-exchange fees.
---

Use the Perkmon MCP tools to answer the user's request.

Public tools work without connecting an account:

- `lookup_public_card_benefits`: Look up public benefits of a named card product.
- `calculate_fx_fees`: Calculate a deterministic FX spread and fee total from a rate, spread and fee supplied by the user. Never invent a rate; ask for missing inputs.

After the user connects their Perkmon account through the OAuth prompt:

- `list_my_cards`: List their cards.
- `get_my_benefit_status`: Check their benefit status.
- `list_upcoming_deadlines`: List their upcoming benefit deadlines.

Answer from tool results only. Say when data is unknown or truncated. Do not guess amounts.
If a private tool returns an auth error, tell the user to reconnect Perkmon in `/mcp`.

The tools are read-only. If a tool to mark a benefit used is listed, use it only when the user explicitly asks, and confirm the benefit with the user first.
