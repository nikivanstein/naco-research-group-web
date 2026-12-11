---
title: BLADE
order: 2
kind: benchmark
description: |
  Benchmark suite for LLM-driven Automated Design and Evolution of iterative optimisation heuristics.
logo: /img/software/blade.png
logo_bg: "#eef1f6"
language: Python
license: MIT
install: pip install iohblade
repo: https://github.com/XAI-liacs/BLADE
docs: https://xai-liacs.github.io/BLADE/
pypi: https://pypi.org/project/iohblade/
website: https://xai-liacs.github.io/BLADE/leaderboard.html
website_label: Leaderboard
people: [stein, shahane, kitharidis]
topics: [genai, bench]
projects: [2024-llamea]
papers:
  - title: "BLADE: Benchmark suite for LLM-driven Automated Design and Evolution of iterative optimisation heuristics"
    venue: GECCO '25 Companion
    url: https://doi.org/10.1145/3712255.3734347
---

BLADE is a standardised benchmarking framework for automated algorithm design
methods that use large language models, such as LLaMEA, EoH, ReEvo,
MCTS-AHD and FunSearch. It bundles problem suites (BBOB, MA-BBOB, SBOX-COST,
photonics, combinatorial and mathematical discovery problems, and more), plugs in
different LLMs and search methods, and logs every generated algorithm.

The final validation of generated algorithms is done with
[IOHexperimenter](../iohexperimenter/), and the built-in analysis tools show
convergence, code evolution and behaviour of the design process. An online
leaderboard compares methods across tasks; all of its runs and generated
algorithms are available as the [BLADE leaderboard data](../blade-leaderboard-data/) set.
