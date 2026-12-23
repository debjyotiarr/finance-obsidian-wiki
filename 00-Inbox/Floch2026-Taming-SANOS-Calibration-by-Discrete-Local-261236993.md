---
type: literature
status: inbox
title: "Taming SANOS: Calibration by Discrete Local Volatility"
authors: ["Fabien Le Floc'h"]
year: 2026
venue: "arXiv q-fin.CP (2612.36993)"
url: https://arxiv.org/abs/2612.36993
pdf_url: https://arxiv.org/pdf/2612.36993
pdf: 00-Inbox/papers/Floch2026-Taming-SANOS-Calibration-by-Discrete-Local-261236993.pdf
swept: 2026-12-23
posted: 2026-12-22
origin: daily sweep script
relevance: medium
tags: [options]
---

# Taming SANOS: Calibration by Discrete Local Volatility

## Abstract (verbatim from arXiv)
SANOS represents the risk-neutral distribution at each expiry as a mixture of lognormal kernels centred at fixed nodes. Calibrating its weights by a linear program under convex-order constraints produces sparse solutions whose density develops holes wherever active nodes are further apart than the kernel width, causing Dupire local volatility to explode beyond the quotes while remaining slow to solve. Generating the discrete weights instead via one implicit Fokker-Planck step per expiry with the lognormal kernel inside the calibration loop guarantees absence of static arbitrage by construction and reduces calibration to a small unconstrained least-squares problem. Making DLV reliable in practice requires a narrow kernel ($η=0.05$), a single fixed graded grid common to all expiries, cancellation-free out-of-the-money wing evaluation, and Andreasen-Huge time interpolation with a delayed start on the first interval to avoid both the wing blowup of SANOS linear price blending and the near-zero Dirac comb. Across 151 SPX surfaces of 2025, DLV achieves 0.72 bp median RMSE in 0.06 second per surface, matching a repaired linear program at 64 times the speed, with smooth Dupire local volatilities and well-behaved PDE spot gammas.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Gamma Exposure and Dealer Hedging]].
