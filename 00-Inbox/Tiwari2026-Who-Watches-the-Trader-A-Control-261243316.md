---
type: literature
status: inbox
title: "Who Watches the Trader? A Control Architecture and Factorial Simulation for LLM/Agentic AI Safety in Financial Decision-Making"
authors: ["Naresh Tiwari"]
year: 2026
venue: "arXiv cs.CY (2612.43316)"
url: https://arxiv.org/abs/2612.43316
pdf_url: https://arxiv.org/pdf/2612.43316
pdf: 00-Inbox/papers/Tiwari2026-Who-Watches-the-Trader-A-Control-261243316.pdf
swept: 2026-12-29
posted: 2026-12-27
origin: daily sweep script
relevance: low
tags: []
---

# Who Watches the Trader? A Control Architecture and Factorial Simulation for LLM/Agentic AI Safety in Financial Decision-Making

## Abstract (verbatim from arXiv)
LLM agents are moving from summarising markets to acting in them, so a manipulated or stale-data trading agent can create irreversible financial positions. We propose WATCHER, a seven-layer control architecture--Witness, Authorize, Throttle, Corroborate, Halt, Evaluate, Record--in which safety-critical controls are enforced outside the LLM in deterministic code. We define a factorial evaluation protocol crossing control configurations with clean, fake-headline injection, and stale-data-plus-volatility scenarios, and run it in a reproducible synthetic simulation (2,000 Monte Carlo paths per cell, 252 days each; no real LLM, market data, or capital). Controls are failure-mode specific: source corroboration cut injection-following from 100% to 30.7%, while limits and halts bounded damage. Full WATCHER reduced mean maximum drawdown under injection from 13.95% to 4.94% and daily 95% VaR from 1.51% to 0.59%, with a leverage-matched baseline showing composition adds value beyond deleveraging. Safety has a measurable price, mostly in upside: clean mean return 5.59% vs 11.76% unguarded, but Sharpe 0.92 vs 0.78. We argue this safety budget should be reported as a first-class result in financial agent evaluations.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
