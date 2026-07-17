# Frontier Bench / Project Kepler — Context 3

**Status:** Working reference for future task engineering (extends `context.md` + `context_2.md`)  
**Created from:** Task 2 — `model-replay-harbor` (`afterquery/model-replay-harbor`) — full automated pipeline pass → human review  
**Expert identity for metadata:** Dereje Simion — `derejesimion21@gmail.com`  
**How to use this file:** Read with `context_2.md` (process + philosophy from Task 1) and this file (calibration lessons from Task 2). Prefer this file when deciding how hard to make a task, how to write instructions, and how to harden after easiness failures.

---

## 0. One-line mandate

> **Reuse the process, not the problem. Deepen the real crux until frontier agents fail for the right reason — never by hiding rules, stacking trivia, or writing a rewrite cookbook.**

Task 1 (`atomic-build-cache`) proved the quality bar and verifier craft.  
Task 2 (`model-replay-harbor`) proved how to survive **repeated easiness fails (3/3)** and land in the acceptance band (**easiness 1/3**, **difficulty 5/8**) without becoming unfair.

---

## 1. What Task 2 achieved (calibration target)

| Stage | Result |
|---|---|
| Similarity | passed |
| Reference verification (oracle=1, nop=0) | passed |
| Quality review | passed (after one permission fix) |
| Anti-cheat | passed |
| Easiness probe | **1 of 3** solved (allowed ≤ 1) |
| Difficulty probe | **5 of 8** solved (band 1–6) |
| Run audit | passed |

**Target shape to aim for again:** easiness ≤ 1/3; difficulty in 1–6 of 8; agents who fail miss a real invariant, not a hidden grader trick.

Final Task 2 domain: **ML / Evaluation** — multi-package release-audit harbor: event-sourced registry, bi-temporal serving, calibration/slices, pending→commit freezes, crash hooks, offline auditor.

Do **not** reskin this problem (registry + freeze + auditor + hooks) for the next task. Keep the discipline; change the mechanics.

---

## 2. Documents hierarchy

| File | Role |
|---|---|
| `context.md` | Official Frontier Bench / Kepler rules, payouts, bundle layout, categories |
| `context_2.md` | Task 1 playbook: philosophy, idea go/no-go, packaging, verifier isolation, anti-cheat |
| `context_3.md` (this file) | Task 2 lessons: easiness hardening, instruction craft, policy fairness vs cookbook, permission traps, near-miss patterns |

When this file conflicts with older habit, **prefer Context 3 for difficulty calibration** and **prefer Context 2 for verifier/isolation hygiene**.

---

# PART I — PIPELINE REALITY (WHAT ACTUALLY FAILS)

## 3. Gate map (what each stage cares about)

### Similarity
- Task must not look like an existing Kepler / Harbor task or a thin reskin.
- **AI-templated instruction prose** is a real risk. Many authors generate similar “professional ticket” language.
- Humanize: uneven casing/grammar OK if intentional; bug symptoms over fix recipes; avoid identical section scaffolds (“What I need working:”, bullet fix lists, “You must implement X in file Y”).

### Reference verification
- Oracle (`harbor run -p . -a oracle -e docker`) → **reward 1 every time**.
- Nop → **reward 0**.
- Run both locally before every submit. No exceptions.

### Quality review (agentic rubric)
Blocking failures we hit or nearly hit:
- **`solvable`**: reference must pass under the **real** verifier user (`nobody` via `setpriv`). Root-passing tests that fail as `nobody` = fail.
- **`difficult`**: checklist bugs / “fix N obvious defects” reads as too easy.
- **`instruction concision`**: over-paraphrased, padded, or AI-smoothed instruction that restates the same contract three ways.
- Fairness / alignment: every graded rule must be findable in instruction or in-repo docs the agent can read.

### Anti-cheat
- Tests sealed; agent must not need to read `/tests`.
- No hardcoded fixture IDs/scores in solution path that only match public data.
- Public transcript = happy path; graded schedules are unseen combinations of documented rules.

### Easiness probe (the killer for Task 2)
- Opus medium effort, 3 trials, **allowed ≤ 1 solve**.
- We failed **multiple times at 3/3** before the redesign landed at 1/3.
- If agents finish in ~10–15 minutes by reading docs and rewriting modules from a cookbook, the task is too easy — **regardless of how “advanced” the domain sounds**.

