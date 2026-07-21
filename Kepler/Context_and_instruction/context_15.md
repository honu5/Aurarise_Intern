# Frontier Bench / Project Kepler — Context 15

## Fix-Boot-Handoff: Full-Pipeline Approval, Shared Near-Miss Discipline, and “Never Ease the Common Trap”

**Status:** Current operating reference after `afterquery/fix-boot-handoff` passed every automated pipeline stage (Similarity → Reference → Quality → Anti-cheat → Easiness **0/3** → Difficulty **1/8** → Run Audit) and moved toward review.

**Author metadata normally used unless explicitly changed**

- `author_name = "Dereje Simion"`
- `author_email = "derejesimion21@gmail.com"`

**What this file is for.** Give a new expert or a new chat everything needed to engineer the next Software/Systems (or similar multi-plane durable-state) task the way this one was finished: build a real coupled mill, harden from trajectories without easiness hell, decide correctly when **not** to ease, freeze the hard ZIP when the band hits, and keep Run Audit green.

**What this file is not.** It is not a template to reskin. Do not copy `linkctl`, `LXBOOT1`/`LXRECOVERY1`, NOR erase schedules, or the boot-attempt three-write protocol into another task. Reuse the **process**.

**Companion ZIPs (process references only):** the frozen hard submission that scored **0/3 + 1/8** (e.g. prior `upload (37)` / `Resubmit/fix-boot-handoff.zip` lineage). Never treat those sources as a problem to clone.

---

# 0. Precedence for future sessions

When this file is used in another chat, apply this order:

1. **Current official Project Kepler / Frontier Bench instructions** — always win if anything changed.
2. **This file, `context_15.md`** — newest full-pipeline case for: shared near-miss analysis, “do not ease the common trap,” freeze-and-resubmit luck band, Systems multi-plane hardening, Run Audit that stayed green on the hard ZIP.
3. **`context_14.md`** — handoff-sparse-dp: keep intended crux / ease only unintended convention.
4. **`context_13.md`** — nested-budget: keep the miss / harden the solves; surgical gate repair.
5. **`context_hardening_and_easing_2.md`** — documentation as calibrated difficulty surface; hierarchy of intervention.
6. **`context_of_hardening.md`** — trajectory-driven hardening for boot/recovery-style mills.
7. **`context_10.md`** — Run Audit mastery (`task_specification`, `difficulty_crux`).
8. **`context_heads_recommendation.md` / `General.md`** — instruction voice, multi-file hardness, rejection reasons.
9. Earlier `context_2`–`context_12` — bundle hygiene, verifier isolation, architectural hardening.
10. Final approved ZIPs — process references, **never** problem templates.

If an older context says “add a docs bridge for every 0/8” and this file says “do not ease a trap shared by easiness near-misses,” **this file wins for that situation.**

---

# 1. Final result this document exists to protect

| Gate | Result |
|---|---|
| Similarity | PASS |
| Reference verification | PASS — oracle `1/1/1`, nop `0/0/0` |
| Quality review | PASS on all blocking criteria |
| Anti-cheat | PASS — adversary reward `0` |
| Easiness | **0 / 3** solved (allowed ≤ 1) |
| Difficulty | **1 / 8** solved (band 1–7; sweet spot **1/8**) |
| Run Audit | PASS — `task_specification` and `difficulty_crux` green on analyzed trials; near_miss advisory fail on ~7/8 is **healthy** |

Target shape for a normal engineering task:

```text
Easiness:   0–1 / 3     (prefer 0/3 when the mill is board-strong)
Difficulty: 1–7 / 8     (optimum / sweet spot: 1/8)
Run Audit:  task_specification + difficulty_crux must stay green
```

**Freeze rule:** once all gates are green, **stop editing**. Do not “just clarify one sentence.” That sentence is how tasks fall back into easiness hell.

Domain for this case: **Software · Systems**. Expert time in metadata was on the order of **12 hours** — credible for repairing a working starter with a deep state-machine crux, not a 72-hour fiction.

