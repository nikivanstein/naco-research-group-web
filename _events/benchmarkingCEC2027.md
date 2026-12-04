---
title: "Benchmarking for Automated Algorithm Design tutorial at IEEE CEC 2027"
status: active
type: tutorial
pending: true

notitle: false

description: |
  Benchmarking for Automated Algorithm Design: principles, metrics and hands-on practice with BLADE. Tutorial at IEEE CEC 2027

people:
  - stein
  - kononova

layout: event
eventdate: 2027-07-25
enddate: 2027-07-28
location: "Edinburgh, Scotland, UK"
venue: "IEEE CEC 2027"
image: /img/events/benchmarking-cec2027.png
largeimage: /img/events/benchmarking-cec2027-wide.png
header:
    og_image: events/benchmarking-cec2027.png
links:
  website: https://ieeecec.org/2027/
last-updated: 2026-12-04
---

We have proposed the 90-minute tutorial **Benchmarking for Automated Algorithm Design: Principles, Metrics and Hands-On Practice with BLADE** at [IEEE CEC 2027](https://ieeecec.org/2027/), 25–28 July 2027 in Edinburgh, Scotland. The tutorial teaches how to evaluate LLM-driven algorithm design fairly, reproducibly and at two levels: the generated algorithm and the generation process that produced it. Its core is a live, hands-on session with the open-source [BLADE](https://github.com/XAI-liacs/BLADE) benchmarking toolbox.

Large Language Models are now used to design optimization algorithms, not just to write code on request: frameworks such as LLaMEA, EoH, ReEvo, FunSearch and AlphaEvolve let an LLM propose, mutate and refine executable heuristics inside an evolutionary loop. This shifts what has to be benchmarked. Classical benchmarking evaluates one fixed, deterministic algorithm. In LLM-driven Automated Algorithm Design (LLM4AAD), the object of study is both the generated algorithm and the stochastic, costly, often closed-source generation process behind it. Current studies frequently conflate the two, mix training and test instances, omit token and call budgets, and are hard to reproduce when model backends change silently.

The tutorial builds on our recent position paper on benchmarking best practices for LLM-driven algorithm design, which adapts established black-box optimization benchmarking principles to this setting, and on BLADE (Benchmark suite for LLM-driven Automated Design and Evolution), an open-source toolbox integrated with IOHprofiler.

### Learning Objectives

After the tutorial, participants will be able to:

1. Distinguish the application problem from the design problem, and the generated algorithm from the generation process, and state which one a result is evidence for.
2. Design a sound LLM4AAD experiment: train/test instance separation, matched budgets (evaluations, runtime, LLM cost), fair baselines and contamination-aware benchmark choices.
3. Select and compute appropriate metrics: optimality gap, fixed-budget and fixed-target views and AOCC for generated algorithms; outcome over time, cost (tokens, calls, wall-clock) and diversity for generation processes.
4. Run, log and analyse an LLM4AAD benchmark with BLADE, comparing search methods and LLMs under controlled settings.
5. Report results so that others can reproduce or at least audit them, using a minimum reporting and logging schema for LLM backends that evolve.

### Intended Audience

Researchers and practitioners in evolutionary computation, metaheuristics and optimization who work on, or plan to start working on, LLM-assisted algorithm design, from PhD students to senior researchers who review or organize benchmarking studies. Familiarity with metaheuristics and basic benchmarking notions (runs, budgets, instances) is assumed; basic Python is helpful for the hands-on part. No prior experience with LLMs or LLM4AAD frameworks is needed.

### Outline (90 minutes)

1. **Why benchmarking breaks** (10 min): the LLM4AAD loop; application problem vs. design problem; generated algorithm vs. generation process; common pitfalls such as conflated reporting, train/test leakage and unreported cost.
2. **Designing the benchmark** (15 min): instance sets and generators (BBOB-style functions, combinatorial tasks such as TSP, real-world tasks); training vs. test instances; baselines under matched budgets; data contamination and contamination-resistant design.
3. **Metrics and analysis** (15 min): at the generated-algorithm level, gap, fixed-budget and fixed-target views, EAF, AOCC and generalisation across dimensions and instances; at the generation-process level, quality over time, token, call and wall-clock cost, diversity, stability across runs and sensitivity to LLM and prompt.
4. **Hands-on with BLADE** (30 min): configure an experiment, run search methods with different LLMs, log, validate with IOHprofiler, and analyse convergence, cost and search behaviour.
5. **Reproducible reporting** (10 min): LLMs as moving targets (model snapshot and access date, decoding parameters, prompts, framework commit, seeds, budgets) and a minimum logging schema for generated algorithms and generation processes.
6. **Open challenges and discussion** (10 min): algorithm artifact databases, leaderboards and competitions, exploration metrics, problem-to-method mapping, cross-paradigm baselines, cross-task generalisation and contamination-resistant benchmarks.

### Hands-on Material

BLADE is an MIT-licensed Python package (`pip install iohblade`, Python 3.11+). It bundles LLM-driven search methods (LLaMEA, EoH, ReEvo, MCTS-AHD, LHNS and a random-search baseline), black-box suites (BBOB, SBOX-COST, MA-BBOB) and real-world tasks (e.g. TSP/VRP, packing, AutoML pipelines), several LLM providers including local open-weight models, standardised logging (local, MLflow, Trackio), IOHprofiler-based validation, plotting helpers and a web app for browsing results.

Demos and exercises use small budgets and open-weight or locally served models, so no paid API access is needed. We will provide slides, a one-page benchmarking and reporting checklist, ready-made Jupyter notebooks, pre-computed experiment logs for the analysis exercises and short video demonstrations, all collected on a tutorial web page with install instructions so participants can prepare beforehand.

### Related Tutorials

The presenters' team has previously given tutorials on [benchmarking optimization algorithms](/events/benchmarkingGECCO2025/) (GECCO 2025), on [LLM-driven automated algorithm design](/events/llmdaad2026/) (IEEE WCCI 2026, [PPSN 2026](/events/llmdaadPPSN2026/)), on [LLMs for metaheuristic design](/events/llm4metaheuristics/) (GECCO 2026) and on structural bias in optimisation heuristics ([CEC 2025](/events/sbCEC2025/), [GECCO 2025](/events/sbGECCO2025/), [PPSN 2026](/events/sbPPSN2026/)).

### Presenters

- Niki van Stein, LIACS, Leiden University, the Netherlands
- Anna V. Kononova, LIACS, Leiden University, the Netherlands
