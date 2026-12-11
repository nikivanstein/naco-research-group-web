---
title: BIAS toolbox
order: 11
kind: tool
description: |
  Detects and explains structural bias in continuous optimisation algorithms, with a deep-learning extension (Deep-BIAS).
logo: /img/software/bias.svg
logo_bg: "#f1f6ef"
language: Python / R
license: BSD-3-Clause
install: pip install struct-bias
repo: https://github.com/nikivanstein/BIAS
pypi: https://pypi.org/project/struct-bias/
zenodo: https://doi.org/10.5281/zenodo.7803623
people: [vermetten, stein]
topics: [bench, meta, xai]
papers:
  - title: "BIAS: A Toolbox for Benchmarking Structural Bias in the Continuous Domain"
    venue: IEEE Transactions on Evolutionary Computation 26(6), 2022
    url: https://doi.org/10.1109/TEVC.2022.3189848
---

Structural bias is the tendency of an optimisation algorithm to prefer some
regions of the search space regardless of the objective function, for example
the centre or the boundaries. The BIAS toolbox tests for this by running an
algorithm on a function without structure and applying a battery of
statistical tests to the final positions.

The Deep-BIAS extension uses a trained neural network to predict not only
whether an algorithm is biased but also the type of bias, and explains the
prediction with explainable-AI techniques. A ready-to-use Docker image with
Jupyter is available.