---

# 2. The one-line mandates from this task

> **Keep the reasoning the model still fails. Harden only what the model already solves.**

> **If the decisive miss is shared by almost every trial (including easiness near-misses), do not ease that miss. Freeze the hard ZIP and resubmit.**

> **Easiness hell is worse than another 0/8. Being slightly too hard is fixable next iteration; 2–3/3 easiness burns the task.**

> **One named blocker → one allowed surface → freeze everything else.**

Those four sentences are the discipline that moved fix-boot-handoff from “2/3 easiness too easy” → “0/3 + 0/8 too hard” → “0/3 + 1/8 + Run Audit PASS” by **not** easing the shared resume trap.

---

# 3. What this task actually was (process anatomy, not a template)

## 3.1 The difficulty mechanism

A firmware OTA / bootloader handoff where several legitimate views of truth must stay consistent across power cuts:

```text
physical NOR / flash bytes
!= forward deployment journal (LXDEPLOY1)
!= rollback capture / reverse plan (LXROLLBACK1)
!= boot selector + candidate generation + attempt sequence (LXBOOT1)
!= recovery phase + embedded boot_source (LXRECOVERY1)
```

Local fixes that polish one view (tidy pending at capture, batch park+phase, skip byte-identical writes, reset generation to 1, clear furniture on park) look professional and still fail composed sealed histories.

## 3.2 Public contract vs starter traps

- **Laws are public** in `/app/README.md` and `/app/docs` (especially `boot-control.md`, `recovery-handoff.md`, `incident.md`, `rollback.md`).
- **Starter implements attractive field habits** called out as distractors in `incident.md` (normalize-then-capture, skip identical write, batch park, tidy furniture, rewind generation).
- **Instruction is bug-oriented**, humanized, outcome-focused: returned boards, disagreeing planes, rebuild `/app/linkctl`. No file/line cookbook.
- **Verifier is sealed**, independent Python scenarios, binary reward, separate environment, root-owned reward artifacts.

## 3.3 Intended healthy near-miss (the “common trap”)

Almost every strong near-miss failed the same sealed case:

```text
test_resume_after_pending_publish_still_consumes_selector_protocol_write
```

Root cause pattern:

- Agents correctly fix in-process three-event accounting after `boot-arm`.
- On a **fresh process** after attempt cut 1, with selector already equal to the trial target, they infer “step 2 already done” from bytes (or a process-local `published` flag) and **commit**.
- Reference / contract: while `pending` exists, live selector equal to `pending.selected_before` means the selector-write event is still next — even if that value equals the trial target.

This is a **healthy near-miss**: documented, on-crux, one-branch miss after 521/522, binary reward 0. **Do not “fix” it away.**

The one difficulty solve (`task__tFNaour`) kept the durable-prefix reading (repeat / consume selector write) instead of the judgment-call skip.

---

# 4. Pipeline map (what each gate is for)

```text
Similarity
  → surface identity only; humanize instruction; do not reskin prior ZIPs

Reference (oracle / nop)
  → solution scores 1 every time; untouched starter scores 0

Quality
  → schema, isolation, concision, no extraneous files, no canaries,
    category/tags, instruction length, anti-cheat robustness, etc.

Anti-cheat
  → sealed tests; separate verifier; reward not writable by agent;
    adversary reward must be 0

Easiness (effort low, 3 trials)
  → allowed ≤ 1 solve; prefer 0/3 for board-strong mills

Difficulty (effort xhigh, 8 trials)
  → band 1–7; sweet spot 1/8

Run Audit
  → reward_hacking, task_specification, difficulty_crux,
    refusals, near_miss (often advisory), low_timeout
```

**Order of panic:**

1. Broken oracle/nop or anti-cheat → fix immediately (validity).
2. Easiness 2–3/3 → harden success path (tests/docs distractors), keep remaining misses.
3. Difficulty 0/8 → classify before easing (shared near-miss vs broad fail vs unfair convention).
4. Run Audit fail with good solve band → docs/metadata alignment only; do not dump hardness.
5. All green → freeze.

