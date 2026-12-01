---
type: literature
status: inbox
title: "When the Peg Breaks: Modeling and Measuring Stablecoin Depeg Losses across DeFi"
authors: ["Weilin Li", "Jiahua Xu"]
year: 2026
venue: "arXiv cs.CR (2611.41377)"
url: https://arxiv.org/abs/2611.41377
pdf_url: https://arxiv.org/pdf/2611.41377
pdf: 00-Inbox/papers/Li2026-When-the-Peg-Breaks-Modeling-and-261141377.pdf
swept: 2026-12-01
posted: 2026-11-30
origin: daily sweep script
relevance: low
tags: []
---

# When the Peg Breaks: Modeling and Measuring Stablecoin Depeg Losses across DeFi

## Abstract (verbatim from arXiv)
Stablecoins and pegged coins are integrated deep into DeFi: pledged as collateral in lending markets, paired on AMMs, reached through vaults that lend to those markets, and held in the reserves of other coins. When such a coin loses its peg, these connections carry the loss to parties who never held it, and make it larger. Prior studies of depegs trace the coin's price, its holders' flows and causes. We give, to our knowledge, the first systematic study of how DeFi integration spreads and enlarges the losses of a depeg: we model the places a coin reaches as a graph of DeFi protocols, and derive for each kind of connection who loses and how much. The largest term arises in lending markets that fix the coin's oracle price at par: anyone can buy the coin cheaply, borrow real assets against it and never repay, leaving the loss with the lenders (oracle arbitrage). Empirically, we studied the depeg events over the last three years. 34 stablecoins and pegged tokens over USD 10M market cap depegged. In 15 depeg events, lending markets kept pricing the coin above the market, and these events caused a total loss of USD 686.8M: 66% fell on lenders who never held the coin, 27% on holders, 5% on borrowers and 2% on AMM liquidity providers. Every term of the bound is public chain state, so a coin's worst case can be computed before its depeg. Among the 30 largest of the pegged coins listed in lending markets, a fall to half of par would result in a loss from USD 291.2M (mETH) to USD 52.83B (USDT), and would cost the coin's lenders up to USD 1.05B (wstETH).

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
