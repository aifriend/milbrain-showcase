# milbrain — reproducing & extending the Thousand Brains cortical model

A research showcase: an independent, verified reproduction of **Monty** (the
[Thousand Brains Project](https://github.com/thousandbrainsproject/tbp.monty)'s sensorimotor
implementation of the neocortex), and a proposal to **grow** its architecture with an indirect
developmental encoding instead of hand-designing it.

**▶ Live interactive dashboard:** https://aifriend.github.io/milbrain-showcase/
*(learned 3D reference-frame models · step-by-step evidence accumulation · per-object results · the N=5 variance study)*

> **What this is and isn't.** This is a *functional* model of the cortical algorithm — reference
> frames, sensorimotor learning, voting columns — **not** a biophysical simulation of neurons or
> spikes. It reproduces the Thousand Brains Project's Monty; all credit for Monty and the theory is
> theirs. This repo is an independent showcase (theory, results, figures) — the implementation code
> lives in a separate private repository.

---

## The result: an exact reproduction

On the `randrot_noise_10distinctobj` benchmark — 10 YCB objects, each under random 3-axis rotation
with sensor noise — the reproduction matches the documented benchmark **exactly**, and not just on
one number:

| Metric | Documented (Monty v0.42.0) | This reproduction |
|---|---|---|
| Recognition accuracy (official metric) | **100.00%** | **100%** |
| Mean match-steps | 30 | **30** |
| Mean rotation (pose) error | 12.85° | **≈12.9°** |
| Misrecognitions (5 seeds × 100 episodes) | — | **0 / 500** |
| Strict-convergence accuracy (5 seeds) | — | 99.2% ± 1.17 |

Three independent quantities agreeing (accuracy, match-steps, pose error) is far stronger evidence
than a single accuracy figure. A **multi-learning-module (5-LM) architecture** was also run
end-to-end — all five columns active and voting, 100% recognition.

*Every number here was verified against the raw benchmark table, not a summary — see the
reproduction record.*

## Growing the architecture — results so far

The reproduction is the baseline; the actual research is whether the architecture can be **grown**
instead of hand-designed. Eight results are in, all pre-registered and reported honestly — including one that corrects an earlier negative of our own:

- **Evolving the *voting topology*** on the fixed 5-column model → a **pre-registered inconclusive
  result**. On the shipped tasks we can claim neither that voting topology matters nor that it doesn't
  (10-object is ceiling-saturated; 77-object is noise-limited even at 10 seeds). The one real,
  tool-grounded finding is a *zero-mean* effect — a sparse tree helps on some object poses and hurts on
  others, cancelling in the mean. [Full write-up →](results/evolving-topology.md)

- **Evolving the *column count*** → a **first, under-powered *positive*.** A grown **three-column**
  cortex is statistically **accuracy-equivalent** to the hand-designed five-column model on 77-object
  recognition (paired TOST, ±2 pt, Holm-corrected, *p* = 0.012) while using **≈36 % of the compute** —
  denied a registered *pass* only because it needs ~4 % more integration steps, not on any accuracy
  deficit. Accuracy is conserved from 2 to 5 columns; what changes is *how* the recognition is paid for
  (parallel voting vs. serial integration time). Not yet "grown beats designed" — but the first evidence
  that the designed column count is load-bearing for *latency*, not *accuracy*.
  **Follow-up (2026-07-23): the connectivity was then tested too, and it is no better than random.**
  Varying *only* the vote matrix at fixed *N* = 3 (56 evaluations, 8 seeds, zero failures), designed
  topologies scored *slightly below* random matrices at the same edge count — the lever is edge **count**,
  not structure. But removing voting *entirely* costs ~nothing in accuracy and **2.5× the integration
  steps**, with *three* edges recovering the whole benefit — a cliff at zero, not a gradient. So the
  voting **connections** are load-bearing for latency too. A correction this forces: "evolving" overstates
  it — the three-column model was a *generated configuration*, not a search product.
  [Full write-up →](results/growing-columns.md)

- **Why the accuracy was flat** → a **verified negative that reframes the program.** Re-analysing the same
  data (no new compute), the columns turn out to make their errors on the *same* objects — inter-column
  **error correlation φ ≈ 0.75**. So *every* column count fails on the same ~7–10% of episodes; adding
  identical columns buys redundancy, not accuracy. The bottleneck is error **correlation**, not column
  **count** — and a cheap pilot showed the obvious fix (spread the sensory patches apart) is geometrically
  self-defeating on small objects. The lever for capability is column *diversity*, not *quantity*.
  [Full write-up →](results/correlation-bottleneck.md)

- **From perception to action** → the **first positive architectural result.** Following the recognition
  finding into a world the agent *changes*: an **object-factored** model — per-object dynamics in each object's
  own reference frame, plus a composition rule — plans successfully on **novel arrangements** (50%) where a
  monolithic learner given the same features, the same planner and **10× the data** collapses (3–7%). The
  deficit is *structural*, not data starvation. Reference frames pay off in **action**, on the axis the static
  task couldn't test. **Replicated across 27 configurations** (3 objects × 3 obstacle sizes × 3 seeds), and the
  factored model **admits a new object with zero interaction data** where no monolithic arm does — even one
  handed that data. The load-bearing caveat: the composition rule is *supplied*, and three pre-registered
  attempts to learn it all failed — locating the limit in the **world's contact variability**, not the learner.
  [Full write-up →](results/compositional-planning.md)

- **The environment search that followed** → a **negative, reported as one.** The page above relocates the
  open question to the choice of *environment*. Seven designs were then screened against pre-registered
  criteria and **none could host the question**. Three findings survive: interaction-forcing tracks *occupancy
  density*, not task description (predicted, then confirmed by altering only occupancy — 1% → 36%);
  environments whose constraints are *ordering* constraints **cannot teach their own rule**, because an agent
  respecting them encounters violations 0% of the time; and one design passed a non-triviality check by 90
  points while being solved perfectly by a one-line heuristic, withdrawing every result measured in it. Two
  attempts to decide whether the required properties are *jointly* satisfiable both failed with the
  **instrument**, not the environment, producing the verdict — so we do **not** claim they are unsatisfiable.
  [Full write-up →](results/compositional-planning.md)

- **…and then one of those seven rejections was withdrawn** → a **correction against our own result.** The
  densest design — the one where interaction-forcing reached 36% — had been rejected for demanding a 12-step
  planning horizon. But "how far ahead must you plan?" depends on what the planner does when it *cannot see
  the goal*, and ours fell back on straight-line distance, which in a nearly-solid environment points the
  **wrong way**: you must shove obstacles *away* from the goal to open a route. Given an estimate of
  *remaining effort* instead, the same world needs a lookahead of **3**, not 12 — and it survives a genuinely
  **learned** estimate (0.76 moves of error, structured, costing ~2 points). Under the screen's own threshold
  that design now **passes**. The check that could have flattered us was pre-registered as a control
  *because* its result was guaranteed in advance. Found by reading the planner's code, not by a run coming
  back wrong. [Full write-up →](results/compositional-planning.md)

- **Settling the column count for free** → **the search is retired by arithmetic.** Re-scoring the archived
  77-object evaluations with the *cheapest* configuration as incumbent (no new compute): accuracy is flat
  across 2–5 columns (spread 0.16 pt, every superiority test *p* = 1.0) while compute grows monotonically, so
  the optimum is the **smallest count by construction** — a four-point sweep picks a strictly better
  configuration than the search product, 2.3× cheaper, and with no landscape to search, evolving the count is
  not worth running. The correlation behind the flatness is measured constant at δ ≈ 0.75 across counts.
  Third independent line to the same place, and the "count" chapter closes.
  [Full write-up →](results/growing-columns.md#follow-up-2026-07-24--enumeration-beat-the-search-and-the-count-question-is-closed)

- **The specialists finally meet a *strong* opponent** → **a clean negative: the trees win.** On the hardest
  small-data problem this project has produced (one hidden bit, ~475 examples), every prior monolith opponent
  was a weak one — so the structural arms were re-tested against the methods that actually win at this scale,
  at identical data and **equalized tuning**, pre-registered with **no predicted winner**. Gradient-boosted
  trees over the plain features beat every specialist — attention, message passing, and expert mixtures alike
  (0.87 vs 0.75 for the best structural arm, interval clear of zero) — and were the *only* learner that also
  planned better end-to-end. The theoretical favourite (attention, which *is* the operation the rule requires)
  finished **below** the old baseline: expressible by an architecture ≠ findable at this scale.
  [Full write-up →](results/the-specialist-test.md)

**→ [Where this points next — the finding in the neuroscience literature](theory/directions-from-the-frontier.md)**

## What you can explore

- **[▶ Interactive dashboard](https://aifriend.github.io/milbrain-showcase/)** — the learned 3D
  reference-frame object models (rotatable), evidence accumulating over sensorimotor steps as the
  correct object overtakes its competitors, the per-object recognition grid, and the variance study.
- **[Theory — a neocortex research landscape](theory/neocortex-research-landscape.md)** — ten
  sub-fields of cortical neuroscience (cortical columns and their skeptics, the canonical
  microcircuit, dendritic computation, predictive coding, grid cells, the Thousand Brains Theory,
  development, connectomics, large-scale simulation, NeuroAI), with ~84 citation-verified references.
- **[The research plan](theory/research-plan.md)** — falsifiable hypotheses, method
  (ES-HyperNEAT / CPPN developmental encoding), experimental protocol, and go/kill gates for
  *growing* the architecture.
- **[Reproduction record](results/reproduction.md)** — the results, and an honest correction (an
  early "95%" reference turned out to be a fetch-summary error; the real documented figure is 100%).
- **[Evolution results — voting topology](results/evolving-topology.md)** — the first
  grow-the-architecture experiment: a pre-registered inconclusive result, the one real zero-mean pose
  interaction found, and the analysis-bug caught by adversarial review.
- **[Evolution results — growing the column count](results/growing-columns.md)** — the first
  accuracy-vs-compute frontier point: grown-3 ≈ designed-5 in accuracy at ~⅓ the compute, under-powered
  for a dominance claim, with the completeness guard and analyzer re-verification that back the number.
- **[The correlation bottleneck — why more columns don't help](results/correlation-bottleneck.md)** — the
  verified negative behind the flat accuracy: inter-column error correlation φ ≈ 0.75 (columns fail
  together), the oracle ceiling and realizable-fusion checks, and the small-object geometry that makes the
  simplest decorrelation lever a dead end.
- **[Structure, not count — compositional planning](results/compositional-planning.md)** — the agency arc:
  finding a regime where planning is genuinely required, the decisive factored-vs-monolithic transfer test
  (and why 10× data doesn't rescue the monolith), the three failed attempts to *learn* the composition rule,
  and the horizon-vs-contact-variability pincer that makes the world — not the learner — the binding
  constraint.

- **[The wall is the model of the physics](results/the-transition-wall.md)** — the agency arc's next
  chapter: with the planning horizon fixed, a **learned** model of the physics still collapses planning to
  **7.6%** even given a perfect sense of distance; the learner is at **chance** on the single fact the world
  withholds; simply **trying** a move beats predicting it (69.3% vs 39.9%) — which is deflating, because it
  means the environment never made the test expensive. Includes the decision **not** to build an eighth
  world, measured rather than argued, and three corrections to our own claims.
- **[The specialists meet a strong opponent](results/the-specialist-test.md)** — the strong-opponent test:
  every structural arm (attention, message passing, expert mixtures) re-tested against modern small-data
  monoliths at identical data and equalized tuning, pre-registered with no predicted winner — and
  gradient-boosted trees win (0.87 vs 0.75), the only learner that also plans better.

- **[Directions from the frontier](theory/directions-from-the-frontier.md)** — the grown-columns
  finding read against the neuroscience literature (cortical redundancy & degeneracy, efficient/sparse
  coding, the speed–accuracy tradeoff, developmental encoding), and the best next experiments
  (*algorithm-level*: the capabilities the system lacks).
- **[Directions at the implementation level](theory/directions-implementation-level.md)** — a companion
  assessing biophysical-realism ideas (dendritic units, bio-plausible backprop, neuromodulation, the
  genomic bottleneck): which add capability to a *functional* model and which are realism for a sister
  project — plus a fact-check of two recent-research claims.
- **[Verifying four implementation-level claims](theory/verifying-implementation-claims.md)** — the
  companion *verification* pass: four proposed directions checked against primary sources by adversarial
  research. Two survived in altered form, one was refuted, one was unsupported and partly inverted — and
  the failure mode was **inflation of real work**, not fabrication. Includes the actual published ceiling
  for bio-plausible credit assignment, why the genomic bottleneck is a regularization result rather than a
  compute one, and the control our own grown-3 claim still owes.
- **[ALIFE 2026 abstract](paper/alife2026-abstract.md)** — the work-in-progress writeup.

## The idea, in one paragraph

The Thousand Brains Theory casts the neocortex as thousands of near-identical cortical columns, each
learning object models in reference frames and voting to a consensus. Monty realizes this — but its
*architecture* (how many learning modules, how they connect, the voting topology) is entirely
hand-designed. Biological cortex, by contrast, is **grown** by local developmental rules. This
project asks whether an indirect developmental encoding can *grow* the Thousand-Brains architecture,
and whether grown structure matches or beats the hand-designed one. An adversarial literature search
(July 2026) found this intersection — evolutionary/developmental encoding × reference-frame cortical
models — **unoccupied**.

## Reproducibility

All reproduction numbers above were measured against **Monty v0.42.0** (commit `61fcea3d`), pinned
to that exact release. The run used the `randrot_noise_10distinctobj_surf_agent` experiment in a
containerized, CPU-only environment with headless software rendering, on 2026-07-11. The documented
reference figures come from the raw `benchmarks/ycb_10objs.csv` table, which is identical across
v0.38.0 to v0.42.0. The full run record is in [Reproduction record](results/reproduction.md). The
implementation code is in a separate private repository, so this repo holds the results, not a
runnable pipeline.

## Credit & license

Monty and the Thousand Brains Theory are the work of the **Thousand Brains Project** (formerly
Numenta), released under the MIT License. This repository is an independent reproduction and
research proposal, not affiliated with or endorsed by them. Written content and figures here are
licensed **CC BY 4.0** (see [LICENSE](LICENSE); copyright and prior-work attribution in [NOTICE](NOTICE)).