### Difficulty probe
- 8 trials, effort max, **pass band 1–6 solves**.
- Task 2 landed 5/8 — ideal: hard but not impossible.

### Run audit
- Checks: reward hacking, task specification fairness, difficulty crux, refusals, near miss, low timeout.
- Failures should come from the **intended crux**, not from ambiguous docs or incidental traps.
- Near-misses that would pass after a one-line “judgment call” fix are signals: either document the exit/behavior clearly, or make the reference and tests agree on the lenient/strict choice explicitly.

---

## 4. The easiness autopsy (Task 2)

### What kept failing
Early versions had real MLOps content (bi-temporal registry, calibration, lineage, auditor) but:

1. **`/app/policy/*.md` was a complete implement-from-scratch recipe** (numbered conditions, exact reason lists, exact digest rules).
2. Agents read README + policy, then **rewrote 6–8 files in one pass** and self-tested with `/tmp` harnesses.
3. Extra features only **enriched the cookbook**; they did not create new failure modes that required discovery.

### What finally worked
Serious hardening of the **same problem family**, not random edge cases:

1. **Event-sourced registry** — append-only facts; correctness requires knowledge-time replay (`recorded_at <= cutoff`), not mutable rows.
2. **Two-phase freeze** — pending snapshot then explicit commit that **must not recompute**; labels between pending and commit are a trap.
3. **Second crash boundary** (`evaluation_before_commit`) interacting with auditor `commit_state`.
4. **Lineage + serving_version + multi-package layout** so a single-file patch cannot pass.
5. **Bug-oriented humanized instruction** pointing at symptoms + docs, not file/block fix steps.
6. **Broken starter wrong in coordinated ways** across packages (plausible, not `BUG:` labeled).

### Hardening rule (memorize)

| Do | Don't |
|---|---|
| Deepen the core invariant interaction | Add unrelated trivia / obscure flags |
| Force multi-file + multi-step state | Hide rules only in tests |
| Make the happy path pass while ugly schedules fail | Make public fixture require the full solution by itself |
| Keep policy fair but narrative | Paste algorithms that agents can retype |
| Fix verifier permission/user issues | “Hardcode” difficulty with timeouts or disabled net |

> **If Opus medium solves 3/3 in ~12 minutes, you do not need more docs — you need a harder crux.**

---

# PART II — INSTRUCTION ENGINEERING

## 5. Instruction goals

The instruction must be:

1. **Sufficient** — with in-repo docs, a careful expert (and a fair agent) can know what “done” means.
2. **Non-prescriptive** — does not name the patch file, the algorithm, or the exact block.
3. **Bug-oriented** — talks about what is broken / drifting / contradicting.
4. **Human** — not identical to other AI-authored Kepler tickets (similarity + quality).
5. **Concise** — one voice; do not triple-state the same contract.

### Good pattern (Task 2 final shape)
- Symptoms: late registry knowledge, revocation, freeze left hanging, crash mid-write, auditor disagrees after restart.
- Pointers: `/app/README.md`, `/app/policy/`.
- Constraints: startup line, SQLite+stdlib, hooks names left alone, no hardcoding fixtures.
- Grade surface: HTTP, exit codes, auditor artifacts.

### Bad pattern
- “Fix `serving/resolve.py` so that conditions (1)–(4) hold…”
- “Implement piecewise-linear interpolation in `calibration/knots.py`…”
- Long paraphrases of FREEZE.md inside `instruction.md` (fails concision / looks AI).

### Similarity / humanization tips
- Uneven capitalization, light grammar roughness, fewer emoji-perfect section headers.
- Prefer concrete ops language over generic “ensure correctness and robustness.”
- **After a heavy human rewrite that passed similarity, do not re-AI-polish it** for small typos unless quality demands it. User-owned intentional grammar stays.

### Timeout footer
Keep the required style line the platform expects (seconds budget + no cheating). Do not invent new anti-cheat poetry.

---

## 6. Docs vs instruction (fairness without cookbook)

Split contracts:

| Layer | Contains | Must not become |
|---|---|---|
| `instruction.md` | Outcomes, symptoms, pointers, hard constraints | Patch recipe |
| `README.md` (in `/app`) | HTTP/CLI surface, startup, hook names, error shapes | Hidden graded semantics only here if policy exists |
| `/app/policy/*.md` | Verification-affecting domain rules | Bullet-by-bullet “copy this into code” cookbook |

