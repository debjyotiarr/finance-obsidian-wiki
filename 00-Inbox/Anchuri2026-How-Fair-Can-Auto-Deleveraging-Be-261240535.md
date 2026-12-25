---
type: literature
status: inbox
title: "How Fair Can Auto-Deleveraging Be Without Increasing Risk?"
authors: ["Pranay Anchuri"]
year: 2026
venue: "arXiv cs.GT (2612.40535)"
url: https://arxiv.org/abs/2612.40535
pdf_url: https://arxiv.org/pdf/2612.40535
pdf: 00-Inbox/papers/Anchuri2026-How-Fair-Can-Auto-Deleveraging-Be-261240535.pdf
swept: 2026-12-25
posted: 2026-12-24
origin: daily sweep script
relevance: low
tags: []
---

# How Fair Can Auto-Deleveraging Be Without Increasing Risk?

## Abstract (verbatim from arXiv)
Perpetual futures let traders go long or short on an asset by posting equity against a position. When the price moves faster than an exchange can liquidate losing positions, the exchange forcibly closes winning positions to cover the losses. This is called auto-deleveraging. The exchange must decide which accounts to cut, by how much, and how fair the cuts are. Campbell et al. showed how to cut positions so as to minimize the exchange's risk. Schlegel and Mamageishvili derived a family of rules from axioms. We ask a related question: given a bound on the risk, what is the fairest way to cut the positions? We show that every rule in the homogeneous axiomatic family with a finite parameter solves a convex optimization problem with one penalty per account. Our formulation adds a risk constraint and minimizes the position-weighted variance of the percentage cuts. At minimum risk, the rule is consistent. If the minimum risk is zero, it is also split-proof. On 10 October 2025, Hyperliquid forcibly closed short positions in 67 markets in a little over a minute. We study the 18 largest, in which 544 million dollars of short positions were closed, and reconstruct the 39,482 short positions in these markets. For the rule of Schlegel and Mamageishvili with theta = -1, the Gini coefficient of the percentage cuts is 0.38. Holding the exchange's risk fixed in each market, we obtain a Gini coefficient of 0.02 on the realized price path, and 0.03 and 0.16 under prices simulated from returns in the month before and the week after the crash. We also audit which positions Hyperliquid actually cut. At comparable leverage, positions on isolated margin were cut on average 37 percentage points more than positions on cross margin.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
