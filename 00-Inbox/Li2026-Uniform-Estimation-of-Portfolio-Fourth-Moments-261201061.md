---
type: literature
status: inbox
title: "Uniform Estimation of Portfolio Fourth Moments in a Basis of Sign Symmetry"
authors: ["Xiaoyu Li", "Zhizhou Sha", "Shuozhe Li"]
year: 2026
venue: "arXiv math.ST (2612.01061)"
url: https://arxiv.org/abs/2612.01061
pdf_url: https://arxiv.org/pdf/2612.01061
pdf: 00-Inbox/papers/Li2026-Uniform-Estimation-of-Portfolio-Fourth-Moments-261201061.pdf
swept: 2026-12-03
posted: 2026-12-01
origin: daily sweep script
relevance: low
tags: []
---

# Uniform Estimation of Portfolio Fourth Moments in a Basis of Sign Symmetry

## Abstract (verbatim from arXiv)
We study uniform estimation of the portfolio fourth moment $m_4(w) = \mathbb{E}\langle w,x\rangle^4$ over weights $w\in\mathbb{R}^n$ of $n$ assets from $T$ i.i.d. observations. Without structure, the minimax rate $\sqrt{n/T}$ is attained only by exponential-time estimators, the sample cokurtosis tensor needs $T$ of order $n^2$ (sub-Gaussian case), and no polynomial-time procedure is known to succeed when $T$ is of order $n$. Motivated by even-core estimators, we analyze laws sign-symmetric in an orthogonal basis. In a known basis, normalizing $m_4(w)$ by the squared variance gives a quadratic form on the probability simplex, reducing uniform tensor control to entrywise matrix control: an $O(n^2T)$ median-of-means estimator attains uniform relative error $\sqrt{μ\log n/T}$ under eighth moments bounded by $μ$, matched by minimax lower bounds in $(n,T)$ for fixed $μ$ and jointly in $(n,μ,T)$ for $T\geμ\log n$. For an eigenbasis of an independent covariance estimate $\widehatΣ$ in a factor model with $r$ sign-symmetric factors and a rotation-invariant bulk, only the $r$ factor directions matter, adding error $\sqrt{μ_* r}\|\widehatΣ-Σ\|_{\mathrm{op}}/g$ on the scale $\|Σ\|_{\mathrm{op}}^2\|w\|^4$ ($g$ the eigengap). A one-factor Gaussian lower bound of order $\sqrt{nσ^2/(θT)}$ (for $T$ above a threshold of order $nσ^2θ/g^2$) links the rate to effective rank. We also derive the exact expectation of the HOSVD Gram matrix. Simulations confirm the contrast between relative and absolute scales and the bias floor without bulk rotation invariance, while studies on 49 daily industry portfolios show how non-stationarity and extreme-day concentration keep Gaussian and elliptical baselines competitive at moderate $T$.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
