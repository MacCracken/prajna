# prajna — Roadmap

> **Open work only**, in the order to do it. The reference is complete and its API is frozen
> since 1.0.0. What shipped, milestone by milestone with its numbers, is in
> [`CHANGELOG.md`](../../CHANGELOG.md); the current version, pins and module list are in
> [`state.md`](state.md); measured results are in [`../benchmarks.md`](../benchmarks.md).
>
> **Thesis:** prove the family's **first second-order / nested gradient** — the
> meta-gradient, differentiating a loss *through* an inner SGD step (MAML /
> learned-optimizer) — is expressible assembly-up in everything-is-i64 Cyrius,
> hand-derived and finite-difference-gated over a two-level computation.

## Rules for every change

- **The API is frozen** ([ADR 0001](../adr/0001-api-freeze.md), [`../api.md`](../api.md)).
  Extend it with new functions, never with a changed signature. A new public function or
  module is a minor; fixes, docs and pin sweeps are patches; a breaking change is a 2.0.
- **The gates are the contract, not the digits.** Every hand-derived gradient has a
  finite-difference (FD) gate through `src/fdgate.cyr`, which fails on NaN and Inf.
- **The gates live in `tests/prajna.tcyr`.** `src/test.cyr` is a stub on purpose.
- **The sine meta-training block in `tests/prajna.tcyr` must mirror `src/main.cyr`**, same
  network and same schedule. A weaker schedule made that assertion false once. The forgetting
  runs (`ec_*`) use the demo's schedule too. The first-order sine, learned-optimizer and text
  blocks are deliberately shorter than the demo's; do not "align" them.

```sh
cyrius deps
cyrius build src/main.cyr build/prajna && ./build/prajna   # exit 0 = every gate passes
cyrius test                                                # the FD gates, a few seconds
```

CI also runs `tests/prajna.bcyr`, and `tests/prajna.fcyr` under `timeout 10`.

---

## Start here — a hardening audit

**Why.** The last audit is from June ([`audit-0.6.md`](audit-0.6.md)). The sibling libraries
and references each had one in November; prajna did not. Some of its instruments measure
nothing:

- `tests/prajna.bcyr` times an empty function.
- `tests/prajna.fcyr` passes four bytes to a function that ignores them.
- **One gate checks nothing.** `sine_sanity` (`src/sine.cyr`) runs the Hessian-vector gate at
  the sine configuration, but `nm_config` allocates a zero direction (`NvW1`, `Nvb1`, `NvW2`,
  `Nvb2`) and nothing fills it, so `nm_hvp_gate` compares 0 with 0. Proof (2026-12-22): with a
  factor 2 removed from the R-pass (`nm_rpass`) that gate still passes, and with a random
  direction it fails. The full meta-gradient gate catches the same error, so no result is
  wrong, but "3 gates pass on a sampled task" in `docs/benchmarks.md` claims too much. The
  fixed-size gate (`nm_init`) does fill its direction.
- **`ec_forward` and `ec_backward` have no size check.** `ec_init` (`src/ewc.cyr`) sizes their
  buffers for 8 rows. With more active rows they overwrite the weight snapshot, the Fisher
  values and whatever was allocated next, with no error.

**Approach.** One patch, with no change to any result. Use the siblings' method: plant one
wrong term at a time in each hand-written backward pass, and check that a gate fails.

**Steps.**
1. In `sine_sanity`, fill the direction with random values (`t_randn`) before `nm_hvp_gate`.
   Do it after `sine_sample_task`, so the sampled task stays the same. The demo seeds again
   after this gate, so its output does not move (tried: byte-identical, and the gate passes).
2. Replace the empty benchmark with four real rows, and record them before changing anything
   else: the nonlinear meta-gradient, the learned-optimizer unroll, one text meta-step, and one
   step of the forgetting model.
3. Replace the empty fuzz body with random shapes through `nm_config` and random parameters
   through the three gates. Fill the direction there too. Inputs 1–4, hidden units and rows
   1–8, and parameter sd 0.5, 1 and 2 are safe: 600 such shapes took 0.39 s with no false
   failure, well inside CI's 10 s.
4. Bound `ec_forward` and `ec_backward` by the row count their buffers were allocated for (kept
   in a global, not a literal 8: the replay work below allocates larger ones). Past the bound,
   `ec_forward` can return NaN, which every gate rejects, and `ec_backward` can return without
   writing. The alternative is to state the limit in `docs/api.md`.
5. Plant the mutants. First one: drop the `(1 − h²)` factor in `ec_backward`.
6. In both harness files, call `main` from a bare statement and exit through `SYS_EXIT`, not
   the literal 60. On agnos 60 is not exit.

**Done when:**
- `docs/audit/<date>-audit.md` (a new folder here) lists the findings above, each mutant and
  the gate that killed it, with every survivor explained;
- `cyrius bench` prints the four rows, and the fuzz harness fails when a gate is broken on
  purpose;
- the demo's output is unchanged.

**Tried** (2026-12-22, scratch copy). Scaling every analytic gradient by 1 + e fails every gate
at e = 0.5%, and all but the second-order one at 0.1%, so the tolerances are tight and need no
change. Five single-term mutants, the first one above included, were each killed by at least
one gate.

