# context_8: linear-extension-statistics v3.0.0 (passed every pipeline)

Read after `HARD_TASK_PLAYBOOK.md`, `TASK_REVIEW_CHECKLIST.md` and `context_4.md` to `context_7.md`. This file records how a task that both models solved in v1 was hardened in two rounds until both failed, and what to reuse next time.

## 1. Status

`linear-extension-statistics` v3.0.0 (mathematical-sciences / applied-mathematics) passed all stages on 2026-11-05/06: script validation (1 warning), auto review round 1 (all dimensions pass), oracle 3 of 3 at 115 of 115, cheat trial reward 0, Pass@1 with both models at reward 0, and auto review round 2 (pass5RewardValidation, all dimensions pass).

| Version | gpt-6-sol (max) | claude-opus-5-5 (low) | What changed |
|---|---|---|---|
| v1.0.2 | reward 1 (4 min) | reward 1 (20 min) | original: parts of at most 34 elements |
| v2.0.0 | reward 0, 38/83 (9 orders timed out) | reward 1, 83/83 | parts up to 80 elements, two regimes (treewidth at most 3, or few down-sets) |
| v3.0.0 | reward 0, 108/115 (H05 timed out) | reward 0, 74/115 (5 timeouts, 6 wrong descent counts) | added the descent distribution and joint position tables |

Package: `linear-extension-statistics-v3.0.0.zip` (24 files, 4.4 MB; `tests/cases.json` is 12 MB because of the joint tables). Work tree and evidence: `work_les/` (final evidence in `work_les/proto/ev5`).

## 2. The task in one paragraph

A single Python program reads a finite partial order (relations given as covers, full closure or a mix, labels shuffled) and reports, exactly: e(P); position distributions of up to 4 elements; before-counts of up to 4 pairs; e(P - x) for up to 3 removals, with implied relations kept; the number of extensions with each number of descents with respect to a supplied natural labelling; and n by n joint position tables for 1 or 2 pairs. Python 3.11 plus numpy only, 60 s, 1 CPU, 4 GB per order, 16 orders, all exact, binary reward.

## 3. How each round was won (the core lessons)

### Round 1: v1 to v2. Attack the bound the instruction gives away.
- v1 said every indecomposable part has at most 34 elements. That told the models that a down-set DP fits, and both wrote one and passed.
- v2 allowed parts up to 80 elements meeting one of two conditions: at most N down-sets, or cover-graph treewidth at most 3. The hidden set had both regimes: sparse blocks (ladders, bands, random trees, partial k-trees) with 1e9 to 1e12 down-sets, and narrow blocks (chains with random cross relations) of 72 to 80 elements, which also break single 64-bit masks.
- **Measure before building.** I ran the recorded v1 programs of both models on candidate families first (`proto/probe_models.py`). A ladder of 40 elements already timed out GPT's memoized recursion, and Opus's numpy down-set DP died on memory or overflowed its masks. This took ten minutes and chose the families.
- **Build an adapted baseline, not only the recorded one.** The recorded programs do not know the new regime. I wrote "the reference planner with pure-Python tables" as a stand-in for a smart model (`baseline_dict.py`). It still passed 12 or 13 of 16, which warned me that v2 depended on speed. That warning came true: Opus passed v2.

### Round 2: v2 to v3. When a model is as fast as the reference, add a derivation, not load.
- Opus passed v2 with a sparse piecewise-polynomial volume elimination whose 83 tests ran faster than my reference (60 s vs 72 s). No size or clock change can beat a solver that is faster than the oracle.
- Per context_4 and context_6: "add a new axis, not more of the old one." The new quantities had to need information that the models' tables do not hold:
  1. **Descent distribution** (the P-Eulerian polynomial). Position tables and volumes do not contain adjacency information. The route is Stanley's theorem: the order polynomial's generating function has numerator sum of t^(1 + des L). An ordinal sum multiplies descent polynomials, while a disjoint union multiplies order polynomials, which must be evaluated up to the union's size. Sparse blocks need order-polynomial values by elimination over value assignments. Narrow blocks need multichains of down-sets, one zeta transform over the distributive lattice per value.
  2. **Joint position tables.** Keeping two elements to the end of an elimination adds a dimension, and the series-parallel tree needs new merge formulas: three gaps when both elements are in one part of a union, a merge of two position distributions across parts, and products with shifts in a sum.
