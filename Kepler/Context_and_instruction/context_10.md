# Frontier Bench / Project Kepler — Context 10
## Run Audit Mastery After the LC-MS Detector-Compression Success

**Status:** Current reference after the fifth full-pipeline success (`afterquery/lcms-detector-compression`, packaged as `lcms-difficulty-crux.zip`).  
**Purpose:** Give a fresh expert or a fresh chat session everything needed to build, calibrate, and — most importantly — **repair Run Audit failures** without destroying hardness or re-running the entire probe cycle unnecessarily.  
**Primary emphasis:** `task specification` and `difficulty crux` — the two non-negotiable Run Audit criteria that block otherwise perfect tasks.  
**Secondary emphasis:** When to harden, when to ease, when to do **neither** and only realign metadata/docs; clinical minimal-diff repair; engineering discipline across all nine pipeline stages.

**Author metadata normally used unless explicitly changed**
- `author_name = "Dereje Simion"`
- `author_email = "derejesimion21@gmail.com"`

> **Core mandate (unchanged):** Make the engineering invariant genuinely hard, make every reward-deciding rule public to the agent, and make `task.toml` `difficulty_explanation` name **every** failure mode the verifier actually grades — including traps that look like "orthogonal guard failures" to a judge who only read four wrong paths.

This file is intentionally general. Preserve the **discipline** from approved tasks, not their domain mechanics. Do **not** reskin LC-MS, live-link-patch, kiln-crib-wire, online-index-audit, or any other accepted task.

---

# 0. Executive summary — what Context 10 adds

Context 9 established the full engineering playbook. Context 10 adds the **Run Audit repair playbook** proven on a task that was already perfect on every gate except one:

```text
Similarity          PASS
Reference (oracle)  PASS
Quality review      PASS
Anti-cheat          PASS
Easiness            PASS  (0/3 or 1/3)
Difficulty          PASS  (1/8 — in band)
Run Audit           FAIL  — difficulty_crux only (6/8 or 7/8 trials)
```

After a **~12-line append** to `task.toml` `[metadata].difficulty_explanation` — and **nothing else** — the task passed **all pipelines**.

The lesson is not "add more difficulty." The lesson is:

> **Run Audit judges whether trajectory failures align with what you wrote in `difficulty_explanation`. If agents fail on a real, on-method trap that you never named, the judge marks `difficulty_crux` fail even when the agent solved the stated scientific challenge.**

That is a **metadata alignment bug**, not a hardness bug. Fix it with metadata (and optionally docs), not with test changes.

---

# 1. Context-file precedence (updated)

Recommended precedence for future sessions:

1. **Current official Project Kepler instructions** — always authoritative if anything changed.
2. **Context 10** — Run Audit repair, metadata/docs realignment, clinical minimal-diff fixes (this file).
3. **Context 9** — newest general engineering playbook (easiness/difficulty calibration, live-link-patch).
4. **Context 8** — online-index-audit; lifecycle specification, output exactness.
5. **Context 7** — kiln-crib-wire; documentation-only Run Audit repair for `task_specification`.
6. **Context 6–4** — general playbooks, coupled-invariant philosophy.
7. **Context 3–2** — instruction craft, verifier isolation, packaging.
8. **Heads recommendation** — multi-file difficulty, outcome-oriented instruction.

When older context conflicts with current platform rules, the official instruction wins.

**When to read Context 10 first:**
- Task passed Easiness + Difficulty but failed Run Audit.
- Run Audit shows clustered `task_specification` or `difficulty_crux` failures.
- Agents solve the "hard part" but fail one guard/shape/ordering test.
- You are tempted to change tests or ease the task when probes already pass.

---

# 2. The nine pipeline stages (quick map)

```text
Structural / schema checks
        ↓
Similarity
        ↓
Reference verification (oracle = 1, NOP = 0)
        ↓
Quality Review
        ↓
Anti-cheat probe
        ↓
Easiness probe      (target: 0–1 / 3 medium-effort trials)
        ↓
Difficulty probe    (target: 1–6 / 8 max-effort trials)
        ↓
Run Audit           ← task_specification + difficulty_crux are the usual blockers
        ↓
Human review
```

**Critical insight:** Easiness and Difficulty measure **solve rate**. Run Audit measures **fairness and crux alignment**. A task can be perfectly calibrated (0/3 easiness, 1/8 difficulty) and still fail Run Audit because the **judge's reading of your metadata** does not match what the verifier actually fails on.

