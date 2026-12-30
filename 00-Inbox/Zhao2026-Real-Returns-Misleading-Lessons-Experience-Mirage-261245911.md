---
type: literature
status: inbox
title: "Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents"
authors: ["Yuxuan Zhao", "Sijia Chen"]
year: 2026
venue: "arXiv cs.AI (2612.45911)"
url: https://arxiv.org/abs/2612.45911
pdf_url: https://arxiv.org/pdf/2612.45911
pdf: 00-Inbox/papers/Zhao2026-Real-Returns-Misleading-Lessons-Experience-Mirage-261245911.pdf
swept: 2026-12-30
posted: 2026-12-29
origin: daily sweep script
relevance: low
tags: []
---

# Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents

## Abstract (verbatim from arXiv)
We identify experience mirage in financial large language model (LLM) agents: even real trading experiences can provide unreliable or harmful guidance. Combining statistical analyses with controlled interventions, our multi-year evaluations across six memory methods, three LLMs, and three market datasets show that this problem arises during both memory formation and memory reuse. During memory formation, trading returns reflect both market movements and trading actions. Agents may remember a profitable rebalance as a success even when it earned less than leaving holdings unchanged. During memory reuse, a lesson from a trade that outperformed its reference can lower the next decision's net return, even when the agent sees current market conditions and past reuse outcomes. Controlled experiments show that models can accurately select useful experiences when the rules for applying them are clear or can be learned from sufficient examples. In real markets, however, models still struggle to identify which experiences benefit current decisions, even when they state the conditions for reuse and check whether the current context matches. Stronger reasoning also does not consistently improve returns: it sometimes avoids harmful choices but can reduce returns by missing more profitable opportunities. Reliable financial memory requires correctly evaluating past actions and judging whether their lessons apply to current decisions. Our source code is available at https://github.com/AgenticFinLab/Experience-Mirage .

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
