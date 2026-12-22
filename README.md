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
| `assets/logo.png` | The Clio logo (a Clio trademark; see [License, terms and trademarks](#license-terms-and-trademarks)) |
| `README.md` | This file |
| `LICENSE` | The Apache License, Version 2.0 |
| `NOTICE` | The copyright notice |
| `CONTRIBUTING.md` | Contribution policy |
| `SECURITY.md` | How to report a security issue |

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
- Terms of service: [clio.com/tos](https://www.clio.com/tos)
- Security issues: see [SECURITY.md](SECURITY.md)

## License, terms and trademarks

**License.** The files in this repository are licensed under the Apache License, Version 2.0 (the “Apache License”) (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). The Apache License applies solely to the Antigravity plugin configuration and instruction files in this repository.

**Clio services.** The hosted Clio service, APIs and underlying platform remain commercial and proprietary. Using them through this plugin may require a Clio account and a subscription for Clio’s services. Such uses through this plugin, and any Clio services, are governed by the Clio terms of service that apply to your account and region. See [clio.com/tos](https://www.clio.com/tos).

**Trademarks and reserved rights.** "Clio", the Clio logo and related names and logos are trademarks of Themis Solutions Inc. dba Clio, its affiliates, or applicable licensors (together, “Clio Parties”). Other names and logos may be trademarks of their respective owners. The Apache License does not grant permission to use any of the foregoing, except as needed to describe the origin of this plugin. Except for the rights granted under the Apache License for the files in this repository, the Clio Parties retain all right, title and interest in and to their respective intellectual property, including services, APIs, platform, content, names, logos and trademarks. No other license is granted, by implication, estoppel or otherwise.

**Contributions.** This repository does not accept outside contributions.
