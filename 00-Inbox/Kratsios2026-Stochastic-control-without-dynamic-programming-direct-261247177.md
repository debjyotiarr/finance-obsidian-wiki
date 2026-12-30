---
type: literature
status: inbox
title: "Stochastic control without dynamic programming: direct optimization over combinations of path features"
authors: ["Anastasis Kratsios", "Chong Liu", "Giulia Livieri", "Philipp Schmocker"]
year: 2026
venue: "arXiv math.OC (2612.47177)"
url: https://arxiv.org/abs/2612.47177
pdf_url: https://arxiv.org/pdf/2612.47177
pdf: 00-Inbox/papers/Kratsios2026-Stochastic-control-without-dynamic-programming-direct-261247177.pdf
swept: 2026-12-30
posted: 2026-12-29
origin: daily sweep script
relevance: low
tags: []
---

# Stochastic control without dynamic programming: direct optimization over combinations of path features

## Abstract (verbatim from arXiv)
Many control and reinforcement learning problems aim to steer a state $X$ along an optimal trajectory, and requiring $X$ to follow a Markovian stochastic differential equation is only one way to do so. Instead, we parameterize the state $X$ via a bounded linear operator acting on controls that weight exogenous, possibly non-Markovian features chosen offline. This formulation covers Volterra integral and signature features. When the nested operator ranges are dense in a prescribed closed subspace of $\overline{\mathcal{H}}_T^2(\mathbb{R}^{d})$ - the space of $\mathbb{R}^{d}$-valued square-integrable progressively measurable processes on $[0,T]$ (including the full space) - our formulation asymptotically achieves the minimal expected running and terminal cost for convex, coercive losses on that subspace. By contrast, for quadratic tracking starting away from an attainable constant target, a controlled diffusion in a family sharing a common drift-diffusion domination condition suffer a strict gap even when optimizing the drift and diffusion coefficients over the family. For smooth convex running and terminal costs, our formulation makes the state linear in the control and the objective convex; at fixed resolution, exact forward-backward splitting achieves $\varepsilon>0$ objective accuracy in $\mathcal{O}(\varepsilon^{-1})$ iterations (and geometric convergence under a strongly convex penalty) without dynamic programming. We numerically evaluate our framework on a flat linear-quadratic problem which admits a closed-form solution, and on a signal-adaptive liquidation problem in mathematical finance, comparing against an approximate dynamic programming benchmark.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