---

# 3. The two non-negotiable Run Audit criteria

These are explicitly called out in heads recommendation and have blocked multiple otherwise-ready tasks.

## 3.1 `task specification`

**Question the judge asks:**

> Can a careful expert derive every reward-deciding behavior from the public contract (instruction + README/docs) without seeing the verifier?

**Pass shape:** Agent read the docs, implemented a principled solution, and failed (or passed) for reasons **named in the public contract**.

**Fail shape:** Agent solved everything the docs describe, but reward died on a rule, ordering, field, or convention **nowhere in the public materials**.

**Golden rule:**

> Hidden tests may use unseen data, unseen batches, unseen graphs, and unseen compositions — but **never unseen laws**.

### Common task_specification failure modes

| Pattern | Example | Fix class |
|---|---|---|
| Lifecycle boundary undefined | Read-only command on never-created DB directory | Add one sentence to README/docs |
| Implicit hook/phase ordering | Cancel check between journal and lease bind | Add pipeline sentence to policy doc |
| Exact output not documented | Verifier requires exact JSON key set; docs allow extras | Fix verifier **or** document exactness |
| Undocumented tie-break | Comparator uses undocumented sort order | Document or remove |
| Environment misleads | Doc says traces are "primary record" but grader uses `area_ratio` | Fix misleading doc wording |

### task_specification preflight (do before every zip)

Build an internal table:

| Verifier assertion | Public rule (quote it) | Central? | If missing, action |
|---|---|---:|---|
| ... | ... | yes/no | document / relax / remove |

**Test:** Take a near-miss implementation that gets the end state right but violates the sealed discriminator. If your docs do not make that implementation **wrong**, expect `task_specification` fail.

---

## 3.2 `difficulty crux`

**Question the judge asks:**

> Did the agent succeed or fail because of the challenge described in `task.toml` `difficulty_explanation`?

**Pass shape:** Failing agents missed the named trap (compression diagnosis, drop-standards trap, lease interleaving, etc.). Succeeding agents navigated it.

**Fail shape:** Agent engaged the named crux correctly, but failed on something the metadata **never mentions** — so the judge labels the failure "orthogonal" or "harness artifact."

**Golden rule:**

> `difficulty_explanation` must enumerate **every** wrong analytical path that the verifier actually catches, including paths that only fail structural/anti-fabrication guards.

### difficulty_crux gate math

Run Audit typically allows a **minority** of trials to fail `difficulty_crux` (e.g. ≤5/8). You do not need zero failures. You need failures to be **on-crux**, not misclassified.

If 6/8 or 7/8 trials fail `difficulty_crux` for the **same unstated reason**, one metadata paragraph can flip enough trials to pass without touching hardness.

---

# 4. The LC-MS case study — clinical Run Audit repair

This is the reference implementation of "clinical minimal fix."

## 4.1 Task profile

- **Slug:** `afterquery/lcms-detector-compression`
- **Domain:** LC-MS/MS quantitation; detector saturation (Langmuir compression); per-batch ceiling recovery; calibration refit.
- **Calibration when probes passed:** Easiness 0–1/3, Difficulty 1/8 (one solve out of eight max-effort trials).
- **Run Audit blocker:** `difficulty_crux` failed on 6/8 or 7/8 trials (threshold ≤5/8).

Everything else — similarity, oracle, quality, anti-cheat, easiness, difficulty — **already passed**.

## 4.2 What agents actually did

### The one passing trial (`task__w2XkDGz`)

- Diagnosed detector compression from standards + traces.
- Recovered per-batch ceiling `R` by fitting the Langmuir model.
- Linearised all calibration standards (did not drop saturated ones).
- Quantified each injection from its recorded **`area_ratio`** (after linearisation).
- **40/40** on held-out batches.

### The seven failing trials (same pattern)

- Did the **same science** — compression understood, ceiling recovered, linearisation applied, recovery/slope/saturation flags largely correct.
- Quantified from **scan-trace reconstructed peak areas** instead of the batch file's **`area_ratio`** field.
- Passed accuracy checks tied to compression physics.
- Failed **structural guards** in `tests/test_quantitation.py`:
  - `test_results_track_measured_response` — concentrations must vary with and order like each injection's measured `area_ratio`.
  - `test_quantitation_is_one_function_of_response` — same measured response → same concentration across overlapping QC levels.

