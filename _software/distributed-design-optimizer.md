---
title: DistributedDesignOptimizer
order: 11
kind: library
description: |
  Modular Python framework to set up, execute and process distributed optimisation for multidisciplinary engineering design.
logo: /img/software/ddo.svg
logo_bg: "#eaf3f5"
language: Python
license: LGPL-3.0
repo: https://github.com/SebastianEllmaier/DistributedDesignOptimizer
docs: https://sebastianellmaier.github.io/DistributedDesignOptimizer/
people: [ellmaier, stein, kononova]
topics: [meta]
projects: [2024-vehicle-design]
papers:
  - title: "DistributedDesignOptimizer: A Modular Python Framework for Setup, Execution and Processing Distributed Design Optimization"
    venue: WCCM-ECCOMAS Congress 2026
    url: https://doi.org/10.23967/wccm.2026.184
---

Multidisciplinary design optimisation of complex engineered systems, from cars
and aircraft to robots, involves coupled subsystems that each have their own
design variables, constraints and objectives. Distributed optimisation lets each
subsystem keep control over its local variables while coordination drives the
whole system towards a consistent optimum.

DistributedDesignOptimizer provides an algorithm-independent way to define such
problems, a choice of state-of-the-art distributed algorithms behind a unified
algorithmic structure, standardised benchmark problems, runtime processing and
an interactive viewer, and deployment on a local machine or a computing cluster.
