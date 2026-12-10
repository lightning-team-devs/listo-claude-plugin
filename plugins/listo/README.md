# Listo for Claude

Listo is a social media manager for brands and agencies with an agency's method built in: it was designed by a social media agency and designers who work on social every day. This plugin connects Claude to Listo so it can plan a brand's week, create posts from the brand's library, run a visual and spelling review, fix each network's sizes and leave everything waiting for the client's approval, the way an agency works.

## What's inside

- **Listo MCP connector** (`https://www.listomanager.com/api/mcp`): projects, brand kit, library, designs, calendar, posts, approvals, balance and links to connect networks. You sign in with your Listo account (OAuth); Claude acts as you, and your team sees everything it does.
- **Skill `listo`**: the agency method (pillars, format mix, cadence, brand consistency, review, sizes per network, client approval), the rules (never approve, publish or delete without being asked), costs and error handling.
- **Ready-made flows** from the server: `plan_week`, `post_from_library` and `review_pending`.

## Install in Claude Code

```
/plugin marketplace add lightning-team-devs/listo-claude-plugin
/plugin install listo@listo
```

Then run `/mcp`, choose `listo` and sign in to Listo.

## Requirements

A Listo account in an organization (https://www.listomanager.com). Creating and publishing posts is paid from the organization's balance: US$0.40 per post created, US$0.15 per network published.

## Docs and support

- For agents: https://www.listomanager.com/agentes and https://www.listomanager.com/llms.txt
- Privacy: https://www.listomanager.com/privacidad · Terms: https://www.listomanager.com/terminos
- Support: info@lightningteam.co