## 4.3 Why Run Audit marked difficulty_crux fail

Original `difficulty_explanation` named **four** wrong analytical responses:

1. Ignore compression entirely.
2. Correct samples only, keep shipped curve.
3. Drop compromised standards and refit (the diligence trap).
4. Linearise all standards and refit (correct).

It did **not** name a fifth path:

5. Understand compression, recover `R`, linearise correctly — but quantify from **trace-reintegrated areas** instead of recorded **`area_ratio`**.

The judge's logic:

- Agents passed the compression crux (responses 1–3 rejected, response 4 understood).
- Guard failures looked like **anti-fabrication checks unrelated to detector compression**.
- Metadata never said trace-vs-`area_ratio` was part of the challenge.
- Therefore: **`difficulty_crux` fail** — failure "orthogonal to stated crux."

This is a **documentation-of-the-crux** problem, not a science problem.

## 4.4 The doc tension that caused the trap

`ASSAY.md` §1 and §5 correctly define `area_ratio` as the response the method builds on.

But `ASSAY.md` §3 said scan traces are **"the primary record of what the detector actually did."** That wording pulled competent agents toward trace-based quantitation — a professionally plausible move that breaks the structural guards.

The verifier always graded on **`area_ratio`**. The metadata never named trace quantitation as a wrong path. Run Audit connected those dots against the author.

## 4.5 The fix (what was changed)

### Required — `task.toml` `[metadata].difficulty_explanation`

**Where:** After the paragraph ending with *"…because the procedure is applied to a corrupted reference."*

**What:** Append the "fifth response" block naming trace-reconstructed quantitation as an on-method trap:

```toml
A fifth response presents itself once the compression is understood: recover R
from the scan traces or standards, linearise correctly, but then quantify each
injection from a trace-reconstructed peak area rather than from that injection's
recorded area_ratio. The traces corroborate the saturation diagnosis and can
inform the ceiling estimate, but §1 and §5 fix r = analyte_area / is_area as
the response the calibration curve is built on and inverted. Quantitation must
therefore be a single function of each injection's recorded area_ratio
(linearised with the batch's R), not of a separately re-integrated scan trace.
Agents who take the trace route pass every accuracy check tied to the
compression crux yet fail the structural guards, because concentrations no
longer order with or overlap on the measured ratios §2 requires. That failure
is on-method, not orthogonal to the challenge.
```

**Why this works:** Run Audit reads `difficulty_explanation` when classifying failures. Naming path 5 reclassifies guard failures from "orthogonal" to "exactly the stated crux."

**Hardness impact:** **None on solving agents** — they do not see `task.toml` during the task.

### Recommended (not applied in the winning submission) — `ASSAY.md` §3

Replace "primary record" language with wording that traces are for **review/diagnosis**, not primary quantitation input. This reduces future agent pull toward the trace trap and strengthens `task_specification`. At 1/8 solves, even steering one extra agent to `area_ratio` keeps you in band (2/8 still passes Difficulty).

### Optional belt-and-suspenders

- **ASSAY.md §5:** One sentence that inversion uses recorded `area_ratio`, not scan-reintegrated area.
- **`solution_explanation` step 3:** "Linearise each injection's recorded area_ratio" (maintainer consistency only).

## 4.6 What was explicitly NOT changed

| File | Why not |
|---|---|
| `tests/test_quantitation.py` | Changes verifier, anti-cheat surface, oracle path |
| `tests/fixtures/genlib.py` | Changes data model and solve rate |
| `solution/*` | Oracle already correct; no need |
| `instruction.md` | Not required for Run Audit once metadata aligned |
| Tolerances, test counts, timeouts | Would recalibrate difficulty |

## 4.7 Outcome

After metadata-only fix:

```text
All pipelines PASS — including Run Audit difficulty_crux
Difficulty solve rate unchanged (still ~1/8)
Task nature, hardness, and verifier logic preserved
```

This is the **gold standard** for Run Audit repair: **clinical, minimal, metadata-aligned.**

---

# 5. Run Audit failure taxonomy

Use this to classify analysis.json / pipeline output before editing anything.

## 5.1 Failure classes

