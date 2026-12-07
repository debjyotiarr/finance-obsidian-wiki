---
type: literature
status: inbox
title: "BATTLE: Belief-Augmented Two-Timescale Learning Algorithm for General-Sum Stochastic Games and its Application in Algorithmic Collusion"
authors: ["Nan Chen", "Yumin Xu", "Ruixun Zhang", "Mingyue Zhong"]
year: 2026
venue: "arXiv q-fin.MF (2612.07868)"
url: https://arxiv.org/abs/2612.07868
pdf_url: https://arxiv.org/pdf/2612.07868
pdf: 00-Inbox/papers/Chen2026-BATTLE-Belief-Augmented-Two-Timescale-Learning-261207868.pdf
swept: 2026-12-07
posted: 2026-12-04
origin: daily sweep script
relevance: medium
tags: [market-making]
---

# BATTLE: Belief-Augmented Two-Timescale Learning Algorithm for General-Sum Stochastic Games and its Application in Algorithmic Collusion

## Abstract (verbatim from arXiv)
We propose a belief-augmented two-timescale learning (BATTLE) algorithm for general-sum multi-agent reinforcement learning. Rather than solving a Nash equilibrium each episode as in the traditional Nash Q-learning, our approach combines a perturbed best-response rule, a fictitious-play belief estimator that requires observing only rivals' actions, and a two-timescale schedule that updates Q-values faster than policies and beliefs to tame non-stationarity. We prove that, from any initialization in the basin of a Lyapunov-stable rest point, the process converges with high probability to an $ε$-Nash equilibrium, without the global-optimum or saddle-point conditions the literature typically imposes. Applying BATTLE to the numerical examples of Bertrand oligopoly and algorithmic market making, we find that collusion is contingent, not universal. We isolate several decisive factors behind collusion formation. Initial policies and agents' patience determine which equilibrium the market reaches. Explicit belief modeling separates robust reward-punishment collusion from fragile pseudo-collusion. In market making, we identify adverse selection as a novel disciplining force-as informed trading intensifies, learned quotes retreat toward the competitive benchmark, so tacit collusion is likeliest in markets dominated by uninformed liquidity traders.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Market Maker Inventory Control]], [[Adverse Selection]].
