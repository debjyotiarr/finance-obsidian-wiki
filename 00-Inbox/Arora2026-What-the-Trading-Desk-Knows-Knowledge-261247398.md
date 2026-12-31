---
type: literature
status: inbox
title: "What the Trading Desk Knows: Knowledge and Practice Gaps in LLM Option Valuation"
authors: ["Abhinav Arora", "Nandan Seth", "Min Heo", "Neisarg Dave"]
year: 2026
venue: "arXiv q-fin.ST (2612.47398)"
url: https://arxiv.org/abs/2612.47398
pdf_url: https://arxiv.org/pdf/2612.47398
pdf: 00-Inbox/papers/Arora2026-What-the-Trading-Desk-Knows-Knowledge-261247398.pdf
swept: 2026-12-31
posted: 2026-12-29
origin: daily sweep script
relevance: low
tags: []
---

# What the Trading Desk Knows: Knowledge and Practice Gaps in LLM Option Valuation

## Abstract (verbatim from arXiv)
Adding a reference document to the prompt is a common way to fix a language model's errors on technical calculations. We ask what such a document must contain to help. We separate two causes of error: a knowledge gap, where the model does not know the method, and a practice gap, where several valid methods exist and the answer depends on which one a trading desk uses in practice, a choice the question never states. We test claude-opus-5 and gemini-3.1-flash-lite on 65 option-valuation questions covering volatility surfaces, lattice pricing and higher-order Greeks. Each question is asked twice, with and without one inserted document, and graded against a reference answer fixed before any model call. The two models need different things from the document. It closes Flash-Lite's knowledge gaps on the Greek questions, which Opus already answers correctly without it. It closes Opus's practice gaps on the surface and lattice questions, where Opus knows the method but not which convention to use; on the lattice questions Flash-Lite stays wrong either way. Opus's lattice failures are refusals: it finds the gap in the question and names the standard fix, but applies it only once the document states the convention. We also find that a model's own numerical self-check catches a missing formula but often misses a misread question. As models get stronger, what they need from a document shifts from methods to conventions.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
