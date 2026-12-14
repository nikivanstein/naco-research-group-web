---
title: PyOCRP
order: 16
kind: library
description: |
  A Python platform for optimizing container relocation problems: more than 30 published algorithms, many problem variants, and command-line and graphical interfaces.
logo: /img/software/pyocrp.svg
logo_bg: "#eef3f9"
language: Python
install: |-
  git clone https://github.com/TR-LW-4/PyOCRP
  pip install -r requirements.txt
repo: https://github.com/TR-LW-4/PyOCRP
people: [liu, fan]
topics: [sustain, meta]
projects: [2022-ai-for-logistics]
---

PyOCRP is a Python-based platform for developing and benchmarking algorithms
for container relocation problems: retrieving containers from a stacked yard
bay in a given order with as few relocations as possible. It supports
restricted and unrestricted relocations across multiple variants, including
distinct and duplicate retrieval priorities, stowage-based retrieval orders,
and online settings.

The platform implements more than 30 published algorithms and runs them on
standard benchmark instance sets, such as the Caserta instances. Command-line
and graphical interfaces let you run experiments, compare the results of
several algorithms, and replay every retrieval and relocation in the yard.

Researchers can build new solvers from reusable components and add new problem
variants through the platform's existing interfaces.
