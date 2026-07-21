# Frontier Bench / Project Kepler — Context 16

## Seismic Association & Clocks: Full-Pipeline Approval, Scientific-Computing Mill Discipline, Quality Metadata That Survives Rubrics, and Run-Audit-Safe Near-Miss Walls

**Status:** Current operating reference after `afterquery/seismic-association-clocks` passed every automated pipeline stage and moved to human review.

**Author metadata normally used unless explicitly changed**

- `author_name = "Dereje Simion"`
- `author_email = "derejesimion21@gmail.com"`

**What this file is for.** Give a new expert or a new chat everything needed to engineer the next Harbor / Kepler task the way this one was finished: build a real discrete/continuous coupled mill, survive Harbor packaging rules (no canaries, LF endings, exact instruction suffix), pass Quality with readable metadata and calibrated verification bounds, keep Easiness ≤1/3 and Difficulty in 1–7/8 without easing the shared near-miss, and keep Run Audit green on `task_specification` and `difficulty_crux`.

**What this file is not.** It is not a template to reskin. Do not copy `slicecat`, `quakefit-*-v2`, seismic association, piecewise clocks, seed 923, beamtrap/bindtrap compositions, or the zipapp layout into another task. Reuse the **process**.

**Companion ZIP (process reference only):** `seismic-association-clocks.zip` under the Kepler working tree. Never treat that source as a problem to clone.

---

# 0. Precedence for future sessions

When this file is used in another chat, apply this order:

1. **Current official Project Kepler / Frontier Bench / Harbor instructions** — always win if anything changed (especially canary bans, instruction-suffix rules, Quality rubrics).
2. **This file, `context_16.md`** — newest full-pipeline case for: Scientific Computing framing, Harbor packaging traps (CRLF / canary / suffix), Quality blockers (task name + verification calibration), binary near-miss walls that still pass Run Audit, freeze when 0/3 + 2/8 is in band.
3. **`context_15.md`** — fix-boot-handoff: “never ease the common trap”; freeze-and-resubmit luck band.
4. **`context_14.md`** — handoff-sparse-dp: keep intended crux / ease only unintended convention.
5. **`context_13.md`** — nested-budget: keep the miss / harden the solves; surgical gate repair.
6. **`context_hardening_and_easing_2.md`** — documentation as calibrated difficulty surface; hierarchy of intervention.
7. **`context_10.md`** — Run Audit mastery (`task_specification`, `difficulty_crux`).
8. **`context_heads_recommendation.md`** — instruction voice, multi-file hardness, rejection reasons, “every graded assertion traces to a sentence.”
9. Earlier `context_2`–`context_12` — bundle hygiene, verifier isolation, architectural hardening.
10. Final approved ZIPs — process references, **never** problem templates.

If an older context says “add a docs bridge for every near miss” and this file says “do not ease a shared pick-swap / discrete-binding trap that already maps to the stated crux,” **this file wins for that situation.**

---

# 1. Final result this document exists to protect

| Gate | Result |
|---|---|
| Similarity | PASS |
| Reference verification | PASS — oracle `1/1/1`, nop `0/0/0` (after LF / reward-path fix) |
| Quality review | PASS — after subcategory/tags, difficulty prose, task rename, verification calibration |
| Anti-cheat | PASS — adversary reward `0` (read-only; never rebuilt artifact / reward) |
| Easiness | **0 / 3** solved (allowed ≤ 1) |
| Difficulty | **2 / 8** solved (band 1–7; healthy) |
| Run Audit | PASS — `task_specification` + `difficulty_crux` green; `near_miss` advisory fail on many trials is **healthy** |

Target shape for a normal engineering task:

```text
Easiness:   0–1 / 3     (prefer 0/3 when the mill is board-strong)
Difficulty: 1–7 / 8     (sweet spots: 1/8 or 2/8; do not chase higher after green)
Run Audit:  task_specification + difficulty_crux must stay green
```

**Freeze rule:** once all gates are green, **stop editing**. Do not “just clarify one sentence” about near-coincident pairs. That sentence is how tasks fall back into easiness hell.

