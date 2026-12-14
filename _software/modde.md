---
title: ModDE
order: 10
kind: library
description: |
  Modular Differential Evolution with a C++ core: classic DE, JADE, SHADE, L-SHADE, jDE and thousands of new variants from interchangeable modules.
logo: /img/software/modde.svg
logo_bg: "#fbf1ea"
language: C++ / Python
license: MIT
install: pip install modde
repo: https://github.com/Dvermetten/ModDE
docs: https://dvermetten.github.io/ModDE/
pypi: https://pypi.org/project/modde/
people: [vermetten]
topics: [meta, bench]
papers:
  - title: "Modular Differential Evolution"
    venue: GECCO 2023
    url: https://doi.org/10.1145/3583131.3590417
---

`modde` builds Differential Evolution variants from interchangeable modules:
initialisation, mutation, crossover, bound correction, parameter adaptation,
population size control and more. Classic DE, JADE, SHADE, L-SHADE and jDE are
all presets of the same algorithm, next to thousands of combinations that no
paper has tried yet.

The algorithm runs in C++ behind a Python interface, every module follows its
original paper, and the presets are validated against independent
implementations. All modules and parameters form a configuration space for
tools such as irace and ConfigSpace, and runs are logged with
[IOHexperimenter](../iohexperimenter/), including the internal state of the
algorithm. It is the DE counterpart of [Modular CMA-ES](../modcma/).
