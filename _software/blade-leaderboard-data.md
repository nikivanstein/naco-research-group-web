---
title: BLADE leaderboard data
order: 12
kind: dataset
description: |
  Raw data behind the BLADE leaderboard: 3,250 runs and 637,583 LLM-generated algorithms from nine automated algorithm design methods and two LLMs.
logo: /img/software/blade-leaderboard-data.svg
logo_bg: "#f1eeff"
language: JSONL / YAML
license: CC-BY-4.0
install: https://doi.org/10.5281/zenodo.25082696
install_label: Download
repo: https://doi.org/10.5281/zenodo.25082696
repo_label: Zenodo
website: https://xai-liacs.github.io/BLADE/leaderboard.html
website_label: Leaderboard
people: [stein]
topics: [genai, bench]
projects: [2024-llamea]
papers:
  - title: "Dataset for the BLADE leaderboard (using Qwen3.8:27b and Mistral-small-4)"
    venue: Zenodo, 2026, doi:10.5281/zenodo.25082696
    url: https://doi.org/10.5281/zenodo.25082696
---

This dataset contains the complete raw data of the
[BLADE leaderboard](https://xai-liacs.github.io/BLADE/leaderboard.html), which
compares LLM-driven automated algorithm design methods on one benchmark suite,
with the same budget and seeds for every method. [BLADE](../blade/)'s default
suite has 28 problems: 5 BBOB function groups in 10-D, 17 AlphaEvolve mathematics
problems and 6 combinatorial problems. Each run evaluates 200 algorithms, with 5
seeds per method and problem.

The methods are LLaMEA, EoH, ReEvo, FunSearch, ShinkaEvolve, MCTS-AHD, LHNS-VNS
and random search, plus LLaMEA-HPO on the BBOB problems. Everything was run with
two open-weight LLMs on a local vLLM server: Qwen3.8-27B and Mistral-Small-4.

For every run, the archives hold each generated algorithm (code, fitness,
feedback, parents), every LLM prompt and response with token counts, and the
method, problem and LLM configuration. The experiment configurations, server
logs and the leaderboard build script are included, so the leaderboard can be
rebuilt and extended. The two archives are about 3.7 GB in total.