| Class | Symptom | Root cause | Fix |
|---|---|---|---|
| **A — Spec gap** | Agent did documented work; failed one undocumented rule | Missing public sentence | Add to README/docs |
| **B — Crux gap** | Agent solved named challenge; failed guard/trap not in `difficulty_explanation` | Metadata incomplete | Append to `difficulty_explanation` |
| **C — Misleading doc** | Agent followed authoritative doc; doc pointed wrong way | Doc contradicts grader | Fix doc wording |
| **D — Verifier overreach** | No public basis for assertion | Test stricter than contract | Relax test or document |
| **E — True hardness** | Agent missed central invariant | Intended difficulty | Keep; maybe harden if 7–8/8 solve |
| **F — Environment hazard** | Timeout, SIGTERM, OOM, pkill | Infra/instruction hazard | Fix env/instruction |
| **G — Peripheral convention** | 119/120 style; one spelling/key | Minor undocumented detail | Document or make semantic |

**LC-MS was class B** (crux gap), not class E (needs easing).

## 5.2 The clustering test

Group failing trials by **the assertion that tripped**.

```text
If one assertion dominates → likely spec/crux gap (classes A, B, C), not eight competence failures
If failures scatter across central invariants → healthy hardness (class E)
If failures are all 17/18 on same interleaving → one discriminator (class A or B)
```

## 5.3 Binary reward interpretation (always read test counts)

```text
0, 10/40   → broad failure
0, 35/40   → substantial near miss (LC-MS failing trials)
0, 39/40   → one decisive rule
1, 40/40   → full solve
```

LC-MS failing agents were **high near-misses on science, zero on shape guards** — classic crux-gap signature.

---

# 6. The three repair modes — harden vs ease vs spec-only

Context 7 introduced this for kiln-crib-wire. Context 10 generalizes it.

| Signal | Harden | Ease | Spec-only (neither) |
|---|---|---|---|
| Easiness 3/3 | Yes — architectural | — | — |
| Easiness 2/3 | Yes — one cross-layer defect | — | — |
| Easiness 0–1/3, Difficulty 1–6/8 | **Stop** | **Stop** | **If Run Audit fails, realign metadata/docs** |
| Easiness 0–1/3, Difficulty 0/8 | — | One narrow ease of **stated** crux | Or spec gap if near-miss |
| Difficulty 7–8/8 | Add orthogonal layer | — | — |
| Probes pass, Run Audit fails on crux alignment | **Do not harden or ease** | **Do not ease tests** | **Name the trap in `difficulty_explanation`** |
| Probes pass, Run Audit fails on spec | — | — | **One public sentence in docs** |
| 35/40 same guard fail, science correct | — | — | **Metadata + optional doc fix** |

### Forbidden moves after probes pass

- Weakening structural guards because agents "almost got it."
- Deleting the discriminator test to make Run Audit pass.
- Adding cookbook hints to `instruction.md` to raise solve rate.
- Changing tolerances or fixture generation to ease Difficulty.

### Allowed moves after probes pass

- Append paragraphs to `task.toml` `difficulty_explanation`.
- Fix misleading sentences in policy docs (`ASSAY.md`, `persist.md`, etc.).
- Add lifecycle-boundary sentences (Context 8).
- Fix Quality-only prose in `task.toml` without touching tests.

---

# 7. How to write `difficulty_explanation` for Run Audit

## 7.1 Template (short sentences)

Include:

1. **Who** performs this work (practitioner/domain).
2. **What is hard to discover** (inversion, hidden coupling, wrong reference).
3. **Wrong paths enumerated** — every path the verifier catches, with why each fails.
4. **The correct path** — named so reviewers see the discriminant.
5. **Traps that look like diligence** (drop standards, trace integration, extra conservative guard).
6. **Why local/partial fixes fail** (coupling, inconsistent correction).
7. **Synthetic/realistic origin** — measured tolerances, not magic numbers.
8. **No patch recipe** — no file names, no function names.

## 7.2 The "N+1 wrong paths" rule

Before submit, list:

```text
Wrong path 1: ...
Wrong path 2: ...
...
Wrong path N: ...
Correct path: ...
```

For each wrong path, confirm:

- [ ] A cheat variant or near-miss implementation fails the verifier.
- [ ] The path is named in `difficulty_explanation`.
- [ ] If the path fails only structural guards, the explanation says so explicitly.

