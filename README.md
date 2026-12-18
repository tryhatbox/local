# Hatbox Local Booster

Fill your chairs and tables: see who beats you on Google Maps and in Google's AI answer in your town (dentists, restaurants, med spas, any local shop), what they offer and what their customers complain about, so you know exactly what to fix to pass them.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/local
```

Type it with the slash: `setup tryhatbox local` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/local`.
It asks for your email, connects Local Booster and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/local](https://tryhatbox.com/local).
Claude Code plugin: `/plugin marketplace add tryhatbox/local`, then `/plugin install hatbox-local@hatbox-local`, then say
`set up hatbox local booster`.

## What you can ask

- "I want more new patients. Show me the top 8 dentists in Denver on Google Maps and the new-patient offers they advertise on their websites."
- "What does Google's AI recommend for 'best tacos in Austin', and why isn't my restaurant in it?"
- "Who's in the Google Maps top 3 for 'med spa' in Scottsdale, and what do their reviews complain about?"

## How it works

Local Booster is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1-3 credits for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:local:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/local) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
