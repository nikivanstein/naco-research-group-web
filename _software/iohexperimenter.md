---
title: IOHexperimenter
order: 4
kind: benchmark
description: |
  Benchmarking platform for iterative optimisation heuristics, with standard problem suites and detailed logging.
logo: /img/software/ioh-experimenter.svg
logo_bg: "#fdf3ea"
language: C++ / Python
license: BSD-3-Clause
install: pip install ioh
repo: https://github.com/IOHprofiler/IOHexperimenter
docs: https://iohprofiler.github.io/IOHexperimenter
pypi: https://pypi.org/project/ioh/
website: https://iohprofiler.github.io/
website_label: IOHprofiler
people: [nobel, ye, vermetten, wang, stein]
topics: [bench, meta]
papers:
  - title: "IOHexperimenter: Benchmarking Platform for Iterative Optimization Heuristics"
    venue: Evolutionary Computation 32(3), 2024
    url: https://arxiv.org/abs/2111.04077
---

IOHexperimenter is the experimentation module of the IOHprofiler environment. It
provides a fast C++ core with Python bindings for running optimisation
algorithms on standard benchmark suites, including BBOB, PBO, W-model,
submodular graph problems, star-discrepancy and CEC 2013/2022 problems, and lets you add
your own problems.

Flexible loggers record performance and algorithm parameters at any
granularity, in a format that is read directly by
[IOHanalyzer](../iohanalyzer/) and [IOHinspector](../iohinspector/). Many
other packages, including [BLADE](../blade/) and [LLaMEA](../llamea/), build on it.

IOHprofiler is developed together with Sorbonne Université / CNRS and
contributors from the wider benchmarking community.
