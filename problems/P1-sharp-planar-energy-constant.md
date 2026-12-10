# P1 — A sharp constant for a difference of two Coulomb-type energies on the plane

**Status:** `CONJECTURED`. The value below is `NUMERICAL` (two independent discretisations
agree to nine digits). Partial proofs exist and are listed; none has had independent human
review. Prepared with substantial machine assistance.

## Statement

Fix `C > 0` (the case of interest is `C = 1`) and let, for `r > 0`,

    K(r) = sqrt(1 + C^2) / sqrt(r^2 + 1)  −  C / r .

`K` is negative for `r < C`, positive for `r > C`, and zero at `r = C`. In Fourier space
it is `2π W(k)/k` with `W(k) = sqrt(1 + C^2) e^{−k} − C`, which changes sign once. For a
finite signed measure `q` on the plane R² with finite Coulomb energy put

    Q(q) = ∬ K(|x − y|) dq(x) dq(y) .

**Problem.** Determine

    J(C) = sup { Q(μ) : μ a probability measure on R² } ,
    κ(C) = sup { Q(q) / ‖q‖₁² : q a signed measure on R² with q(R²) = 0, q ≠ 0 } ,

where `‖q‖₁` is the total variation.

**Conjecture.** For `C = 1`:

1. `J = 0.0554941379…`, approached by a radial density on a disc of radius
   `a* = 7.38989…` that vanishes like `sqrt(a* − r)` at the edge. The density solves a
   Love-type integral equation on the disc, and `a*` is the radius at which its solution
   first vanishes at the edge.
2. `κ = J/2 = 0.02774706895…`: the best neutral pattern is a positive part and a
   negative part, each of the optimal shape, moved infinitely far apart.
3. More strongly, for every signed `q` with positive and negative parts `q₊`, `q₋`:
   `Q(q) ≤ J · (q₊(R²)² + q₋(R²)²)`.

For `C = 2` the corresponding numerical values are `κ = 0.0052380690` and `a* ≈ 23.97`.

## What is known

- `κ ≥ J/2` trivially (separate the two parts), and `κ ≤ 0.0676` at `C = 1` is proved in
  the source below. So at `C = 1`: `0.027747 ≤ κ ≤ 0.0676`.
- Item 2 is proved for patterns whose positive and negative parts stay at distance at
  least `C` from each other, since `K ≥ 0` there.
- Radial optimality in item 1 is proved, under two numerically verified hypotheses (a
  bound on the potential of the optimal density off the disc, and spectral thresholds in
  each angular sector), for probability measures supported within `11.3425` of their
  barycentre.
- Numerical searches over non-radial and over neutral patterns found nothing larger.
- A dead end: no pointwise bound on the potential of a general probability measure can
  work; concentrated measures violate it. Symmetric rearrangement does not help either,
  since it raises both terms of `K`.

## What would settle it

A proof of item 3 (which implies 1 and 2 given the radial computation), or a measure with
`Q(μ) > 0.0554942` at `C = 1`, or a neutral `q` with `Q(q)/‖q‖₁² > 0.0277471`. A
counterexample must come with code that reproduces it.

## Source

The problem arises as the ratio of an entangling rate to a dephasing rate for two bodies
in M. Sperzel, *Entanglement from the Diósi–Penrose Model: An Exact Criterion, and Why It
Stays Small at Any Distance*, hexagon:2611.00327 (the constant appears from version 4,
submitted 2026-12-09), where lengths are in units of the separation `d`. The statement
above needs none of the physics.
