---
id: "prog:p-versus-ppad"
type: program
slug: "p-versus-ppad"
title: "Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD)"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/p-versus-ppad/"
repo: "https://github.com/AIignment/p-versus-ppad"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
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

- [[programs/p-versus-ppad/frt_fedad641b51a|Push the frontier: Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD)]] `verified` · w60
- [[programs/p-versus-ppad/pm-034-formalize|Formalize Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD) in Lean 4]] `verifying` · w20
- [[programs/p-versus-ppad/pm-034-frontier|Map barriers, subcases & attack frontier for Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD)]] `open` · w30
- [[programs/p-versus-ppad/task_88eb86817ad723cd|Extend the End-of-Line scan to explicit congruence cells]] `verified` · w10

<!-- agihome:end -->

## Notes