- **What actually broke them in v3 (from the trajectories):**
  - Opus knew the theory, but its weak-mode (order polynomial) tree-decomposition tables exploded (13M-row joins, memory kills). Its modular descent path also returned wrong integers, such as a 168-digit value where the answer is 1. It saw the failure itself and submitted anyway.
  - GPT-6 solved everything except one narrow order (H05), where its marked-pair elimination for the joint table was too slow. It measured that bottleneck itself and submitted at about 67 of 300 minutes.
- The pattern from context_4 to context_7 held again: **both models stop when their own checks pass on what they imagine, and fail on legal structure they did not stress.**

## 4. Engineering principles to reuse

1. **Read the passing model's code and the bound it relied on.** The cheapest hardening is to remove a hint the instruction gave (here, "34 elements").
2. **Two regimes in one promise.** "At most N down-sets OR treewidth at most 3" forces two engines plus a per-part choice. A single engine fails one regime by memory or time. Disclose both conditions honestly; the auto review accepted naming treewidth as an input guarantee, not a method hint.
3. **Ask for a quantity that the strongest method does not hold.** Speed-matching models are beaten by a new derivation (descents), not by size.
4. **Exactness with big integers is a silent trap.** Counts reach 371 bits; a fixed small set of primes gives wrong answers without a crash (the "five fixed primes" variant fails 11 of 16).
5. **Queries that change the structure.** Pair queries raise width along a path; removals add pred x succ edges; joint queries add a dimension. Each one is a natural place for an engine to blow up.
6. **Calibrate with real variants on the real verifier image** (`tests/provenance/calibrate.py`), at most 3 to 4 jobs at once. The final table:

   | Variant | Orders passed |
   |---|---|
   | Plain order-polynomial tables, no prefix sums | 16 (so prefix sums are a speed-up, not a requirement; do not claim otherwise) |
   | Pure-Python descent table on narrow blocks | 14 |
   | Elimination engine only | 13 (memory) |
   | 64-bit masks | 13 (overflow) |
   | Dictionary tables | 12 (time) |
   | Memo recursion | 7 (time) |
   | Down-set engine only | 5 (memory) |
   | Five fixed primes | 5 (wrong integers) |

7. **Tune the instance, not the limit.** I tuned block sizes, narrow densities (aiming close to the stated down-set bound) and pair reach (`REACH`) until the reference took at most about 20 to 30 s. Picking far-apart pairs in parts of treewidth 3 made the reference 60 to 200 s, so in those parts the queries go to the rim of the block.
8. **Independent truth with a different principle passed the hard gate:**
   - sparse blocks: the strict order polynomial with mixed finite differences (`polycount.py`) for counts, positions and joint tables, and strict versus weak (ascents) for descents;
   - narrow blocks: definition-based pure-Python dictionary programs (a (down-set, last element) table for descents);
   - tree level: record-based exact formulas in `truth.py`;
   - cross-checks: brute force, Euler zigzag numbers, the hook-length formula, and the two key engines against each other (`validate_small.py`).

   The reviewer reran brute force on H01 itself.

## 5. Process and tooling lessons (each cost time)

