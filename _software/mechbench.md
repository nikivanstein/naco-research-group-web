---
title: MECHBench
order: 10
kind: benchmark
description: |
  Black-box optimisation benchmarks from structural mechanics: crash box, three-point bending and crash tube problems.
logo: /img/software/mechbench.svg
logo_bg: "#f3f4f7"
language: Python
license: MIT
install: git clone https://github.com/BayesOptApp/MECHBench
repo: https://github.com/BayesOptApp/MECHBench
people: [rodriguez, raponi]
topics: [bench, meta]
papers:
  - title: "MECHBench: A Set of Black-Box Optimization Benchmarks originated from Structural Mechanics"
    venue: arXiv, 2025
    url: https://arxiv.org/abs/2511.10821
---

Most black-box optimisation benchmarks are synthetic. MECHBench offers a curated
set of problems rooted in structural mechanics, based on simplified crash
simulations with the open-source explicit FEM solver OpenRadioss: a star-shaped
crash box, a three-point bending problem and a crash tube with trigger
optimisation.

Each model provides multiple outputs, so single- and multi-objective, constrained
and unconstrained tasks can be defined. The simulation is decoupled from the
optimisation logic, which makes it easy to evaluate algorithms on objective
quality, constraint satisfaction, convergence and computational cost.
