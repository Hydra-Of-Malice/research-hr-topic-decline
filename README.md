# research-hr-topic-decline

How do research topics **decline**? This repository holds the team's work on topic decline in an HR / management research field, using author–keyword networks, citation data, and the economic tier of authors' countries.

## Background

This project extends Chen, Kang & Wang (2026), *How academic hot topics emerge: a bipartite mutualistic network analysis*, Scientometrics 131:5317–5337, [doi:10.1007/s11192-026-05718-7](https://doi.org/10.1007/s11192-026-05718-7).

That study built yearly author–keyword bipartite networks for AI conference papers (Scopus, 1980–2023) and found that a hot topic's emergence shows up as a shift from a modular to a nested network structure (null-normalized nestedness via spectral radius; Barber's bipartite modularity *Q*).

## Our extension

We study the opposite process: topic **decline**, in an HR / management domain, using Scopus journal data.

- **Domain:** Knowledge Management or Leadership. *TBD, pending a Scopus pilot feasibility check.*

Four pillars:

1. **Network structure during decline.** How nestedness and modularity behave as a topic declines. Is decline the mirror image of emergence?
2. **Keyword-to-topic displacement.** Which keywords fade, and what replaces them.
3. **Citation lineage and reference ageing.** How declining topics cite, and how old their references are.
4. **Economic tier of the corresponding author's country** (World Bank income groups). Does decline unfold evenly across tiers?

## Research questions (draft)

- **RQ1.** How does author–keyword network structure shift during topic decline and displacement?
- **RQ2.** How do citation lineages and reference ages behave for declining vs. rising topics?
- **RQ3.** Do these patterns differ across country income tiers?

## Principles

- Objective, reproducible, auditable measures.
- Rules for defining decline and displacement are fixed **before** analysis.
- Robustness checks throughout (absent from the original study).
- Non-parametric and trend tests, reported with effect sizes.

## Status

Early planning. Data, code, and documents will be added as the work progresses.
