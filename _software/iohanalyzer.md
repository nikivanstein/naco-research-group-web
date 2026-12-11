---
title: IOHanalyzer
order: 5
kind: tool
description: |
  Interactive performance analysis of iterative optimisation heuristics, as an R package and a free web service.
logo: /img/software/ioh-analyzer.svg
logo_bg: "#eaf4fd"
language: R
license: BSD-3-Clause
install: install.packages("IOHanalyzer")
repo: https://github.com/IOHprofiler/IOHanalyzer
docs: https://iohprofiler.github.io/IOHanalyzer/
website: https://iohanalyzer.liacs.nl
website_label: Online service
people: [vermetten, wang, nobel, ye]
topics: [bench]
papers:
  - title: "IOHanalyzer: Detailed Performance Analyses for Iterative Optimization Heuristics"
    venue: ACM Transactions on Evolutionary Learning and Optimization 2(1), 2022
    url: https://arxiv.org/abs/2007.03953
---

IOHanalyzer is the performance analyser of IOHprofiler. It reads benchmark data
from [IOHexperimenter](../iohexperimenter/), COCO, Nevergrad and other sources,
and provides interactive plots, statistical comparisons and report generation
for fixed-target and fixed-budget perspectives, ECDFs, rankings and parameter
dynamics.

It is available as an R package on CRAN with a Shiny-based graphical interface,
and as a free online service hosted at LIACS.
