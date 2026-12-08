# Whop plugins

Official Whop plugin for whatever AI agent you use. The Claude Code plugin's source
lives in [whopio/skills](https://github.com/whopio/skills); this repo lists it in the
catalog, so existing install commands keep working.

## Install

**Claude Code**

```
/plugin marketplace add whopio/plugins
/plugin install whop@whop
```

Restart Claude Code, then run `/whop-developer:connect`. To sign in, run `/mcp`, pick `whop`,
and authenticate.

**Grok Build**

Install `whop` from the built-in marketplace, then run `/whop-connect`. To authorize,
open `/mcps`, select `whop`, and press `i`.

Other agents (Codex, Cursor, Gemini, Kimi, Antigravity): see
[whopio/skills](https://github.com/whopio/skills#install).

## Catalog entries

| Client | Entry | Reads |
| --- | --- | --- |
| Claude Code | `.claude-plugin/marketplace.json` | `whopio/skills`, pinned to a commit (`/claude/mcp`) |
| Grok Build | [`clients/grok/marketplace-entry.json`](clients/grok/marketplace-entry.json) | [`dist/grok/whop`](dist/grok/whop) here, pinned to a commit in xAI's catalog (`/mcp`) |

Claude Code changes go in whopio/skills; bump the `sha` here to ship them. Grok Build
keeps its own copy in `dist/grok/whop` because it uses the full `/mcp` endpoint, which
whopio/skills does not point at.

## License

Apache-2.0. See [LICENSE](LICENSE).