**Fairness law:** if the verifier asserts it, the agent must be able to derive it from instruction + readable `/app` docs.

**Easiness law:** if policy reads like a coding interview solution key, Opus will implement it and pass.

Write policy as **operational narrative + invariants**, not as pseudocode with numbered predicates that map 1:1 to functions. Still include every rule that grading needs (reason order, digest definition, pending/commit semantics, etc.) — just don’t present them as a checklist labeled for rewrite.

---

# PART III — ENVIRONMENT / SOLUTION / VERIFIER DISCIPLINE

## 7. Bundle shape that forced real work (Task 2)

Useful structural patterns (adapt, don’t clone):

- **Multiple packages** under `/app` (`registry/`, `serving/`, `calibration/`, `audit/`, `tools/`, plus `persist.py` / `transport.py`).
- **Broken environment** is coherent but wrong: ignores knowledge time, auto-commits freezes, stub consistency, step-function calibration, empty lineage.
- **Reference solution** is the minimal correct cross-package repair, applied via `solution/solve.sh`.
- **Public data** passes a quiet happy path; graded tests use unseen combinations.
- **Offline second process** (CLI auditor) must match live HTTP after restart — kills “memory-only” fakes.
- **Deterministic fault injection** (`HARBOR_EVENT_SCHEDULE` → exit 75 at named boundaries). Never rely on `sleep` races.

### Starter code hygiene
- No `BUG:` / `FIXME: intended` markers beside defects.
- Plausible production-ish wrongness > random corruption.
- Agent should explore and form hypotheses.

### `task.toml`
- `artifacts` lists every path the verifier reads from the agent tree.
- `environment_mode = "separate"` required.
- Explanations must match the **actual** crux (event replay + pending/commit, not leftover prose from an older design).
- `relevant_experience` must be domain-personal, not generic.
- Category/subcategory/tags must match submit form.

---

## 8. Verifier craft (binary, sealed, nobody-safe)

### Always
- Grade **observable behavior**, not “did they edit the right file.”
- Unseen schedules/data, **same documented rules**.
- `test.sh` writes binary reward; pytest as `nobody` is the real world.
- CTRF / isolation patterns from Task 1 still apply (`context_2.md`).

### Permission trap (Task 2 quality fail)
- Verifier runs as `nobody`.
- `/app/output` created as root `0755` → bundle write → `CalledProcessError` → oracle **0** under real harness even if root pytest was green.
- **Fix:** write test artifacts to pytest `tmp_path` (or chmod output 0777 in **both** images if the contract truly requires `/app/output`). Prefer `tmp_path` when the CLI accepts `--out PATH`.

### Oracle-vs-nop delta
- Unmodified broken env must fail multiple tests.
- After `solve.sh`, all tests pass.
- Local `harbor` oracle/nop before every zip rebuild.

### Near-miss lessons from Task 2 audit (design explicitly)
Agents often failed for judgment calls that were still “almost right”:

1. **Empty cohort vs 404** — evaluating a version not visible at cutoff should yield **empty lineage / labeled_count 0**, not `404 unknown model version`, if current registry already knows the version. Document via serving/cohort semantics; don’t leave ambiguous.
2. **Fail-closed bundle vs process exit** — writing a bundle with `commit_state` violations should produce the **artifact with `ok: false`**; do not require `sys.exit(2)` unless README/tests both say so. Task 2 tests used `check=True` and expected a written JSON body.
3. **Commit must not recompute** — explicitly tested with labels arriving after pending.

Design tests so the intended judgment is unambiguous in docs **or** accept the lenient behavior in both reference and tests.

### Do not modify / anti-cheat
- Agent must not need to touch tests.
- Instruction: don’t hardcode transcript IDs or fixture scores.
- Optional `cheat/` is informational only (never executed by pipeline).

---

## 9. Hardening vs making easier (decision tree)

### Too easy (easiness 2–3/3 or difficulty 7–8/8)
Ask: **Did they bypass the crux or just execute a cookbook?**

If cookbook → harden crux:
- Add a **lifecycle** the agent must preserve (pending/commit, two-phase, fencing).
- Add a **counterfactual / as-of / replay** requirement that current-state shortcuts break.
- Add a **second process / restart** agreement check.
- Split correctness across packages so one rewrite leaves another invariant broken.
- Make the public fixture insufficient as a sole oracle.

