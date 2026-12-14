---
title: MA-BBOB
order: 6
kind: benchmark
description: |
  Many-affine BBOB: a generator of new benchmark functions from affine combinations and shifts of the 24 BBOB problems.
logo: /img/software/mabbob.svg
logo_bg: "#eef4fb"
language: C++ / Python
license: BSD-3-Clause
install: pip install ioh
repo: https://github.com/Dvermetten/Many-affine-BBOB
repo_label: Paper code
docs: https://iohprofiler.github.io/IOHexperimenter
people: [vermetten, ye, nobel]
topics: [bench, meta]
papers:
  - title: "MA-BBOB: A Problem Generator for Black-Box Optimization Using Affine Combinations and Shifts"
    venue: ACM Transactions on Evolutionary Learning and Optimization
    url: https://arxiv.org/abs/2312.11083
  - title: "MA-BBOB: Many-Affine Combinations of BBOB Functions for Evaluating AutoML Approaches in Noiseless Numerical Black-Box Optimization Contexts"
    venue: AutoML Conference 2023, PMLR 224
    url: https://proceedings.mlr.press/v224/vermetten23a.html
---

The BBOB suite is the standard benchmark for continuous black-box optimisation,
but its 24 functions are a small and fixed set. MA-BBOB generates arbitrarily
many new problems by taking weighted combinations of several BBOB functions
with a shared, randomly placed optimum. The weight sampling is designed to avoid
biases, and the generated functions fill the space between the original "pure"
BBOB functions well, as measured with exploratory landscape analysis.

This makes MA-BBOB well suited for training and testing algorithm selection and
configuration methods, and for checking whether conclusions drawn on BBOB
generalise. The generator is built into [IOHexperimenter](../iohexperimenter/)
as `ioh.problem.ManyAffine` and is one of the problem suites in
[BLADE](../blade/). The paper repository contains the reproduction code, the
instance definitions and the ELA and performance data.
