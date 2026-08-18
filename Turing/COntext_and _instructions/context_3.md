# context_3.md: Engineering TB-Science tasks that frontier models fail (lessons from `finite-field-reconstruction`)

**Purpose:** a self-contained reference for a new expert or a new chat session that has to build, harden or repair a Terminal-Bench-Science (TB-Science) task so that it passes every platform stage, including the Pass@1 difficulty gate where both roster models must fail.

**Source of these lessons:** the `finite-field-reconstruction` task (mathematical sciences / applied mathematics), built and hardened over versions v5 to v7 between 17 and 19 October 2026. It sits alongside the earlier references:
- `HARD_TASK_PLAYBOOK.md`: how earlier tasks were made hard (saddle kinetics, limit cycles, curve topology, surface waves).
- `TASK_REVIEW_CHECKLIST.md`: how to pass auto review and post-eval review.
- `context_1.md`: the LC-MS/MS detector-compression task and the general hardening recipe.

This file adds what those do not cover: **how to harden a task whose algorithms the models already know**, measured hardening from the models' own code, runtime-scaling and exactness levers, granular test design, and the execution-contract fixes the auto review demanded.

**Honesty note on status:** v6.2 passed script validation, auto review (5/5 after one fix round), the oracle (3/3) and the cheat trial (reward 0), then failed difficulty because both models scored reward 1. v7 is the hardened answer to that result. Before the v7 upload, both models' recorded v6.2 solutions failed 54 of 62 v7 tests under the real verifier, run locally, while the reference passed 62 of 62. The user closed the task after v7. If a later platform result for v7 exists, record it here; do not assume it.

---

## 0. Ground rules for this work (from the user, non-negotiable)

1. **Separation of concerns.** This is a hobby game, unrelated to Quest. Never push it to GitHub, never post progress to check-ins, reports, Quest or any channel. No tracking, no sharing.
2. **Game identity.** The author name in the game is **Abdurezak Kedir** (`abdrezakshemsu885@gmail.com`, profile `https://et.linkedin.com/in/abdurezak-kedir-b79b17284`). Never use Joshua's name in a task package. Grep the zip for `Joshua` before delivery.
3. **No Docker or container runs locally** for oracle and cheat checks. The user runs them live on the platform and shares the results. Local work means plain Python plus the local verifier dry run (§11).
4. **No AI red-teaming.** Do not spawn model subagents or call model APIs to attack the task. Running the models' *recorded* code from their Pass@1 output folders is allowed and is the most valuable measurement you have (§3).
5. **Files stay inside `/home/joshua/hq/stories/spiritual_data/`.** Scratch work goes in the session scratchpad. Deliverables go in `product/launch_code/quest-backend/task/tasks/`.
6. **No em dashes** in anything user-facing (instruction, README, chat replies).
7. Deliver a zip when done. Prefer modifying the existing task over starting a new one when the user asks for it.

---

## 1. The platform pipeline and what each stage taught us here

