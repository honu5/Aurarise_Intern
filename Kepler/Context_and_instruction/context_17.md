# Frontier Bench / Project Kepler — Context 17

## Pinframe GNSS PPP Replay: Full-Pipeline Approval, Five Hardening Principles, and Scientific-Computing Near-Miss Discipline

**Status:** Current operating reference after `afterquery/gnss-ppp-replay` (pinframe dual-frequency PPP reconstruct / multi-stamp replay) passed every automated pipeline stage and moved to review.

**Final calibrated band (the result this document exists to protect):**

| Gate | Result |
|---|---|
| Similarity | PASS |
| Reference verification | PASS — oracle `1/1/1`, nop `0/0/0` |
| Quality review | PASS on all blocking criteria |
| Anti-cheat | PASS — adversary reward `0` |
| Easiness | **1 / 3** solved (allowed ≤ 1) |
| Difficulty | **6 / 8** solved (pass band 1–7) |
| Run Audit | PASS — `task_specification` and `difficulty_crux` green on analyzed trials |

**Author metadata normally used unless explicitly changed**

- `author_name = "Dereje Simion"`
- `author_email = "derejesimion21@gmail.com"`

**What this file is for.** Give a new expert or a new chat everything needed to engineer the next Scientific Computing / Software task the way this one was finished: real multi-plane product contracts, trajectory-driven hardening (not cosmetic doc edits), solution-shaped distractors, composed sealed tests, quality-safe instruction voice, and freeze discipline once the band hits.

**What this file is not.** It is not a template to reskin. Do not copy pinframe, Sagnac signs, ephemeris JSONL, or `public_case` into another task. Reuse the **process** and the **five principles**.

---

# 0. Precedence for future sessions

When this file is used in another chat, apply this order:

1. **Current official Project Kepler / Frontier Bench instructions** — always win if anything changed.
2. **This file, `context_17.md`** — newest full-pipeline case for Scientific Computing / multi-product as-of reconstructs; five hardening principles; desk-vs-policy near-miss without smoking guns; easiness **1/3** + difficulty **6/8**.
3. **`context_15.md`** — shared near-miss discipline; “never ease the common trap”; freeze rule; Systems multi-plane mills.
4. **`context_14.md` / `context_13.md`** — keep intended crux; ease only unintended convention; surgical gate repair.
5. **`context_hardening_and_easing_2.md`** — documentation as calibrated difficulty surface; good vs bad vagueness.
6. **`context_of_hardening.md`** — make the clean model incomplete; tempting near-miss recipe.
7. **`context_10.md`** — Run Audit mastery (`task_specification`, `difficulty_crux`).
8. **`context_heads_recommendation.md` / `General.md` / `Context_General.md`** — instruction voice, multi-file hardness, rejection reasons.
9. Earlier `context_2`–`context_12` / `context_16.md` — bundle hygiene, verifier isolation, architectural hardening.
10. Final approved ZIPs — process references, **never** problem templates.

If an older context says “add a docs bridge for every near-miss” and this file (or `context_15`) says “do not ease a trap shared by easiness near-misses,” **do not ease that trap.**

---

# 1. Target shape (board / difficulty-benchmarker role)

```text
Easiness:   0–1 / 3     (prefer 0/3 when the mill is board-strong; 1/3 is still advance)
Difficulty: 1–7 / 8     (this task landed 6/8 — inside band; sweet spot often 1–3/8)
Run Audit:  task_specification + difficulty_crux must stay green
Quality:    difficult + instruction concision + verification explanation must stay honest
```

**Difficulty-benchmarker mandate (platform ceiling):**

- Your tasks set the relative difficulty bar.
- Harder than your benchmark → rejected as “too difficult.”
- Easier → passes relative to your bar.
- Goal is **legitimate** hardness from real reasoning, not unfair hidden rules.

**Freeze rule:** once all gates are green, **stop editing**. Do not “just clarify one sentence.” That sentence is how tasks fall back into easiness hell (`context_15`).

---

# 2. What this task actually was (process anatomy, not a template)

## 2.1 Domain mechanism

Offline dual-frequency carrier-phase PPP reconstruct + multi-stamp knowledge-time replay:

```text
observations (known_at, epoch, carrier/code)
!= clocks (known_at, at, dt_s)
!= ephemerides (known_at, epoch, sat_ecef)     ← separate product plane
!= geometry (one-shot Earth rotation / light time)
!= arcs / floats / IF mixes
!= per-stamp reconstruct
!= multi-stamp replay digests
```

Local “desk” habits that keep a nondispersive public smoke pin quiet are individually reasonable and still fail sealed synthetic folders.

