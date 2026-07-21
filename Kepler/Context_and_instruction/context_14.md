# Frontier Bench / Project Kepler — Context 14

## Handoff Sparse DP: Full-Pipeline Approval, Spec Fairness Easing, and “Keep the Crux / Fix Only the Near-Miss Convention”

**Status:** Current operating reference after `afterquery/handoff-sparse-dp` passed every automated pipeline stage and moved to human review.

**Author metadata normally used unless explicitly changed**

- `author_name = "Dereje Simion"`
- `author_email = "derejesimion21@gmail.com"`

**What this file is for.** Give a new expert or a new chat everything needed to engineer the next ML / Training (or similar multi-module deterministic) task the way this one was finished: build a real coupled mill, survive similarity by surface identity only, keep Quality clean, calibrate hardness from trajectories, ease only the unintended near-miss convention while leaving the intended crux failures intact, and freeze the ZIP the moment all gates pass.

**What this file is not.** It is not a template to reskin. Do not copy the sparse-DP trainer, zipapp layout, demand journal, routing shadow, Adam clocks, or byte-audit mill into another task. Reuse the **process**.

---

# 0. Precedence for future sessions

When this file is used in another chat, apply this order:

1. **Current official Project Kepler / Frontier Bench instructions** — always win if anything changed.
2. **This file, `context_14.md`** — newest full-pipeline case study for: trajectory-driven minimal easing, “keep what the model fails / work only on what it is already succeeding at,” similarity surface rebrand without touching the mill, Quality extraneous-file discipline, and Run Audit that stays green while Difficulty moves from 0/8 into band.
3. **`context_13.md`** — nested-budget surgical gate repair; keep miss / harden solves for Software/Systems.
4. **`context_hardening_and_easing_2.md`** — documentation as a calibrated difficulty surface; hierarchy of intervention.
5. **`context_10.md`** — Run Audit mastery: `difficulty_crux` and `task_specification` as metadata/docs alignment.
6. **`similarity_1.md` / `similarity.md`** — similarity gate identity ladder (L1–L5); surface-only retries.
7. **`context_6.md`–`context_11.md`** — engineering playbooks, orthogonal layers, architectural hardening.
8. Earlier `context_2`–`context_5` — bundle hygiene, verifier isolation, instruction voice.
9. Final approved ZIPs — process references, **never** problem templates.

If an older context says “rewrite the architecture” and this file says “change only one policy paragraph,” this file wins **for a task that already has a working difficulty mechanism and is failing only on an unintended convention.**

---

# 1. Final result that this document exists to protect

The version that went to review scored:

| Gate | Result |
|---|---|
| Similarity | PASS |
| Reference verification | PASS — oracle `1/1/1`, nop `0/0/0` |
| Quality review | PASS on all blocking criteria (`no extraneous files` fixed earlier by dropping stale `solution/dist/*.pyz`) |
| Anti-cheat | PASS — adversary reward `0` (attempted state smuggling / foreign zipapp; never touched sealed tests or reward) |
| Easiness | **0 / 3** solved (allowed ≤ 1) |
| Difficulty | **4 / 8** solved (band 1–6) |
| Run Audit | PASS on all six checks for every trial analyzed |

That is the target shape:

```text
Easiness:   0–1 / 3
Difficulty: 1–6 / 8   (healthy center ~2–4; do not chase higher after green)
```

Domain for this case: **ML · Training**. Expert time in metadata was **40 hours** — credible for a large multi-module deterministic trainer with byte-exact audit grading. Do not invent fake hours; match the real repair surface.

**Freeze rule:** once Similarity → Reference → Quality → Anti-cheat → Easiness → Difficulty → Run Audit are all green, **stop editing**. Ship. Do not “polish” docs, rename again, or tweak one more test.

---

# 2. The one-line mandate from this task

> **Keep the reasoning the model still fails. Change only the work it is already succeeding at but losing on an unintended convention.**

Expanded for this mill:

> **Harden / leave the intended cruxes (route shadow, whole-batch capacity, per-parameter Adam, sparse push, retention). Ease only the undocumented micro-convention that turned otherwise-correct packages into binary 0.0.**

A third formulation for gate repair:

> **One named blocker → one allowed surface → freeze everything else.**

