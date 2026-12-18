# Hatbox Competitor Spy

Know exactly how your competitor wins: their offer, their ads, where their traffic comes from and what their customers hate.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/spy
```

Type it with the slash: `setup tryhatbox spy` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/spy`.
It asks for your email, connects Competitor Spy and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/spy](https://tryhatbox.com/spy).
Claude Code plugin: `/plugin marketplace add tryhatbox/spy`, then `/plugin install hatbox-spy@hatbox-spy`, then say
`set up hatbox competitor spy`.

## What you can ask

- "I want to win customers from ridge.com. Read their site and tell me their offer, price and guarantee, and where they're weak."
- "Show me every Facebook ad ridge.com is running and the angles they rely on."
- "Build me a full dossier on ridge.com: ads, keywords, traffic, social following and what customers complain about."

## How it works

Competitor Spy is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1-2 credits (the full dossier is 10-30) for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:spy:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/spy) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