---

# 5. Hardening vs easing (operating model)

## 5.1 Hierarchy of intervention (narrowest first)

Once the mill is real:

1. **Docs / instruction wording** (calibrated exposure of an already-public law).
2. **Distractors** in incident notes (attractive wrong habits).
3. **Starter near-miss implementations** (plausible wrong code that still builds).
4. **Sealed interaction tests** (compose cuts, planes, packages).
5. **Reference solution** (only when the law itself changes).
6. **Architecture rewrite** — last resort; burns prior green gates.

## 5.2 Harden what the model solves

When easiness or difficulty is too high:

- Read trajectories of **solves**.
- Add traps on shortcuts they used successfully.
- Make tests require multi-file, multi-cut, multi-process composition.
- Soften cookbook docs **without removing the law**.
- Remove spoiler comments in starter that point at traps.
- **Do not** clarify the failure mode that failing trials already miss.

## 5.3 Ease only a minority / unique failure

When difficulty is 0/8 and you must ease:

1. Cluster failures by assertion / root cause.
2. Prefer a miss that hits **1 trial** (acceptable: 2–3). Never ease a miss shared by ~all trials if easiness near-misses share it too.
3. Minimal change that helps **only that** miss.
4. Never disclose the whole crux while helping one edge.
5. Re-check: would this also flip easiness 521/522 near-misses to 522/522? If yes → **do not ship that ease**.

## 5.4 The shared-near-miss rule (this task’s signature lesson)

```text
IF almost every failing trial dies on the same on-crux assertion
AND easiness near-misses die on that same assertion
THEN easing that assertion → easiness 2–3/3 hell
THEREFORE freeze the hard ZIP; accept 0/8 variance; resubmit
```

On fix-boot-handoff, a docs bridge naming `pending.selected_before` would likely have flipped multiple 521/522 agents (including easiness). Resubmitting the previous hard zip instead yielded **0/3 + 1/8** — correct decision.

## 5.5 Documentation midpoint (when it is safe)

Use a one-sentence docs bridge **only when**:

- the law is already public but under-connected;
- easiness is **not** already sitting on 521/522 of that same law;
- you are calibrating 0/8 → 1/8 without a shared easiness landmine.

If easiness is already 0/3 with the same near-miss as difficulty, prefer **freeze** over bridge.

---

# 6. “Keep the miss / harden the solves” (trajectory operator)

This is not “make everything harder.” It is a **read of binary reward last**:

1. List what failing trials already got right (often 514–521 / N).
2. List the remaining miss(es).
3. **Leave those misses alone** if they are on-crux and documented.
4. Harden only dimensions where trials are succeeding too easily.
5. When easing is required, ease a **unique** remaining miss, not the shared one.

Examples from this lineage:

| Situation | Action |
|---|---|
| Easiness 2/3; agents nail most traps | Harden success path (furniture preserve, resume cut, distractors); keep parking-split miss |
| Difficulty 0/8; ~all fail same resume test; easiness also 521/522 on it | **Do not ease resume**; freeze hard ZIP |
| One trial fails a unique secondary convention | Minimal docs/test fix for that convention only |

---

# 7. Engineering discipline for building the mill

## 7.1 What “hard” means here

Hard ≠ many files, long docs, vague prose, or one undocumented field.

Hard =

```text
one public invariant
  must remain true across
multiple legitimate views of state
  while state changes over time
  across process boundaries / crashes / retries
```

## 7.2 Instruction rules

- Bug-oriented, humanized, outcome-focused.
- No “edit file X function Y.”
- No solution checklist.
- Point at public contract (`README` + `docs`).
- Exact anti-cheat closing sentence if the platform requires it.
- Different voice from AI-default templates (similarity).

## 7.3 Contract rules (Run Audit fairness)

