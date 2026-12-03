---
type: literature
status: inbox
title: "Settlement Observability under CFTC Section 16.03: Part I: What the Disclosure Record Can Identify"
authors: ["Maksym Nechepurenko"]
year: 2026
venue: "arXiv q-fin.TR (2612.01108)"
url: https://arxiv.org/abs/2612.01108
pdf_url: https://arxiv.org/pdf/2612.01108
pdf: 00-Inbox/papers/Nechepurenko2026-Settlement-Observability-under-CFTC-Section-16-261201108.pdf
swept: 2026-12-03
posted: 2026-12-01
origin: daily sweep script
relevance: high
tags: [hft]
---

# Settlement Observability under CFTC Section 16.03: Part I: What the Disclosure Record Can Identify

## Abstract (verbatim from arXiv)
The Commodity Futures Trading Commission (CFTC) has adopted new reporting requirements for certain event contracts. We audit Section 16.03 against three duration targets: source publication to exchange determination, its collector-relative counterpart, and determination to a venue settlement state. The settlement items added by Section 16.03(b)(2) name the event's time and date, conditional on occurrence, and a determining source. They do not themselves supply the source-publication, determination, or settlement-state timestamps needed for these targets. The mandate therefore does not guarantee direct evaluation. Identification depends on additional records and their semantic binding. We bind endpoints to predicates, retain precision and observation assumptions, and compute compatible duration ranges using classical difference constraints. Outputs distinguish points, finite intervals, one-sided bounds, unbounded ranges, and targets that cannot yet be evaluated. Observationally equivalent histories show why public records need not identify account cash availability without an additional link. Constructed examples address stale negative observations, shared clock error, reduced timestamp precision, and inconsistent evidence. Exact-arithmetic calculations are checked by exhaustive assignment enumeration within 120 sampled closed systems and 2,300 sampled strict systems. No venue latency is estimated. A proposed, unregistered protocol specifies a small Consumer Price Index (CPI) contract case series after 29 January 2027. The contribution is an auditable application of established identification and temporal-reasoning methods to the disclosure regime, with a prospective test of its practical information content.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Latency Arbitrage]].