- **Never keep work under `%TEMP%`.** Windows Storage Sense deleted every extracted zip file (old timestamps) mid-session; only freshly written files survived. Work in `D:\...\Turing\work_les\`.
- **A failed `docker build` leaves the old image.** Twice I measured stale `cases.json` (once with a KeyError, once silently). After every build, check that it succeeded, or compare `md5sum /tests/cases.json` inside the image with the local file. If the registry is unreachable, mount the file with `-v cases.json:/tests/cases.json:ro`.
- **Timing depends on load.** With 15 containers on 16 logical CPUs, the reference ran 3 to 4 times slower and failed a 40 s limit, so I kept 60 s. The platform matched local idle speed (oracle 3 trials in about 5 minutes).
- **The permission classifier blocks broad Docker cleanup** (`docker ps -q | docker rm -f`). Only touch containers from your own image.
- **Memory:** a dense 4-axis table times 13 primes reached 3.3 GB. The fix was to process primes in batches when a plan's peak is large, plus a capped table cache. Afterwards the peak was 1.3 GB.
- **Cache keys must include the batch width;** a full run and the first prime batch collided.
- **Windows line endings:** `json.dump` in text mode on Windows writes CRLF. `pack.py` asserts there is no CRLF and sets mode 755 on `.sh` files explicitly.
- **Pipes buffer** (`| Select-Object -Last`); run long jobs with `Start-Process` and logs to files, then poll.
- **The PC shut down mid-evidence;** keep evidence scripts restartable (`evidence5.ps1`) and per-job output files.

## 6. Review lessons from this task

- Naming "treewidth" and "down-sets" in the input guarantee passed Writing quality and Scientific validity: it is a bound, not a method.
- Define every new quantity's convention once: descents compare supplied labels; joint rows are x and columns are y; labels increase along relations (the audit checks this). The reviewer recorded these in "Author-chosen items" and found all pinned.
- The audit test must cover every stated endpoint: 80 elements, width 3, parts beyond each bound, joint list lengths 1 and 2, natural labels, and consistency of stored keys (descents sum to e and d = 0 has count 1; joint tables sum to e with an empty diagonal).
- Calibration claims must match measurements. When the plain-tables variant passed 16/16, I removed "needs prefix sums" from the README.
- The README states timing variance honestly: the reference's slowest order takes 20 to 30 s across runs, and the 60 s limit allows for a slower host. Reviewers accepted it.

## 7. Evaluation comment that went with it (pattern)

One factual block, no lists, in three short paragraphs:
1. what the program computes, how it is graded, and why it is mathematically hard;
2. both models at reward 0 with the concrete failure of each (orders, timeouts, a wrong value with its expected value), with no tampering;
3. the strict verifier, the independent keys, and the reference margin (about 22 s of 60 s, 1.4 GB of 4 GB).

The note is under 1,000 characters with the same facts. No em dashes. Say "timed out" when it timed out.

## 8. Next-axis candidates for this family (if a later task reuses it)

- Non-natural labellings ((P, omega)-partitions with strict and weak edges); an ordinal sum then no longer multiplies, so it needs a new derivation.
- Jump number or bump statistics distributions.
- The balance constant (the pair closest to 1/2) over all incomparable pairs; this needs all-pairs before-counts efficiently.
- Higher treewidth (4) with a smarter reference (sparse cone storage instead of dense tensors).
- Counting linear extensions of interval orders or 2-dimensional orders above 80 elements, with closed-form special structures planted as decoys.

## 9. Files to start from next time

- `work_les/task/solution/extensions.py`: two-engine reference with the planner, batching, zeta transform and joint tables.
- `work_les/task/tests/test_state.py`: sandboxed verifier with strict JSON parsing and the input-class audit.
- `work_les/task/tests/provenance/`: `make_cases.py`, `posets.py`, `truth.py`, `polycount.py`, `validate_small.py`, `calibrate.py` and `profile.py`.
- `work_les/proto/`: probes (`probe_models.py`, `design.py`, `prof3.py`), key generation (`gen_keys.py`, `merge3.py`), evidence (`evidence5.ps1`, `peak.py`) and the packer (`pack.py`).
