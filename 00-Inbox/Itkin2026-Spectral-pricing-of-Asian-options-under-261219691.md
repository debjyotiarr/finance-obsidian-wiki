---
type: literature
status: inbox
title: "Spectral pricing of Asian options under tiled local volatility"
authors: ["Andrey Itkin", "Dmitry Muravey"]
year: 2026
venue: "arXiv q-fin.CP (2612.19691)"
url: https://arxiv.org/abs/2612.19691
pdf_url: https://arxiv.org/pdf/2612.19691
pdf: 00-Inbox/papers/Itkin2026-Spectral-pricing-of-Asian-options-under-261219691.pdf
swept: 2026-12-15
posted: 2026-12-12
origin: daily sweep script
relevance: low
tags: []
---

# Spectral pricing of Asian options under tiled local volatility

## Abstract (verbatim from arXiv)
We develop a spectral method for arithmetic Asian options under local volatility that is piecewise constant in price and time. The Fourier transform of the running integral of the price is propagated across the time intervals on which the volatility is constant, by projecting the transformed equation onto the real eigenbasis of the diffusion operator on each interval. European and double knock-out claims are then evaluated by a cosine expansion on the interval that contains the average. For Bermudan claims, a cosine representation in the running integral gives a backward induction without time stepping between exercise dates. For closely spaced exercise dates, an expansion of the transition kernel on the interval reached by each increment of the running integral, with separate integration across the exercise boundary, improves convergence and permits extrapolation to American exercise. A regularity analysis identifies the boundary and interface contributions to the algebraic convergence of the eigenfunction expansion. Modifying the integrand near barriers that only truncate the price domain removes the boundary contribution. Numerical experiments show substantial accuracy and speed improvements over the tested finite-difference solver for European and barrier claims, and smaller improvements for Bermudan claims.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