**Needs** nothing. The small corrections at the end of this file can ride the same patch.

---

## After that — how many old examples does replay need?

**What is wrong today.** The headline "replay retains task A, 0.56 against 0.00006" is one
seed, and the replay buffer holds **all four** points of task A (`ec_init` copies them into
`EC_Xab`). That is training on both tasks at once, not a small memory. The verdict that EWC
(the Fisher penalty) fails also comes from the task: a four-point zigzag can only be
memorized, so nothing learned from one point helps another. On that task, over 20 random
starts (scratch run, 2026-12-22):

| stored points of task A | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| mean task-A loss after task B | 1.11 | 1.11 | 0.52 | 0.27 | 0.016 |

Even with all four, 2 of the 20 starts kept more than a tenth of the naive loss (worst 0.15).

**Approach.** Add a second task pair that can be generalized, and vary the number of stored
points. Use the same 1→8→1 network, steps and learning rates as `src/main.cyr`: 2,000 steps at
0.3 on task A, then 3,000 at 0.03 on task B.

- **Task A:** y = 0.7·sin(3x) at 32 points on [−2, −0.5]. **Task B:** y = −0.7·sin(3(x+1)) at
  32 points on [0.5, 2]. Use exactly these. A true mirror image of task A gives about half the
  forgetting.
- **Points:** point i of 32 sits at (i + 0.5) / 32 of the interval. Stored point q of r is the
  one at index (2q + 1)·32 / (2r), rounded down. Spacing from the end points changes the rows
  for one and two stored points.
- **Replay:** r stored points for r = 1, 2, 4, 8, 16, 32, repeated to fill 32 slots, so old and
  new data weigh the same.

**First step.** Put it in a new module, `src/replay.cyr`, and leave the frozen `ec_*` functions
alone. It can reuse `ec_forward` and `ec_backward` through the active-data globals (`EC_X`,
`EC_T`, `EC_M`), but only after this:

1. Call `ec_init`, then **re-allocate the working buffers for 64 rows before any use**: `EC_Z`,
   `EC_Hh`, `EC_dHh` and `EC_dZ` at 64 × 8, and `EC_Y`, `EC_dY` and `EC_dXd` at 64. Without it
   the passes write out of bounds. A scratch test got 17 of 25 gradients wrong, with no error.
2. Seed and draw the weights again, in `ec_init`'s order and with its sd of 0.5: `ec_init`
   always seeds 31415. The table below uses seeds 31415 to 31434.
3. Write its own old-task loss and Fisher. `ec_loss_a` and `ec_fisher` are fixed to four points.

**What to expect** (20 starts, scratch runs, 2026-12-22; none of these runs diverged). Two
programs written separately agree on the means they share; the worst cases and the row at 200
come from one of them.

| | mean task-A loss | worst | mean task-B loss |
|---|---:|---:|---:|
| naive (nothing stored) | 2.51 | 4.24 | 0.009 |
| replay, 1 stored point | 0.27 | 0.45 | 0.010 |
| replay, 2 | 0.059 | 0.092 | 0.011 |
| replay, 4 | 0.0064 | 0.029 | 0.013 |
| replay, all 32 | 0.0050 | 0.018 | 0.013 |
| EWC, penalty 50 | 0.92 | 2.54 | 0.015 |
| EWC, penalty 200 | 0.65 | 3.98 | 0.040 |
| EWC, penalty 1,000 | 0.28 | 3.11 | 0.12 |

So EWC does work on this pair: it beats naive on all 20 starts at 50 and at 1,000, and on 19 at
200. Its mean never reaches that of four stored points, and its worst case stays bad. An
independent program with 40 other starts gave the same ranking. Penalty 1,000 is at the edge of
stability: at least one of those 40 diverged, and 11 of 20 diverge at 10,000. Report the number
of diverged starts beside each mean, and use 50 and 200 as the headline.

**Done when:**
- `docs/benchmarks.md` has the table for both task pairs, with starts, mean, worst case and
  diverged count, and its old row says the buffer held all of task A;
- a gate in the suite passes over three starts: four stored points keep the old-task loss under
  a tenth of naive, **and** the loss with one stored point is above the loss with four. The
  first half alone does not prove r is honoured, since one stored point passes it on half the
  starts;
- the gate fails when the setter ignores r or stores nothing;
- the suite stays under about 10 s. The three-start gate alone takes about 1 s. The full
  20-start sweep took 54 s on a busy machine and 21 s on a quieter one, so it belongs in the
  bench;
- `docs/api.md` lists the new functions.

**Needs** the audit first, because both touch `src/ewc.cyr`. A new public module makes it a
minor.

**Tried.** The textbook Fisher for a squared loss, which leaves out the residual, gives a
similar trade at a smaller penalty (median task-A loss 0.02 at 10, task B 0.15), diverges on
every start at 200, and does not change the ranking.