## 2.2 Public contract vs starter traps

- **Laws are public** under `/app/policy/` (CARRIER, FRAME, KNOWLEDGE, PRODUCTS, NUMBERS, REPLAY).
- **Starter implements a coherent day-shift path** matching `/app/desk/` (row-carried ECEF, mean dual-freq, sample-time clock gate, full-cycle slips, newest-sample floats, converged Sagnac, string stamps, sliced replay).
- **`desk/SEALED_BRIDGE.md`** (final harden) restates desk habits in sealed vocabulary — merging desk + “a bit of policy” fails sealed grades.
- **Instruction** is outcome-focused and humanized: recover planted ECEF + jumps; follow product contract; quiet public sample is not enough. No module cookbook.
- **Verifier** is sealed pytest, binary reward, separate environment, synthetic forward-model folders, 1e-6 m position floor with calibrated freshness margins.

## 2.3 Intended healthy near-miss (what failures actually looked like)

On easiness and difficulty failures, agents often:

1. Rewrote almost the entire sealed contract correctly (IF, eph bind, half-cycle, known_at-only, replay independence, fractional stamps).
2. Then **empirically fitted Earth-rotation sign** against `public_case` / `desk_quiet` residuals.
3. Flipped to the desk sense (`−ω_e·τ`) because it made the public pin quiet (~3.7 m vs ~64 m).
4. Validated only against a self-built synthetic folder generated with that same wrong sense.
5. Failed every sealed position test by ~57 m — **categorical convention miss**, not a threshold near-miss.

Restoring the single policy sign often made their code pass essentially all sealed tests. That is a **healthy near-miss**: documented, on-crux, binary reward 0. **Do not ease it away.**

One easiness trial and most difficulty trials kept the policy sense and rejected the quiet-pin lure.

---

# 3. The journey: what failed before the win (trajectory truth)

## 3.1 Superficial “hardening” that did not move difficulty

Repeated easiness **3/3** while agents:

- `find` + `cat` all policy/desk markdown;
- rewrite the whole package in one heredoc from memo bullets;
- accept quiet failure “by design” when the instruction / BOUNDARY / quiet comments made that obvious.

Cosmetic changes (reword difficulty_explanation, soften jargon, delete BOUNDARY wording partially) did **not** stop the mechanical rewrite.

## 3.2 What finally moved the band (author’s minimal real harden)

After architectural pieces were in (ephemeris plane, composed tests, desk quiet residual pressure), the **winning polish** was:

1. **Near-miss distractor** — `desk/SEALED_BRIDGE.md` restates desk habits in sealed vocabulary (prefer row `sat_ecef`, dual clock gates, full-cycle slips, converged Sagnac, sliced replay). Merging desk + “a bit of policy” fails sealed grades.
2. **Removed smoking guns** — instruction no longer says “desk ≠ memos”; `desk_quiet.py` no longer hints that policy rotation breaks quiet; README no longer maps “policy = sealed / desk = smoke.”
3. **Policy memos restructured** — less checklist prose; constants/thresholds split; products/ephemeris binding kept normative but not as a one-liner patch list.
4. **Harder composition test** — poisoned obs ECEF + late eph revision + half-cycle slip + two-stamp replay in one sealed case.
5. **Humanized instruction** — short, outcome-focused, less AI template.

That combination produced **easiness 1/3** and **difficulty 6/8** with Run Audit green.

## 3.3 Lesson hierarchy

```text
Architectural incomplete model (extra product plane, composed histories)
    > coherent solution-shaped distractors (SEALED_BRIDGE / FIELD_BOOK)
        > removing smoking guns that teach agents to ignore the distractor
            > soft softening / metadata rewrites
```

If you only do the bottom layers, expect easiness 3/3 forever.

---

# 4. The five principles (detail — use on every future task)

These are the five principles used on pinframe. Apply them together; any one alone is usually too weak against frontier agents.

---

## Principle 1 — Vague instruction and vague agent-facing docs (the right way)

### Good vagueness (implementation-vague, semantically complete)

- State the **outcome**: recover planted ECEF + jumps; CLIs must follow the product contract; public smoke quiet is not enough.
- Name deliverables and constraints (stdlib, offline, no hard-coded IDs).
- Do **not** name modules, functions, or “flip this sign.”
- Do **not** list a patch checklist.

### Bad vagueness (hidden semantics)

- Secret thresholds, undocumented tie-breaks, or verifier-only conventions.
- “Preserve the snapshot correctly” with no public law.

### Smoking guns to remove (they destroy distractors)

Agents treat these as permission to ignore the near-miss:

