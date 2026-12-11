---
title: BLADE_DB
order: 3
kind: tool
status: prototype
description: |
  A prototype for storing BLADE experiments in a PostgreSQL database, with an HTTP API and a web front end.
logo: /img/software/blade-db.png
logo_bg: "#e7eef5"
language: Go
install: git clone https://github.com/XAI-liacs/BLADE_db
repo: https://github.com/XAI-liacs/BLADE_db
people: [shahane, stein]
topics: [genai, bench]
projects: [2024-llamea]
---

BLADE_DB explores a database back-end for [BLADE](../blade/). BLADE runs produce
large numbers of generated algorithms, scores and logs; BLADE_DB stores them in
PostgreSQL and translates database queries into HTTP endpoints, so that BLADE
and its web interface can read and write experiment data through one service.

The schema is managed with goose migrations and type-safe queries are generated
with sqlc. This is a research prototype and still under active development.
