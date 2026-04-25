# JackAI Nexus Skills

Expert [JackAI Nexus](https://nexus.jack-ai.net) help — right inside [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).

This plugin adds a specialized skill that walks JackAI Nexus customers through setup, channel integrations, AI assistant configuration, lead management, and building MCP servers — including sending PDFs, images, and voice messages to customers.

---

## Install

```bash
/plugin install jack-ai-net/jack-ai-nexus-skills
```

That's it. The skill auto-loads when you ask a Nexus-related question.

---

## What's inside

### `jack-ai-nexus-support`

A single, customer-focused skill covering:

- **Account & organization setup** — sign up, configure the org, invite team members.
- **Channel integration** — WhatsApp Cloud API, WhatsApp Direct, Messenger, Instagram, Web Chat; 24-hour messaging window; templates.
- **AI assistant configuration** — knowledge base, system prompts, model settings.
- **Leads & portals** — lead scoring, status flows (action / AI behavior / terminal), team portals, push notifications.
- **MCP server building** — connect your business data to your Nexus AI assistant; send PDFs, images, voice messages via the JSON media convention.
- **Troubleshooting** — channel errors, AI not replying, MCP connection issues, media delivery problems.

The skill ships with a curated knowledge base so it works fast and offline. For brand-new features, it falls back to the live docs at [nexus.jack-ai.net/docs](https://nexus.jack-ai.net/docs).

---

## Example prompts that trigger the skill

> "How do I connect WhatsApp Cloud API to my Nexus account?"

> "I want to build an MCP server that sends PDF brochures to customers via my Nexus AI assistant."

> "How do lead statuses work in Nexus? What's the difference between AI Behavior and Terminal?"

> "My WhatsApp integration shows Error — what do I do?"

---

## Documentation

The full Nexus customer documentation lives at [nexus.jack-ai.net/docs](https://nexus.jack-ai.net/docs):

- [Getting Started](https://nexus.jack-ai.net/docs/getting-started)
- [Connecting Channels](https://nexus.jack-ai.net/docs/connecting-channels)
- [AI Assistants & Knowledge Base](https://nexus.jack-ai.net/docs/ai-assistants)
- [Lead Management](https://nexus.jack-ai.net/docs/lead-management)
- [Team Management & Portals](https://nexus.jack-ai.net/docs/team-management)
- [Building an MCP Server](https://nexus.jack-ai.net/docs/mcp-server-guide)
- [FAQ & Troubleshooting](https://nexus.jack-ai.net/docs/faq)

Arabic: replace `/docs/` with `/ar/docs/`.

---

## How it stays up to date

- **Live docs** at `nexus.jack-ai.net/docs` update with every Nexus production deploy.
- **Bundled reference files** in this repo are auto-synced from the source docs via a GitHub Action — usually within minutes of any doc change.
- Hand-curated content (`troubleshooting.md`) is updated as new customer issue patterns emerge.

---

## Contributing

Issues and PRs welcome. If you've hit a recurring issue with Nexus that this skill didn't cover, open an issue with the symptom and we'll add it to `troubleshooting.md`.

For bugs in JackAI Nexus itself (not this skill), email **info@jack-ai.net**.

---

## License

MIT — see [LICENSE](./LICENSE).
