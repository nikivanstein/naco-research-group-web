---
title: IOHinspector
order: 8
kind: tool
description: |
  Python library to load, convert and analyse benchmark data of optimisation heuristics, from the logs to the figure.
logo: /img/software/ioh-inspector.svg
logo_bg: "#e8eef8"
language: Python
license: BSD-3-Clause
install: pip install iohinspector
repo: https://github.com/IOHprofiler/IOHinspector
docs: https://iohinspector.readthedocs.io/
pypi: https://pypi.org/project/iohinspector/
people: [nobel, vermetten]
topics: [bench, moo]
papers:
  - title: "MO-IOHinspector: Anytime Benchmarking of Multi-objective Algorithms Using IOHprofiler"
    venue: EMO 2025, LNCS
    url: https://doi.org/10.1007/978-981-96-3506-1_17
---

IOHinspector loads the logs of iterative optimisation heuristics from
[IOHexperimenter](../iohexperimenter/), COCO, Nevergrad or plain CSV files,
keeps them in one open dataset format, and computes running times,
fixed-budget values, ECDFs, attainment functions, rankings and statistical
comparisons, for single- and multi-objective runs.

Built on polars, it handles data sets far too large for a web interface, and it
is the analysis engine behind the new [IOHanalyzer](../iohanalyzer/) website.
Publication-ready figures can be rendered for common venues in one call.