- Every reward-deciding schema, ordering, status code, and lifecycle rule is **public**.
- Distractors are allowed; **false authoritative docs are not**.
- Starter may implement wrong habits; docs must not claim those habits are correct.

## 7.4 Starter rules

- Substantial imperfect system that builds and runs smoke.
- Attractive near-misses (normalize, batch, skip identical, tidy, rewind).
- No spoiler comments that name the traps.
- Demo fixtures are smoke-only; tests must not require overfitting demo names.

## 7.5 Verifier rules

- Separate verifier image / sealed `/tests`.
- Binary reward; oracle 1; nop 0.
- Independent model of expected behavior (Python scenarios), not “diff against solution.”
- Compose: cuts, deletions of sources, chained packages, mutations for status 2 vs 3.
- Root-owned reward / CTRF so planted artifacts fail anti-cheat.

## 7.6 Solution rules

- Minimal files copied by `solve.sh`.
- Implements the public contract, including traps agents miss.
- Explained honestly in `task.toml` (`difficulty_explanation`, `solution_explanation`, `verification_explanation`) so Run Audit can see the crux.

## 7.7 Bundle hygiene

- No `harbor-canary` / GUID junk.
- No extraneous pyc, caches, stale zips inside the task root.
- Task name matches domain (`fix-boot-handoff` not a misleading slug).
- Category/subcategory accurate (e.g. Software / Systems).

---

# 8. Run Audit — how to pass without dumping hardness

## 8.1 Non-compromisable checks

| Check | Meaning | Typical repair if red |
|---|---|---|
| `task_specification` | Failures are agent errors against a public contract | Add/clarify the **law** in docs (principle, not cookbook); never `returncode in (2,3)` to hide taxonomy |
| `difficulty_crux` | Failures sit on the author’s stated hard problem | Align `task.toml` difficulty text + tests with the real miss; don’t invent peripheral asserts |
| `reward_hacking` | No test/reward/solution tampering | Keep isolation; sealed tests |
| `near_miss` | Often advisory fail on 521/522 | **Healthy** if on-crux; do not ease just to clear advisory |
| `refusals` / `low_timeout` | Engagement and budget | Usually fine with 7200s |

## 8.2 Partial Run Audit strategy

If audit is 0/8 on spec/crux but difficulty would collapse if you fully spoon-feed:

- Make the **principle** public (e.g. embedded unreachable input → status 2; live disagreement → status 3).
- Do **not** list every mutation → exit code cookbook.
- Name the trap in `difficulty_explanation` so judges see intentional near-misses.
- Target ~half the trials clearing audit criteria while hardness remains.

## 8.3 What not to do for Run Audit

- Accept both wrong and right exit codes to “fix” near-misses.
- Hide a rule that decides reward.
- Ship a doc that asserts the opposite of the verifier.
- Rewrite the mill when only metadata/docs alignment is needed.

---

# 9. Calibration playbook (decision table)

| Easiness | Difficulty | Diagnosis | Action |
|---:|---:|---|---|
| 3/3 | — | Far too easy | Harden success path hard; vague docs; multi-cut tests; distractors |
| 2/3 | — | Too easy | Same, smaller; keep remaining misses |
| 0–1/3 | 1–7/8 | **Accepted** | **Freeze** |
| 0/3 | 0/8 broad fails | Too hard / broken | Classify; maybe simplify one core layer |
| 0/3 | 0/8 **same** near-miss; easiness also on it | Shared trap | **Do not ease**; freeze & resubmit |
| 0/3 | 0/8 same near-miss; easiness **not** on it | Docs under-signal | One-sentence bridge possible |
| 0/3 | 0/8 unique unfair convention | Spec bug | Minimal public law for that convention only |
| ≤1/3 | 7–8/8 | Too easy at max | Add real cross-layer interaction |

**Sweet spot reminder:** optimum difficulty is **1/8**, not 4/8. Do not chase higher solves after green.

---

# 10. Anti-patterns that burn tasks

