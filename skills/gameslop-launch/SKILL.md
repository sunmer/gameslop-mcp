---
name: gameslop-launch
description: Get an AI-made game discovered. Benchmark it against its genre, fix its SEO and AI visibility, write launch posts, and find where to launch. Use when someone asks how to market, launch, promote or get players for a game they made with AI.
---

# GameSlop Launch

Help the user get players for a game they made with AI. This skill uses the GameSlop MCP server at `https://gameslop.live/mcp`. It is free and needs no sign-in.

If its tools are not available, ask the user to add the server:

- Claude Code: `claude mcp add --transport http gameslop https://gameslop.live/mcp`
- Codex: `codex mcp add gameslop --url https://gameslop.live/mcp`

## Steps

1. Read the project to find the title, genre, AI model, play link and what makes the game fun. Ask only for what you cannot find.
2. Call `get_ai_game_trends` with the genre. Say what is winning. If the result has a `caution`, repeat it.
3. Call `audit_game_launch`. Omit `play_url` if the game is not hosted.
4. Offer to add the missing tags from `launchKit` to the page. Use a real gameplay image for `og:image`. After the user deploys, run the check again.
5. Call `get_launch_directories`. Pick the three best places for this game and adapt the launch posts to each.

## Rules

- Likes measure social interest, not plays.
- The audit reads the page. It does not play the game or measure search rankings or AI mentions.
- Do not post or submit anything unless the user asks you to.
