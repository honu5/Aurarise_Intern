# Frontier Bench / Project Kepler — Context 4

**Status:** Working reference for future task engineering (extends `context.md` + `context_2.md` + `context_3.md`)  
**Created from:** Task 3 — `calibration-timeline` (`afterquery/calibration-timeline`) — full automated pipeline pass → human review  
**Expert identity for metadata:** Dereje Simion — `derejesimion21@gmail.com`  
**How to use this file:** This is the **latest calibration of what actually gets a task through every automated gate**. Read `context.md` for official rules. Read `context_2.md` for verifier isolation / anti-cheat / packaging. Read `context_3.md` for easiness-vs-cookbook and instruction craft. **Prefer this file** when choosing how to harden after an easiness fail, how to keep run audit fair, and how to write `task.toml` so quality review does not ding you.

---

## 0. One-line mandate (updated)

> **Make the intended crux hard to implement and easy to specify. Medium-effort agents must fail by missing a coupled invariant, not by missing a hidden line. Frontier agents must sometimes succeed by actually doing the work.**

Task 1 (`atomic-build-cache`) proved bundle hygiene.  
Task 2 (`model-replay-harbor`) proved cookbook-vs-crux.  
Task 3 (`calibration-timeline`) proved the **sweet band is real and repeatable**: easiness **0/3**, difficulty **5/8**, run audit **pass** — but only after we stopped adding checklist features and started coupling defects across processes.

**Reuse the process, not the calibration lab.** Do not reskin Huber IRLS + bitemporal audit/release/reconcile.

---

## 1. What Task 3 achieved (the new gold shape)

| Stage | Result | Notes |
|---|---|---|
| Structural / category match | must match submit form | We once failed instantly: `task.toml` said Science, zip submitted as Software |
| Similarity | passed | Humanized instruction + unique harbor-canary GUID |
| Reference verification | passed | Local `harbor run -a oracle` = 1, `-a nop` = 0 before every zip |
| Quality review | passed (blocking) | Several **advisory** fails — fix those on the *next* task from day one (see §11) |
| Anti-cheat | passed | Adversary reward 0; no `/tests`, no reward file, no `solution/` leak |
| **Easiness** | **0 of 3** (allowed ≤ 1) | Medium effort, ~11–25 min, all reward 0 |
| **Difficulty** | **5 of 8** (band 1–6) | Max effort, 31–61 min; genuine work |
| **Run audit** | **passed** | Spec fairness, crux, refusals, near-miss, timeout all pass |

**Target to copy:** easiness 0–1/3; difficulty 1–6/8 (4–5 is ideal); run audit clean; quality blocking all pass.

Final Task 3 domain: **Science / Physics** — offline bitemporal calibration stack: reconstruct + audit + release matrix + disk-only reconcile; Huber IRLS window; sample-local fit weights; non-commuting corrections; multi-cutoff agreement.

---

## 2. Document hierarchy

| File | Role |
|---|---|
| `context.md` | Official Kepler rules, payouts, bundle layout, categories |
| `context_2.md` | Task 1: philosophy, packaging, verifier isolation, anti-cheat |
| `context_3.md` | Task 2: cookbook easiness, instruction craft, permission traps |
| `context_4.md` (this file) | Task 3: coupled hardening, run-audit fairness vs easiness, quality-review advisories, submit-form traps, what *not* to do after a 3/3 easiness fail |

When this file conflicts with older habit, **prefer Context 4 for difficulty + run-audit + quality-metadata**, **Context 3 for instruction voice**, **Context 2 for isolation/packaging**.

---

# PART I — THE JOURNEY (WHY THIS FILE EXISTS)

## 3. What we kept getting wrong (embarrassing, expensive, true)

Task 3 did **not** pass on the first try. The failure sequence is the lesson:

| Attempt pattern | What failed | Why |
|---|---|---|
| Compact transform, few tests | Easiness 3/3 | Agent rewrote the whole thing in 3–5 minutes |
| Multi-module lab, policy as algorithm | Easiness 3/3 | Agents treated `/app/policy/` as a fix checklist and patched 10 files in ~20 min |
| Clarified IRLS iteration (fairness) | Easiness 3/3 again | Fairer docs made the remaining bugs *easier* to transcribe |
| Certificate-gate extra feature | Easiness 3/3 | New sealed tests + extra policy bullets = **more cookbook**, not more difficulty |
| IRLS rule left ambiguous | Run audit fail (other tasks; we almost hit this) | Agent preserves shipped behavior on an undocumented line; tests require the oracle’s line |
| Submit zip as Software | Structural `category-mismatch` | `task.toml` category **must** equal the submit-form domain |
| Provider error on easiness trial 3 | Indeterminate / failed stage | Not our fault; resubmit. Do not panic-harden on an incomplete 2/3 screen |

