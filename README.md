<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Banner reading: Adam Boudjemaa. Web3 x AI. Independent, based in France. ERC-3643 (Final). ERC-6960, ERC-7410 and ERC-8203 (Draft)."/>
</p>

<p align="center">
  <a href="https://adam-boudjemaa.com">adam-boudjemaa.com</a> ·
  <a href="https://www.linkedin.com/in/adam-boudjemaa">LinkedIn</a> ·
  <a href="https://x.com/AdamBoudj">X (@AdamBoudj)</a> ·
  <a href="https://adam-boudjemaa.com/contact">Contact</a>
</p>

## What I do

I build AI agent systems that a company can trust with real work, and I write Ethereum standards for tokenized assets.

- **AI in production:** I shipped an 11-agent AI platform for a US real-estate investment fund. In one bank-reconciliation workflow I measured, the time went from 8 hours to 23 minutes.
- **Ethereum standards:** I'm a named author on four ERCs. An ERC is an Ethereum standard: a shared spec that wallets and apps follow so tokens work the same way everywhere.
- **Open-source tools:** I publish the Claude Code plugins I use every day to ship and check that work.

I'm independent, based in France, and open to senior AI engineering and Web3 protocol roles, plus consulting.
More detail: [about](https://adam-boudjemaa.com/about) · [AI engineering](https://adam-boudjemaa.com/ai-engineer) · [Web3 x AI](https://adam-boudjemaa.com/web3-ai) · [services](https://adam-boudjemaa.com/services)

## Recent work

| Role | When | What I did |
|---|---|---|
| Forward-Deployed AI Engineer, Ilayer | Mar to Aug 2026 | Built the first 11-agent platform for a US real-estate private-equity fund. Search over its documents (RAG: the AI answers from the fund's own files) with checked citations, and the system says "I don't know" when the evidence is missing. Brought about 2 TB and 1.4M files from 13 sources into one place. |
| CTO, Integra | Mar 2025 to Jun 2026 | Built the engineering team from zero. Led a Layer-1 blockchain (its own base network) for real-world assets from design to a launch-ready mainnet. Cut the AWS bill by 60%. |
| Blockchain Technical Lead, Biconomy | Aug 2023 to Oct 2024 | Led a team of six on modular smart accounts, wallets run by code (ERC-4337 and ERC-7579). |

## Ethereum standards

What I wrote is listed here. How others use these standards is their work, not mine, and is not counted here.

| Standard | What it is | Status | My role |
|---|---|---|---|
| [ERC-3643](https://adam-boudjemaa.com/ercs/erc-3643) | Rules for regulated tokens, so only approved holders can own them | Final | Named author, one of five ([spec](https://eips.ethereum.org/EIPS/eip-3643)) |
| [ERC-6960](https://adam-boudjemaa.com/ercs/erc-6960) | Two-layer tokens for assets split into classes and fractions | Draft | First author, of six ([spec](https://eips.ethereum.org/EIPS/eip-6960), [code](https://github.com/Aboudjem/ERC-6960)) |
| [ERC-7410](https://adam-boudjemaa.com/ercs/erc-7410) | Lets an app lower the token spending limit (allowance) it was given | Draft | Co-author, second of three ([spec](https://eips.ethereum.org/EIPS/eip-7410)) |
| [ERC-8203](https://adam-boudjemaa.com/ercs/erc-8203) | Payments between AI agents that settle only when the work is proven | Draft, open pull request, not merged | Co-author, second of three, and reference code ([PR #1614](https://github.com/ethereum/ERCs/pull/1614), [code](https://github.com/Aboudjem/erc-8203-ref), [billing profile](https://github.com/Aboudjem/erc-8203-metered-billing)) |

A Draft standard can still change. Check the current spec before you build on it. All four: [adam-boudjemaa.com/ercs](https://adam-boudjemaa.com/ercs).

Also: an [educational ERC-3643 version](https://github.com/Aboudjem/ERC-3643) (for learning, not production; the main repo is [ERC-3643/ERC-3643](https://github.com/ERC-3643/ERC-3643)) and a [Solidity style guide](https://github.com/Aboudjem/solidity-style-guide) with Solhint and Prettier configs.

## Open-source tools

Claude Code plugins, all installed from one list called [10x](https://github.com/Aboudjem/10x). Inside a Claude Code session:

```text
/plugin marketplace add Aboudjem/10x
/plugin install <name>@10x
```

| Tool | What it does | Install name |
|---|---|---|
| [sniff](https://github.com/Aboudjem/sniff) | Opens your running app in a real browser, clicks through it like a user, and reports each bug with the steps to reproduce it. | `sniff@10x` |
| [secure-my-app](https://github.com/Aboudjem/secure-my-app) | A security review over 65 checks. Each finding shows its proof and a command to verify the fix. | `secure-my-app@10x` |
| [ui-ux-suite](https://github.com/Aboudjem/ui-ux-suite) | A design audit that points to the exact line, the measured value and the fix. | `ui-ux-suite@10x` |
| [goalify](https://github.com/Aboudjem/goalify) | Turns a large task into a brief and a stop condition, so an agent run ends with proof it is done. | `goalify@10x` |
| [loopify](https://github.com/Aboudjem/loopify) | Sets up repeating agent jobs that log what each run did. | `loopify@10x` |
| [contextify](https://github.com/Aboudjem/contextify) | Writes AGENTS.md from what the repo shows, and checks later if it is still true. | `contextify@10x` |
| [humanizer-skill](https://github.com/Aboudjem/humanizer-skill) | Names 55 patterns of AI writing, scores a draft from 0 to 100 and rewrites it. Runs locally. | `humanizer@10x` |
| [recap-studio](https://github.com/Aboudjem/recap-studio) | Turns a topic or a coding session into one offline explainer page. | `recap-studio@10x` |
| [aws-cost-audit-skill](https://github.com/Aboudjem/aws-cost-audit-skill) | Audits an AWS bill against live AWS prices. Deletes nothing without your approval. | `aws-cost-audit@10x` |

Outside Claude Code: [Sleepless](https://github.com/Aboudjem/Sleepless), a macOS menu-bar app that keeps a MacBook awake with the lid closed (`brew install --cask aboudjem/tap/sleepless`).

All tools: [adam-boudjemaa.com/tools](https://adam-boudjemaa.com/tools)

## Work in other projects

My merged pull requests to other open-source projects are public: [search them on GitHub](https://github.com/search?q=author%3AAboudjem+is%3Apr+is%3Amerged&type=pullrequests).