If they bypassed via reward hack → seal verifier, remove leakage, fix artifacts.

### Too hard (easiness 0/3 and difficulty 0/8, or audit “spec” fails)
- Clarify ambiguous contracts (without turning into a patch recipe).
- Remove incidental traps (permissions, exit-code judgment calls, hung `read(-1)`).
- Ensure reference and broken env both build cleanly.
- Do **not** soft-grade by weakening the real invariant just to hit a band — fix fairness first; retune crux depth second.

### Never “harden” by
- Disabling internet
- Obscure wording as the only difficulty
- Requirements only in tests
- Flaky timing
- Huge unrelated codebases with one-line bugs buried randomly

---

# PART IV — ENGINEERING WORKFLOW FOR THE NEXT TASK

## 10. Build loop (repeatable)

1. **Idea check** — failure mode first; swap-test against Task 1 and Task 2.
2. **Write the crux in one paragraph** — what must stay true across components.
3. **Design broken env + reference** together so the delta is real.
4. **Document fairly** — instruction symptoms; policy invariants; README surface.
5. **Write tests for interactions**, not for “each file has a bug.”
6. **Local oracle=1, nop=0**.
7. **Zip** (no `__pycache__`, no `jobs/`).
8. Submit → watch easiness.
9. If easiness 3/3 → **deepen crux** (Context 3 §4), don’t pad docs.
10. If quality `solvable` fails → reproduce as `nobody`; fix perms/paths.
11. Touch instruction only when needed; keep human voice if similarity already passed.

## 11. Pre-submit checklist

- [ ] Idea is not a reskin of `atomic-build-cache` or `model-replay-harbor`
- [ ] Difficulty is a concrete agent failure mode
- [ ] Instruction is bug-oriented, human, non-prescriptive
- [ ] Every graded rule is in instruction or `/app` docs
- [ ] Policy is not a paste-ready algorithm key
- [ ] Multi-file / multi-step required; single-file patch fails tests
- [ ] Happy path ≠ full grade
- [ ] Oracle 1 / nop 0 under Docker
- [ ] Tests pass as `nobody` (no root-only writable paths)
- [ ] Crash/hooks deterministic if used
- [ ] No fixture hardcoding required
- [ ] `task.toml` explanations match current design
- [ ] Zip contents = task root files only

## 12. Local commands

```bash
harbor run -p . -a oracle -e docker   # must be 1.0
harbor run -p . -a nop -e docker      # must be 0.0
```

Rebuild zip after instruction-only edits too — the platform grades the zip, not the working tree.

---

# PART V — WHAT TO STEAL VS WHAT TO AVOID FROM TASK 2

## 13. Steal (process)

- Start from agent failure mode.
- Harden by lifecycle + counterfactual + cross-process agreement.
- Humanized bug-oriented instructions.
- Separate packages with coordinated defects.
- Explicit pending/commit or equivalent “don’t recompute” seams when state freezes matter.
- Self-check near-miss judgments (404 vs empty; exit code vs fail-closed body).
- `tmp_path` for verifier writes under `nobody`.

## 14. Avoid (content)

- Another “evaluation harbor / model registry / freeze auditor / HARBOR_EVENT_SCHEDULE” stack.
- Copying Task 2 policy filenames and reason enums into a new domain with nouns swapped.
- Turning every task into HTTP+SQLite+hooks by default — only if that shape serves a **new** crux.

## 15. Domain selection reminder

Pick a domain you can defend in `relevant_experience`. Payouts differ by category (`context.md`). Prefer depth over novelty-for-novelty.

Before building Task 3: state the failure mode in one sentence, run the swap test against Task 1 and Task 2, then choose domain.

---

## 16. Quick reference — Task 2 facts

- **Slug:** `afterquery/model-replay-harbor`
- **Category:** ML / Evaluation
- **Expert estimate:** 18h
- **Agent timeout:** 5400s
- **Final easiness:** 1/3
- **Final difficulty:** 5/8
- **Key crux:** event-sourced knowledge-time registry × serving attribution × pending/commit non-recompute × lineage × offline auditor agreement × dual crash boundaries
- **Incidental bug fixed for quality:** bundle paths must be writable by `nobody` (use `tmp_path`)

---

*End of Context 3. For the next task: select a new domain and a new failure mode; keep this calibration discipline.*
