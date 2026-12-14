---
type: literature
status: inbox
title: "Feynman-Kac forward-backward interference for quantum option pricing"
authors: ["Boualem Djehiche", "Björn Löfdahl"]
year: 2026
venue: "arXiv q-fin.CP (2612.18482)"
url: https://arxiv.org/abs/2612.18482
pdf_url: https://arxiv.org/pdf/2612.18482
pdf: 00-Inbox/papers/Djehiche2026-Feynman-Kac-forward-backward-interference-for-261218482.pdf
swept: 2026-12-14
posted: 2026-12-11
origin: daily sweep script
relevance: low
tags: []
---

# Feynman-Kac forward-backward interference for quantum option pricing

## Abstract (verbatim from arXiv)
We study quantum option pricing using the forward and backward forms of the Feynman-Kac formula. By conditioning at an intermediate date, the option value can be expressed as a pairing between a discounted forward distribution and a backward continuation value. We construct a quantum circuit that retains both evolutions in superposition and estimates their pairing by interference. For European puts and calls, put-call parity allows us to work with the common time value, which vanishes as the spot tends to zero or infinity. Subtracting intrinsic value introduces a Dirac source, which we remove by a Green-function correction. We approximate the remaining pricing equation by a Fourier series and apply Schrödingerization to solve it using a quantum circuit. We show that, with a continuous auxiliary coordinate and exact propagation, the interference measurement recovers the option price given by the Fourier approximation for any choice of intermediate date. For a Black-Scholes put, we compare the prices obtained from Qrisp statevector simulations with those obtained by solving the same equations directly on the auxiliary grid, by solving the Fourier pricing equation without the auxiliary coordinate, and by the Black-Scholes formula. This separates errors due to the circuit, the auxiliary grid and the Fourier approximation.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