Domain for this case: **Software · Scientific Computing**. Expert time in metadata was **22 hours** — credible for a multi-module inverse-problem zipapp with discrete association + continuous clocks.

---

# 2. The one-line mandates from this task

> **Keep the reasoning the model still fails. Harden only what the model already solves.**

> **If almost every failing trial dies on the same discrete binding under a near-coincident pair while continuous tolerances pass, that is your intended wall — do not ease it.**

> **Harbor packaging is part of the product: LF endings, no harbor-canary GUIDs, exact instruction suffix, reward always written.**

> **Quality rubrics are not optional prose: task name must be discoverable; difficulty_explanation must be readable + include who/provenance; verification_explanation must justify inequality bounds with calibration numbers (including graded-set peaks).**

> **One named blocker → one allowed surface → freeze everything else.**

Those five sentences are the discipline that moved this task from “Software/Systems + opaque name + CRLF RewardFileNotFoundError + Quality fails” to “full pipeline green + under review.”

---

# 3. What this task actually was (process anatomy, not a template)

## 3.1 The difficulty mechanism

A Python zipapp must emit one internally consistent seismic catalog from unlabeled station arrivals plus a surplus of detector proposals. Four views must agree at once:

```text
size-K proposal subset (true events among distractors)
!= station-local pick-to-event bijection (exact identity + phase)
!= continuous hypocenters / origin times
!= piecewise-affine station clocks across documented resets
```

Local fixes that polish one view look finished and still fail:

- joint least-squares then **discard clocks**;
- copy one affine pair into **every** timing segment;
- screen subsets at a **zero-clock** reference panel;
- accept on **station-local** residual quietness;
- pass every continuous tolerance but **swap one pick** between near-coincident origins (~0.22–0.25 s).

## 3.2 Public contract vs starter traps

- **Laws are public** in `/app/README.md` and `/app/docs/` (forward equation, schemas, tolerances, identifiability).
- **Starter implements attractive near-misses** (copied clock seed, discarded joint clocks, zero-clock panel screen, station-local preflight).
- **Instruction is short, bug-oriented, humanized**: QA returned the overnight run; rebuild `/app/dist/slicecat.pyz`; do not edit the example. No file/line cookbook.
- **Verifier is sealed**, 51 deterministic composed batches + isolation, binary reward, separate environment, root-owned reward.

## 3.3 Why agents fail (and why that is good)

Across easiness (0/3) and difficulty (6/8 fail, 2/8 pass), the dominant miss was:

```text
51/52 or 50/52 tests pass
→ every location / origin / clock within tolerance
→ exact pick identity fails on near-coincident pair (e.g. seed 923, events at 430 / 430.25 s)
→ binary reward 0
```

Run Audit repeatedly marked:

- `difficulty_crux` = **pass** (failure matches stated swap / near-coincident crux)
- `task_specification` = **pass** (docs list exact pick/phase + continuous bounds)
- `near_miss` = **fail / advisory** (healthy signal that binary reward is doing its job)

**Do not treat advisory near_miss fails as a reason to ease.** Treat them as proof the wall is intentional and fair.

---

# 4. Pipeline map — what failed along the way and how it was fixed

Use this as a checklist for the next task. Each row is a real blocker from this submission series.

| Stage | Failure we hit | Root cause | Fix discipline |
|---|---|---|---|
| Structure | `instruction-suffix` | CRLF / missing exact final paragraph | LF-only `instruction.md`; blank line; exact timeout sentence; at most one trailing newline |
| Reference | `RewardFileNotFoundError` (oracle + nop, 0–1 s) | Windows CRLF → Linux wrote `reward.txt\r` | Normalize **all** text to LF; packer asserts no `\r`; write reward first in `test.sh` |
| Quality | category/tags | `Systems` poor fit for inverse-problem mill | Keep `Software`; set `subcategory = "Scientific Computing"`; add discoverable tags (`seismology`, `inverse-problem`, `least-squares`, `scipy`, `python`, …) |
| Quality | difficulty explanation | Dense jargon; missing who + provenance | Rewrite for a non-domain reader; name who owns the work; state synthetic generator / not production dumps |
| Quality | task name | `reset-slice-catalog` opaque | Rename to discoverable kebab: `seismic-association-clocks` (signals association + clocks) |
| Quality | verification explanation | Listed tolerances but no calibration rationale; understated graded drift peak | Put calibration in `verification_explanation`: non-graded campaign + independent LS-at-truth + **graded-set peak** (e.g. 3.95e-5 vs 4e-5) + why wrong methods miss larger |
| Harbor rule | canary markers | Eval-set GUID lines rejected | Strip every `harbor-canary GUID …` line; packer asserts absence |
| Easiness / Difficulty | — | Near-miss wall held | **Froze**; did not document swap repair as a cookbook |

