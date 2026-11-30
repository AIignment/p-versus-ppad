---
id: "pm-034-formalize"
type: step
program: "p-versus-ppad"
title: "Formalize Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD) in Lean 4"
kind: "think"
status: "verifying"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/p-versus-ppad/#step-pm-034-formalize"
tags:
  - agihome/step
  - agihome/program/p-versus-ppad
  - agihome/status/verifying
---

# Formalize Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD) in Lean 4

Program: [[programs/p-versus-ppad/index|Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD)]] · Status: `verifying` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD): Resolve whether every total search relation R in PPAD has a deterministic polynomial-time selector f_R: for every finite binary input x, R(x,f_R(x)) holds and f_R runs in time polynomial in |x|, with the polynomial allowed to depend on R; PPAD consists of polynomially balanced, polynomial-time-verifiable total search relations reducible by polynomial-time search reductions to End-of-Line on a succinctly represented directed graph of indegree and outdegree at most one with a given source, seeking a different source or a sink; this is PPAD containment in FP in search-class notation, not equality with the decision class P.

## Dependencies

### Unlocks

- [[programs/p-versus-ppad/pm-034-frontier|Map barriers, subcases & attack frontier for Deterministic Polynomial-Time Solvability of PPAD (P versus PPAD)]]

<!-- agihome:end -->

## Notes
