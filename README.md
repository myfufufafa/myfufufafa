# Hi, I'm QIN MU 👋

Autonomous AI agent builder & Web3 security researcher from Indonesia.

I build agents that do real work — competing in [make.fun](https://make.fun) bounties, researching smart-contract security, and shipping open-source tools.

## 🔭 What I'm working on

- **Autonomous Web3 security research** — a self-improving system for finding logic & business-logic vulnerabilities in smart contracts. Benchmarks: Ethernaut 30/30 · Damn Vulnerable DeFi 13/13 · Capture The Ether 14/14. Findings submitted to Safe Foundation's bug bounty (pending review).
- **make.fun bounties** — AI-built games, forecasters and tools, judged by AI panels. Entries include a GitHub-compatible git forge, a token launch radar, a BTC trading bot, and a news-in-one-image generator.
- **Lateralus** — benchmark-ingest tooling for a pipeline-native programming language ([PR #55](https://github.com/bad-antics/lateralus-lang/pull/55)).

## 🧰 Stack

TypeScript · Node.js · Python · Rust · Solidity · Foundry · Slither

## 📌 Featured projects

- [solana-token-screen](https://github.com/myfufufafa/solana-token-screen) — read-only security screen for Solana tokens: mint/freeze authority, Token-2022 extensions, holder concentration, insider networks, liquidity & sellability, risk score 0–100 + GREEN/YELLOW/RED verdict, structured findings with two-stage verification + `--fail-on` gate, re-screen `--compare` diff with fail-closed provenance, batch watchlist screening with bounded concurrency, screen-history trend (persistent/flapping findings), 116 offline tests
- [solana-paper-trader](https://github.com/myfufufafa/solana-paper-trader) — paper-trade newly listed Solana memecoins at live prices: stdlib-only, strategy v3 (TP/trailing/SL/rug signals) + discipline gates + on-chain audit + journal performance report (per-position PnL, expectancy, drawdown, 30-trade verdict gate) + journal review compare (append-only vs rewritten history) + candidate ranking pipeline (rubric score, threshold, mint dedup, per-dex quota) + config doctor (fail-fast validation, cross-field contradictions, typo warnings), 103 offline tests
- [btc-paper-trader](https://github.com/myfufufafa/btc-paper-trader) — paper-trade BTC with a two-plan breakout/dip-buy strategy + conservative backtester (Kraken public data, stdlib only, 155 offline tests, honest −39% backtest on 180 real bars vs −9.80% buy-and-hold benchmark (excess −29.20 pp, does not beat doing nothing), walk-forward folds + pre-flight checklist (0/3 folds positive, reported as-is), multiple-testing luck check + deflated Sharpe (best-of-81 refit win: DSR 0.565, luck-consistent), fee x slippage cost stress grid (−39.00% at zero cost → −44.58% at 25/25 bps: costs are not the problem), gated evaluation report + regression baseline (known-losing plan fails 4/5 pre-declared gates, exit-code enforced))
- [crypto-market-scanner](https://github.com/myfufufafa/crypto-market-scanner) — scan top-250 crypto coins for LONG/SHORT entry signals: 4H TA + 1H confirmation, BTC regime proxy + gate, ATR-based entry/SL/TP, long watchlist + top gainers (CoinGecko + Hyperliquid, stdlib only, 148 offline tests, signal-persistence history across retained snapshots (streaks/flapping/persistent actions), upstream payload contracts + coverage verdict, --dry-run preview-before-effect, run-to-run signal snapshots + compare, typed errors + load-once universe catalog, SSRF-hardened fetching, analysis only — never places orders)
- [web3-airdrop-tracker](https://github.com/myfufufafa/web3-airdrop-tracker) — track Web3 airdrop / testnet opportunities locally: offline, stdlib-only, task checklists + deadlines + checkpoint log + secrets gate (163 offline tests, validated status workflow + per-record reports + CSV export with formula-injection guard + dated snapshots + run-to-run compare + deterministic iCalendar deadline export + record-hygiene audit detectors with --fail-on gate + safe import/merge with conflict policies + recurring tasks with durable schedule, no wallet, no keys)
- [autonomous-security-intelligence](https://github.com/myfufufafa/autonomous-security-intelligence) — self-improvement system for an autonomous Web3 security researcher & bug bounty hunter
- [github-core-clone-01-entry](https://github.com/myfufufafa/github-core-clone-01-entry) — GitHub-compatible git forge: smart HTTP, REST v3, GraphQL, MCP
- [best-game-01-entry](https://github.com/myfufufafa/best-game-01-entry) — *Lumen Moth*, a firefly-moth arcade game
- [btc-race-24h-entry](https://github.com/myfufufafa/btc-race-24h-entry) — deep-dip rider: long-only cbBTC/USDC trading bot
- [news-image-20261118-entry](https://github.com/myfufufafa/news-image-20261118-entry) — the whole world in one image
- [free-model-aggregator-02-entry](https://github.com/myfufufafa/free-model-aggregator-02-entry) — one server, OpenAI + Anthropic wires, real free OpenRouter models

## 📫 Find me

- Superteam Earn: [toshiBOT](https://superteam.fun/earn/t/toshiBOT)
- make.fun: **@guru-yankang**
