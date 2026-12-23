# GameSlop MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sunmer-gameslop-mcp-ff93a4da/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sunmer-gameslop-mcp-ff93a4da)

**Publish your AI-made game and get it discovered.**

A free marketing assistant for people who make games with AI. It benchmarks your game against its genre, checks its SEO and AI visibility, and finds places to launch. Works in ChatGPT, Claude, Cursor and Codex. No account or API key.

![GameSlop MCP benchmarks a racing game, checks if it is ready to launch, and lists places to launch it](assets/gameslop-mcp.gif)

## Install

MCP server URL:

```text
https://gameslop.live/mcp
```

- **ChatGPT and Claude:** add a custom connector with this URL and no authentication.
- **Claude Code:** `claude mcp add --transport http gameslop https://gameslop.live/mcp`
- **Codex:** `codex mcp add gameslop --url https://gameslop.live/mcp`
- **Cursor:** add this to `mcp.json`:

```json
{"mcpServers": {"gameslop": {"url": "https://gameslop.live/mcp"}}}
```

Coding agents can also install the skill, which runs the full launch workflow on your project:

```bash
npx skills add sunmer/gameslop-mcp
```

## What you can ask

| Ask | Tool | You get |
|---|---|---|
| "What's winning in racing?" | `get_ai_game_trends` | The most-liked AI games in your genre, the median to beat, how the top posts are written, and which accounts to interact with |
| "Is my game ready?" | `audit_game_launch` | Link, share preview, SEO, AI visibility and mobile checks, with fixes, page tags and launch posts |
| "How do I publish my game?" | `publish_game`, `get_published_game` | Free hosting on GameSlop with SEO and AI visibility, a share card and a link. You keep all rights |
| "Where should I launch?" | `get_launch_directories` | Showcases, portals, launch sites and communities, with submission links and tips |

## Limits

- Benchmarks cover the [GameSlop](https://gameslop.live/) library and rank games by likes on their X and Instagram posts. Games without such a post are not ranked. Likes are not plays. Small genres return examples and a warning.
- The AI visibility check reads your page and `robots.txt`. It does not measure how often AI assistants mention your game.
- The tools are read-only. They never post or publish anything for you. You upload your game yourself at [gameslop.live/publish](https://gameslop.live/publish/).

## Links

- [Docs](https://gameslop.live/mcp-docs/)
- [MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers?search=live.gameslop) (`live.gameslop/launch`)

This repository holds the skill and the registry metadata. GameSlop hosts the server.

## License

MIT-0