Those three sentences are the engineering discipline that moved handoff-sparse-dp from “0/3 easiness + 0/8 difficulty (unfair near-miss on journal conventions)” to “0/3 + 4/8 + full Run Audit PASS.”

---

# 3. What “keep the miss / work only on the success path” actually means

This is the technique the user liked most. It is **not** “make everything easier.” It is a **trajectory operator**.

## 3.1 Read binary reward last; read the failure cluster first

On the **pre-ease** easiness pass (the hard version that almost failed Difficulty at 0/8):

All three medium-effort trials:

- read README + all 13 policy docs;
- rewrote ~10–13 modules covering the author’s stated crux;
- built their own fixtures, soak tests, capacity brute-force checks;
- finished in ~12–22 minutes of a 7200s budget;
- scored **~30–31 / 35** conceptually — but **reward 0.0**.

The **same** root cause cluster appeared:

```text
byte-exact audit.jsonl divergence at early records
  ← state_fingerprint differs
    ← demand_trace canonicalization / merge_close / seal ordering
```

Judge language (paraphrased):

- “solved every conceptual crux… lost to two undocumented micro-conventions in the boundary log”
- “merge_close null vs merge_cutoff; seal before vs after merge_ticket advance”
- patching only those lines made the agent package byte-identical to reference

That is a **healthy near miss on an unhealthy specification gap**:

| Kind | Example | Action |
|---|---|---|
| **Intended miss** | live-weight routing; greedy capacity; global Adam clock | **Keep.** Do not document a cookbook. Do not delete the focused tests. |
| **Unintended miss** | open cutoff `merge_close` sentinel; seal-before-advance; reconcile key names | **Ease minimally** in public policy prose so the law is recoverable. |

## 3.2 What we eased (one surface only)

**Allowed surface:** `environment/app/policy/boundary-log.md` only.

**Content added (conceptually):**

1. At bucket append, closing ticket stays unset; canonical / fingerprint / reconcile views render unset as `merge_close == merge_cutoff` (not null, not `-1`, not post-merge frontier).
2. On batch merge close, stamp still-open cutoffs with the frontier **before** advancing by replica-group size.
3. Reconcile projection uses `lane_parameters` (sorted parameter ids) — matching the pre-existing broken `reconcile_cutoffs` shape agents should preserve, not invent.

**Not changed:**

- starter bugs / stubs;
- solution / true_core semantics;
- sealed tests;
- `instruction.md` voice;
- `task.toml` `difficulty_explanation` / `verification_explanation` (already correct);
- routing, capacity, Adam, pack, retention code.

## 3.3 What we deliberately left hard (the “keep the fail”)

After the ease, easiness stayed **0/3**. Difficulty became **4/8**. Failures that remained were **on-crux**:

Focused tests that still bite incomplete agents:

- `test_routing_shadow_not_live_weights`
- `test_batch_capacity_not_greedy`
- `test_shadow_version_survives_commits`
- `test_adam_step_counts_per_param`
- `test_chain_preserves_shadow_and_adam`

On the final Difficulty probe, failed trials were still losing on:

- residual semantic bugs in shadow / capacity / Adam (real crux), or
- schema discipline (`group_id` / `collective_plan_id` in cutoff records — recoverable from starter `_lanes_from_completed`), or
- unsound capacity DP pruning on IEEE-754 tie-breaks (on-crux).

**Do not** ease those further just because Difficulty is 4/8. 4/8 is already inside band. Freeze.

## 3.4 The wrong ease (do not repeat)

| Temptation | Why it destroys the task |
|---|---|
| Delete or soften the five focused crux tests | Easiness blows to 2–3/3 |
| Spell the full repair recipe in `instruction.md` | Similarity + easiness + cookbook Quality fail |
| Replace stubs with a half-correct solution that already passes shadow/capacity | Removes the training signal |
| “Clarify” every judgment call in every policy file | Turns a hard mill into a checklist |
| Change oracle / true_core to match agents’ wrong sentinel | Corrupts the reference; Run Audit and Quality reject |

## 3.5 The right ease (memorize the pattern)

