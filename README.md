# Whop plugins

Official Whop plugin for whatever AI agent you use. The source lives in
[whopio/skills](https://github.com/whopio/skills); this repo only lists it in
catalogs, so existing install commands keep working.

## Install

**Claude Code**

```
/plugin marketplace add whopio/plugins
/plugin install whop@whop
```

Restart Claude Code, then run `/mcp`, pick `whop`, and sign in with Whop.

**Grok Build**

Install `whop` from the built-in marketplace. To authorize, open `/mcps`, select
`whop`, and press `i`.

Other agents (Codex, Cursor, Gemini, Kimi, Antigravity): see
[whopio/skills](https://github.com/whopio/skills#install).

## Catalog entries

| Client | Entry | Reads |
| --- | --- | --- |
| Claude Code | `.claude-plugin/marketplace.json` | `whopio/skills`, default branch |
| Grok Build | [`clients/grok/marketplace-entry.json`](clients/grok/marketplace-entry.json) | `whopio/skills`, pinned to a commit in xAI's catalog |

Change skills, the MCP config, and the icon in whopio/skills, not here.

## License

Apache-2.0. See [LICENSE](LICENSE).
