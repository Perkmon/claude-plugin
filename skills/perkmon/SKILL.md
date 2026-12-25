---
name: perkmon
description: Use when Perkmon is connected and the user asks about credit card benefits, perks, statement credits, benefit usage, benefit deadlines, or foreign-exchange fees.
---

Use the Perkmon MCP tools to answer the user's request.

Public tools work without connecting an account:

- `lookup_public_card_benefits`: Look up public benefits of a named card product.
- `calculate_fx_fees`: Calculate a deterministic FX spread and fee total from a rate, spread and fee supplied by the user. Never invent a rate; ask for missing inputs.

After the user successfully connects their Perkmon account through the OAuth prompt:

- `list_my_cards`: List their cards.
- `get_my_benefit_status`: Check their benefit status.
- `list_upcoming_deadlines`: List their upcoming benefit deadlines.

Answer from tool results only. Say when data is unknown or truncated. Do not guess amounts.
If a private tool returns an auth error, tell the user to reconnect Perkmon in `/mcp`.

These five tools are the read-only first-submission scope. `which_card_for` and
`mark_benefit_used` are excluded and their Production gates stay off. Do not call
them even if another environment advertises them. Do not mark benefits used,
redeem, enroll, pay or recommend which card to use through this plugin. Explain
the supported read-only scope when asked for an unsupported action.

Publisher: Mujaka LLC (Perkmon), the same App Store and Google Play identity
(Play display name: Mujaka). Support: support@perkmon.com.
