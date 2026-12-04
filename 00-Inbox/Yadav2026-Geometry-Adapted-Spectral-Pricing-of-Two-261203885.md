---
type: literature
status: inbox
title: "Geometry-Adapted Spectral Pricing of Two-Asset Knockout Options"
authors: ["Alvin Yadav", "Sören Petrat"]
year: 2026
venue: "arXiv q-fin.CP (2612.03885)"
url: https://arxiv.org/abs/2612.03885
pdf_url: https://arxiv.org/pdf/2612.03885
pdf: 00-Inbox/papers/Yadav2026-Geometry-Adapted-Spectral-Pricing-of-Two-261203885.pdf
swept: 2026-12-04
posted: 2026-12-02
origin: daily sweep script
relevance: low
tags: []
---

# Geometry-Adapted Spectral Pricing of Two-Asset Knockout Options

## Abstract (verbatim from arXiv)
In this paper we discuss the pricing of two-asset European knockout options with eigenfunction expansions adapted to the boundaries within the Black-Scholes framework. The standard change of variables turns the Black-Scholes equation into the heat equation on a bounded domain, and the shape of the transformed barrier selects the eigenbasis. Here, we consider Fourier sine modes for rectangles, Bessel modes for discs, and Mathieu modes for ellipses. Since the eigenfunctions are chosen to be automatically adapted to the boundary, once we have decomposed the payoff with respect to the eigenbasis, we immediately obtain an approximation of the option price as a finite sum, which holds for every maturity above a chosen minimum at once and gives the spot Greeks without further solves. A stable implementation of the method accompanies the paper. Our main contribution is a reliable, geometry-adapted implementation for continuously monitored two-asset barriers, with a careful account of the evaluation of Mathieu functions and of repeated valuation. We pay particular attention to elliptical boundaries, which require Mathieu functions computed from their three-term recurrence and a payoff projection weighted by the Jacobian of elliptic coordinates. We compare the eigenfunction approach in detail with a second-order finite-difference scheme in whitened coordinates and with the Monte Carlo method. On the curved barriers the prices agree with the finite differences to within 0.002%. At matched accuracy neither method is uniformly faster, so the case for the spectral method rests on its exact dependence on time, on cheap revaluation for new payoffs on a fixed barrier, and on its use as an independent check.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