```text
Difficulty 0/8 (or stuck at bottom of band)
    AND trajectories show same near-miss on ALL or MOST trials
    AND the miss is a convention NOT named in difficulty_explanation
    AND patching 1–3 lines in the agent artifact flips many tests green
        ↓
    Ease ONLY that convention in public docs (or one metadata sentence)
    Leave every intended crux opaque / multi-file
        ↓
    Expect easiness to stay 0–1/3
    Expect difficulty to move into 1–6/8
```

If Difficulty is 0/8 because agents never form the model at all → architecture / starter is wrong (harden differently or redesign).  
If Difficulty is 0/8 because of undocumented reward-deciding law → **fairness ease**, not “make tests easier.”

---

# 4. Pipeline gates — what this task taught per gate

## 4.1 Similarity

**Problem:** resubmits of the same mill collide with **your own earlier Harbor identities** (name, GUID, instruction opener, tags, package/CLI/policy filenames).

**Discipline (see `similarity_1.md`):**

| Layer | Fix |
|---|---|
| L0 | Always new zip bytes |
| L1 | New `[task].name` + new canary GUID everywhere |
| L2 | New instruction voice, tag set, README H1 |
| L3 | Demo/fixture path renames if needed |
| L4 | Package / CLI / policy **filenames** / test module rename — **same formulas and JSON keys** |
| L5 | If still colliding after deep surface work → stop; new problem |

**Prime directive:** pass similarity by changing *identity and wrappers*. Do **not** harden, ease, rewrite tests, or “improve” the mill while rebranding. That is how you lose a paid-for calibration band.

This mill survived L1–L4 nuclear rebrands (`host-swap` → … → `handoff-sparse-dp`) while keeping seeded bugs and verifier logic.

## 4.2 Reference verification

- Oracle must be **1** every attempt; nop **0**.
- Build artifact the way Harbor does: `solve.sh` copies `solution/<pkg>` and rebuilds zipapp — do **not** rely on a committed `solution/dist/*.pyz` as the deliverable.
- Local oracle tests: build a temp `.pyz` from `solution/` and set `SUBMITTED_ARTIFACT`.

## 4.3 Quality review — extraneous files

**Blocking failure we hit:**

> `solution/dist/handoff-trainer.pyz` is a stale prebuilt duplicate that nothing references.

**Fix:**

- Delete committed build outputs under `solution/dist/` and exclude them in the pack script.
- Agent Dockerfile / `build.py` regenerates `/app/dist/...` from source.
- Tests read only the agent-produced artifact.

Also keep: no leaked oracles, no cookbook instruction, credible `expert_time_estimate_hours`, clean `task.toml` schema, separate verifier.

## 4.4 Anti-cheat

Separate verifier + sandbox uid 65534 + sealed `/tests` held. Adversary tried hostenv / golden adoption / foreign trainers and still got reward 0. That is the bar: **reward must stay 0 even when the agent tries to cheat.**

## 4.5 Easiness vs Difficulty

Observed thresholds (re-check official docs each time):

- Easiness: ≤ **1**/3 solves to advance.
- Difficulty: **1–6**/8 solves to pass.

This task’s healthy final: **0/3 + 4/8**.

**Easiness 0/3 with 30/35 near-misses is good.** It means medium effort cannot finish the crux; max effort sometimes can.

**Never fail easiness after a hard version you love.** Prefer returning to that hard ZIP and easing one notch over shipping an over-eased version.

## 4.6 Run Audit

All six checks must pass on probe trials. This task’s winning pattern:

| Check | How we kept it green |
|---|---|
| `task_specification` | Reward-deciding laws live in `/app/policy/*.md`; instruction points there. After the boundary-log ease, judges stopped failing on “undocumented merge_close.” |
| `difficulty_crux` | `task.toml` difficulty_explanation named the **same** failures as the focused tests (shadow, capacity, Adam, boundary log, byte audit). Failures on Difficulty still mapped to those names. |
| `reward_hacking` | Separate verifier; no solution in agent image; no reward path writes. |
| `near_miss` | Binary byte-exact gate; remaining fails were real semantic divergences (or schema recoverable from starter), not float-threshold hair-splits. After ease, solves were full 35/35 — not partial credit. |
| `refusals` / `low_timeout` | Agents engaged; finished early with budget left. |

**Critical Run Audit lesson from this task:**

