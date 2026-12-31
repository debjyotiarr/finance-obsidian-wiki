---
type: literature
status: inbox
title: "Gaussian Process Covariances for the Prediction Error of Boosted Trees"
authors: ["Agus Sudjianto", "Aijun Zhang"]
year: 2026
venue: "arXiv stat.ML (2612.48777)"
url: https://arxiv.org/abs/2612.48777
pdf_url: https://arxiv.org/pdf/2612.48777
pdf: 00-Inbox/papers/Sudjianto2026-Gaussian-Process-Covariances-for-the-Prediction-261248777.pdf
swept: 2026-12-31
posted: 2026-12-30
origin: daily sweep script
relevance: low
tags: []
---

# Gaussian Process Covariances for the Prediction Error of Boosted Trees

## Abstract (verbatim from arXiv)
Gradient-boosted trees do not report how far a prediction may be from the regression function or how errors at different inputs are related. We model the error of a fitted boosted model as a Gaussian process whose mean is the boosted prediction, whose scale comes from held-out residuals after a noise variance is removed, and whose covariance shape is supplied separately. Boosting through fixed trees and then back through them in reverse order is a block symmetric Gauss--Seidel sweep. It is therefore exactly a Gaussian process posterior mean at every input, with explicit prior and posterior covariances. Because CatBoost computes the forward half of this sweep once its splits are chosen, the covariance can be attached to a fitted CatBoost model. For the scale, the cancellation of shared noise known from comparing models by cross-validation, applied to held-out residuals and a noise estimate from trees grown without the response, gives a consistency condition under second moments. In our synthetic, plasmode and real-data experiments, covariances from the fitted CatBoost trees track the error of a single model better than adversarial forest kernels and small ensembles, and about as well as large ensembles at a fraction of the cost. Intervals from a boosting variant built for inference undercover, because its error is mostly bias. No shape captures the systematic part of the error, the noise estimate fails when trees grown without the response cannot represent the regression function, and for intervals on the response a model of the noise variance matters more than the error covariance.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