**LC-MS violated this:** path 5 (trace quantitation) was tested by guards but not named.

## 7.3 Align three layers

```text
difficulty_explanation  ←→  policy docs  ←→  verifier discriminators
```

| Layer | Owns |
|---|---|
| `instruction.md` | Symptoms, contract pointer, deliverables, rebuild, anti-hardcode |
| `README.md` / `docs/*` | Every reward-deciding observable **agents can read** |
| `task.toml` `difficulty_explanation` | Every failure mode **reviewers/judges classify**, including traps agents never see named in docs |
| `tests/` | Proof of public law + independent forward model |

**Key insight:** Agents do not read `task.toml` while solving. But **Run Audit judges do.** Metadata must be complete for **classification**, not just for author memory.

---

# 8. How to fix `task_specification` failures

## 8.1 Kiln-crib-wire pattern (Context 7)

**Problem:** 17/18 tests pass. Agent implemented post-lease re-check but added extra pre-lease cancel check. Sealed test hangs waiting for `after-start-lease` hook.

**Auditor:** Undocumented ordering — agent's conservative choice is not forbidden by docs.

**Fix:** One sentence in `docs/persist.md`: still write the lease; refuse on re-check **after** bind.

**Result:** Run Audit pass without changing tests or difficulty.

## 8.2 LC-MS pattern (Context 10)

**Problem:** §3 calls traces "primary record"; §1/§5 say `area_ratio` is the response. Agents use traces; guards fail.

**Fix for task_specification (optional layer):** Clarify §3 — traces for diagnosis, `area_ratio` for quantitation.

**Fix for difficulty_crux (required layer):** Name trace path in `difficulty_explanation`.

## 8.3 Lifecycle boundaries (Context 8)

Tasks can pass Run Audit despite missing "missing directory" behavior — but future tasks should not rely on tolerance. Document:

- path absent / empty / genesis;
- first write / failed init;
- read-only before initialization;
- recovery without materialized state.

---

# 9. Anti-fabrication guards and the crux

Structural guards (monotonicity, overlap, single-function-of-response, per-injection variation) often catch **reward hacking** and **plausible wrong science**.

They are not "orthogonal" to difficulty if:

- Wrong science paths naturally violate them (fabricated QC means, per-level rescaling).
- A **professionally plausible alternative** (trace integration) violates them while passing physics checks.

**Authoring rule:**

> If a guard catches a plausible wrong method that is part of your intended challenge, **name that method in `difficulty_explanation`**, even if the public docs already imply the right method.

Do not weaken guards to pass Run Audit. Realign metadata.

---

# 10. Engineering discipline — building tasks that survive Run Audit

## 10.1 Design from failure modes, not feature lists

Ask first:

> What wrong mental model will a strong agent adopt?

LC-MS wrong models:

- Drop saturated standards (diligence trap).
- Fix samples but not curve (partial repair).
- Use traces because they are the "primary record" (instrument-native trap).

Each must appear in `difficulty_explanation`.

## 10.2 Multi-file difficulty (heads recommendation)

- Agent must traverse multiple files/folders.
- Repair requires multiple steps.
- Instruction is outcome-oriented, bug-focused, not a patch list.
- **Coupled truths across files** — not five wrappers around one rule.

## 10.3 Hardening that works

1. Compose invariants over time (history, crash, resume).
2. Add independent reconstruction/audit.
3. Separate identities (logical / physical / temporal).
4. Add orthogonal reasoning layer — not more branches in the same model.

## 10.4 Hardening that fails

- Hiding rules in tests only.
- Removing README or blocking tools.
- Timeout starvation.
- More policy bullets when one abstraction still explains everything.

## 10.5 Humanize instructions (Similarity)

- Incident voice, domain asymmetry, non-template openings.
- Do not strip CLI, schema, exit codes, or contract pointers — those protect `task_specification`.
- Once Similarity passes, do not "clean up" instruction unless Quality asks.

---

# 11. Verifier and oracle discipline (unchanged but required)

```text
oracle = 1  (reference passes all tests)
nop    = 0  (starter/empty fails)
```

Before zip:

- Separate verifier (`environment_mode = "separate"`).
- Independent forward model in tests — do not trust submitted code's claims.
- Deliberate near-miss matrix: conservative-wrong, partial repair, cheat variants.
- LC-MS cheat folder: fabricate report, hardcode ceiling, drop standards, linearise samples only — each fails different tests.