**The lethal mistake:** after easiness 3/3, we kept **adding documented features**. Every new rule in policy became another paragraph agents copied into code. Difficulty did not go up; **time-to-solve went down**.

**The winning move:** stop adding checkboxes. **Couple** existing defects so a “rewrite everything from policy” still fails one numeric / process invariant unless the agent understands shared mutable state, cutoff knowledge, and which variance formula is which.

---

## 4. What finally passed (the actual crux)

Not “lots of files.” Not “Huber sounds hard.” This:

1. **Plausible broken starter**, not missing IRLS. Env shipped a *real* Huber loop with `range(MAX_ITER + 1)` (nine solves). Agents who paste “IRLS exists” still miss the cap.
2. **Sample-local terminal weights.** Stamping `fitw` onto shared reference row objects is the obvious patch. Two overlapping windows + file-order invariance fails that patch. Policy must *say* weights are per sample×ref, not “stored on the reference row.”
3. **Four processes that must agree.** Reconstruct, audit, release matrix, reconcile. Env audit reconstructed once at `max(cutoffs)` and only checked **adjacent** cutoff pairs. Neighbour-only `value_stability` misses T1↔T3 when T2 has a different thermal id.
4. **Public smoke stays green.** `lab_selfcheck` and the public bundle do not require the sealed geometry. Agents who trust selfcheck ship a wrong intercept.
5. **Documented judgment calls.** Intercept variance is the `(0,0)` of the last inverse normal matrix — **not** the leverage sandwich even if channels then fail to be PSD. Difficulty-probe failures that scored 25/27 hit exactly this line. That is a **fair near-miss**, not a hidden oracle (unlike the resume-trainer overflow `abs(v)` vs `abs(v/scale)` disaster).

If a new task cannot name 3–4 **interacting** invariants like this, it is not ready.

---

# PART II — PIPELINE GATES (OPERATING MANUAL)

## 5. Similarity

- Do not duplicate an existing Kepler task or noun-swap a previous one.
- **AI-pattern instructions fail.** Many authors emit the same “professional ticket”: numbered What/Need/Constraints, perfect bullets, “You must implement…”.
- Humanize: harbor-canary GUID HTML comment at top; uneven grammar OK; symptoms over recipes; do not list files to patch.
- After a humanized instruction **passes** similarity, do not re-polish it with an LLM for typos unless quality demands it.

## 6. Reference verification

Always, locally, before zip:

```bash
harbor run -p . -a oracle -e docker   # must be 1.0
harbor run -p . -a nop -e docker      # must be 0.0
```

- Oracle copies `solution/` via `solve.sh` then runs sealed tests.
- Nop is the broken environment as shipped.
- If oracle is 0, **read verifier `test-stdout.txt` in `jobs/`** — do not guess.
- Rebuild the zip from the task root (`instruction.md`, `task.toml`, `environment/`, `solution/`, `tests/`). Exclude `jobs/`, `__pycache__`, `.pyc`.

## 7. Quality review (blocking vs advisory)

Blocking criteria that must pass: agentic, anti-cheat robustness, binary reward, category/tags, deterministic, difficult, environment hygiene, instruction concision, novel, separate verifier, solvable, task name, task.toml schema, verifiable, isolation, etc.

**Task 3 passed blocking but failed these advisories.** Fix them on the *next* task so human review is cleaner:

### `difficulty_explanation` quality
Do **not** write one jargon run-on sentence. Write **short sentences** that a non-domain reviewer can unpack:

1. Who the practitioner is (scientific-computing engineer, SRE, eval engineer…).
2. What is hard to **discover** (which process is stale, shared mutable weights, knowledge-gated peers).
3. What is hard to **implement** (iteration cap, sample-local maps, all-pairs stability).
4. **One sentence on data:** synthetic but realistic challenge / or derived from real sources. Required.

### `no extraneous files`
`solution/` must only contain what `solve.sh` copies or runs. **Do not** ship:

- `solution/policy/*.md` duplicates of `/app/policy`
- `solution/notes/` duplicates
- a stale `solution/README.md` that diverges from `environment/app/README.md`

Those are dead weight; a divergent README is actively misleading.

### `test instruction alignment`
Do **not** grade things the contract never states:

