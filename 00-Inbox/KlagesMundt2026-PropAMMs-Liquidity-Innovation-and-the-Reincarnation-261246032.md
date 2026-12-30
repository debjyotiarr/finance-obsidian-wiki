---
type: literature
status: inbox
title: "PropAMMs: Liquidity Innovation and the Reincarnation of the Sandwich Attack"
authors: ["Ariah Klages-Mundt", "Zhimeng Yang"]
year: 2026
venue: "arXiv q-fin.TR (2612.46032)"
url: https://arxiv.org/abs/2612.46032
pdf_url: https://arxiv.org/pdf/2612.46032
pdf: 00-Inbox/papers/KlagesMundt2026-PropAMMs-Liquidity-Innovation-and-the-Reincarnation-261246032.pdf
swept: 2026-12-30
posted: 2026-12-29
origin: daily sweep script
relevance: high
tags: [execution, impact, market-making]
---

# PropAMMs: Liquidity Innovation and the Reincarnation of the Sandwich Attack

## Abstract (verbatim from arXiv)
PropAMMs (proprietary automated market makers) can quote tighter spreads by screening trades against stale prices, which can lead to more efficient onchain liquidity. However, that same pricing mechanism can be abused to spoof attractive simulated quotes while delivering less during execution. We model which orders reach the posted price and how much a venue can withhold once a trader or swap aggregator commits to a route. Going beyond quote-to-fill degradation in prior work, we characterize split-route slippage extraction, where a venue spoofs quotes to win a minority share of a larger swap and changes that small leg mid-execution to extract the entire order's slippage tolerance. This works because swap routers typically check slippage only on total output, recreating a sandwich attack from inside the swap. We show why positive markouts alone cannot distinguish better liquidity from extraction, and why venues quoting below cost can prefer small shares over the full trade. Tests across six aggregator families on Ethereum and Solana confirm this router exposure, while Ethereum and Base quote replays and live swaps document simulation-dependent pricing and severe small-leg shortfalls. Routers can close this gap by enforcing per-leg minimum outputs tied to committed quotes, limiting what any venue can withhold even when other legs vary.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Market Maker Inventory Control]], [[Square-Root Law of Market Impact]], [[Optimal Execution (Almgren-Chriss)]].
