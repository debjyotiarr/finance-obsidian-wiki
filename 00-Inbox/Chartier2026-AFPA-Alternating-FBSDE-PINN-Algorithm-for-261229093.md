---
type: literature
status: inbox
title: "AFPA: Alternating FBSDE--PINN Algorithm for Structural Carbon Allowance Pricing"
authors: ["Erwan Chartier", "Matthias Ehrhardt"]
year: 2026
venue: "arXiv q-fin.CP (2612.29093)"
url: https://arxiv.org/abs/2612.29093
pdf_url: https://arxiv.org/pdf/2612.29093
pdf: 00-Inbox/papers/Chartier2026-AFPA-Alternating-FBSDE-PINN-Algorithm-for-261229093.pdf
swept: 2026-12-18
posted: 2026-12-17
origin: daily sweep script
relevance: low
tags: []
---

# AFPA: Alternating FBSDE--PINN Algorithm for Structural Carbon Allowance Pricing

## Abstract (verbatim from arXiv)
Structural models of emission trading systems determine the price of a carbon allowance based on market fundamentals, such as electricity demand, fuel prices, and cumulative emissions. Because the emission rate depends on the allowance price via the merit order of power generation, the allowance price is the solution to a fully coupled forward--backward stochastic differential equation (FBSDE). Equivalently, it solves a nonlinear, degenerate parabolic partial differential equation (PDE) in several state variables with a discontinuous terminal condition. Grid-based solvers suffer from the curse of dimensionality, and standard physics-informed neural networks (PINNs) tend to overshoot and undershoot near the terminal discontinuity. We propose an Alternating FBSDE--PINN Algorithm (AFPA) that uses two representations of the same pricing problem. The PINN enforces the local differential form of the PDE, and a deep FBSDE solver simulated by Monte Carlo provides pathwise estimates based on the probabilistic representation. These two neural networks are alternately trained and coupled through mutual consistency terms. In particular, the Monte Carlo estimates enter the PINN loss as a probabilistic consistency regularization, and we show that Monte Carlo noise in these estimates does not bias the minimizer of the expected regularization term. Collocation points concentrated near the discontinuity and an exact boundary condition at the emission cap complete the method. Numerical experiments on fully coupled benchmark FBSDEs with known solutions show that the Monte Carlo supervision reduces the PINN error at the initial state and along the trajectories by a factor of up to five, and that each coupling direction improves the receiving network when the emitting network is the more accurate one.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
