---
title: LLaMEA
order: 1
kind: library
description: |
  Large Language Model Evolutionary Algorithm: a Python framework that uses LLMs to generate, mutate and refine optimisation algorithms automatically.
logo: /img/software/llamea.png
logo_bg: "#eef7f4"
language: Python
license: MIT
install: pip install llamea
repo: https://github.com/XAI-liacs/LLaMEA
docs: https://xai-liacs.github.io/LLaMEA/
pypi: https://pypi.org/project/llamea/
zenodo: https://doi.org/10.5281/zenodo.13842144
people: [stein, shahane, yin, vermetten, kitharidis]
topics: [genai, meta]
projects: [2024-llamea, 2026-genaide]
papers:
  - title: "LLaMEA: A Large Language Model Evolutionary Algorithm for Automatically Generating Metaheuristics"
    venue: IEEE Transactions on Evolutionary Computation, 2025
    url: https://doi.org/10.1109/TEVC.2024.3497793
---

LLaMEA couples a large language model with an evolutionary loop. The LLM writes
complete optimisation algorithms as code, the framework evaluates them on a
benchmark, and the scores and error feedback are fed back to the LLM to mutate
and refine the best candidates. In this way LLaMEA discovers new metaheuristics
that are competitive with state-of-the-art, human-designed algorithms.

The framework supports many LLM back-ends, (μ+λ) and (μ,λ) evolution
strategies with several parent-selection schemes, optional in-the-loop hyper-parameter optimisation, and detailed
logging of every generated algorithm. Algorithms designed with LLaMEA have won
a Silver Humies award (2025) and competition prizes.

LLaMEA is the core engine of our research line on LLM-driven automated algorithm
design; use [BLADE](../blade/) to benchmark it against other methods.
