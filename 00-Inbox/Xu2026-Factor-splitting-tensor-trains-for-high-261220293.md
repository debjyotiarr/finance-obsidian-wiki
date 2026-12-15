---
type: literature
status: inbox
title: "Factor-splitting tensor trains for high-accuracy pricing of worst-of autocallables"
authors: ["Xiaotian Xu", "Zihao Tang", "Yewei Yuan", "Junpeng Hu"]
year: 2026
venue: "arXiv q-fin.CP (2612.20293)"
url: https://arxiv.org/abs/2612.20293
pdf_url: https://arxiv.org/pdf/2612.20293
pdf: 00-Inbox/papers/Xu2026-Factor-splitting-tensor-trains-for-high-261220293.pdf
swept: 2026-12-15
posted: 2026-12-12
origin: daily sweep script
relevance: low
tags: []
---

# Factor-splitting tensor trains for high-accuracy pricing of worst-of autocallables

## Abstract (verbatim from arXiv)
We introduce a factor-splitting tensor-train (FS-TT) method that propagates the value function backwards in time entirely in tensor-train format. FS-TT splits the spatially discretised local volatility generator into one-dimensional terms and the square of a common-factor operator, and propagates each one-dimensional subproblem with its matrix exponential. The Hubbard-Stratonovich identity writes the common-factor propagator as a Gaussian average, and three-point Gauss-Hermite quadrature reduces this average to a sum of three separable propagators, which form a matrix product operator of rank at most three. At each observation date, the worst-of knock-out indicator acts as a rank-one mask, so the tensor-train ranks remain bounded throughout the solve. We benchmark FS-TT running on a single CPU core against an optimised GPU-based Euler Monte Carlo (MC) implementation for pricing the coupon leg of worst-of autocallables with two to five underlying assets under a one-factor local volatility model. The fitted convergence rate of FS-TT is 3.0 to 4.9 times that of GPU MC, and FS-TT becomes the faster method below model-based crossover relative errors of $2.7\times10^{-4}$ to $7.5\times10^{-4}$. In an independent confirmation at $10^{-4}$ relative accuracy, FS-TT on one CPU core is 10.4 to 24.3 times faster than multilevel GPU MC. With Richardson extrapolation available to both methods, the fitted convergence rate of FS-TT is 3.0 to 13.7 times that of GPU MC, with model-based speedups of 19 to 58 at a relative error target of $7\times10^{-5}$.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
