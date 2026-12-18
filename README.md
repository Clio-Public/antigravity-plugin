# Clio for Google Antigravity

Bring Clio's legal intelligence into Antigravity. Research the law, search US court dockets, draft legal documents and review contracts, with citations back to the underlying sources. Your matters and firm data stay governed in Clio.

## What you can do

- **Research the law:** find and read cases, statutes and commentary in the vLex library, check citations, and get legal questions answered by Clio's research agent. Compare the law across every US state with a 50-state survey.
- **Search US dockets:** find real federal and state cases that match a fact pattern, read filings, and look at a judge's or party's record.
- **Draft documents:** have Clio write memos, letters, clauses and agreements, revise them, and export them as Word or PDF.
- **Review many documents at once:** ask the same questions across a set of documents and get the answers as a review table.
- **Work with your firm's records:** if your firm uses Clio Manage, read and update matters, tasks, calendar entries, time entries and bills.

You don't have to name Clio. Ask a legal question and the agent uses Clio to answer it.

## Requirements

- A Clio account with access to Clio Work or Vincent AI. The tools you see depend on your account. For example, the Clio Manage tools need a Clio Manage subscription.

## Install and sign in

1. In Antigravity, open the Marketplace and install **Clio** from the Legal shelf.
2. The first time the agent uses Clio, Antigravity opens a browser window. Sign in to Clio and approve access.
3. The first time, if Clio asks you to, sign in to Clio on the web once.

Antigravity keeps your session. Clio does not store a password or token in this plugin.

## What's in this plugin

| Path | Purpose |
| --- | --- |
| `plugin.json` | The plugin manifest |
| `mcp_config.json` | Connects to Clio's MCP server, `https://mcp.api.clio.com/mcp` |
| `skills/` | Instructions that tell the agent when and how to use Clio's tools |
| `assets/logo.png` | The Clio logo (not covered by the plugin license) |
| `README.md` | This file |
| `LICENSE` | The Clio Plugin License Agreement |

This repository contains no application code and no credentials.

## Example prompts

- "Advise me on this legal situation and explain my options, with supporting authorities."
- "Review this contract for legal risks to the customer and suggest changes."
- "Draft a legal memo with supporting authorities and export it as Word."
- "How have federal courts in Texas ruled on motions to dismiss in trade secret cases?"
- "What's due on the Smith matter this week?"

## Support

- Help: [help.clio.com](https://help.clio.com)
- Privacy policy: [clio.com/privacy](https://www.clio.com/privacy/)
- Terms of service: [vlex.com/terms](https://vlex.com/terms)

## License

This plugin is licensed under the Clio Plugin License Agreement (see [LICENSE](LICENSE)). Use of Clio services through this plugin requires a Clio account and is governed by your Clio terms of service.