- “When field book and policy disagree, policy wins.”
- “Quiet fails under the correct rotation — expected.”
- README: “policy = sealed contract; desk = smoke only.”
- Comments in `desk_quiet.py` that the policy sense leaves tens of metres.

**Keep laws public. Remove the neon signs that say which folder is bait.**

### Instruction voice

- Humanized, slightly imperfect English is fine (similarity / anti-AI-template).
- Must still pass **instruction concision**: a non-specialist can audit the objective in the first lines.
- Absolute paths for CLIs; Harbor suffix paragraph exact.

---

## Principle 2 — Strong solution-like distractors

Distractors must look like **working production code + docs**, not toy bugs.

### What worked

| Distractor | Why it confuses |
|---|---|
| Coherent starter tree matching desk SOP | Local residuals / smoke / quiet look professional |
| `FIELD_BOOK.md` / `RELEASE.md` | Narrative SOP for the smoke pin |
| `SEALED_BRIDGE.md` | Desk habits rewritten in sealed vocabulary — looks like “how to seal” |
| `desk_quiet.py` residual band | Empirically rewards the wrong Earth-rotation sense on `public_case` |
| `public_case` generated with desk rotation sense | Probing data “proves” desk sign |

### What failed as distractors

- Examples that *openly* say “historical, ignore me.”
- BOUNDARY.md that tells agents to discard the distractor.
- Defect-label comments in starter (`# near-miss`, `# wrong sign`).

### Rule

> The strongest distractor is often **working code + a quiet common fixture**, not prose alone (`context_of_hardening`).

---

## Principle 3 — Near-miss methods (multiple layers)

Stack near-misses so polishing any single layer still fails sealed grades.

### A. Coherent wrong global model (day-shift path)

One alternate physics/ops model that is correct on the common fixture:

- mean dual-freq when bands agree;
- `−ω_e·τ` with refreshed light time;
- clock gated by `at` and `known_at`;
- float from newest arc sample;
- 1-cycle GF break;
- string stamp compares;
- sliced multi-stamp replay;
- trust observation-row `sat_ecef`.

### B. Empirical-fit near-miss (the killer on this task)

Agents rewrite policy correctly, then **measure** `+ω` vs `−ω` on `public_case`, adopt the quieter residual, and poison their own synthetic generator with the same wrong sense.

Design so:

- written contract states the graded sense;
- public fixture is planted with the opposite sense;
- instruction warns quiet public sample is insufficient **without** saying “ignore quiet for rotation.”

### C. Incomplete clean model / extra product plane

Make the successful rewrite strategy incomplete:

```text
observations ≠ clocks ≠ ephemerides
```

Agents who only fix IF / slips / clocks / replay but keep row-carried ECEF fail poisoned-eph tests.

### D. Bridge distractor (SEALED_BRIDGE)

A document that sounds like the sealed path but encodes desk habits. Agents who “merge” desk + policy through the bridge fail composition tests.

### E. Healthy near-miss scoring

Prefer failures that are:

- on-crux;
- large margin (57 m vs 1e-6 m), not threshold jitter;
- one conceptual choice after an otherwise correct stack.

Do **not** ease that miss when easiness near-misses share it (`context_15`).

---

## Principle 4 — Hidden tests (allowed) vs hidden laws (forbidden)

### Allowed

Hidden tests may use unseen folders, histories, PRNs, stations, orderings, fractional stamp forms, late/revised products, poisoned row fields, missing eph rows, composed multi-stamp audits.

### Forbidden

Hidden tests must **not** invent undocumented semantics. Every reward-deciding law must appear in agent-readable contract docs.

### Composition tests beat checklist tests

Weak:

```text
test_if_mix
test_half_cycle
test_sagnac_sign
test_eph_bind
… (independent)
```

Strong:

```text
test_poisoned_row_ecef_with_late_eph_and_slip
(+ multi-stamp replay digests)
```

One history that requires several planes at once. Agents’ self-synth often validates planes separately and still fails the composition case — or, as on this task, fails the global convention after composition looks green on a wrongly signed generator.

---

## Principle 5 — Extremely hard, multi-file, multi-step work

### What “hard” means here

Not: many files for churn, huge code, cryptic riddles, timeout pressure.

Yes:

```text
one public invariant
  must remain true across
multiple product planes
  while
knowledge arrives over time
  and
a coherent alternate path keeps the common fixture healthy
```

### Multi-file requirement

Fixes should span loaders, knowledge gates, mixes, geometry, eph bind, slips/floats, pipeline, and replay — not one function. Instruction must not name those files.

### Self-synth is not the verifier

Agents will build `/tmp/sealed` generators. Design so:

