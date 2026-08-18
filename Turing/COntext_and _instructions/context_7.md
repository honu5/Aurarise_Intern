# context_7: network-branch-spectra v6 (passed every pipeline)

## 1. Status

`network-branch-spectra` v6 passed all stages on 2026-10-22: script validation, auto review round 1 and round 2 (all dimensions pass), oracle 3 of 3 trials at 98 of 98, cheat trial reward 0, and Pass@1 with both models at reward 0. The instruction text is the v5 wording, unchanged (it had already passed review); v6 changed only the instances, the reference and the provenance.

| Model | Reward | Checks | Why it failed |
|---|---|---|---|
| gpt-6-sol (max) | 0 | 43 of 98 | Nine hidden inputs gave no output: caterpillar16, heavy_a, heavy_c, heavy_e, heavy_f, heavy_g hit the 60 s limit; heavy_b, heavy_d, heavy_h were killed by SIGKILL (memory) at 30.5, 36.0 and 17.3 s. Its solver is a sparse dictionary over the whole active-edge frontier, evolved state by state. Also wrong on parallel_edges totals (see below). |
| claude-opus-5-5 (low) | 0 | 97 of 98 | Passed every run contract and all heavy inputs (dense joint tables). Failed only parallel_edges total and internal: 2.686404 vs 2.685846 and 2.218047 vs 2.217156 (errors 5.6e-4 and 8.9e-4, about 5e5 times the 1e-9 tolerance). |

Package: `tasks/network-branch-spectra-v6.zip`. Platform note: the Opus bundle "missing/unexpected trial ids" lines in pass5 are platform bookkeeping, not a task defect.

## 2. What the v5 recordings taught (basis of v6)

- v5 failed difficulty because gpt-6-sol passed 98 of 98 (42 min) with a sparse global-frontier DP with packed uint64 keys, merged by argsort, nodes ordered by simulated annealing. Opus was wrong (bugs). The v5 instances were too light for that design.
- Analysis showed that with strong annealing a global frontier and a factorised table differ by only about 0.5 to 2 bits of width. Factorisation alone is not the lever. The lever is constant factors (dense BLAS tensors instead of sparse keys) plus a planned node order. My earlier claim of a big structural gap was wrong; do not repeat it.

## 3. What v6 added

1. New reference: dense tensors per group of coupled populations. State (a, b) = pure-S lineages and lineages with no S allele; contact kills the path. Operations: push (matrix product with kernel Q times P), reward only where the others have a = 0, Toeplitz-like join, sparse close, index-map split. Lineage-count law by uniformization plus doubling in float64.
2. `plan()`: symbolic cost simulation of node orders (greedy plus 60 seeded randomised greedy trials, smallest peak of live cells). Turned one 8 GB / 55 s instance into 0.7 GB / 3 s.
3. Internal length = total minus sum over species of count times the single-allele branch (exchangeability), which avoids a huge (u, v) rectangle.
4. Eight heavy instances (12 species, recipient species with 6 or 7 extra alleles, three reticulations coupling many populations, balanced half-of-every-species branch and edge sets). Reference runs 6 to 18 s, peak 1.9 GB. The frontier baselines run out of memory or time on all eight.
5. Independent truth `truth_np.py` (sparse sorted keys, long double, a different state (a, f, d), Tavare closed form in Decimal) validated against the 50-digit mpmath `truth.py` (3.6e-15) and against the reference (4e-13); reduced 13-allele check on the heavy networks; fuzz of 240 random networks (1.6e-13); brute force; Monte Carlo (max |z| 2.9).
6. `calibrate.py` with eight one-component variants and two frontier baselines (`baselines/`): the baselines pass 6 of 15 hidden inputs, the variants fail where intended. Auto review re-ran a greedy-order and a matrix-exponential variant: both pass, so the tolerance does not depend on the reference method.

## 4. Lessons

- Read the failing model's own code, not only its result. Sol's design looked fine on its own stress inputs (10 to 16 s); the graded heavy structure (many alleles in a recipient species, coupled populations) is what broke it. Build stress instances from the structure that makes the state grow, then measure the best known baseline (annealed order) on them before shipping.
- Calibrate with programs, not guesses. Having the recorded model program plus an annealed-order variant as baselines made "all eight heavy instances fail" a measured fact.
- Opus survived every heavy input and fell only to a small semantic trap: counting the lone lineage on a finite edge after the whole sample has coalesced (a species with no sampled allele makes this possible, parallel_edges). Sol made the same mistake. One trap decided Opus, as one value decided Sol in context_6. Keep several independent small traps per task, and keep the instruction explicit enough that the verifier is fair ("the final lineage has no branch above the genealogy root").
- Both models stop when the public case matches and a self-made stress case runs. Hidden structure beyond that is where they fail.
- Reference margin: worst error 5e-12 against 1e-9 (about 345 times headroom after all variants); per-instance time at most about 9 s in the sandbox against 60 s.
- Auto review keeps: no grader wording in the instruction, every stated bound exercised, conventions pinned (alleles start at the lower end of the parent edge, root stopping rule, unrooted edge as sum of two branches, profile scope).
- Process: no local docker, oracle and cheat are checked on the platform; stale scratch files and `__pycache__` must go before packing (`pack.py` asserts none); never `pkill -f` a pattern in your own command line.

## 5. Evaluation comment and note that went with it

Comment: one factual paragraph (task and scoring, both models at reward 0 with the concrete failures, sound verifier and independent truth, oracle margin, no harness tampering, difficulty computational, auto review passed with top scores). Note under 1000 characters with the same facts compressed. Say "timed out" or "killed for memory" when that happened and give the numbers when it was wrong. No em dashes.

## 6. Next-axis candidates if a later round needs more

Queries on the rooted clade of a species set with a hybrid zone, more reticulations with a stated bound change, time-constrained expectations (length above a given height), or per-edge occupancy breakdowns.
