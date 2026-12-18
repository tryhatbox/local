# Hatbox Local Booster

Get your phone ringing: see who beats you on Google Maps in your town, why they win, and exactly what to fix to pass them.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/local
```

It asks for your email, connects Local Booster and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/local](https://tryhatbox.com/local).
Claude Code plugin: `/plugin marketplace add tryhatbox/local`, then `/plugin install hatbox-local@hatbox-local`, then say
`set up hatbox local booster`.

## What you can ask

- "Show me who's beating me on Google Maps for 'plumber near me' in Miami and how I get more calls."
- "What do customers say in the Google reviews of the top 3 plumbers in Miami? What should I copy, and what do people hate?"
- "Give me a 30-day plan to get into the Google Maps top 3 for 'emergency plumber' in Miami."

## How it works

Local Booster is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1-2 credits for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:local:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/local) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
