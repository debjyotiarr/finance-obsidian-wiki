---
type: literature
status: inbox
title: "CompanySim: Beyond Industry Taxonomies with Open Embeddings for Comparable-Company Retrieval"
authors: ["Sebastian Erhardt"]
year: 2026
venue: "arXiv cs.IR (2612.46667)"
url: https://arxiv.org/abs/2612.46667
pdf_url: https://arxiv.org/pdf/2612.46667
pdf: 00-Inbox/papers/Erhardt2026-CompanySim-Beyond-Industry-Taxonomies-with-Open-261246667.pdf
swept: 2026-12-30
posted: 2026-12-29
origin: daily sweep script
relevance: low
tags: []
---

# CompanySim: Beyond Industry Taxonomies with Open Embeddings for Comparable-Company Retrieval

## Abstract (verbatim from arXiv)
Industry codes miss most economically comparable companies: in US SEC filings, 66.5% of board-selected compensation peers and 56.4% of M&A fairness-opinion peers cross four-digit SIC boundaries. We introduce CompanySim, an open-weight 8B embedding model for comparable-company retrieval trained solely on public data: compensation peers, short and long company descriptions in English and German, and industry classifications. Fine-tuning on industry codes alone triggers what we call the Taxonomy Trap: classification rises, but cross-industry peer retrieval, German-English transfer, and market alignment fall below the base model. Joint training across all signals avoids this trade-off. On held-out US firms, CompanySim lifts compensation-peer NDCG@10 from 21.9% to 35.5% and beats Hoberg-Phillips ETNIC-3 and OpenAI's text-embedding-3-large on audited M&A peers, factor-adjusted return comovement, institutional co-holdings, and cross-sectional EV/Sales explanatory power. These retrospective market gains persist when peer labels are restricted to pre-2021 filings. Outside static public-filing networks, CompanySim generalizes to peer recovery and return comovement for post-2020 US IPOs and to German-language descriptions of private equity portfolio companies.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