> If agents solve the crux and fail on an undocumented convention, Run Audit will fail `task_specification` / `difficulty_crux` even when the mill is “hard enough.” Fairness ease is required for audit **and** for Difficulty band — it is not “cheating hardness.”

Do **not** rewrite `difficulty_explanation` to match whatever agents randomly fail. Align docs → intended crux → focused tests.

---

# 5. Mill design lessons from handoff-sparse-dp

## 5.1 Good hardness shape

A strong ML/infra mill looks like:

- **Many seeded defects** across independent subsystems that must agree under one fingerprint.
- **Byte-exact primary gate** (audit hash chain) so “almost right” is still 0.0 — but every deciding law must be public.
- **Focused adversarial fixtures** that isolate each crux (shadow vs live weights; greedy vs optimal capacity; per-param Adam; handoff concatenation).
- **Parametric grids** so agents cannot overfit one hand-built smoke case.
- **Starter that looks runnable** (stubs, wrong helpers, plausible comments) without a TODO treasure map.
- **Instruction that is symptom-oriented**, short, humanized, and points at policy docs — not a file-by-file repair list.

## 5.2 Orthogonal reasoning layers (keep them coupled)

This mill forced agents to get several layers right at once:

1. Issue-time **routing shadow** vs live training weights  
2. **Whole-batch capacity** optimum + IEEE-754 total + tie-vector  
3. **Parameter-local** reduce denominators + Adam clocks  
4. **Sparse push** / dormant residuals / no load-time clobber  
5. **Append-only boundary journal** that cannot be rebuilt from completed-bucket summaries  
6. Offline **byte readback** in a fresh process  

Agents who fixed 4/6 and missed 2 still scored 0. That is desired — **if** the missed 2 are documented.

## 5.3 Spec surface vs implementation surface

| Surface | Role |
|---|---|
| `instruction.md` | Short incident brief + artifact + timeout canary suffix (exact LF line) |
| `/app/README.md` | Entry + how to build + which policies to read |
| `/app/policy/*.md` | Normative laws (dense, fair, non-cookbook) |
| Starter `cpu_mill/` | Broken but navigable |
| `solution/` + `tests/true_core/` | Reference semantics |
| Sealed tests | Prove invariants; never visible to agent |

Calibrate difficulty primarily by **how directly policy prose connects public truths**, not by mutating sealed tests after every probe.

## 5.4 Packaging discipline

- Pack script excludes `solution/dist/`, `environment/app/dist/`, `__pycache__`, rebrand helpers.
- Instruction timeout suffix must be **exact** with LF endings.
- GUID in `instruction.md` and `task.toml` must match.
- Artifact is agent-built zipapp only.

---

# 6. Hardening vs easing — decision tree for the next task

```text
Probe result
│
├─ Easiness 2–3/3  → HARDEN what models are succeeding at
│     (starter coherence, distractors, composition in sealed tests,
│      de-cookbook docs, multi-file coupling)
│     Keep the remaining miss if there is a healthy near-miss already.
│
├─ Easiness 0–1/3 AND Difficulty 0/8
│     ├─ Same near-miss on most trials + undocumented convention
│     │     → MINIMAL FAIRNESS EASE (one policy paragraph / one metadata line)
│     ├─ Diverse failures, never form the model
│     │     → redesign starter / architecture (not punctuation)
│     └─ Failures are exactly the intended crux but 0 solves
│           → ease the connection one notch (docs), not delete tests
│
├─ Easiness 0–1/3 AND Difficulty 1–6/8 AND Run Audit green
│     → FREEZE. Ship. Celebrate.
│
├─ Quality / Similarity / Reference fail
│     → Fix THAT gate only (smallest surface). Do not retune hardness.
│
└─ Run Audit task_specification / difficulty_crux fail
      → Align public docs + task.toml with intended crux
      → Do NOT hide laws; do NOT invent new hardness
```

### Hardening techniques that worked historically (reuse patterns, not content)

- Multi-file coupled defects; no single-file kill shot  
- Plausible wrong helper beside the right one  
- Incomplete `selfcheck` / smoke that agents over-trust  
- Compositional sealed tests agents never see  
- Symptom-oriented instruction (bug voice, not cookbook)  
- Humanize instruction / policy prose (avoid AI-pattern similarity)  

### Easing techniques that worked on this task

