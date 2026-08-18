# context_6: numerical-semigroup-census v3 (passed every pipeline)

## 1. Status

`numerical-semigroup-census` v3.0.0 passed all stages on 2026-10-22: script validation (1 warning), auto review round 1 and round 2 (all dimensions pass), oracle 3 of 3 trials at 92 of 92, cheat trial reward 0, and Pass@1 with both models at reward 0.

| Model | Reward | Checks | Why it failed |
|---|---|---|---|
| gpt-6-sol (max) | 0 | 91 of 92 | hidden_5 `h5-tiny` max_lengths[7]: generators 21, 22, 38, n = 177, returned 7, key 6. The only factorization of 177 is (3, 0, 3), length 6. Its small-query length code kept a state that is not reachable (sentinel -1 plus 1), a phantom factorization. |
| claude-opus-5-5 (low) | 0 | 29 of 92 | hidden_3 to hidden_9 hit the 30 s limit (nothing graded). Its three-generator constructor is a step-by-step negative-regular continued fraction, which does not finish on the long thin L-shape family. Its own stress input used random 40-digit triples, which are not thin, so it never saw the problem. |

Package: `tasks/numerical-semigroup-census-v3.zip` (35 files, 92 checks).

## 2. What the v2 recordings taught (basis of v3)

- Sol passed v2 with generic machinery: floor-sum counts, binary-search L-shape, heap Dijkstra, flat gluing found by subset search. It matched the reference on 273 structured triples, so more cases of the same kind could not stop it.
- Opus was correct wherever it finished and timed out only on thin L-shapes.
- Both models validate against brute force on small numbers and stop when that agrees. What they cannot brute-force (huge scale, new structure) is where they fail.

## 3. What v3 added (each needs a new derivation)

1. Shortest and longest factorization lengths (new query fields): lattice-point optimization, polygon lattice counting with floor sums inside a binary search.
2. Assembled gluings: nesting up to three levels, pieces with 4 or 5 minimal generators and multiplicity up to 700000 (table pieces), up to 8 listed entries.
3. Arithmetic sequences a, ha+d, ..., ha+kd (k = 2 to 5): closed Apery set, PF set and genus.
4. Listed redundant entries on the thin and complete-intersection cases.

## 4. Lessons

- Add a new axis, not more of the old one. Check each new axis against the recorded programs first (v2 Sol program failed 90 of 92 on v3).
- Sol came within one value of passing. A single fragile fallback path (tiny generators, large n, a unique factorization near the boundary of S) decided the difficulty gate for Sol. Next time add several independent small traps of that kind per hidden input (tiny generators with length and count queries on elements that have exactly one or two factorizations, queries at the edge of S), so that passing does not hinge on one value.
- Opus fails by speed. Keep the thin L-shape family at full scale in at least seven hidden inputs; it cost Opus 63 checks.
- The reference must have wide margin: first version took 37 s on one assembled case (49 wrong-candidate table builds plus eager PF). Fixes: drop listed entries that are sums of at most 6 others before the subset search, lazy invariants, vectorized PF, cache table pieces. Final 1.2 to 3.9 s per input (1.04 to 5.40 s in the auto review sandbox).
- The domain audit caught that the first "nested" cases were not nested (inner gluing with only 3 minimal generators is basic). Always audit the claimed regime in the generator, not only the bound.
- Auto review keeps: no grader or scoring wording in `instruction.md`, every stated bound exercised in the graded inputs and checked by the audit, conventions pinned (zero in S, Apery modulus, factorization basis, S = N edge case).
- `task.toml` already followed schema 1.4 (`turing/` name, `category` and `subcategory`); no change needed.

## 5. Evaluation comment and note that went with it

Comment: one factual paragraph (task and scoring, models and rewards, the concrete failures, sound verifier and independent keys, oracle margin, no harness tampering, difficulty computational and disclosed). Note under 1000 characters: the same facts compressed (720 characters). Say "timed out" when it timed out; say "returned 7, key 6" when it was wrong. No em dashes.

## 6. Next-axis candidates if a later round needs more

Lengths for four-generator arithmetic sequences, count queries for gluings with small n, Betti elements, quotients S/d, Kunz-polyhedron faces.
