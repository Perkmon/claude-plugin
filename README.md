# Perkmon for Claude Code

This plugin provides one MCP server, `perkmon` at https://perkmon.app/mcp, plus one skill for credit card benefits and foreign-exchange fees.

Install in Claude Code:

```text
/plugin marketplace add Perkmon/claude-plugin
/plugin install perkmon@perkmon
```

Alternatively, connect the MCP server directly:

```sh
claude mcp add --transport http perkmon https://perkmon.app/mcp
```

The first submission includes five read-only tools:

- `lookup_public_card_benefits`: look up shared card benefits without login.
- `calculate_fx_fees`: calculate fees from explicit inputs without login.
- `list_my_cards`: read your open Perkmon cards after OAuth approval.
- `get_my_benefit_status`: read your current benefit usage after OAuth approval.
- `list_upcoming_deadlines`: read your upcoming deadlines after OAuth approval.

Personal tools require a Perkmon OAuth connection (`mcpPrivateToolsEnabled` on
in Production; automated OAuth, read-tool, isolation and revoke/reconnect
acceptance verified 2026-12-19 UTC). `which_card_for` and `mark_benefit_used`
are excluded from this first submission. The plugin does not recommend which
card to use or change your data.

Publisher: **Mujaka LLC (Perkmon)**, the same identity used for Perkmon on the
App Store and Google Play (Play display name: **Mujaka**).
Support: **support@perkmon.com**.

[Privacy Policy](https://perkmon.com/privacy) · [Terms of Service](https://perkmon.com/terms)