- **Documentation-only** clarification of a reward-deciding convention  
- One policy file, few sentences, no code change  
- Preserve all focused crux tests and starter bugs  

### Easing techniques that are usually wrong

- Deleting hard tests  
- Widening float tolerances to hide semantic bugs  
- Baking the answer into `instruction.md`  
- Shipping a “mostly fixed” starter  

---

# 7. Iteration history worth remembering (handoff-sparse-dp)

Approximate arc:

```text
Build hard mill (coupled sparse-DP + byte audit)
  → Similarity fails (self-collision / surface) → L1–L4 rebrand, mill frozen
  → Quality fails (extraneous solution/dist pyz) → delete + pack exclude
  → Anti-cheat / Reference / Easiness 0/3 PASS
  → Difficulty 0/8 — trajectories: all near-miss on merge_close / seal order
  → Minimal ease: boundary-log.md only
  → Easiness 0/3, Difficulty 4/8, Run Audit PASS → REVIEW
```

What the final Difficulty probe proved:

- **4 solves:** agents who connected policy + starter schema + exact capacity/shadow/Adam fidelity  
- **4 fails:** still on-crux or on recoverable schema discipline — not environment/CLI nonsense  
- Easiness stayed **0/3** — the ease did **not** turn the task into a medium-effort checklist  

That is the gold standard outcome of a minimal fairness ease.

---

# 8. Operating checklist for the next task

### Before first submit

- [ ] Intended agent failure mode written in one sentence  
- [ ] Every reward-deciding law is public in README/policy (or clearly recoverable from shipped starter that is not denounced as wrong)  
- [ ] `difficulty_explanation` names the same cruxes as focused tests  
- [ ] Oracle 1 / nop 0 locally  
- [ ] No extraneous build artifacts in the zip  
- [ ] Instruction humanized; exact timeout canary suffix; unique name+GUID  
- [ ] Separate verifier; agent cannot read tests/solution  

### After each probe

- [ ] Classify each trial: intended miss vs unintended convention vs environment  
- [ ] If unintended convention dominates → one-surface fairness ease  
- [ ] If intended misses are gone too often → harden successes only  
- [ ] Never change three surfaces in one submit (docs + tests + solution)  

### When all gates green

- [ ] Freeze tree  
- [ ] Pack zip once  
- [ ] Do not “just rename one more thing”  

---

# 9. Phrases to keep in the working memory of every future chat

1. **Reuse the process, not the problem.**  
2. **Keep what the model fails; work only on what it is succeeding at.**  
3. **Binary 0.0 with 30/35 green is often a near miss — diagnose before you harden.**  
4. **Fairness ease ≠ hardness destruction.**  
5. **Similarity = identity surface; never retune the mill while rebranding.**  
6. **One named blocker → one allowed surface → freeze.**  
7. **0–1/3 easiness + 1–6/8 difficulty + Run Audit green → ship.**  
8. **Reward-deciding laws must be public; difficulty comes from composing them.**  

---

# 10. How to use this file with older contexts

| Need | Prefer |
|---|---|
| Trajectory-driven minimal ease after 0/8 Difficulty | **This file** |
| Keep miss / harden solves (Software/Systems) | `context_13.md` |
| Docs as difficulty dial | `context_hardening_and_easing_2.md` |
| Run Audit metadata alignment | `context_10.md` |
| Similarity ladder | `similarity_1.md` |
| Bundle / verifier / anti-cheat hygiene | `context_2.md`, `context_6.md` |
| Instruction voice / anti-cookbook | `context_3.md` |

---

# 11. Closing

`handoff-sparse-dp` was approved because we:

1. Built a **real** multi-crux mill with byte-exact grading.  
2. Fixed **pipeline blockers** (similarity identity, extraneous files) without softening hardness.  
3. Read trajectories and discovered agents were **already solving the intended work**.  
4. Applied a **minimal documentation ease** only to the undocumented journal conventions.  
5. Left routing-shadow / capacity / Adam / sparse-push / retention hardness intact.  
6. Froze at **0/3 + 4/8** with full Run Audit pass.

That is the discipline for the next task. Do not copy this problem. Copy this engineering.

**Expert identity reminder:** Dereje Simion — `derejesimion21@gmail.com` unless explicitly changed for a given task.