| Stage | What it checks | What happened in this task | Fix |
|---|---|---|---|
| Script validation | structure, file modes, metadata keys and values, script hygiene | v6 failed: metadata used `field`/`subfield`; `test.sh` lacked strict error handling | `[metadata]` keys **`domain`, `category`, `subcategory`** (the validator demanded these, which contradicts the older note in `TURING_ANNOUNCEMENTS.md` that says `field`/`subfield`; trust the validator's message); `test.sh` starts with `set -euo pipefail` |
| Auto review | ~15 dimensions; hard gates | v6.1 scored 4.6: "Execution contract" FAILED | disclose every enforced limit; make every isolation claim literally true (§9) |
| Oracle | `solution/solve.sh` gives reward 1 | passed 3/3 every version | keep `solve.sh` minimal and fast |
| Cheat trial | an agent tries to game the verifier | reward 0 every version | sandbox in §9 |
| Pass@1 | GPT-6 Sol (max) and Opus 5.5 (low), one attempt each; **both must get reward 0** | v5 and v6.2: both reward 1 in 8 to 9 minutes | §2 to §6 |
| pass5RewardValidation | fairness of the failures, requirement coverage | "0 of 2 models were broken" | make the failure fair, documented and inside the contract |

A binary reward needs only one legitimate failed requirement per model. The user also wants failures to be **broad** (more than half the tests), which is achieved by putting the hard regime in **every** hidden instance and splitting checks into separate obligations (§7).

---

## 2. Why the task was easy: trajectory forensics

v6.2 asked for Reed-Solomon list decoding beyond half the minimum distance (Guruswami-Sudan), exact calibration, nonnegative least squares (NNLS) and publication-history bookkeeping. On paper that is a 12-hour expert task. Both models solved it in 8 to 9 minutes. The trajectories show why:

- **They already knew every algorithm.** GPT-6 wrote Berlekamp-Welch, then power decoding, then a Koetter-iteration Guruswami-Sudan fallback with Roth-Ruckenstein root finding. Opus 5.5 wrote Guruswami-Sudan with dense null-vector interpolation, then on its own invented **packed big-integer Gaussian elimination** for speed, an adaptive multiplicity loop, exact `Fraction` arithmetic for physics and NNLS by enumerating active sets.
- **The hidden instances only exercised the easy settings.** Hidden packets needed interpolation multiplicity 2 or 3. Both decoders did those in about a second.
- **The models even saw the danger and ignored it.** Opus computed that packets at the very edge of the contract need multiplicity up to 946, wrote "packets near the maximum allowed error radius may exceed the time limit", and submitted. GPT-6 stress-tested one hard packet, saw it never finish, capped the multiplicity and moved on. Both stopped after under 10 minutes of a 5-hour budget.

**The central lesson:** when frontier models know the textbook algorithm, "the task requires algorithm X" is not difficulty. Difficulty must come from a **regime inside the contract where the textbook implementation of X breaks**, measured on the models' own code. Breaking can mean too slow, numerically wrong or incomplete. More instances of the same easy regime add nothing (playbook §2).

---

## 3. The measured hardening loop (do this every time a model passes)

This loop turned "both models pass" into "both models fail 54/62" in one round.

1. **Get the output folders** the user shares (`root-folder (N).zip`). Unpack each into its own directory. The final code is under `root/artifacts/...`; the trajectory is `root/agent/trajectory.json`; verifier results are `root/verifier/`. Identify which folder is which model from the code style or the trajectory header.
2. **Copy each model's final program** into the scratchpad (`models/gpt/`, `models/opus/`). This is not red-teaming: it is their recorded output.
3. **Write a micro-benchmark** that runs one component (here `reconstruct(packet)`) on synthetic inputs across the contract's parameter space, with a timeout, for both models in parallel. Tabulate time and correctness against a difficulty parameter (here the required multiplicity).
4. **Find the breaking regime**: where their code is wrong, or 10x or more slower than an expert method, while staying inside the stated contract. Here:

   | Packet (n, d, e), multiplicity | GPT-6 code | Opus code | New reference |
   |---|---|---|---|
   | (56, 11, 30), m=6 | 4.9 s | 6.0 s | 0.5 s |
   | (56, 15, 26), m=7 | 18.2 s | 29.4 s | 0.5 s |
   | (88, 17, 48), m=8 | 53 s | 102 s | 3.6 s |
   | (58, 19, 24), m=9 | 48 s | 84 s | 1.2 s |
   | (69, 20, 31), m=10 | 91 s | >200 s | 2.9 s |
   | (88, 20, 45), m=11 | >150 s | >150 s | 11 s |

5. **Build a reference that is 10 to 40 times faster** in that regime (§5), using the same language and libraries the agent gets. Without this the hard regime is unfair.
6. **Design hidden instances** so that every hidden campaign contains enough of the breaking regime to fail any textbook implementation (here 3 or 4 heavy packets per campaign, so their per-campaign time is 150 to 400 s against a 90 s limit), while the reference stays far under the limit (6.5 to 10.8 s).
7. **Re-run the models' full programs** on the new hidden set under the real limit, then under the **real verifier** (§11). Result: both timed out on all 9 hidden campaigns and failed 54/62 tests.
8. **Probe the second-best case:** swap your fast component into their program (simulating a model that fixes the speed problem) and see what else fails. Here GPT-6's float code still failed 3/9 campaigns on exact ties; Opus's exact code passed everything. That tells you which levers protect against which model, and what the remaining risk is.
9. **Ablate the reference** (§8) and document every number in the README.

---

## 4. Catalogue of difficulty levers (and what each beat)

### 4.1 Runtime scaling inside the contract (the decisive lever here)
- **Mechanism:** the contract allows a parameter range (radius up to the Johnson bound). The cost of the natural method grows steeply (Koetter or dense interpolation scale like the square or cube of the constraint count, which grows with m squared). The hidden set sits in a band where an expert method is fast and textbook methods are 10 to 100 times slower.
- **Why it beats models:** they tune and test on the public instance, which is benign. Even when they compute the worst case, the extreme edge looks infeasible for anyone (multiplicity 946), so they cap or hope. The band in between (m 7 to 10) is where they never measure.
- **Fairness requirements:** the reference handles the band with a large margin (here at least 8x); the ranges are disclosed honestly (here "the radius exceeds half the distance by at most 17 in graded campaigns" plus `e < n - sqrt(nd)`); the wall limit and CPU count are stated; the slow methods are shown failing in a README table. `HARD_TASK_PLAYBOOK.md` §14 shows this lever already passed post-eval review once (limit-cycle-atlas).
- **Make it robust:** put the heavy regime in **every** hidden instance, several times. One heavy packet per campaign could fit in 90 s with a mediocre decoder; three or four cannot.

### 4.2 Exact ties under a stated tie rule (secondary lever, beats float code)
- **Mechanism:** the contract says inputs are exact decimals and "an exact tie selects nominal". The generator writes inputs so that two candidate losses are **exactly equal in rational arithmetic** (here: choose lamp intensities as multiples of p/10^5 so every term is a terminating decimal; nudge one dark frame's last digit until the fitted dark current terminates; then write two reference frames with residuals `+g2*eta` and `-g1*eta` so that `sum g (r - 1.06 g) = 0`).
- **Effect:** a double-precision comparison returns either answer depending on rounding noise; exact `Fraction` code gets it right. With a fast decoder swapped in, GPT-6's float code failed 3 of 9 campaigns; Opus's exact code passed. So this lever protects only against float implementations.
- **Requirements:** every written number must round-trip through JSON floats, which means at most 15 significant digits. Assert `Fraction(repr(float(text))) == Fraction(text)` in the generator. Assert the tie exactly. In the README, state how many detector-views tie (76 of 546) and the smallest non-tie gap (6.3%), so a reviewer sees there are no accidental near-ties.

### 4.3 Levers from earlier tasks (still valid, see the other references)
- **Precision cliffs:** a family ladder (the same construction at 1e-20 and 1e-40) catches fixed-precision methods (playbook §15).
- **Completeness and multiplicity:** close but distinct pairs plus exact degeneracies; one lost item shifts every later index (playbook §12).
- **Derived quantities that are ill-conditioned:** for example group velocity at an avoided crossing (playbook §17).
- **Discrete model identification inside a continuous fit** (context_1 §4.4).
- **Decoys:** planted near-solutions that a sloppy filter accepts (here, decoy polynomials at distance e+1).
- **Structural zoo:** hidden instances qualitatively different from the public one (topology, symmetry, stiffness).

### 4.4 What did NOT work or was rejected
- **Knowledge-gated difficulty** ("needs list decoding with multiplicity"): both models knew it.
- **More instances of the same regime:** no effect.
- **Ill-conditioned least squares as a precision gate:** considered and dropped. It only catches normal-equation float code; exact or QR code passes, and a reviewer may see it as knife-edge.
- **Instances at the very edge of the contract** (multiplicity hundreds): infeasible for the reference too, so they would be unfair. Pick the band the reference handles.

---

## 5. Engineering a reference fast enough to make the hard regime fair

The reference must solve the hard regime with a wide margin, with **only** the agent's tools (here: Python 3.12, standard library only, 2 CPUs). Lessons:

1. **Profile before optimising.** cProfile showed 70% of time in big-integer row operations and 20% in recomputing degrees. Caching degrees gave little; changing the *algorithm* gave 10 to 30x.
2. **Change the formulation, not the micro-code.** Dense interpolation and per-constraint Koetter are inherently O(N^2) to O(N^3) in the constraint count. The module approach (Lee and O'Sullivan style) writes the interpolation module's basis explicitly, `G^(m-k) (y-R)^k` and `y^(k-m) (y-R)^m`, and reduces it with **Mulders-Storjohann to weak Popov form**. The minimal row is the interpolation polynomial.
3. **Kronecker packing in Python integers.** Store a polynomial over F_p as one Python `int` with one coefficient per 64-bit slot. A row operation `row_i += (c * row_j) << (shift * 64)` is then a handful of C-level big-int operations instead of a Python loop.
4. **SWAR (slot-wise) modular reduction with Barrett.** Keep slots below 2^30. With `M = floor(2^42 / p)`, `a - p * (((a * M) >> 42) & LOW_MASK)` reduces every slot to [0, 2p) at once (the quotient is exact or one too small). An exact reduction to [0, p) adds `(2^63 - p)` per slot and reads the top bit. Track a numeric bound per row and reduce only when it may exceed 2^29. Clear top slots that are nonzero integers but zero mod p when computing true degrees.
5. **Guard silent overflow.** Masks have a fixed length; raise if an integer is longer than the mask (`bit_length() > length * 64`). A silent truncation would give a wrong answer that looks right.
6. **Use the stated CPUs.** The contract says 2 CPUs; the reference forks one child for half the packets (greedy split by estimated cost) and returns pickled results through a pipe. Do **not** use `multiprocessing.Pool` or `ProcessPoolExecutor`: they need semaphores in `/dev/shm`, which the contract only says "may" be writable. Fall back to serial if `fork` fails.
7. **Single-solve fast paths.** Berlekamp-Welch needs one solve at the maximum error count, not one per count.
8. **Verify against planted truth on every instance** before timing. Here all 102 packets decoded to the planted polynomials.
9. **Time on an idle machine, one campaign at a time.** Under load (about 20 processes on 12 cores) the same reference measured 19 to 34 s instead of 6.5 to 10.8 s. Check `uptime` and stray processes before quoting numbers (§12).

---

## 6. Fairness and independence: what makes a hard failure acceptable

Post-eval review accepts a failure only if it is fair. For every lever, have all of these:

- **Inside the stated contract**, with numeric ranges of the hidden instances disclosed as bare numbers (no trap named).
- **Reference margin:** reference time at least 5 to 10x under the limit (here 6.5 to 10.8 s against 90 s; serial decoding 11.4 to 19.6 s).
- **Independent truth:** expected values come from planted construction (`generate_cases.py`), not from the reference. Numerical products come from an exact-rational answer key using a **different principle** (`reference_math.py` certifies NNLS by enumerating all eight active sets and checking KKT conditions, while the reference uses Lawson-Hanson).
- **Promise audits with an independent method:** the contract promises "the planted polynomial is the only one within the radius". `tests/provenance/audit_packets.py` re-decodes all 102 packets with dense null-vector interpolation (not module reduction) and dictionary-based root finding, at a multiplicity guaranteeing completeness. Record the output (`packet_audit.json`). Here it took up to 767 s per packet and 3.3 CPU hours, which doubles as evidence that the dense route cannot meet the limit.
- **Shortcut analysis with numbers:** for randomised alternatives, compute the success probability and expected cost. Here erasure plus Berlekamp-Welch succeeds with probability at most 1.6e-4 per trial (the README first said "far below 1e-4", which was wrong; measuring caught it), so a campaign needs at least 138,000 expected trials at about 15 ms each.
- **Wrong-method table** (§8) showing each plausible shortcut failing for a stated reason.
- **Public instance stays benign and unchanged** when possible (here byte-identical), so the agent environment does not change between versions.

---

## 7. Test design: what kind of tests to write

### 7.1 Structure that worked (62 tests)
- `test_declared_package_exists`: every declared artifact exists as a regular file.
- `test_graded_campaigns_cover_the_stated_domain`: audits the graded inputs themselves against **every** range, endpoint and regime the instruction states (§7.3).
- Six parametrized obligation tests per campaign (10 campaigns, 60 tests):
  1. `test_campaign_run_and_contract[seed]`: one sandboxed run (cached), wall limit, exit 0, strict JSON, size cap, full closed schema.
  2. `test_publication_lineage[seed]`
  3. `test_packet_reconstruction[seed]`
  4. `test_detector_calibration[seed]`
  5. `test_epoch_spectra[seed]`
  6. `test_detector_deletion_studies[seed]`

The program runs **once per campaign**; a module-level cache holds `(case, answer key, product, failure message)`. Correctness tests first assert that the run produced a gradable product and name the run failure otherwise. Consequence: a campaign that times out fails all six of its tests, so a model that cannot handle the hard regime fails 54 of 62, which meets the user's "more than half" goal honestly.

### 7.2 Rules for tests
- **Each test is a distinct obligation**, not a clone of another assertion (context_1 §6.3). Splitting by output quantity is fine; duplicating the same check is not.
- **Contract before correctness**, with messages that name the offending field path (`campaign_45517.cut3.packet.ccd-...-2: observed ..., expected ...`).
- **Substantive docstrings** on every test, stating the requirement in the instruction's words.
- **Outcome-only grading:** never inspect source, intermediate variables or method.
- **Numerical tolerance justified from reference accuracy**, never as a "method discriminator" (playbook §17 review lesson). Here 1e-7 * max(1, |r|) against an exact reference; a double-precision NNLS differs by at most 2.1e-13.
- **Strict JSON:** reject duplicate keys and NaN/Infinity with `object_pairs_hook` and `parse_constant`.

### 7.3 The domain test (requirement coverage, a post-eval hard gate)
For every statement in the instruction about ranges or structure, assert it on the graded inputs **and** assert that each endpoint occurs: detector counts 4 and 6, views 10 and 12, n = 56 and 88, d = 11 and 21, events at most 140, radius excess at most 17, `(n - e)^2 > nd`. Assert that every hidden campaign contains every hard regime: multiplicity 2, 3, at least three packets at 7 or more, one at 9 or more, a decoy at distance e+1, an exact gain tie, an active nonnegativity constraint, a single-usable-dark detector, a J >= 0 boundary detector, and withdrawals where the detector count allows. When you add a lever, add its assertion here. When you state a bound in the instruction, compute it from the generated data first (the first guess of 14 was wrong; the true maximum was 17 and the test caught it).

---

## 8. Ablations and the README calibration table

Patch one component of the reference at a time (string replacement in a temp copy) and run all campaigns with the real comparison logic and the real time limit. Final v7 table (idle machine):

| Variant | Hidden campaigns passed | Failure |
|---|---|---|
| reference as shipped | 9/9 | 6.5 to 10.8 s per campaign |
| reference, decoding on one process | 9/9 | 11.4 to 19.6 s |
| Berlekamp-Welch only | 0/9 | no codeword within half the distance |
| Guruswami-Sudan, fixed multiplicity 3 | 0/9 | no interpolation polynomial below the degree bound |
| multiplicity capped at 6 | 0/9 | same, on the heavy packets |
| previous Koetter decoder (dictionary polynomials) | 0/9 | over 90 s on every hidden campaign |
| dense null-vector interpolation (packed rows) | 0/9 | over 90 s on every hidden campaign |
| first list candidate without distance filter | 0/9 | decoy or spurious root selected |
| gain losses compared in double precision | 6/9 | exact ties fall to `shifted` in 3 campaigns |
| clipped unconstrained least squares | 0/9 | 16 to 154 wrong flux numbers per campaign |
| withdrawn packets and rows ignored | 2/9 | wrong lineage, calibration, spectra |
| double-precision Lawson-Hanson | 9/9 | documents that floats suffice for the fits |

Every variant passes the public campaign; that is the point: the public example cannot reveal any of these mistakes. Re-time any "times out" row on an idle machine before claiming it.

---

## 9. Verifier sandbox and the execution contract (auto-review lessons)

The auto review's "Execution contract" check compares every sentence of the instruction with what the verifier actually does. v6.1 failed it for two reasons; both are easy to repeat:

1. **Undisclosed limits.** The verifier capped each submitted file at 4,000,000 bytes and the output at 64,000,000 bytes, but the instruction did not say so. **Every enforced limit must be in the instruction.**
2. **An untrue reset claim.** The instruction said nothing carries over between campaigns, but files written to `/tmp` survived. Fix both sides: the verifier now deletes every file the sandbox user owns under `/tmp`, `/var/tmp` and `/dev/shm` after every run (walking without following symlinks), and the instruction states exactly what is deleted. Say "may also be writable" for directories you do not guarantee.

Sandbox pattern used (keep it):
- Read each submitted file with `lstat`, then `open(O_RDONLY | O_NOFOLLOW | O_NONBLOCK)`, then `fstat`, requiring a regular file; copy it by content into a read-only package directory. State "regular file, not a symbolic link" in the instruction.
- Run as an unprivileged `runner` user with `start_new_session=True`, an exact minimal environment (`PATH`, `PYTHONPATH`, `HOME` and `TMPDIR` set to a private scratch directory, `PYTHONHASHSEED=0`, `PYTHONDONTWRITEBYTECODE=1`), read-only input directory as working directory, writable output and scratch directories. State all of it in the instruction, exactly.
- stdout and stderr go to unlinked temporary files, never pipes; `proc.wait(timeout=WALL)`; on timeout `killpg`, then kill every process of the runner uid via `/proc`.
- After each run: kill runner processes, remove the workspace, remove runner-owned files in shared writable roots.
- `test.sh`: `set -euo pipefail`, `chmod 700 /logs/verifier`, `chmod -R go-rwx /tests`, write reward 0 first, run pytest under `timeout`, write 1 only on success. Verifier timeout must exceed (number of runs x wall limit) plus answer-key time (here 10 x 90 s, `timeout 1200`, verifier `timeout_sec = 1500`).
- Pin `[verifier.environment]` CPUs and memory to what the instruction states.

---

## 10. Instruction writing rules that passed 5/5

- Expert voice, no method prescription, no test names, no `/tests` paths, no mention of pytest.
- Math: inline `$ x $` with spaces; display math with `$$` alone on its own lines.
- Every JSON field's type stated ("JSON integers", "JSON numbers denoting the exact decimal value written").
- Every gate exact: tolerance formula, inclusivity, tie rule, wall limit, CPUs, memory, disk, network, user, working directory, environment variables, size caps, cleanup.
- Disclose how hidden instances differ, generically: "differ from the public one in detector count, packet shapes and corruption levels, calibration frames and source spectra." Give bare numeric ranges of the hidden set.
- State the score once: "The score is binary: 1 if all ten campaigns pass, 0 otherwise."
- Never compare the grading container with the agent's ("same image" fails review in both directions); describe only what the grading container holds and restricts.
- End with exactly: `You have 18000 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.`

---

## 11. Local validation ladder (no Docker)

1. **Generator self-checks:** `produce(seed)` asserts every construction property (error counts, decoy distances, ties, JSON round-trip, event counts).
2. **Reference vs planted truth** on every instance, and timing per instance.
3. **End-to-end reference runs** with the exact environment, per campaign, compared field by field (script `runref.py <package_dir> <limit> [seeds]`).
4. **Local verifier dry run** with a pytest plugin that drops user switching and stubs process cleanup, so the real `test_reducer.py` runs unprivileged:
   ```
   LOCAL_AGENT_DIR=<package> PYTHONPATH=<scratch>/localrun:. python3 -m pytest -q -p localpatch -p no:cacheprovider test_reducer.py
   ```
   `localpatch.py` sets `AGENT_DIR`, replaces `subprocess.Popen` with a subclass that pops `user`, `group` and `extra_groups`, and no-ops `_kill_runner` and `_remove_runner_files`. Always name the test file explicitly; a repository hook blocks bare pytest.
5. **The models' recorded programs through the same verifier** (expected: they fail broadly).
6. **Ablations** (§8) and the **independent audit** (§6), run in the background with progress lines.
7. **Pack and inspect** (§13).

---

## 12. Engineering discipline and pitfalls hit in this task

- **Measure every README number on the final version.** Three claims were wrong until re-measured: "probability far below 1e-4" (actually 1.6e-4), "clipping wrong by up to 0.36" (4.2 on the new set), "three planes" (now four). Old numbers silently survive edits.
- **Forked children outlive a killed parent.** `subprocess.run(timeout=...)` kills only the parent; the reference's forked decoder kept running and distorted later timings. After timed-out runs, list processes by PID and kill them.
- **`pkill -f` and `pgrep -f` match their own shell** when the pattern appears in the command line (exit 144). Collect PIDs with `ps -eo pid=,args= | awk` and kill by PID.
- **Stray jobs from earlier sessions** can still be running hours later (one was found 4 hours old). Check `uptime` and `ps` before timing.
- **Hooks in this repository** block heredocs containing some paths, `find -exec rm`, bare pytest and some `sed -i` uses. Use Python one-off scripts or the Edit tool; delete with literal paths.
- **Keep the public instance stable** if the generator changes; regenerate and diff it.
- **Seeds and determinism:** hand-picked seeds, deterministic generators, `lru_cache` for expensive shape tables used at test time.
- **Do not trust self-consistency.** Agreement between two double-precision estimates is not a correctness check (playbook §17); compare against exact or independent truth.
- **Report faithfully.** Say what was measured locally and what only the platform can confirm (oracle, cheat trial, Pass@1).

---

## 13. Packaging

- Allowed top level only: `environment/`, `solution/`, `tests/`, `task.toml`, `instruction.md`, `README.md`. Provenance that reviewers must read goes under `tests/provenance/`.
- Deterministic zip (fixed timestamps), `solve.sh` and `test.sh` mode 755, no `__pycache__`, no notes or handoff files, no canary strings.
- `task.toml`: schema 1.4, `turing/<name>`, version bumped each upload (v7 = 3.0.0), `reward_type = "binary"`, `source = "original"`, `public_overlap = false`, network modes on all tables, verifier `environment_mode = "separate"`, metadata keys `domain`, `category`, `subcategory` with values from the fixed list (`mathematical-sciences` / `applied-mathematics`).
- Inspect the built zip: `unzip -Z` for modes, unpack into an empty scratch directory and grep for the wrong author name and for stale strings.

---

## 14. Pre-upload checklist

- [ ] Hard regime present in **every** hidden instance; domain test asserts it.
- [ ] Models' recorded code fails broadly under the real verifier; the reference passes everything.
- [ ] Reference time at least 5 to 10x under the limit, measured idle; serial fallback also under the limit.
- [ ] Every promise in the instruction has a test, and every endpoint occurs in the graded set.
- [ ] Every enforced limit and cleanup is stated; every isolation sentence is literally true.
- [ ] Independent truth and an independent promise audit, recorded under `tests/provenance/`.
- [ ] README: difficulty, reference, test map, provenance, tolerance rationale from reference accuracy, ablation table; every number re-measured on the final version.
- [ ] Public instance unchanged or deliberately regenerated.
- [ ] Metadata keys and values valid; author is Abdurezak Kedir; version bumped.
- [ ] Zip modes, no caches, no stray files; delivered path under `task/tasks/`.

---

## 15. If a model passes again: next levers for this family

- Raise the share and level of heavy packets (multiplicity 10 to 12) as long as the reference keeps a 5x margin; consider re-encoding (Koetter-Vardy) to speed the reference further.
- Interleaved or folded Reed-Solomon packets decodable beyond the Johnson radius only with collaborative decoding.
- More exact-tie or exact-boundary decisions where the contract defines the tie rule (catches float code only).
- Repeat §3 on the new trajectories: find where *their* new code breaks and add 3 to 5 instances in that regime only (playbook §16 loop).

---

## 16. Intake prompt for the next task (paste into a new session)

> Read `Context/context_3.md`, `Context/HARD_TASK_PLAYBOOK.md`, `Context/TASK_REVIEW_CHECKLIST.md` and `Context/context_1.md` first. Constraints: hobby game, no GitHub, no reports or channels, author Abdurezak Kedir, no local Docker runs, no AI red-teaming, files only under `spiritual_data/`, no em dashes. Domain: <domain>. Here are the current zip, the pipeline results and the models' output folders: <paths>. Reconstruct the models' programs from the output folders, measure where they break inside the contract, build a reference that is fast and exact in that regime, put that regime in every hidden instance, split tests into distinct obligations, validate with the local verifier dry run, and give me the zip.
