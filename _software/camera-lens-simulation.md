---
title: Camera Lens Simulation
order: 13
kind: library
description: |
  Differentiable geometric ray tracing in JAX with loss builders and optimisers for lens design, including the LDG-EA evolutionary algorithm.
logo: /img/software/lens.svg
logo_bg: "#eef6fb"
language: Python (JAX)
license: MIT
install: pip install -e .
repo: https://github.com/nikivanstein/CameraLensSimulation
people: [antonov, stein, kononova]
topics: [meta]
projects: [2022-lens-design, 2026-ai4optics]
papers:
  - title: "Lens-descriptor guided evolutionary algorithm for optimization of complex optical systems with glass choice"
    venue: arXiv, 2026
    url: https://arxiv.org/abs/2601.22075
---

Camera Lens Simulation implements geometric ray tracing for rotationally
symmetric lens systems in JAX, with 64-bit precision and automatic
differentiation. It contains a lens-system data model with paraxial solvers,
loss factories for curvatures, separations and glass choices, Schott glass
catalogues, Zemax-style parsers and visualisation of lens layouts and ray fans.

The repository also contains the source code of LDG-EA, the lens-descriptor
guided evolutionary algorithm for quality-diversity optimisation of constrained
optical designs, demonstrated on a Double-Gauss design.
