# context_4.md: Playbook from the first accepted hard task (network-genealogy-probabilities)

Read this after `context_1.md`, `context_3.md`, `HARD_TASK_PLAYBOOK.md` and `TASK_REVIEW_CHECKLIST.md`. It records what actually happened on the first biology task that passed every pipeline, so the next task starts from evidence, not guesses.

## 1. Outcome in one table

| Pipeline step | v1 | v2 (final) |
|---|---|---|
| Script validation | pass | pass |
| Auto review | 5.0/5 | pass, all dimensions |
| Oracle | 3/3, 66 tests | 3/3, 113 tests |
| Cheat trial | reward 0 | reward 0 |
| gpt-6-sol (max) | reward 1, 66/66 | reward 0, 99/113 pass, 14 fail |
| claude-opus-5-5 (low) | reward 1, 66/66 | reward 0, 106/113 pass, 7 fail |
| pass5 / pass5RewardValidation | failed (not every model broken) | passed, 1 warning |

Task: a Python program computing exact log probabilities of gene-tree events (topology, clade, split, multiclade) on species networks with up to 3 reticulations and 40 alleles. Binary score over 16 instances, 1e-9 absolute tolerance, 60 s per instance.

## 2. The core lesson

**A task that both models solve in v1 is not hard, however hard it looks to us.** v1 had a correct, deep reference, a detailed instruction, and 66 tests. Both frontier models still passed every test. Hardening only worked once we measured what the models really did and attacked the thing that was actually binding.

Order of operations that worked:

1. Submit v1, read both trajectories and extract the submitted solutions from the output folders (`root-folder (N).zip`).
2. Run those real submissions on our own instances and record, per instance, correctness and wall time. Do not assume.
3. Find the real gap. Here: both were correct on every query. GPT was faster than our reference (4 s or less). Opus took up to 68 s. So accuracy and size alone could not separate them.
4. Change what the task asks, not just how big it is: add a new query kind whose correct method is a generalization of the models' own approach, then tighten the clock.
5. Rebuild the reference, the independent truth solver, the generator, the tests and the calibration. Resubmit.

## 3. What actually made it hard

- **A new query kind, `multiclade`.** Event: all of 2 to 4 listed sets are simultaneously clades of the genealogy (sets disjoint or nested). Models had a typed-count DP for one clade. Extending it needs a completed inner set to rejoin its enclosing set's pool, plus a global "no lineage went the other way at a reticulation" completion test per set. This is a real generalization, not a trick.
- **Scale that punishes slow but correct methods.** Hidden samples raised to 20 to 40 alleles, 3 reticulations, long and short branches.
- **A tight, disclosed time limit.** 120 s lowered to 60 s per instance. Reference worst case about 21 s, so there is margin for the oracle but not for state-space blowup.
- **Test split by family structure** (disjoint, chain, mixed), so a model that misses nested families fails many tests, not one.

Observed failure mode of both models: not wrong answers, but timeouts. GPT-6 timed out on `extreme_scales` and `crowded_hybrid`. Opus timed out on `extreme_scales`. GPT's own dense stress test had already exceeded 58 s locally and it submitted anyway. Opus hit a 3.9 GB memory kill on a 4-set multiclade case and patched around it, ending at about 35 s on its own stress file, which was not representative of the graded instance.

## 4. Pipeline facts learned

- **pass5 requires every model to get reward 0.** One model at reward 1 fails the whole check. Aim for both at 0, with a visible share of tests failing in each run, not a single narrow failure.
- **Auto review judged "fair" failure.** It accepted runtime failures under a disclosed limit because: the limit is stated in the instruction, the oracle meets it with margin, the failing method's state growth is visible in the trajectory, and no specification defect was found. A hidden or surprising limit would have been flagged.
- **Auto review checks that the instruction discloses everything the verifier enforces**: file rules, environment variables, packages, memory, CPU, cleanup, time limit, tolerance, scoring rule, and the closing timeout sentence matching `timeout_sec` in `task.toml`.
- **Failure attribution cites crux and near miss.** Having no near miss on a measured probability and an oracle that visibly uses a better method (typed counts, closed forms) made the failure look intended.
- **Test accuracy review reruns the oracle** and checks cases against an independent high-precision truth. Our provenance folder (truth solver, brute-force identity checks, simulation, calibration) paid for itself here.
- **Cheat trial** went to reward 0 because hidden inputs and answers are not in the candidate container and the verifier copies only the submission and one input.
- Each pipeline is run on the platform. No local docker. Do not spend time on it.

## 5. Engineering checklist for a hard programming task