- fitting the public sample does not equal sealed truth;
- a generator that copies the desk sign “passes” locally and fails sealed;
- composition cases are harder than their unit probes.

### Expert time

Metadata expert hours should be credible for a professional PPP/product engineer (this task used on the order of **6–8 hours**), not inflated fiction.

---

# 5. Quality review blockers seen on this lineage (and minimal fixes)

| Blocker | Typical cause | Minimal safe fix |
|---|---|---|
| `instruction concision` | Cryptic roleplay / no clear objective | First lines state the goal plainly; keep humanized voice |
| `difficult` | Cookbook memos + undergrad one-day patch list; trap called “contrivance” | Soften checklist prose; frame intrinsic multi-plane difficulty; remove neon “prefer policy” |
| `difficulty explanation quality` | Dense jargon; describes agent behaviour | Plain language; persona + provenance + human vs agent intrinsic challenges |
| `verification explanation quality` | Bare tolerances | Justify 1e-6 / freshness margins vs linearization floor and planted shifts |
| `effective instruction length` | Contradictory example folders padding | Cut trap examples that aren’t load-bearing; keep laws concise |

**Never** “fix” quality by removing the intended near-miss test.

---

# 6. Run Audit non-negotiables

## `task_specification`

- Every reward-deciding behaviour is discoverable from instruction + agent environment docs.
- Failures must be agent errors against a public contract, not secret conventions.
- If agents override a clear memo with a data fit, that is still a **pass** for specification (as on the Sagnac-sign misses).

## `difficulty_crux`

- Success and failure must go through the author’s intended challenge.
- Name the crux honestly in `difficulty_explanation` (composition + desk alternate path + Earth-rotation sense + eph binding, etc.).
- Near-miss advisory fails on “one sign away” can still be healthy if the miss is conceptual and on-crux.

## Anti-cheat

- Separate verifier image; no solution in agent container; reward root-owned.
- Tests generate truth in memory — scavenger modules must not find planted truth on disk.

---

# 7. Hardening vs easing playbook (from this task + context_15)

### When easiness is 2–3 / 3

1. Read trajectories — what was the **successful** shortcut?
2. Harden that shortcut (incomplete model, distractor, composition test, remove smoking guns).
3. Do **not** only reword metadata.

### When difficulty is 0 / 8 and the same miss appears on easiness near-misses

- **Do not ease that miss.** Freeze and resubmit, or harden elsewhere.

### When difficulty is 0 / 8 and easiness is already 0 / 3 with a different miss

- One-sentence docs bridge may be allowed (`context_15` calibration rules).

### When the band is green (e.g. 1/3 + 6/8)

- **Freeze.** Ship. Do not polish.

---

# 8. Engineering discipline checklist (before every resubmit)

- [ ] Oracle 1 on every attempt; nop 0.
- [ ] Binary reward; sealed verifier; CTRF; deterministic.
- [ ] Instruction: clear objective + humanized + no module cookbook + Harbor suffix exact.
- [ ] Laws public; distractors coherent; no smoking guns that neutralize distractors.
- [ ] At least one **composition** sealed test that needs multiple planes.
- [ ] Tolerances justified in `verification_explanation`.
- [ ] `difficulty_explanation` plain, intrinsic, human vs agent, no jargon wall.
- [ ] Mutant of “old checklist rewrite” fails new planes/tests.
- [ ] Trajectories of prior 3/3 easiness were actually read and blocked.
- [ ] ZIP rebuilt with POSIX paths; no `__pycache__` / jobs noise.

---

# 9. One-page mandates for the next chat

> **Do not make a task hard by hiding a rule. Make it hard by making a plausible model of the system incomplete.**

> **Keep the reasoning the model still fails. Harden only what the model already solves.**

> **Solution-shaped distractors + quiet common fixtures beat soft wording.**

> **Remove smoking guns that teach agents to discard the distractor.**

> **Compose planes in sealed tests; don’t only unit-test memo bullets.**

> **If easiness near-misses share the decisive miss, do not ease that miss.**

> **When the band is green, freeze the ZIP.**

---

# 10. Companion references

- Approved pinframe submission ZIP (process reference only — do not clone the problem).
- `context_15.md` — freeze / shared near-miss / Systems mills.
- `context_of_hardening.md` — incomplete clean model; near-miss recipe.
- `context_hardening_and_easing_2.md` — good vagueness; docs as difficulty surface.
- `context_10.md` — Run Audit.
- `context_heads_recommendation.md` — multi-file hardness; instruction anti-cookbook.

---

*End of context_17.md — Pinframe full-pipeline lessons for future Kepler / Frontier Bench task engineering.*
