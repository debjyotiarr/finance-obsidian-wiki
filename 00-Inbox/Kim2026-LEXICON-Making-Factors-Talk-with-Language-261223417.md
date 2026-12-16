---
type: literature
status: inbox
title: "LEXICON: Making Factors Talk with Language-Grounded Anchors in Stock Return Prediction"
authors: ["Namhyoung Kim", "Jiwon Park", "Yosep Na", "Jae Wook Song"]
year: 2026
venue: "arXiv cs.LG (2612.23417)"
url: https://arxiv.org/abs/2612.23417
pdf_url: https://arxiv.org/pdf/2612.23417
pdf: 00-Inbox/papers/Kim2026-LEXICON-Making-Factors-Talk-with-Language-261223417.pdf
swept: 2026-12-16
posted: 2026-12-14
origin: daily sweep script
relevance: low
tags: []
---

# LEXICON: Making Factors Talk with Language-Grounded Anchors in Stock Return Prediction

## Abstract (verbatim from arXiv)
Modern neural architectures improve cross-sectional stock-return prediction, but their latent representations lack stable financial identities across stocks and dates. We propose LEXICON, an interpretable factor model in which prediction and explanation share one computation path. LEXICON comprises: (i) a frozen anchor dictionary of atomic financial concepts, expressed as natural-language propositions tied to market states observable at prediction time and embedded by a frozen language model; (ii) a temporal-cross-sectional encoder grounded using those observed states; and (iii) balanced Optimal Transport that composes anchors into factors. Each learned factor composition defines the factor's financial meaning and provides the weights used to compute stock-specific loadings. The systematic score thus decomposes exactly into factor- and anchor-level contributions, with a bounded idiosyncratic alpha reported separately. On CSI 300 and S&P 500, LEXICON attains the highest mean RankIC (0.0773 and 0.0128, respectively) among 11 baselines, as well as the highest gross annualized return and Sharpe ratio in both markets. Semantic audits show that anchor alignments agree with observed market states, and ablations and inference-time audits support the predictive roles of state grounding, balanced composition, and anchor identity.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
