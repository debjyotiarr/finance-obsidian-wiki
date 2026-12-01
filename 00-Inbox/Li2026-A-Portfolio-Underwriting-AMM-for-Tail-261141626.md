---
type: literature
status: inbox
title: "A Portfolio Underwriting AMM for Tail Liquidity in Rare-Event Prediction Markets"
authors: ["Weilin Li", "Stefanos Chaliasos", "Jiahua Xu"]
year: 2026
venue: "arXiv cs.GT (2611.41626)"
url: https://arxiv.org/abs/2611.41626
pdf_url: https://arxiv.org/pdf/2611.41626
pdf: 00-Inbox/papers/Li2026-A-Portfolio-Underwriting-AMM-for-Tail-261141626.pdf
swept: 2026-12-01
posted: 2026-11-30
origin: daily sweep script
relevance: medium
tags: [orderbook]
---

# A Portfolio Underwriting AMM for Tail Liquidity in Rare-Event Prediction Markets

## Abstract (verbatim from arXiv)
Prediction market prices are read as probability forecasts, but for rare events they are expensive to back: selling a claim on a low-probability outcome locks nearly its full payout as collateral, so block-sized depth is scarce. Pooling the capital alone does not solve this: a price-bounded, never-default provider serves at most $O(K)$ claims per reserve $K$. To lift this ceiling, we introduce puAMM, an AMM that sells rare-event claims on $n$ markets and underwrites their aggregate liability with one shared reserve, given a joint distribution of outcomes. Two CVaR protections define the mechanism: premiums must cover the average payout over the worst $σ_2$-fraction of outcomes, and premiums plus reserve must cover it over the rarer $σ_1$-fraction, while traders bear a proportional haircut with probability at most $σ_1$. It is provably the frontier of the two protections, and it certifies $Ω(\sqrt{n})K$ notional per reserve $K$ across $n$ independent rare-event markets, with markup vanishing as $n$ grows. Numerical experiments show that at $(n,p)=(100,0.02)$ one reserve dollar backs 55.34 dollars of claims, 54.2 times the full-collateral ceiling, and that leverage tracks how rarely rare events coincide, not merely how rare they are. On Polymarket order books outside the most liquid quartile, where 10K shares cost 6.6 times the mid, puAMM is the cheaper or only venue in 64% of markets at 10K shares and in nearly every market at 100K. A replay on 907 rare-event markets is consistent with independence and shows no insolvency.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Limit Order Book Shape as Signal]].
