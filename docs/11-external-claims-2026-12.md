# 11 — External claims, December 2026 (abc, Vojta, effective Mordell and others), and the state of the November proof

**Status of this page:** a dated record of public sources, read on 2026-12-10. It is not a
review of the mathematics, and nothing here was reproduced in this repository. Each item is
marked **read** (the primary source was opened by the maintainer's assistant), or
**reported** (secondary coverage only). This record was prepared with substantial machine
assistance and has had no independent human review. It continues
[doc 10](10-external-claim-2026-11.md).

## 1. The new announcement (7 December 2026)

Levent Alpöge posted on X that, a few days after the work recorded in doc 10, he and a
colleague not yet named obtained, "heavily" using Claude: the abc conjecture (over number
fields, uniform, with Szpiro's conjecture), effective forms of Roth's theorem and the
subspace theorem, effective Mordell and Shafarevich, Vojta's conjecture with Bombieri–Lang,
effective Zilber–Pink for mixed Shimura varieties, a candidate notion of "absolute
shtuki", a new proof of the extended Riemann hypothesis with Artin's and Dedekind's
conjectures by Stepanov's method, and corollaries such as the Skolem problem. He writes
that what was found was "the right definition". (**reported**: the post is not readable
without an account; text as passed to the maintainer and as quoted by news sites.)

**No proof has been released.** What is public is an archive of formal statements,
`alpo.ge/statements_only.tar.gz` (**read**: 69,913 bytes, ETag
`732bbdadd7ce495a9b75aac81a521b3b` on 2026-12-10): 41 Lean files, 7,424 lines, importing
only Mathlib, each ending in `theorem statement : Statement := sorry`. The files contain no
added axioms and no `native_decide`. Read as text only; not built.

What the statements say, from the files read:

- `AbcInequalityRationals`: for every n, for coprime positive a, b with a + b = c,
  `c ≤ K · rad(abc)^(1 + 1/(n+1))` with `K = tower 3 (12n + 90)`, a triple tower of
  exponentials. A fully effective abc.
- `AbcInequalityFields`: versions over number fields with a double-exponential constant in
  the degree and the precision.
- `ExtendedRiemannHypothesis`: for every number field F, `(s − 1)·ζ_F(s)` extends to an
  entire function whose zeros in `Re s > 0` have `Re s = 1/2`.
- `VojtaConjecture` (390 lines): defines varieties, divisors, places and Weil functions
  itself, then states an explicit form (five nested exponentials) and a form uniform in
  the degree of the point.
- `ZilberPinkConjecture`, `EffectiveMordell`, `SharpMordellConjecture` (787 lines) and
  the rest were listed, not read in full.

**The open question about these files is faithfulness**: whether each formal statement,
with its home-made definitions, is the conjecture mathematicians mean. A compiled proof
proves exactly what is written. No review of the 41 statements was found anywhere as of
2026-12-10. The author himself says some of the release is still wrong ("some garbage").

Reactions (**reported**, Scientific American, 8 December): A. Sutherland: until there are
proofs these are unverified claims, and several would rank among the year's top results
if true; H. Pasten: the post says very little. No statement was found from Scholze, Stix,
Mochizuki, Tao or Buzzard on the December claims.

## 2. The November proof, as it stands

- **Code** (**read**, GitHub API, 2026-12-10):
  `leanprover-community/riemann-hypothesis`, Apache-2.0, about 1.29 GB, last push
  2026-12-10, 464 open issues, described as the archive "being cleaned up by members of
  the Lean community"; `lsernau/grh-lean`, "A short Lean 4 proof of the Generalized Riemann
  Hypothesis", published 2026-11-25, 11.8 MB.
- **Machine checks** (**read**, Sutherland's page `math.mit.edu/~drew/grh/`, last updated
  2026-11-27): the source compiles; the five headline theorems depend only on the three
  standard axioms; every module replays through the Lean kernel; two independently written
  kernels (nanoda, con-leche) accept the full export and lean4lean accepts every module;
  independent implementations of the statement comparison confirm the five theorems
  against the community's challenge file; a sandboxed rebuild reproduces the export byte
  for byte. Rubinstein's page records the same for the short proof (**reported**).
- **Human account** (**reported**, Rubinstein's page): a 45-page outline of the short proof
  and a 265-page guide; neither is a complete proof on paper, and no refereed account
  exists. The author's own note said he did not yet command the whole argument.
- **Objections.** A claim that the proof's "geometric witnesses" are vacuous (a predicate
  that is trivially true) circulates (**reported**). E. Schiller's audit, arXiv:2611.37492
  (**read**: title and abstract), reports an independent successful build and axiom check
  and asks whether a trivially true predicate invalidates a kernel-checked proof. Our
  reading: a trivially true auxiliary predicate cannot make a kernel-checked proof of
  Mathlib's `RiemannHypothesis` wrong; it can only mean that part of the archive is
  unnecessary. That reading has not been checked by us against the archive.
- **Institutions** (**reported**): the Lean FRO and the Mathlib Initiative certified the
  statement and proof of RH on 21 November; the Clay Mathematics Institute called the
  announcement historic on 4 December and has decided nothing about the prize, whose rules
  require publication and a waiting period.

## 3. What is established on 2026-12-10

1. A Lean proof of Mathlib's `RiemannHypothesis` and of the stated theorems on Dirichlet
   L-functions compiles and is accepted by several independent checkers. This is as strong
   as machine verification currently gets.
2. No complete human-readable proof exists, and the mathematical community has not said it
   understands why the theorem holds.
3. The December claims have statements and no proofs. They are unverified.

## 4. What to watch

| Source | Key for comparison on 2026-12-10 |
|---|---|
| `alpo.ge/statements_only.tar.gz` | ETag `732bbdadd7ce495a9b75aac81a521b3b`, 69,913 bytes |
| `alpo.ge/` and `alpo.ge/remark.pdf` | 11,625 and 245,114 bytes |
| `github.com/leanprover-community/riemann-hypothesis` | last push 2026-12-10T05:24Z |
| `github.com/lsernau/grh-lean` | last push 2026-11-25T20:45Z |
| `math.mit.edu/~drew/grh/` | updated 2026-11-27 |
| `math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/` | guide revised 2026-12-09 (reported) |
| Hexagon, search "Alpöge", "abc" | many derived, unrefereed postings |
| Lean Zulip; clay.org | not read |

The decisive events, in order: proofs replacing the `sorry`s and compiling; specialists
confirming that the formal statements are the conjectures; a human-readable account of the
new definition.