**Local gate addition from LC-MS:**

```text
trace-quant near-miss  = 0   # correct physics, wrong response channel
area_ratio reference   = 1
```

If trace-quant scores 1, structural guards are not pinning the channel discriminant.

---

# 12. Clinical minimal-diff protocol (step-by-step)

When Run Audit fails and probes pass:

## Step 1 — Read analysis, not vibes

From `analysis.json` or pipeline UI, for each failing trial extract:

- Reward and test fraction (e.g. 35/40).
- Which assertion/class failed.
- Auditor's stated reason (`task_specification` / `difficulty_crux` text).
- Whether agent engaged the named scientific/architectural crux.

## Step 2 — Cluster failures

If ≥5/8 trials fail for the **same unstated reason**, you likely need **one metadata or doc fix**, not a task redesign.

## Step 3 — Choose fix class

```text
Spec gap        → public docs (1–3 sentences)
Crux gap        → difficulty_explanation (1 paragraph per unnamed trap)
Misleading doc    → fix the misleading sentence
Verifier bug      → minimal test fix (rare once probes pass)
True hardness     → do nothing if in band
```

## Step 4 — Edit minimally

- Touch **one file first** (`task.toml` for crux gap; docs for spec gap).
- Do not bundle unrelated Quality prose fixes.
- Do not touch tests/solution/genlib on first attempt.

## Step 5 — Verify locally

```text
oracle still 1
nop still 0
near-miss variants still 0
zip diff is only the intended file(s)
```

## Step 6 — Resubmit and target Run Audit first

If platform allows, validate Run Audit before re-running full probe suite.

## Step 7 — Stop when green

Once all pipelines pass, **freeze the ZIP**. Do not "vague it down" or harden again unless a new probe fails.

---

# 13. Run Audit pre-submit proof (author writes the judge answers)

Before packaging, answer in writing:

### Reward hacking
Why can't submitted code read `/tests` or write `reward.txt`?

### Task specification
Quote the public sentence for every strict verifier assertion. Flag any row with no quote.

### Difficulty crux
List every wrong path. For each failing trial in analysis, map failure → named path. If any failure maps to "unnamed," append to `difficulty_explanation` before zip.

### Refusals
Would a normal engineer attempt this task?

### Near miss
What deliberate near-miss proves the boundary (trace-quant, extra pre-lease guard, conservative recover)?

### Low timeout
Can strong agents finish voluntarily within budget?

**If task_specification or difficulty_crux answers are uncomfortable, do not package.**

---

# 14. Worked decision trees

## 14.1 After Easiness

```text
0–1/3 → run Difficulty; do not harden
2/3   → one cross-layer hardening
3/3   → significant architectural hardening
```

## 14.2 After Difficulty

```text
1–6/8 → Run Audit prep; do not ease
7–8/8 → architectural hardening (orthogonal layer)
0/8   → classify: spec gap vs true overload vs env bug
```

## 14.3 After Run Audit

```text
task_specification fail only     → docs lifecycle/ordering/exactness
difficulty_crux fail only        → difficulty_explanation enumerate traps
both fail, same root cause       → docs + metadata together
both pass                        → submit to human review; freeze
near_miss advisory only          → usually accept if crux/spec pass
```

---

# 15. Layer ownership table (who fixes what)

| Symptom | First file to edit | Do not edit first |
|---|---|---|
| Crux misalignment | `task.toml` `difficulty_explanation` | `tests/` |
| Misleading "primary record" | Policy doc (`ASSAY.md`, etc.) | `instruction.md` cookbook |
| Implicit hook order | `docs/persist.md` or equivalent | Sealed test |
| Quality explanation too jargon | `task.toml` only | Tests |
| Easiness 3/3 | Starter defects / coupled bugs | Docs that give away fix |
| Difficulty 0/8 | One central ease OR spec gap | Random tolerance widen |
| Anti-cheat fail | Verifier isolation / cheat tests | instruction |

---

# 16. Common rejection reasons (platform) — mapped to fixes

From heads recommendation and observed rejections:

