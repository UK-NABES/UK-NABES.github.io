---
layout: post
title: "October 2026 Workshop Summary: Reading Group on Hybrid Process-Machine Learning Models"
date: 2026-10-26 17:26:00 -0000
categories: news
---

For October’s workshop, NABES members split into groups to discuss three different
papers implementing hybrid process-machine learning models:
* [Knowledge-guided graph machine learning improves corn yield mapping in
the U.S. Midwest](https://doi.org/10.1016/j.rse.2026.115287)
* [Knowledge-Guided Machine Learning for Operational Flood Forecasting](https://doi.org/10.1029/2024WR039064)
* [Inferring processes within dynamic forest models using hybrid modelling](https://doi.org/10.1111/2041-210x.70347)

After discussing the individual papers, the groups came back together for a broader
discussion. This focussed on the different ways that knowledge can be incorporated
with machine learning models. Constraints on the loss function seem most typical, as
is done with physics-informed neural networks (PINNs). Alternatively, constraints can
be imposed on what interactions/correlations are possible within the system based
on expert knowledge. However, this could lead to misidentifiability issues (predicting
the right things for the wrong reasons) if some of that knowledge is flawed.

Bayesian PINNs could give a network the flexibility to add/remove interactions while
including process knowledge as priors on what interactions exist.
