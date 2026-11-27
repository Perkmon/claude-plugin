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

Public tools need no login. Personal tools prompt you to sign in to Perkmon through OAuth.

[Privacy Policy](https://perkmon.app/privacy) · [Terms of Service](https://perkmon.app/terms)