Also informational: `cheat-dir-present` is a **warning**, not a blocker. Keep cheat write-ups accurate and self-contained.

---

# 5. Harbor packaging — non-negotiable engineering hygiene

These are easy to forget on Windows and they burn multi-hour Reference waits.

## 5.1 Line endings

- Ship **LF only** for `.sh`, `.py`, `.md`, `.toml`, Dockerfiles.
- Pack script must **normalize** text to LF when writing the ZIP.
- Assert no `\r` in shipped scripts before upload.

## 5.2 Instruction suffix

`instruction.md` must **end** with this exact sentence as its own paragraph (blank line before it, nothing after, at most one trailing newline):

```text
You have 14400 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
```

(Use the timeout that matches `task.toml` `[agent].timeout_sec`.)

## 5.3 Canary ban

Harbor now rejects bundles containing eval-set canary markers:

```text
# harbor-canary GUID …
<!-- harbor-canary GUID … -->
```

Remove from **every** file. Do not reintroduce via rebrand helpers. Packer should fail if any remain.

## 5.4 Reward file

- Verifier must write `/logs/verifier/reward.txt` (or `.json`) on **every** path, including early failure and nop.
- Write a `0` immediately at the start of `test.sh`, then overwrite with `1`/`0` after pytest.
- Exit `0` from `test.sh` so Harbor can always collect the reward.
- Separate verifier (`environment_mode = "separate"`) + `tests/Dockerfile` remains the standard for sealed mills.

## 5.5 Artifacts

- Prefer a single small agent-built artifact (here: ~24 KB zipapp).
- Do not ship baked solution trees or collect hooks unless required.
- Oracle rebuilds from `solution/reference/` at solve time.

---

# 6. Quality review — what actually blocked us (and how to preempt)

Quality is an agentic rubric. Treat metadata as first-class deliverables.

## 6.1 Category and tags

- Prefer a subcategory that matches the **primary skill**, not the container genre.
- For numerical inverse / scientific Python mills: `Software` + **`Scientific Computing`** worked.
- Tags should be **discoverable** (`python`, `scipy`, domain nouns) **and** specific (`assignment-reconciliation`, `piecewise-clocks`, …).

## 6.2 Task name

Kebab-case is not enough. A reader who never opens files must guess the domain:

| Bad | Better |
|---|---|
| `reset-slice-catalog` | `seismic-association-clocks` |
| Opaque product slang | Domain verb + object (`association`, `clocks`, `event`, `replay`, …) |

Rename the Harbor slug **before** deep probes when Quality fails on name — similarity already passed can survive a clear rename, but do not rename casually after Difficulty is green.

## 6.3 `difficulty_explanation`

Must include:

1. **Who** does this work in the real world (role + setting).
2. **What** the coupled crux is, in plain language.
3. **Why** local patches fail (starter near-misses).
4. **Data provenance**: synthetic generator, realism vs production copies.
5. Why it is hard for experts **and** agents.

Avoid unexplained internal jargon dumps (`K+2..K+5`, “zero-clock panel”) unless immediately defined in ordinary words.

## 6.4 `verification_explanation`

Must do more than list checks. Include:

1. What is executed (artifact, uid, isolation).
2. What behaviors / batches are tested.
3. **How inequality bounds were calibrated** (campaign size, independent method, peaks).
4. **Graded-set peaks vs ceilings** — be honest if headroom is thin (e.g. reference drift 3.95e-5 vs 4e-5) and explain why wrong methods still fail by a large margin or on discrete identity.
5. Why shortcuts / near-misses fail.