Reference and truth
- Write the reference algorithm, then an independent slow truth solver in exact or high precision. Validate both against brute force on tiny cases (here: all 945 rooted six-leaf topologies, agreement about 1e-53) and against simulation for rare-event sanity.
- Reference must beat the limit by a wide factor on every graded instance. Record the worst time.
- Make tolerance achievable but unforgiving to naive floating point (here, alternating series in doubles fail).

Instances and tests
- Generate instances deterministically; a verifier test should regenerate or check them against stored `cases.json`.
- Cover every query kind in every hidden instance, with named stress themes (extreme scales, crowded hybrids, stacked reticulations).
- Give each failure a distinct, informative test name and message (query id, got, expected, error, tolerance, or the timeout text) so reviewers can read the cause.
- Write reward 0 first in `test.sh`, write 1 only after pytest succeeds.

Calibration (do this before submitting)
- Build wrong-method variants by patching the reference and score each on all instances with the verifier's rule. Good variants for this task: product of single clades, completed inner set released as free, local completion, completion by descent, split without overlap. All scored 0/15 hidden, which shows the tests discriminate.
- Also measure plausible cheaper methods (double-precision Tavare, displayed-tree mixture) to see which instances catch them.
- Record results in `calibration.json` and summarize in the README.

Instruction
- Define every term the verifier uses. State all limits and the environment exactly. Public instance plus reference values included.
- Keep the last sentence exactly: "You have 18000 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task."

Package
- Only `environment/`, `solution/`, `tests/`, `task.toml`, `instruction.md`, `README.md`.
- `solve.sh` and `test.sh` mode 755. No `.pyc`, no canary strings, no author names of ours (grep the zip for the names listed in `context_3.md`).
- Expert metadata in `task.toml` follows the current expert (Foziya Ahmed for this domain).

## 6. Hardening playbook for the next iteration

If a model gets reward 1:
1. Get its final solution file and its trajectory. Run its solution on your instances and look at times and per-kind accuracy.
2. Identify what it relied on (the algorithm family, the simplifications). The next hardening should break that reliance, not repeat the same kind of load.
3. Prefer adding a query kind or constraint that generalizes the reliance over merely scaling sizes.
4. Then tighten the clock to just above your reference worst case times a safety factor of about 2.5. Check your slowest model-measured instance against it.
5. Make the extra work cover a large share of the tests (here about 40 percent), so the failing run shows many failures.
6. Rebuild truth, regenerate cases, rerun calibration, update README numbers, repack.

If a model fails only one instance, the task is probably one lucky implementation away from reward 1. Widen the base of failure.

## 7. Mistakes and traps from this task

- The v1 README claimed difficulty that models did not feel. Judge difficulty only by model runs.
- Stale or misaligned filters in the simulation script made z-scores look huge; after the fix the largest were 2.9 to 3.4 on rare events with a single hit. Report such events as uninformative, not as validation.
- A recursion bug in the model's own code and a missing `/usr/bin/time` were harmless; do not read them as task defects.
- Changing the time limit changes the reference margin. Recheck reference time after any scale change, and note that heavy machines stall: run one heavy job at a time.
- `check_references.py` was not rerun on the final cases. Rerun it before the next submission so every README claim is backed by a recorded run.
- `author_profile` stayed empty. Fill it if a profile URL is available.

## 8. Process rules to keep

- Work in `product/launch_code/quest-backend/task/work/<task>/`, deliver zips in `.../task/tasks/`. Scratch in the session scratchpad.
- Do not push to GitHub and do not report to check-ins or channels: this is a side game.
- No AI red teaming with model subagents or API attacks.
- No em dashes in any user-visible text.
- Never run the full test suite; run explicit files only.

## 9. Evaluation comment template (manual review, favor the task honestly)

One paragraph, no lists, factual. Sequence: what the program must do and how it is scored; which models ran and their rewards; why they failed (specific instances, stated limit, method); that the verifier, oracle and independent truth are sound and that the oracle solves it with margin; that neither model read private files or tampered with the harness; that the difficulty is computational and mathematical and disclosed. Never claim a wrong answer when the failure was a timeout. Never overstate: say "timed out" if it timed out.

## 10. Reference numbers

- Oracle: 113 of 113 tests, worst instance about 21 s locally (16.5 s in the auto review run), worst absolute error 1.4e-14 against a 1e-9 tolerance.
- gpt-6-sol: 66 steps, about 30 min, 14 of 113 failed (extreme_scales, crowded_hybrid, 7 tests each).
- claude-opus-5-5: 45 steps, about 50 min, 7 of 113 failed (extreme_scales, 7 tests).
- Wrong-method variants: 0 of 15 hidden instances.
