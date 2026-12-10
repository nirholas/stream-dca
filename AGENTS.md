# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

A Uniswap v4 hook (Solidity, Foundry) that runs value-averaging buy orders inside other people's swaps: each period it buys enough to lift a position to a growing target, so it buys more after a price fall and nothing after a rise. No keeper bot. Unaudited.

- Homepage: https://stream-dca.pages.dev
- Source: https://github.com/nirholas/stream-dca
- Primary language: Solidity
- License: Apache License 2.0 (see the LICENSE file)

## Repository layout

- `src/hooks/StreamDCAHook.sol`: the hook. `src/base/ForgeHook.sol`: base with metadata and the `PoolManager` check.
- `test/`: `StreamDCAHook.t.sol` (32 tests, including fuzz), `StreamDCAHook.invariant.t.sol` (stateful invariants: budgets held, purchases backed, exact closes, settlement never freezes the pool, settlement never makes a trader's swap revert), `utils/ForgeTest.sol`.
- `script/Deploy.s.sol`: mines the CREATE2 salt and deploys (constructor takes only the `PoolManager`). `script/DeployLocal.s.sol`: local demo deploy.
- `web/`: the site source. `node web/build.mjs` writes `web/dist`.
- `docs/`: deploying and integrating notes. `hook.json`: the manifest `specURI()` points at.
- `lib/`: git submodules. Clone with `--recurse-submodules`.

## Setup

```bash
git clone --recurse-submodules https://github.com/nirholas/stream-dca
cd stream-dca
```

No npm install is needed. Foundry is required for the contracts; Node is only used for `node web/build.mjs`.

## Commands

| Task | Command |
|---|---|
| build contracts | `forge build` |
| test (33 tests) | `forge test` |
| build the site | `node web/build.mjs` |

Run `forge test` before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of skipping it.

## Hook rules

- The hook's only callback is `beforeSwap`, fixed by the low 14 bits of its address (mask `0x80`). Changing `getHookPermissions()` changes the salt that must be mined.
- The hook holds users' unspent budgets (ERC-20) and bought currency (ERC-6909 claims), so do not describe it as holding no funds.
- Work per swap is bounded by `MAX_PER_SWAP` (settled) and `MAX_SCAN` (looked at). Do not remove either bound.
- It is unaudited. Do not call it audited or production-ready.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/stream-dca/issues
- Questions and ideas: https://github.com/nirholas/stream-dca/discussions
- Security issues: report privately at https://github.com/nirholas/stream-dca/security/advisories/new, never in a public issue.