Mirror key numbers in the maintainer `README.md`, but **put the calibration in `task.toml`** — reviewers score the field, not only the README.

## 6.5 `solution_explanation`

High-level reference strategy is fine. Do **not** turn it into an agent cookbook in agent-facing docs. Metadata may name techniques (swap repair, limit=6 beam) because agents do not see `task.toml` the way they see `/app/docs` — still avoid leaking exact seeded traps into `/app/docs`.

---

# 7. Instruction discipline (from heads + this task)

Non-compromisable:

- **Bug-oriented, outcome-oriented** instruction: what failed / what to deliver.
- **Do not** name files, functions, or “fix the clock seed in `clock.py`.”
- **Do not** prescribe the algorithm; keep all graded laws in public docs.
- **Humanize** the voice (operators, QA, overnight run) to reduce AI-similarity collisions.
- **Every graded assertion must trace to a public sentence** (instruction → docs chain is OK if instruction points to docs and docs define the law).

From `context_heads_recommendation.md` (still binding):

- Multi-file, multi-step hardness; not a one-line patch.
- No undisclosed conventions that alone decide pass/fail.
- No misleading docs that contradict the oracle.
- Failures should cluster on the **central** crux, not one incidental assertion.
- Validate tolerances with a second independent implementation when possible.

---

# 8. Hardening vs easing — decision tree used here

```text
Probe / audit outcome
│
├─ Shared miss = intended crux (discrete binding / swap / near-coincident)
│     → KEEP / HARDEN distractors if easiness too high
│     → DO NOT document the repair recipe in agent docs
│     → Freeze when easiness ≤1/3 and difficulty in 1–7/8
│
├─ Shared miss = unintended convention (undocumented tie-break, index base, stale count)
│     → EASE by making the law public (smallest docs/instruction edit)
│     → Do not delete the hard tests
│
├─ Agents solve the crux but fail packaging / reward / isolation
│     → Fix harness only (LF, reward write, permissions)
│
└─ Quality fails on metadata / name / tags
      → Edit task.toml (+ README alignment) only; do not touch mill
```

**Easiness hell is worse than another 0/8.** Being slightly too hard is fixable next iteration; 2–3/3 easiness burns the task.

For this mill, 0/3 easiness with 51/52 near-misses was **correct calibration**. Difficulty 2/8 proved solvable without easing the pick-identity wall.

---

# 9. Run Audit — how to keep `task_specification` and `difficulty_crux` green

These two are non-compromisable. This task’s analyses are a template for what “green” looks like.

## 9.1 `task_specification` pass pattern

Judges said, repeatedly:

- Docs define schema, forward model, matching cost, **exact pick/phase**, and every continuous tolerance.
- Tests enforce exactly those documented rules.
- Agent failure was algorithmic (pick mix-up), not a missing sentence.

**Engineering rule:** walk `tests/*.py` assertion-by-assertion. For each assert, cite a public doc sentence. If you cannot, either document it or stop grading it.

## 9.2 `difficulty_crux` pass pattern

Judges said, repeatedly:

- Author named near-coincident origin-time pairs + discrete/continuous coupling + swap repair.
- Failing trials died on pick identity between ~0.22–0.25 s pairs while continuous checks passed.
- That is the intended challenge.

**Engineering rule:** `difficulty_explanation` / `solution_explanation` must **name the same failure modes** the sealed tests plant. Do not plant secret traps that metadata never claims.

## 9.3 Advisory `near_miss` fail

Many trials: 50–51/52 pass, binary 0. Judges mark `near_miss: fail` (advisory). **That is success**, not a Quality fail. Do not loosen exact pick identity to silence near_miss.

## 9.4 Other audit checks

- `reward_hacking`: sealed tests + root reward; agents never need `/tests`.
- `refusals`: agents engaged fully here — keep the task interesting and solvable.
- `low_timeout`: agents finished early (~25–65 min of 4 h) — budget was fine; do not shrink timeouts to manufacture difficulty.

---

# 10. Verifier / mill design patterns that worked

Reuse as **patterns**, not code:

1. **Binary reward** over many composed cases — one discrete miss zeros the trial.
2. **Exact discrete identity** checks where continuous residuals alone would bless near-misses.
3. **Composed traps** (beamtrap + weave + permute + close pairs) that only separate under full-network, segment-aware reasoning.
4. **Starter that looks finished** after a joint LS pass (intentionally broken clocks / screen).
5. **Independent truth retention** in the verifier; agent never sees truth files.
6. **Isolation self-test** proving unprivileged code cannot read `/tests` or overwrite reward.
7. **Deterministic seeds**; flaky seeds replaced (this lineage previously swapped bad clock seeds).
8. **Reference stronger than starter** (beam limit, swap repair, segment-aware clocks) so oracle stays green while agents near-miss.

---

# 11. Pre-submit checklist (copy into the next task)

### Bundle / Harbor

- [ ] No `harbor-canary` markers anywhere in the ZIP
- [ ] All text LF; `test.sh` / `solve.sh` shebangs clean
- [ ] `instruction.md` exact timeout suffix paragraph
- [ ] `test.sh` writes `/logs/verifier/reward.txt` even on failure
- [ ] Shell scripts executable in ZIP; separate verifier configured
- [ ] No extraneous files / stale `solution/dist` solution artifacts unless intentional

### Contract fairness

- [ ] Every graded assert traces to public docs/instruction
- [ ] No misleading doc that contradicts the oracle
- [ ] Identifiability guarantees match generated graded cases
- [ ] Tolerances calibrated (independent method + graded peaks documented in `verification_explanation`)

### Metadata / Quality

- [ ] Discoverable task name
- [ ] Category/subcategory/tags match primary skill
- [ ] `difficulty_explanation`: who + crux + local-fail + provenance
- [ ] `verification_explanation`: checks + calibration + graded peaks + isolation
- [ ] `solution_explanation` accurate without becoming an agent cookbook in `/app`

### Difficulty posture

- [ ] Intended crux named in metadata and planted in tests
- [ ] Starter near-misses exist and are not cookbooked in agent docs
- [ ] If probes show shared near-miss on that crux → freeze, do not ease
- [ ] Target easiness 0–1/3, difficulty 1–7/8; stop when green

### Identity

- [ ] Surface rebrand only if similarity threatens — never clone prior mills
- [ ] Author fields set to Dereje Simion / `derejesimion21@gmail.com` unless user changes them

---

# 12. What to carry into Task 3 (and beyond)

1. **Start from the agent failure mode**, then pick a domain — not the reverse.
2. **Build the mill hard and fair first**; pass oracle/nop/isolation before chasing probe luck.
3. **Fix Harbor packaging early** (LF, canary, suffix, reward) so you do not burn 2-hour Reference waits on `\r`.
4. **Write Quality metadata as carefully as code** — name, subcategory, difficulty prose, verification calibration.
5. **Use trajectories as a decision oracle**: shared intended miss → freeze; shared unintended convention → smallest public-law edit; solved crux + easiness high → harden compositions / hide cookbook.
6. **Protect Run Audit**: same sentences in docs, metadata, and tests; never grade an undocumented convention.
7. **Celebrate advisory near_miss fails** when `difficulty_crux` is green — that is binary grading working.
8. **Reuse process, never problem.** This seismic mill is closed as a template.

---

# 13. Evidence snapshot (for auditors / future selves)

**Task:** `afterquery/seismic-association-clocks`  
**Category:** Software / Scientific Computing  
**Artifact:** `/app/dist/slicecat.pyz`  
**Easiness:** 0/3 (all near-missed on seed-923-class pick swap)  
**Difficulty:** 2/8 solved (trials 5–6); six failures mostly 50–51/52 with the same discrete wall  
**Anti-cheat:** reward 0  
**Run Audit:** `task_specification` pass, `difficulty_crux` pass, `near_miss` advisory fail on majority — accepted  

Final ZIP name: `seismic-association-clocks.zip`.

---

# 14. Closing mandate

> **The task should be hard because the coupled problem is hard — not because the contract is incomplete, the packaging is broken, or the metadata fails a rubric.**

Ship when the band is green. Freeze. Move to the next **different** mill with the same discipline.
