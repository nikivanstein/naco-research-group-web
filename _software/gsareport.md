---
title: GSAreport
order: 12
kind: tool
description: |
  Easy-to-use global sensitivity analysis reports: variance-, density- and model-based methods in one interactive report.
logo: /img/software/gsareport.png
logo_bg: "#f5f9ee"
language: Python
license: MIT
install: docker pull ghcr.io/nikivanstein/gsareport:main
repo: https://github.com/nikivanstein/GSAreport
docs: https://nikivanstein.github.io/GSAreport/
zenodo: https://zenodo.org/badge/latestdoi/445445786
people: [stein, raponi]
topics: [xai]
papers:
  - title: "GSAreport: Easy to Use Global Sensitivity Reporting"
    venue: Journal of Open Source Software, 2022
    url: https://doi.org/10.21105/joss.04721
  - title: "A Comparison of Global Sensitivity Analysis Methods for Explainable AI With an Application in Genomic Prediction"
    venue: IEEE Access, 2022
    url: https://doi.org/10.1109/ACCESS.2022.3210175
---

GSAreport generates a complete global sensitivity analysis of a model or
simulator: it samples the inputs, evaluates the model (or uses existing data)
and produces an interactive HTML report with Sobol, Morris, FAST, DGSM,
delta-moment, PAWN and SHAP-based analyses.

It runs as a Docker container without writing any code, or as a Python package,
and builds on SALib. GSAreport is used to explain machine-learning models and
expensive engineering simulators alike.