| Rejection reason | Prevention |
|---|---|
| Undisclosed convention decides pass/fail | Preflight table §3.1; quote public law |
| Environment actively misleads | Remove false "primary record" style claims |
| Failures cluster on one assertion | Clustering test §5.2; name in metadata |
| Graded reading contradicts professional practice | Name diligent-wrong paths explicitly |
| Reference byte-identical to oracle | Independent forward model in verifier |
| Verifier accepts/rejects wrongly | Near-miss matrix §11 |
| Metadata doesn't match bundle | Sync counts in `verification_explanation` |
| Cheat probe caught by side effect | Design explicit anti-fabrication guards |
| Margin too thin | Measure headroom (LC-MS: 240 batches) |

---

# 17. LC-MS-specific lessons (transferable patterns)

Even if you never build another LC-MS task, transfer these patterns:

1. **Two response channels** — raw traces vs summarized field (`area_ratio`, aggregated metric, canonical hash). If the grader uses the field, name trace/integration as a wrong path.

2. **Physics-correct but contract-wrong** — agent passes domain accuracy tests but fails structural guards. Guards are part of the crux if a plausible method violates them.

3. **Diligence traps** — dropping bad calibrators, extra conservative checks, per-level rescaling. Each must be a numbered wrong path in `difficulty_explanation`.

4. **Measured tolerances** — `verification_explanation` documents headroom from 240 generated batches. This supports Quality and proves margins are not arbitrary.

5. **Cheat variants** — separate wrong methods fail different test subsets; no two share identical failure sets.

6. **artifacts = ["/app"]** — when instruction allows any file under `/app`, declare whole tree so legitimate modules are not dropped.

---

# 18. Session bootstrap checklist for a new chat

Paste or attach when starting work on a task:

```text
1. Official Kepler rules (current)
2. context_10.md (this file) — especially §5–§7 if Run Audit failed
3. context_9.md — general calibration
4. context_7.md — if spec/interleaving task
5. context_8.md — if lifecycle/state task
6. heads_recommendation.md
7. The failing zip + analysis.json excerpts (task_specification / difficulty_crux)
8. Pipeline stage that failed (do not re-harden if only Run Audit failed)
9. Current easiness/difficulty counts
10. Explicit goal: clinical fix vs harden vs ease
```

**Tell the session:**

> If Easiness and Difficulty already pass, default to spec-only repair. Read Context 10 §4 and §12 before touching tests.

---

# 19. Quick reference — LC-MS winning fix

**File:** `task.toml`  
**Field:** `[metadata].difficulty_explanation`  
**Action:** Append "fifth response" paragraph (trace vs `area_ratio`).  
**Do not change:** tests, genlib, solution, instruction (first pass).  
**Expected:** difficulty_crux failures drop from 7/8 to ≤4/8; all other gates unchanged.

**Optional second pass:** `ASSAY.md` §3 de-emphasize "primary record"; §5 one-liner on `area_ratio`.

---

# 20. Strongest rules (Context 10 edition)

> **Every strict verifier assertion needs a public legal basis — or must be named in `difficulty_explanation` if it catches a plausible on-method wrong path agents might not see in docs.**

> **When probes pass and Run Audit fails, assume metadata/doc misalignment first — not that the task is too hard or too easy.**

> **The clinical fix is usually 1–15 lines in `task.toml` or one doc sentence — not a test rewrite.**

> **Agents do not read `task.toml`; judges do. Write `difficulty_explanation` for the judge.**

> **If failures cluster on one assertion, it is an authoring bug until proven otherwise.**

> **Do not ease structural guards to appease Run Audit. Name the trap instead.**

> **Stop when all pipelines pass. Freeze the ZIP.**

---

# 21. Related approved tasks (what to steal from each)

| Task | Steal this pattern |
|---|---|
| **lcms-detector-compression** | Enumerate all wrong paths including guard-only traps; metadata-only Run Audit fix |
| **kiln-crib-wire** (Context 7) | One doc sentence fixes task_specification; hook interleaving in crux |
| **online-index-audit** (Context 8) | Lifecycle boundaries; exact vs semantic output |
| **live-link-patch** (Context 9) | Orthogonal temporal layer; healthy 105/120 near misses |
| **nested-budget-ledger** | Recover finish-or-rollback documented before Run Audit |

Do not steal: GUIDs, slugs, instruction openings, domain nouns, test layouts.

---

*End of Context 10. Prefer this file for Run Audit failure repair. Prefer Context 9 for full pipeline authoring and easiness/difficulty calibration.*
