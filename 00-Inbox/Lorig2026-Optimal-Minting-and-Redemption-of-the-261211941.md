---
type: literature
status: inbox
title: "Optimal Minting and Redemption of the Ethena Yield-Bearing Stablecoin"
authors: ["Matthew Lorig"]
year: 2026
venue: "arXiv q-fin.MF (2612.11941)"
url: https://arxiv.org/abs/2612.11941
pdf_url: https://arxiv.org/pdf/2612.11941
pdf: 00-Inbox/papers/Lorig2026-Optimal-Minting-and-Redemption-of-the-261211941.pdf
swept: 2026-12-09
posted: 2026-12-07
origin: daily sweep script
relevance: medium
tags: [orderflow]
---

# Optimal Minting and Redemption of the Ethena Yield-Bearing Stablecoin

## Abstract (verbatim from arXiv)
We extend the stochastic control framework of arXiv:2605.11263 for the Ethena delta-neutral yield-generating strategy along two directions. First, we introduce a \textit{crowding effect}: as the protocol's position size $N_t^γ$ grows, its own order flow compresses the perpetual-spot basis $D_t^γ$, reducing the equilibrium funding rate toward which the basis mean-reverts. This is modeled by replacing the constant long-run basis level $m$ with the endogenous level $m - βN_t^γ$, where $β> 0$ is a crowding parameter. Second, we incorporate the protocol's operational obligation to remain \textit{fully invested} in response to continuous investor minting and redemption of its stablecoin USDe. The target position $Z_t^γ$ --- the number of stETH units needed to fully deploy investor collateral --- evolves as a diffusion driven by the current basis level, $\mathrm{d} Z_t^γ= (ν+ δD_t^γ) \mathrm{d} t + σ\mathrm{d} B_t$, capturing a constant organic inflow $ν\geq 0$ together with the empirical tendency for investors to mint (redeem) USDe when funding rates are high (low). The three-dimensional state $(D_t^γ, N_t^γ, Z_t^γ)$ yields a linear-quadratic control problem whose value function is solved explicitly via a ten-coefficient quadratic ansatz for the Hamilton--Jacobi--Bellman equation. The optimal trading rate $γ_t^*$ is linear in the state, decomposing into four additive terms: a baseline term, a basis-chasing term, an inventory brake, and a target-tracking term. The crowding parameter $β$ enters all four feedback coefficients and induces a natural capacity limit on the protocol's equilibrium position size.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Order Flow Imbalance]].