**Sources.** Very small memories beat methods designed for continual learning
([arXiv:1902.10486](https://arxiv.org/abs/1902.10486)). Papers rarely say how they compute
EWC's Fisher term, and it changes the results
([arXiv:2502.11756](https://arxiv.org/abs/2502.11756)). EWC's weights vanish when the model
already fits the old task well ([arXiv:2603.18596](https://arxiv.org/html/2603.18596)).

---

## Maintenance — any patch

- **Pin and dep sweeps** when cyrius, rosnet, tyche or akshara cut new tags. The FD gates must
  stay green. The demo's last digits may move; say so in the CHANGELOG.

---

## Settled

One line each, so nobody proves them again. The numbers are in the CHANGELOG entry named.

- The second-order meta-gradient matches finite differences in the scalar, linear and nonlinear
  (Pearlmutter R-operator) cases, and the first-order one (FOMAML) does not (0.1.0, 0.2.0).
- Meta-training improves few-shot adaptation: sine loss 2.48 → 1.56 (0.2.0), text NLL 2.37 →
  0.49 (0.4.0).
- **At this size full second-order MAML and FOMAML tie**, 1.692 against 1.690 (0.2.0). Finn et
  al. (2017) report the same.
- A learned optimizer beats the best fixed-rate SGD, 0.096 against 0.107, and a recurrent one
  reaches 0.085 (0.3.0).
- A bare `f64_le` passes on NaN. All gates and training checks go through `src/fdgate.cyr`
  (0.6.0, 0.6.1).

## Looked at and not worth it

- **Reptile with several inner steps.** It is degenerate at one inner step. First- and
  second-order MAML already tie here, so a third first-order method would show nothing new.
- **Another Fisher formula to rescue EWC on the shipped four-point task.** Tried over 20 starts:
  no better, and it diverges at large penalties.
- **The logit-reversal fix for EWC** ([arXiv:2603.18596](https://arxiv.org/html/2603.18596)). It
  is defined for classifier outputs, and this model is a regression.
- **Loss-of-plasticity studies.** They need very long task sequences to show the effect, and no
  consumer asks.
- **Splitting `fdgate.cyr` into its own library.** No other repo depends on prajna. ADR 0001
  allows it later, if a consumer asks.
- **Sharing the parameter addressers and the per-gate perturb loop.** Left in each module on
  purpose (CHANGELOG 0.6.3): it would need function-value indirection and make the reference
  harder to read.

## Out of scope

- **The test-time-memory / Titans incarnation** (TTT/Titans learned-memory at
  inference) — that is the `generative-paradigms.md` **Beyond / Type-2** rung, gated
  behind the Type-2 recurrent reference; prajna only supplies its differentiable
  core. Not built here until Type-2 exists.
- **GPU** (mabda) — CPU f64 only; the meta-grad is the point, not throughput.
- **The recursive-self-improvement orchestration** (generate→verify→retrain) — a
  *tarka recipe*, mapped in agnosticos `planning/self-improvement-lane.md`, not prajna.
- **RL / reward / search** — tarka's, always.
- **Language-model continual learning**: self-distillation fine-tuning
  ([arXiv:2601.19897](https://arxiv.org/abs/2601.19897)), sparse memory fine-tuning and the
  like. They need a model that learns from examples in its prompt, or one with a memory layer.
  prajna's text model is an embedding and a linear head, 72 parameters, so it has nothing to
  distil from. They belong to anukulana, which runs a real imported transformer with LoRA. Do
  not grow a transformer here to host them.

## Small corrections to make

Found on 2026-12-22 in other files of this repo.

**`docs/development/state.md`**
- "Toolchain": the 6.5.27 paragraph and the story below it are history, told in the CHANGELOG
  (1.0.1). One line is enough. "`cyrius test` does not run `[build].test`" is no longer true:
  since cyrius 6.6.17 it runs both (CHANGELOG 1.0.3).
- "Surface": `src/sine.cyr` has no `f64_sin` of its own; cyrius supplies it. The gates are in
  `tests/prajna.tcyr`, not `src/test.cyr`.
- "Verification" still carries the date of 1.0.0 and "2 passed / 0 failed". The suite is 34 of
  34 in `tests/prajna.tcyr`, plus the stub's 2.
- "Dependencies": rosnet 1.4.1, tyche 1.2.2 and akshara 1.3.3, all in use (`cyrius.cyml`).
- "Next" says no active engineering; point it here.

**`docs/benchmarks.md`**
- "Footprint" is from June (224 KB, 2,246 lines, `cyrius test` 290 ms). Re-measure. On
  2026-12-22: 120,312 bytes with dead-code removal at 1.0.4, 2,084 lines in 13 files under
  `src/`, and 3.1 s for the suite (6.5 s when the machine was busy).
- "Convergence": the sine loss ends at 1.560, not 1.598, which is its value after 800 of the
  1,000 steps. The scalar demo ends at θ = 3.499, not 3.493.

**Elsewhere**
- `README.md` calls `f64_sin` sovereign; it is cyrius's.
- `SECURITY.md`'s supply-chain table lists the June tags as the pinned ones. Name `cyrius.cyml`
  instead.
- `CLAUDE.md` describes this file as "Milestones through v1.0"; it now holds the open work. Its
  "`var buf[N]` = N bytes" is true inside a function; at module scope it is N i64 slots.
