---
type: literature
status: inbox
title: "Loss-Versus-Rebalancing for Proprietary AMMs: A Local-Time Comparison with Constant-Function Market Makers"
authors: ["Santiago Di Paolo", "Agustín Muñoz González", "Juan Pablo Pinasco"]
year: 2026
venue: "arXiv q-fin.TR (2612.39489)"
url: https://arxiv.org/abs/2612.39489
pdf_url: https://arxiv.org/pdf/2612.39489
pdf: 00-Inbox/papers/Paolo2026-Loss-Versus-Rebalancing-for-Proprietary-AMMs-261239489.pdf
swept: 2026-12-24
posted: 2026-12-23
origin: daily sweep script
relevance: high
tags: [hft, market-making]
---

# Loss-Versus-Rebalancing for Proprietary AMMs: A Local-Time Comparison with Constant-Function Market Makers

## Abstract (verbatim from arXiv)
Unlike constant-function market makers (CFMMs), which quote a fixed curve, proprietary automated market makers (PropAMMs) are on-chain pools repriced by one maker around its fair-value estimate. We study the loss-versus-rebalancing (LVR) of a curve, or of a replenished quote, as half the price's local time integrated against the depth measure. We prove the identity for atomic depth measures and show that, for a Brownian price and a compactly supported holding density, a fixed quote ladder that is never re-centred converges to the curve's LVR as its spacing vanishes. Re-centring at every update turns a PropAMM's LVR into a charge per window rather than a rate. When the quote is centred at fair value, the information lag is $L$ and one informed taker trades at the end of the window, the expected charge net of the half-spread $h$ is the Bachelier strangle $2σ\sqrt{L}\,ψ(h/(σ\sqrt{L}))$. Shorter blocks leave a CFMM's LVR of $σ^2/8$ unchanged and only shift it between fees and arbitrage profit, whereas a shorter information lag lowers the PropAMM's charge. On Ethereum, builder-side ordering supplies the timing condition among a set of sufficient conditions for zero gross LVR: it applies when maker and taker have equal latency and each submits as soon as it receives its information.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Market Maker Inventory Control]], [[Latency Arbitrage]].