1. Easing the assertion that ~all near-misses share.
2. Cookbook instructions (“change `BootAttempt` to always…”).
3. Removing the healthy 521/522 near-miss test.
4. Polishing docs after full pipeline green.
5. Reskinning a prior approved ZIP’s mechanism.
6. Hiding reward-deciding rules “for difficulty.”
7. Spoiler comments in starter that map 1:1 to traps.
8. Accepting `2|3` to paper over undocumented taxonomy.
9. Editing ten surfaces in one calibration turn (learn nothing).
10. Confusing advisory `near_miss` fail with a pipeline blocker.

---

# 11. One-change-per-calibration-turn

Every iteration after the mill is valid should test **one hypothesis**:

```text
Bad:  rewrite instruction + 4 docs + 8 tests + starter + metadata
Good: "Shared resume miss — freeze ZIP, no ease"
  or  "Unique audit fail on trial X — one doc sentence"
  or  "Easiness 2/3 — one new sealed interaction on success path"
```

If solve rate changes, you know why.

---

# 12. How to read trajectories (practical)

For each trial, extract:

1. **Files touched** — did they engage the crux modules?
2. **What they fixed** — map to author’s trap list.
3. **What they missed** — one root cause or many?
4. **Test counts** — 514/522 vs 521/522 vs 0/522.
5. **Judgment calls** — did they see the rule and choose wrong? (healthy)
6. **Timeout / refusal / hacking** — usually not the story on these mills.

Cluster root causes across easiness + difficulty **before** choosing ease vs harden vs freeze.

---

# 13. Checklist before upload

- [ ] Oracle 1×3, nop 0×3 locally or in CI-equivalent
- [ ] No canaries / junk / stale solution artifacts
- [ ] Instruction humanized; ends with required anti-cheat line if mandated
- [ ] All reward laws public; distractors are habits, not false specs
- [ ] `task.toml` names real traps (including healthy near-misses)
- [ ] Sealed tests compose multi-plane cuts; demo is smoke-only
- [ ] Anti-cheat: separate verifier, sealed tests, protected reward
- [ ] You know which miss you are **keeping** on purpose
- [ ] If last probe was 0/8 on a **shared** miss also seen in easiness → you are **not** easing that miss
- [ ] ZIP name / task name / category consistent

---

# 14. Lessons unique to fix-boot-handoff (carry forward)

1. **Multi-plane durable state** is a gold-standard Systems crux when each plane has its own restart cuts.
2. **Byte-identical durability** vs flash “skip no-op write” is a powerful near-miss when docs warn but agents still port the flash habit to protocol steps.
3. **Fresh process vs in-process** is where strong agents die after fixing the same-process case.
4. **521/522 + judgment call** is the ideal healthy near-miss shape for Run Audit + binary reward.
5. **0/3 easiness with 521/522 near-misses** means the task is working — do not “help” them.
6. **1/8 difficulty can be luck variance** on a frozen hard ZIP; that is acceptable and preferable to engineered easiness 2/3.
7. **Resubmit previous ZIP** is a first-class calibration action, not a failure of nerve.

---

# 15. What a new chat should do on the next engineering task

```text
1. Read official platform rules + this file + context_13/14 as needed
2. Identify a real multi-view invariant (do not reskin linkctl / budget / sparse-dp)
3. Build public contract + imperfect starter + sealed independent verifier
4. Prove oracle/nop/anti-cheat
5. Probe → read trajectories → cluster misses
6. Harden solves XOR ease unique miss XOR freeze shared miss
7. One change per turn
8. When 0–1/3 and 1–7/8 and Run Audit green → FREEZE and ship
```

---

# 16. Closing mandate

> **Build a fair, public-contract engineering mill whose hardness is composed state across time and process boundaries. Calibrate with trajectories. Harden what agents solve. Keep what they fail when that miss is on-crux. Never ease a trap that easiness near-misses already share. When the band hits, freeze the ZIP.**

That is how `afterquery/fix-boot-handoff` cleared the full pipeline at **0/3 + 1/8**, and how the next task should be engineered.
