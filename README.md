# Listo plugin for Claude

[Listo](https://www.listomanager.com) is a social media manager for brands and agencies with an agency's method built in: it was designed by a social media agency and designers who work on social every day. This repository is a Claude plugin marketplace with one plugin, `listo`, that connects Claude to Listo so it plans, creates, reviews and schedules posts the way an agency works: pillars, format mix, cadence, brand consistency, visual and spelling review, sizes per network and client approval.

## Install in Claude Code

```
/plugin marketplace add lightning-team-devs/listo-claude-plugin
/plugin install listo@listo
```

Then run `/mcp`, choose `listo` and sign in with your Listo account.

## What's inside

- [`plugins/listo`](plugins/listo): the Listo MCP connector (`https://www.listomanager.com/api/mcp`, OAuth sign-in, no keys stored here) and the `listo` skill with the agency method, rules and costs.
- The skill is the same guide Listo serves at https://www.listomanager.com/api/skill; a daily workflow keeps this copy in step.

## Links

- For agents: https://www.listomanager.com/agentes · https://www.listomanager.com/llms.txt
- Privacy: https://www.listomanager.com/privacidad · Terms: https://www.listomanager.com/terminos
- Support: info@lightningteam.co

MIT licensed.
