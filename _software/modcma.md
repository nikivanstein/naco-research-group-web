---
title: Modular CMA-ES
order: 9
kind: library
description: |
  A fast, modular CMA-ES in C++ for Python: switch modules independently to get CMA-ES, IPOP/BIPOP, sep-CMA-ES, MA-ES and millions of other variants.
logo: /img/software/modcma.svg
logo_bg: "#ecebfa"
language: C++ / Python
license: MIT
install: pip install modcma
repo: https://github.com/IOHprofiler/ModularCMAES
docs: https://modularcmaes.readthedocs.io
pypi: https://pypi.org/project/modcma/
people: [nobel, vermetten]
topics: [meta, bench]
papers:
  - title: "The Modular CMA-ES: A Framework for Modern Evolution Strategies"
    venue: arXiv, 2026
    url: https://arxiv.org/abs/2610.09699
  - title: "Tuning as a Means of Assessing the Benefits of New Ideas in Interplay with Existing Algorithmic Modules"
    venue: GECCO '21 Companion
    url: https://doi.org/10.1145/3449726.3463167
---

`modcma` implements the Covariance Matrix Adaptation Evolution Strategy as a set
of interchangeable modules: covariance update, step-size adaptation, sampling,
selection, restarts, bound handling and more. Each module can be switched
independently, so one optimiser covers CMA-ES, IPOP- and BIPOP-CMA-ES,
sep-CMA-ES, MA-ES, Cholesky-CMA-ES, xNES and every combination in between.

The C++ core is fast: up to 10 dimensions it is 20 to 43 times faster than
pycma. Every module supports an ask-tell interface, runs are reproducible with
per-optimiser seeds, and the full module space is exposed as a ConfigSpace for
algorithm configuration. Together with [ModDE](../modde/) it is a standard
algorithm portfolio in our benchmarking studies.