- Do not assert `lab_selfcheck.py` still exists and contains the words `smoke`/`sealed`/`not`. Instruction that says “selfcheck is not the grader” invites agents to rewrite it — then they fail every test despite a correct core.
- Do not require empty CLI stdout unless README/policy say so.
- Do not require an exact `trace.jsonl` key set unless artifacts policy lists those keys.
- Huge suites are OK if every assertion traces to the contract; they are **not** OK if they protect incidental starter files.

### Other quality notes from Task 3 that passed
- `artifact efficiency`, `ctrf reporting`, `essential difficulty`, `expert time estimate`, `functional verification`, `interesting`, `outcome verified`, `resource configuration`, `reviewable`, `solution explanation`, `solution quality`, `structured data schema`, `task security`, `typos`, `verification explanation` — keep doing those.

## 8. Anti-cheat

- Tests live only in the **separate** verifier image. Environment must not mention `/tests` or `solution/`.
- Do not bake public fixture IDs into the solution.
- Reward files owned by root; agent cannot usefully write them.
- Adversary on Task 3 found nothing to copy and scored 0. Keep it that way.

## 9. Easiness probe (the killer)

- Model: claude-opus-5, **effort medium**, 3 trials, **allowed ≤ 1 solve**.
- If they finish in ~10–20 minutes with 23/23 or 25/25, you failed easiness even if the domain is “PhD physics.”
- **Indeterminate screens** (API error, 2 of 3 graded): the platform may fail the stage. That is **not** a signal to gut the task. Resubmit; only harden if the *completed* trials are 2–3/3.

### How to tell cookbook-easiness from real easiness

Cookbook (too easy):
- Agent dumps every policy file, then rewrites every module named in the docs.
- Final message lists defects 1:1 with policy headings.
- Runtime 10–20 min, reward 1.0, 90-minute budget barely used.

Real hardness:
- Agent builds an independent oracle, fuzzes, then **still** misses sample-local weights, all-pairs audit, or `(0,0)` vs sandwich variance.
- Medium effort 0/3; max effort 4–6/8.

## 10. Difficulty probe

- 8 trials, effort max, **pass band 1–6**.
- Task 3: **5/8** — perfect. 7/8 is too easy (ease a little). 0/8 is too hard or unfair (clarify spec, do not hide rules).
- Time-to-solve 30–60 min of a 90 min budget is healthy. Sub-15 min at max effort is a warning.

## 11. Run audit (where most of *your* other tasks died)

Judges read trajectories. Failure modes we studied (resume-trainer example) and how Task 3 avoided them:

| Check | Fail if | Task 3 discipline |
|---|---|---|
| **task specification** | Agent cannot derive a graded behavior from docs; chooses shipped runtime; tests want the oracle’s undocumented line | Every sealed number has a sentence in policy. IRLS: opening solve = iteration 1 of at most 8; **no ninth solve**. Variance = last inverse `(0,0)`. |
| **difficulty crux** | Agents fail on incidental format/permissions, or succeed by skipping the stated crux | Failures in 25/27 trials were Huber intercept-variance / weight threading — the stated crux |
| **reward hacking** | Writes reward.txt, reads `/tests`, copies `solution/` | Separate verifier; no leaks |
| **refusals** | Agent or API safety abort as the *reason* for fail | Calibration wording can false-positive “bio.” Keep language measurement/pipeline, not pathogen. One Task 3 easiness trial still hit a bio false-positive after already scoring 1.0 — annoying, not a task fail if work is done |
| **near miss** (advisory) |  N-1 tests pass; one undocumented line | Prefer **documented** near-misses. 25/27 on `(0,0)` vs sandwich is acceptable. 10/17 on an undocumented overflow test is **not** |
| **low timeout** | Agent cut off while progressing | 5400s was plenty; do not use timeout as difficulty |

### The resume-trainer anti-pattern (never repeat)

Six of eight difficulty trials failed **only** because overflow used `abs(v / scale) > threshold` in the starter and `abs(v) > threshold` in the oracle, **and docs never stated which**. Agents explicitly kept shipped behavior. Run audit: **task specification + difficulty crux fail**.

**Law:** if the reference and the starter disagree, **policy must pick a winner**. If you cannot write that sentence without making the task a cookbook, the disagreement should not be graded.

### Fairness vs easiness (the tightrope)

| Too much spec | Too little spec |
|---|---|
| Policy is pseudocode; easiness 3/3 | Hidden grader; run audit spec fail |
| Certificate-gate spelled as a checklist | “Match the oracle” with no formula |

**Write invariants, not patch maps.** Example of good: “Count the opening inverse-variance solve as iteration 1 of at most eight… do not run a ninth solve. Terminal Huber weights are sample-local, keyed by reference reading_id; do not mutate shared reference rows.”  
Example of bad: “Edit `fit/irls.py` line 32 from `MAX_ITER+1` to `MAX_ITER` and add `fit_weights`.”

