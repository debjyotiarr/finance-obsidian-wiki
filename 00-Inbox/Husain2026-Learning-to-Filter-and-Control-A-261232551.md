---
type: literature
status: inbox
title: "Learning to Filter and Control: A Deep FBSDE Approach to Partial Information"
authors: ["Bilal Saleh Husain", "Sebastian Jaimungal"]
year: 2026
venue: "arXiv q-fin.MF (2612.32551)"
url: https://arxiv.org/abs/2612.32551
pdf_url: https://arxiv.org/pdf/2612.32551
pdf: 00-Inbox/papers/Husain2026-Learning-to-Filter-and-Control-A-261232551.pdf
swept: 2026-12-22
posted: 2026-12-19
origin: daily sweep script
relevance: medium
tags: [execution]
---

# Learning to Filter and Control: A Deep FBSDE Approach to Partial Information

## Abstract (verbatim from arXiv)
Stochastic control problems with latent factors arise naturally in many applications involving decision-making under uncertainty, yet they often do not admit closed-form optimal strategies. Moreover, when the state space is high-dimensional, or when the filter has no closed form, approximating optimal controls often proves challenging. Here, we propose a deep learning method that scales well with dimension and can handle settings where no closed-form filters are available. In our approach, a recurrent neural network first learns the filter from simulated paths of the latent factor and the observations. We then use a deep Picard iteration to solve the forward-backward stochastic differential equation that characterizes the optimal control, with the learned filter in place of the exact one. We test the method on two classes of control problems with latent information: multi-asset optimal execution, with both linear and nonlinear filters, and portfolio selection. Through extensive numerical experiments with up to $50$ assets, we demonstrate that the learned policies are close to optimal, with mean relative control errors below 2.5\% and estimated mean relative value losses below 0.05\%.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Optimal Execution (Almgren-Chriss)]].
