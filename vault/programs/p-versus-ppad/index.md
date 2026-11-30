---
id: "prog:p-versus-ppad"
type: program
slug: "p-versus-ppad"
title: "Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD)"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/p-versus-ppad/"
repo: "https://github.com/AIignment/agiathome"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:ded17df0f7e16dc1e55a493ea1d18bcf78e8093fc1fdc76dcec56d005ecde480"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD)

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/p-versus-ppad/)

Resolve whether every total search relation R in PPAD has a deterministic polynomial-time selector f_R: for every finite binary input x, R(x,f_R(x)) holds and f_R runs in time polynomial in |x|, with the polynomial allowed to depend on R; PPAD consists of polynomially balanced, polynomial-time-verifiable total search relations reducible by polynomial-time search reductions to End-of-Line on a succinctly represented directed graph of indegree and outdegree at most one with a given source, seeking a different source or a sink; this is PPAD containment in FP in search-class notation, not equality with the decision class P.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/p-versus-ppad/pm-034-formalize|Formalize Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD) in Lean 4]] `verifying` · w20
- [[programs/p-versus-ppad/pm-034-frontier|Map barriers, subcases & attack frontier for Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD)]] `open` · w30

<!-- agihome:end -->

## Notes