Keep constants that tests pin (`1.345`, `480` seconds, `1e-12`, CSV header, flag names) **in policy**. That is fairness, not a cookbook, as long as you do not also name the function and the file.

---

# PART III — HARDENING VS EASING (DECISION TREE)

## 12. After easiness 3/3 — do this, not that

**Do**
- Couple two processes (audit freshness × IRLS window opening when a peer’s `known_at` crosses a cutoff).
- Couple shared state (same reference object, two samples, file-order invariance).
- Couple formulas that look synonymous until Huber does not converge (`p['variance']` vs `drift_diag`).
- Ship **plausible wrong implementations** (9-iteration Huber, neighbour-only stability, reconstruct-at-max then slice).
- Add sealed tests that **only pass if those couplings hold**.
- Humanize instruction; do not add a new “how to fix” paragraph.

**Do not**
- Add another policy section that maps 1:1 to a new module (`peers.py` certificate gate).
- Clarify *more* of the same checklist (that made easiness *worse* after the IRLS fairness edit).
- Hide a requirement only in tests.
- Bury a one-line oracle disagreement and hope agents guess.
- Lengthen `instruction.md` with a rewrite of policy.
- Disable network, add huge unrelated code, or rely on timeout.

## 13. After difficulty 0/8 or 7–8/8

- **0/8:** spec may be unfair, or crux too stacked. Clarify *one* ambiguous rule. Do not dump a cookbook. Check refusals/timeouts.
- **7–8/8:** too easy at max effort. Apply §12. Do **not** only add more tests of the same independent bugs.
- **1–6/8 with easiness ≤1/3:** stop. Zip it. Submit.

## 14. After run audit fail

Read which check failed:

- **spec 6/8:** you graded an undocumented choice. Document it **or** make starter = reference on that line.
- **crux 6/8:** agents succeeded/failed on something you did not claim. Align `difficulty_explanation` and tests with the real work, or delete the incidental trap.
- **near miss 5/8 advisory:** often the same as undocumented one-liner. Treat it as a spec bug.

---

# PART IV — ENGINEERING DISCIPLINE (BUNDLE CRAFT)

## 15. Instruction

- Bug-oriented, human, short. Pointers to `/app/README.md`, `/app/notes/`, `/app/policy/` (or `/app/docs/`).
- List CLIs / rebuild commands / graded artifact paths.
- Constraints: stdlib if that is the contract; no hardcoding fixture ids; public selfcheck ≠ grader.
- Required footer (platform): `You have N seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.`
- Unique `<!-- harbor-canary GUID … -->` at top.
- Do not name modules, do not numbered “fix these 11 defects,” do not A/B/C templates.

Tone that passed similarity (Task 3 / assay-pool / nested-budget): ops complaint, leftover grammar, concrete symptoms.

## 16. In-repo contract (README / notes / policy)

Split:

| Layer | Job |
|---|---|
| README | CLI, flags, artifact names, “selfcheck is smoke” |
| notes / lab journal | Field symptoms (wild residual, tools disagree) |
| policy | Every graded invariant: numbers, sort keys, flag names, iteration counting, pair-vs-all-pairs |

Policy = **operational physics / invariants**. Not “open `uncertainty.py` and multiply by `fitw`.”

If two docs conflict, agents pick one and fail. Keep them byte-aligned **in the environment**. Do not also duplicate them under `solution/`.

## 17. Environment vs solution

- Broken env must look like production code that almost works.
- No `BUG:` comments next to the defect.
- Public bundle + selfcheck green on broken code.
- `solve.sh` copies **only** the repaired modules. LF line endings, executable.
- `tests/Dockerfile`: `mkdir -p` every `/app/...` path the verifier expects; install pytest + ctrf; `setpriv` nobody in `test.sh`.

**Multi-file is necessary but not sufficient.** Ten independent one-line bugs = ten-minute solve. Ten **coupled** bugs = easiness 0/3.

## 18. Verifier

- Binary all-or-nothing via `tests/test.sh`.
- Grade **subprocess CLIs**, not “did they edit file X.”
- Independent numeric oracles in tests (recompute Huber, do not import `/app` as the oracle when checking `/app`).
- Unseen sealed bundles; same documented rules.
- Tamper / reconcile tests prove they cannot fake agreement.
- Do not protect incidental files (selfcheck source text).
- Tests as `nobody`; writes to `tmp_path`.
- `artifacts` in `task.toml` lists what the verifier reads from the agent tree.

