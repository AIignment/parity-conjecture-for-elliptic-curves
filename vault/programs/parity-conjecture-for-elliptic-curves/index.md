---
id: "prog:parity-conjecture-for-elliptic-curves"
type: program
slug: "parity-conjecture-for-elliptic-curves"
title: "Parity conjecture for elliptic curves"
category: "Number theory & arithmetic geometry"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/parity-conjecture-for-elliptic-curves/"
repo: "https://github.com/AIignment/parity-conjecture-for-elliptic-curves"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Parity conjecture for elliptic curves

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/parity-conjecture-for-elliptic-curves/)

For every number field K and every elliptic curve E/K, is w(E/K)=(-1)^rank_Z E(K), where rank_Z E(K) is the Mordell-Weil rank and w(E/K)=product_v w(E/K_v) is the global root number? The local factors are the usual Weil-Deligne root numbers at finite places, equal to1 at all but finitely many places, and -1 at every archimedean place; their definition does not assume analytic continuation of L(E/K,s).

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/parity-conjecture-for-elliptic-curves/pm-173-formalize|Formalize Parity conjecture for elliptic curves in Lean 4]] `open` · w20
- [[programs/parity-conjecture-for-elliptic-curves/pm-173-frontier|Map barriers, subcases & attack frontier for Parity conjecture for elliptic curves]] `open` · w30

<!-- agihome:end -->

## Notes
