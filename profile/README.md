# Phoebis Project

A router for Claude Code. Every request lands on the right account.

Phoebis Router relays Claude Code's requests to Anthropic through one of your own accounts and picks that account from a
pool. A session sticks to one account, a rate limit fails over to a sibling, prompt caches stay warm, and a web console
shows each request. You run the router yourself, on your own machine or server. Phoebis is a genus of sulphur
butterflies, migrants of the Americas that land on the right flower.

## Repositories

| Repository | What it holds |
| --- | --- |
| [phoebis](https://github.com/phoebis-project/phoebis) | Phoebis Router and its web console |
| [phoebis-companion](https://github.com/phoebis-project/phoebis-companion) | Phoebis Companion, the Claude Code plugin that reports session state to the router and gives the model a tool to read its remaining allowance |
| [phoebis-docs](https://github.com/phoebis-project/phoebis-docs) | The documentation site of the router, the companion and the proxy |
| [phoebis-marketplace](https://github.com/phoebis-project/phoebis-marketplace) | The Claude Code plugin catalog that installs the companion |
| [phoebis-proxy](https://github.com/phoebis-project/phoebis-proxy) | Phoebis Proxy, a tunnel proxy that sends a session's claude.ai Artifacts and connector calls to the router |

The documentation is published at <https://phoebis-project.github.io/phoebis-docs/>.

## A note on the terms

Phoebis Router switches between Claude accounts that you personally own and pay for. Anthropic still enforces each
account's limits, and switching accounts to work past a limit is a gray area under Anthropic's consumer terms, so you run
the router at your own risk. Do not back a shared or commercial service with consumer subscriptions.
[The router's README](https://github.com/phoebis-project/phoebis#readme) states the terms in full.