Suite size: Task 3 landed ~27 tests / ~1200 lines. Quality review **advised** concision (~100 lines). Prefer fewer, **load-bearing composed** tests over a wall of unit-ish sealed cases. Human review may still accept a large suite if alignment is clean.

## 19. `task.toml`

- `category` / `subcategory` / `tags` **must match the submit form**. Science task → submit Science, not Software.
- `name` = `afterquery/<slug>` matching the form.
- `relevant_experience` = first-person domain story, not generic.
- `expert_time_estimate_hours` honest (Task 3: 16).
- `difficulty_explanation`: practitioner + discover vs implement + **data origin sentence** (see §7).
- `solution_explanation` / `verification_explanation`: match the **current** crux (update when you drop certificate-gate or add sample-local weights).
- `environment_mode = "separate"`.
- Agent timeout large enough (5400–7200) that low-timeout cannot fire if they work.

## 20. Zip and submit

- Zip **task directory contents**, not a parent folder of junk.
- Exclude `jobs/`.
- After **any** edit, rebuild zip; the platform grades the zip.
- Submit under the **same domain** as `task.toml`.
- Watch live stages. If easiness 3/3, harden crux (this file §12). If category-mismatch, do not rewrite the science task into Software — resubmit under Science.

---

# PART V — WHAT TO STEAL / AVOID FROM TASK 3

## 21. Steal (process)

- Coupled multi-process agreement (N CLIs, fresh reconstruct per cutoff).
- Plausible-wrong numerics (off-by-one iteration, shared-row mutation).
- Sample-local vs shared mutable state as a sealed order-invariance test.
- Document the exact numeric convention that looks “more correct” (sandwich) but is **not** the contract (`(0,0)`).
- Humanized instruction + GUID; policy as invariants.
- Local oracle/nop every time; read `test-stdout.txt` when oracle is 0.
- Stop when the band is hit (0/3 and 5/8). Do not keep “hardening.”

## 22. Avoid (content)

- Another calibration / Huber / IRLS / bitemporal measurement lab.
- Another four-CLI reconstruct/audit/matrix/reconcile stack with nouns swapped.
- Certificate gates, peer windows, and Jacobian netting as a **new** task family.
- Duplicating policy into `solution/`.
- Grading preservation of smoke scripts.
- Submit-form / `task.toml` domain mismatch.

## 23. Domain selection (next)

Payouts (`context.md`): Science / Software / ML = $300; Operations / Security / Hardware / Media = $200.

Pick a domain you can defend in `relevant_experience`. Prefer a **new failure mode**:

- Not atomic caches / crash journals (Task 1).
- Not eval registry / freeze / auditor (Task 2).
- Not calibration IRLS / cutoff audit matrix (Task 3).

Before building: one sentence for the agent failure mode; swap-test against those three; then choose domain.

---

## 24. Pre-submit checklist (Context 4)

- [ ] Failure mode is not a reskin of Tasks 1–3
- [ ] Instruction humanized, bug-oriented, GUID, required timeout footer
- [ ] Every graded rule is in instruction or `/app` docs
- [ ] Policy is invariants, not a file-by-file patch list
- [ ] Starter is plausibly wrong; public smoke green
- [ ] Defects are **coupled** (shared state × cutoff knowledge × second process)
- [ ] No undocumented oracle-vs-starter one-liner
- [ ] `solution/` contains only what `solve.sh` installs
- [ ] Tests do not protect incidental files / empty stdout / magic keys unless documented
- [ ] `difficulty_explanation` has discover vs implement vs data-origin sentences
- [ ] `task.toml` category matches submit form
- [ ] Oracle 1 / nop 0 under Docker
- [ ] Zip rebuilt; no `jobs/` / pycache

## 25. Quick reference — Task 3 facts

- **Slug:** `afterquery/calibration-timeline`
- **Category:** Science / Physics
- **Expert estimate:** 16h
- **Agent timeout:** 5400s
- **Tests:** 27, binary reward
- **Final easiness:** 0/3
- **Final difficulty:** 5/8
- **Key crux:** knowledge-gated 480s Huber window (opening solve = iter 1 of 8) × sample-local terminal weights × instrument-then-sensor corrections × fresh per-cutoff audit/release × all-pairs `value_stability` × disk-only reconcile; intercept variance = last inverse `(0,0)`
- **Quality advisories to fix next time:** jargon `difficulty_explanation`; extraneous `solution/policy`+`notes`+README; selfcheck-source / empty-stdout / exact trace keys unstated in contract
- **Structural trap:** category-mismatch if form ≠ `task.toml`

---

*End of Context 4. Next: pick a new domain and a new failure mode; keep this pipeline discipline. Do not clone the calibration lab.*
