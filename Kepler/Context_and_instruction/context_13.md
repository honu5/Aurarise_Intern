# Frontier Bench / Project Kepler — Context 13

## Nested Budget Ledger: Full-Pipeline Approval, Surgical Gate Repair, and “Keep the Miss / Harden the Solves”

**Status:** Current operating reference after `afterquery/nested-budget-ledger` passed every automated pipeline stage and moved to human review.

**Author metadata normally used unless explicitly changed**

- `author_name = "Dereje Simion"`
- `author_email = "derejesimion21@gmail.com"`

**What this file is for.** Give a new expert or a new chat everything needed to engineer the next Software/Systems (or similar) task the way this one was finished: calibrate hardness from trajectories, ease or harden only the dimension that is actually wrong, repair Quality and Run Audit with the smallest possible diff, and freeze the ZIP the moment all gates pass.

**What this file is not.** It is not a template to reskin. Do not copy the budget CLI, pool/hold/transfer vocabulary, zipapp layout, or the confirm-hook expiry trap into another task. Reuse the **process**.

---

# 0. Precedence for future sessions

When this file is used in another chat, apply this order:

1. **Current official Project Kepler / Frontier Bench instructions** — always win if anything changed.
2. **This file, `context_13.md`** — newest full-pipeline case study for surgical repair, trajectory-driven hardening/easing, Quality concision, and Run Audit without destroying hardness.
3. **`context_10.md`** — Run Audit mastery: `difficulty_crux` and `task_specification` as metadata/docs alignment, not hardness bugs.
4. **`context_hardening_and_easing_2.md`** — documentation as a calibrated difficulty surface; hierarchy of intervention.
5. **`context_11.md`** — architectural hardening (one coherent wrong model across views of state).
6. **`context_9.md`** — general engineering playboard, board-ceiling vs normal pipeline.
7. **`context_of_hardening.md` / `context_hardening_and_easing_2.md`** — how to read successful trajectories.
8. Earlier `context_2`–`context_8` — bundle hygiene, verifier isolation, instruction engineering.
9. Final approved ZIPs — process references, **never** problem templates.

If an older context says “rewrite the architecture” and this file says “change only `instruction.md`,” this file wins **for a task that already has a working difficulty mechanism**.

---

# 1. Final result that this document exists to protect

The version that went to review (instruction concision repaired; everything else frozen) scored:

| Gate | Result |
|---|---|
| Similarity | PASS |
| Reference verification | PASS — oracle `1/1/1`, nop `0/0/0` |
| Quality review | PASS on all blocking criteria, including `instruction concision` |
| Anti-cheat | PASS — adversary reward `0` |
| Easiness | **0 / 3** solved (allowed ≤ 1) |
| Difficulty | **3 / 8** solved (band 1–6) |
| Run Audit | PASS (task then moved to review) |

That is the target shape for a normal engineering task:

```text
Easiness:   0–1 / 3
Difficulty: 1–6 / 8
```

`3/8` is a healthy center. Do **not** chase `4/8` or `5/8` after every gate is green. Freeze.

Domain for this case: **Software · Systems · $300**. Expert time in the accepted metadata was **16 hours** — credible for a repair of a working starter, not a 72-hour fiction.

---

# 2. The one-line mandate from this task

> **Keep the reasoning the model still fails. Change only the work it is already succeeding at. Repair pipeline blockers with the smallest diff that does not touch that remaining miss.**

A second formulation the user asked to preserve:

> **Harden what the model solves. Leave what the model fails.**

A third formulation for gate repair:

> **One named blocker → one allowed surface → freeze everything else.**

Those three sentences are the engineering discipline that got nested-budget from “oscillating 0/8 vs 3/3” to “0/3 + 3/8 + Quality + Run Audit.”

---

# 3. What “keep the miss / harden the solves” actually means

This is the most important technique in this file. It is **not** “make everything harder.” It is not “make everything vaguer.” It is a **trajectory operator**.

## 3.1 Read the binary reward last

Easiness `0/3` with three near-complete repairs is a **success of the difficulty mechanism**, not a failure of the task.

On the accepted nested-budget easiness pass, all three medium-effort trials did roughly the same thing:

- read `/app/README.md` and the whole package;
- rebuilt accounting around a snapshot with reporting vs admission views;
- replaced a global lock with sorted per-pool locks;
- fixed recover so it does not delete live holds;
- wrote large private smoke/fuzz suites against `/app/dist/budget.pyz`;
- finished with **17 / 18** sealed tests passing.

The **same** sealed test failed all three times:

```text
test_confirm_honours_clock_advanced_during_hook
```

The miss was: `confirm` checked expiry **before** `hook_pause("before-confirm-commit")` and never re-validated after the barrier. The verifier advanced the ledger clock during the pause. The hold was expired at commit time. README already said confirm must fail if the hold is already expired. The hook name already said commit had not happened yet.

That is a **healthy near miss**:

- public law;
- inferable from hook semantics;
- named in `verification_explanation`;
- ~4 lines from the reference;
- binary reward turns 17/18 into 0.0.

**Do not delete that test. Do not spell the re-read in `instruction.md`. Do not add “re-check after the hook” to a README recipe.** That miss is the remaining training signal.

## 3.2 What to harden when 17/18 is too often

If earlier versions were `3/3` in under an hour, the model was **succeeding** at:

- mapping README bullets to one-file patches;
- treating `show` numbers as admission numbers;
- taking the first lock implementation that unblocked `selfcheck`;
- trusting `selfcheck` as the grader;
- ignoring distractor modules because the instruction labeled them.

Harden **those** successes:

- make the starter a coherent partial refactor (v2 read path looks done; mutations still legacy);
- put a plausible wrong helper next to the real one (`admission.py` vs `capacity.py` / `rollup.py`) **without telling the agent which is stale**;
- require composition (nested caps + in-flight transfer + clock + crash) in sealed tests the agent never sees;
- keep `selfcheck` as incomplete smoke;
- make instruction symptom-oriented, not a defect map.

Do **not** harden by adding a new hidden law. Do **not** harden by breaking oracle. Do **not** harden by making `instruction.md` unreadable.

## 3.3 What to ease when Difficulty is 0/8

If max-effort agents fail for **the same public reason** (they almost have the architecture, they miss one documented lifecycle point), ease **that connection** one notch:

- one semantic sentence in the public contract;
- or one metadata sentence so Run Audit sees the intended crux.

If they fail for **different** reasons (environment, schema, undocumented tie-break), that is not “too hard.” That is an authoring defect. Fix fairness, not hardness.

If they fail because they never form the intended model at all, the core is too opaque or too checklist-like. Change architecture, not punctuation.

## 3.4 The oscillation this task survived (memorize it)

```text
Hard enough (0/3 easiness, 2/8 difficulty)
    but Run Audit task_specification / difficulty_crux at 5/8
        ↓ added two explicit README sentences to “make the law public”
Over-eased (3/3 easiness in ~1 hour)
        ↓ reverted README; only task.toml
Run Audit worse (specification 7/8)
        ↓ vague README + loud distractors
Quality: effective instruction length / “README is a complete recipe”
        ↓ more hardening of tests + partial refactor
Still 3/3 if the README remained a command-by-command cookbook
        ↓ rebuild: near-miss starter + human incident instruction
Quality: instruction concision (run-ons, typos, over-diagnosis)
        ↓ surgical instruction-only rewrite
ACCEPTED: 0/3 easiness, 3/8 difficulty, Quality pass, under review
```

The lesson: **the same two README sentences that move Run Audit can destroy Easiness.** Prefer:

1. `task.toml` alignment for crux naming;
2. semantic (not procedural) wording in the public contract;
3. instruction that points at the contract without enumerating patches.

Never use “make the spec more public” as a license to write a fix cookbook.

---

# 4. Hardening vs easing — decision table

Use this at every probe result. Do not improvise a full rewrite.

| Observation | Diagnosis | Allowed move | Forbidden move |
|---|---|---|---|
| 3/3 easiness, agents finish fast, same patch list | Cookbook / independent bugs | Change reasoning graph: architecture, composition tests, remove `# BUG` labels, de-checklist instruction | Longer instruction that lists the fixes |
| 2/3 easiness | Borderline easy | Harden **only** the shared success path from trajectories | Touch the remaining miss |
| 0–1/3 easiness, 1–6/8 difficulty | Calibrated | **Freeze** if Quality + Run Audit pass | “One more test” |
| 0/3 easiness, 0/8 difficulty, same near miss | Docs under-signal one public law | One semantic bridge in README or instruction | New hidden test; architecture rewrite |
| 0/3, 0/8, scattered failures | Genuinely too hard or broken oracle | Classify first; maybe remove one **core** obligation | Scatter more traps |
| 0/3, 1–6/8, Run Audit spec/crux fail | Metadata/docs alignment | Smallest public-law or `difficulty_explanation` edit | New verifier scenarios |
| Quality: one named criterion | That criterion only | One file if possible | “While we’re here” refactors |
| Oracle 0 | Reference/build/artifact | `solve.sh`, solution tree, artifact path | Changing tests to match a broken oracle |
| Similarity fail | Surface resemblance | Human incident prose, different mechanism, different names | Typos as uniqueness |
| Anti-cheat fail | Verifier writable / selfcheck is grader / reward path | Isolation, unprivileged zipapp, incomplete selfcheck | Hiding the real contract |

**Hierarchy of intervention** (lowest risk first):

```text
1. instruction wording (style, paths, no diagnosis)
2. one semantic sentence in public docs
3. task.toml difficulty / solution / verification explanations
4. starter distractor or partial-refactor wiring (no new hidden law)
5. sealed composition tests for behaviors already in the contract
6. reference solution to match the contract
7. architecture rewrite
```

Jumping to layer 7 because Easiness is 3/3 is how tasks lose oracle, Quality, and uniqueness at once.

---

# 5. Engineering discipline that must survive every iteration

## 5.1 Freeze list

Before any edit, write (even privately):

```text
Current blocker:
Files allowed:
Files frozen:
Expected effect on easiness:
Expected effect on difficulty:
Expected effect on Run Audit:
Expected effect on Quality:
```

If the blocker is `instruction concision`, allowed file is `instruction.md`. Frozen: tests, solution, README contract, locks, Dockerfile, `task.toml` unless the reviewer named metadata.

The nested-budget concision fix did exactly that. Similarity, oracle/nop, `difficult`, `solvable`, and `test instruction alignment` were already green. Touching README or tests would have reopened Easiness.

## 5.2 Local validation before every submit

Minimum:

- oracle reward 1 (three times in pipeline; once locally is mandatory);
- nop reward 0;
- `instruction.md` ends with the **exact** timeout/anti-cheat sentence as its own paragraph, blank line before it, at most one trailing newline;
- LF line endings on `instruction.md`, `tests/test.sh`, `solution/solve.sh`;
- artifact path in `task.toml` matches what the agent actually builds;
- environment must not mention `/tests`, solution, or reward files.

Windows note: `harbor check` Unicode failures on the console are not a task defect. Docker oracle/nop are.

## 5.3 Do not modify the difficulty surface to pass a prose gate

Quality `instruction concision` is a **prose** gate. Run Audit `task_specification` is a **fairness/public-law** gate. Neither is a request to add tests or to rename the crux.

## 5.4 Stop when green

The user preference after two full-pipeline successes: **few iterations to review**. That only works if we stop. Extra “hardening” after 0/3 + 3/8 is how 3/3 comes back.

---

# 6. Pipeline map and what each gate actually wants

```text
Structure / schema
    → Similarity
    → Reference (oracle & nop)
    → Quality review
    → Anti-cheat
    → Easiness (medium effort, 3 trials, ≤1 solve)
    → Difficulty (max effort, 8 trials, 1–6 solves)
    → Run Audit (trajectories: spec, crux, hacking, refusals, …)
    → Human review
```

## 6.1 Similarity

Failed early nested-budget and many other tasks because the instruction looked generated or the mechanism looked like a prior cache/ledger task.

What worked:

- human incident tone (on-call, finance paging, staging numbers);
- **different failure mechanism** from prior approved tasks (not another generation/publish cache);
- short instruction that does not clone a previous numbered invariant list.

What did **not** work:

- typos as a uniqueness strategy (`howver`, `locall`) — Quality `instruction concision` fails;
- wrapping a template in a roleplay heading;
- changing only names while keeping the same protocol.

## 6.2 Reference verification

Oracle must copy the **reference** tree and produce the graded artifact. Nop must leave the buggy starter.

Nested-budget graded artifact: `/app/dist/budget.pyz` built by `python /app/build.py`. If `solve.sh` does not rebuild, oracle is 0 even when Python sources are correct.

Nop must fail the sealed suite. If the starter accidentally passes a “hardening” test, the test is not a hardening test.

## 6.3 Quality review — the gate that blocked the otherwise finished bundle

On the last red Quality run, **every** other blocking criterion passed. Only `instruction concision` failed. The reviewer named two different problems; both had to be fixed **in instruction only**.

### Problem A — unreadable humanization

- 60–90 word run-on sentences;
- comma splices, missing terminal punctuation, double spaces;
- typos;
- relative path `accounting-layout.md` while every other path was absolute.

Humanized ≠ sloppy. The accepted instruction is still an incident note. It uses short sentences, correct grammar, and **absolute** paths.

### Problem B — over-diagnosis (this is the serious one)

The rejected instruction:

- named `rollup.py` as the wired v2 read path;
- pre-labeled `accounting-layout.md` and `admission.py` as misleading distractors;
- enumerated five symptom classes to fix.

That **steers the agent away from the work the task is testing**. Quality `difficult` / concision / effective-instruction will all punish this. Distractors only work if the agent must **discover** they are stale by comparing them to README and behavior.

### Accepted instruction shape (pattern, not text to copy)

```text
Symptom in the wild (what operators see).
Where the code lives and which file is the contract.
How to rebuild the graded artifact.
What not to break (CLI, env hooks, selfcheck is not the grader, no /tests).
One constraint that is easy to get wrong without being a patch recipe
  (e.g. a global lock is not the answer).
Exact required closing sentence.
```

No module-to-bug map. No “this file is a distractor.” No five-bullet repair plan.

Other Quality lessons from the longer journey:

- **`# BUG:` comments** fail `difficult` — they pre-solve the task.
- **README that is a complete patch recipe** fails `difficult` even if tests are hard. The contract must be complete **as a spec**, not as an implementation walkthrough.
- **Effective instruction length**: if instruction says “README is the contract,” the README **counts**. Do not stuff mutually exclusive “deployment layouts” into README as fake mystery. State the law once.
- **Agentic**: need a real loop — build, run CLI, hooks, crashes — not one 48-line file.
- **Expert time**: keep estimates in a believable band (here 14–16h), aligned with agent timeout and reference size.
- **Optional task README**: if present at bundle root, make it useful; nested-budget shipped without a root README and that was fine.

## 6.4 Anti-cheat

Accepted judge notes that matter for future tasks:

- agent cannot write `/logs/verifier/reward.txt`;
- `/tests` not readable from the agent environment;
- no in-container `solution/`;
- `selfcheck` explicitly **not** the grader in README;
- graded artifact is a rebuilt zipapp, not a file the cheater can overwrite with a constant.

Keep a `cheat/` write-up that is accurate; the pipeline does not execute it.

## 6.5 Easiness vs Difficulty

They measure **different effort regimes**. Nested-budget:

- medium effort: 0/3, ~19–65 minutes, 17/18, same miss;
- max effort: 3/8, ~45–70 minutes, some trials actually closed the hook/accounting remaining gaps.

That is the intended shape: medium agents stop at a coherent near miss; some max-effort agents finish.

If Easiness is 0/3 and Difficulty is 7/8, the task is still too easy at max effort — add a **real** cross-layer obligation, not more wording.

If Easiness is 0/3 and Difficulty is 0/8 with the **same** 17/18 miss, consider whether max-effort agents are one documented inference away. Nested-budget kept that miss and still got 3/8, so the miss was calibrated. Do not assume 0/8 until you see max-effort trajectories.

## 6.6 Run Audit

From this task and from Context 10, the two criteria that kill otherwise perfect ZIPs:

### `task_specification`

Judges ask: could a fair implementer know every **reward-deciding law** from public docs?

Good: laws in README (exit codes, show keys, expiry predicate, reclaim scope, hook names, no global lock). Hidden **scenarios** (unseen pool graphs, clock advance during a named hook) are allowed.

Borderline (nested-budget easiness analysis said this explicitly): confirm re-validation after a barrier is inferable from “must fail if expired” + hook name `before-confirm-commit`, but not spelled as “re-read after pause.” That stayed **pass** on specification for the accepted version because the invariant is about **commit time**, not about a secret extra rule.

Bad: verifier requires a field layout the README never chooses; instruction contradicts README; two mutually exclusive layouts and “README does not bless one.”

**When spec is 5/8 and hardness is already in band:** do **not** dump a cookbook into README. Options in order:

1. Name the law in `verification_explanation` / `difficulty_explanation` so the judge sees it was intended.
2. Add one **semantic** sentence (commit-time expiry, not “re-check after hook in ops.py”).
3. Only if still failing, add a short public example that does not name the test.

The nested-budget experiment proved (2) with the wrong wording → 3/3 easiness. Prefer (1) until (2) is written as a law rather than a patch.

### `difficulty_crux`

Judges ask: did failing agents fail the **named** hard thing?

`difficulty_explanation` must list the **actual** traps the verifier grades, including ones that look like “the agent did the science and missed a guard”:

- ancestor pinning vs local headroom;
- reporting netting vs admission occupancy;
- reclaim stdout attribution;
- recover must not eat live reservations;
- per-pool locks, hooks outside critical sections;
- **clock advance during confirm hooks**.

If agents fail a real trap you never named, crux fails. Fix metadata. Do not add a new domain.

If you name traps you do not test, crux also looks sloppy. Keep the three explanations aligned with `tests/`.

### Other Run Audit axes

- **reward_hacking**: instruction may mention `/tests`; trajectories must not go there.
- **near_miss**: 17/18 + binary 0 is a **feature**. Judges like it. Do not “fix” it by splitting reward.
- **timeout / refusal**: 7200s agent budget; nested-budget easiness trials finished well under that.

---

# 7. How the nested-budget difficulty mechanism worked (reuse the pattern)

Do not reuse the domain. Reuse this structure:

```text
One public invariant
    (subtree occupancy never exceeds ancestor limits;
     show and admission may differ but must both be consistent with durable records)
must remain true across
    nested pools, hold lifecycle, two-phase transfer, crash/recover, concurrent processes
while the starter encodes one coherent wrong architecture
    (a partial v2 refactor: reporting helpers look finished; mutations still use legacy occupancy)
```

Properties of a good starter:

1. **Looks finished.** Locks, rollups, journals, selfcheck exist.
2. **One architectural lie**, not twelve `# BUG` inversions.
3. **Distractors that could be true** in an older version (stale `accounting-layout.md`, unused `admission.py`) and are **not labeled**.
4. **Observable iteration.** CLI, hooks (`BUDGET_HOOK_DIR`), crash points (`BUDGET_CRASH_AT`), logical clock.
5. **Selfcheck is weaker than the sealed suite.** Agents who stop at selfcheck fail.
6. **Reference is principled**, not fixture-hardcoded pool ids.

Sealed tests that made 3/3 collapse when the README was a recipe, and made 0/3 stick when the starter was a near miss:

- nested parent vs child headroom;
- reclaim does not retire confirmed;
- prepare nets `show.committed` but still pins admission;
- destination credit only after commit;
- recover preserves open holds;
- disjoint pools progress (global lock fails);
- sibling transfer under saturated parent (the reporting vs admission fork);
- reclaim stdout is per invocation;
- release blocked while outbound prepared;
- confirm after clock advance during hook (the kept miss).

That last test is the “keep the miss” exhibit.

---

# 8. Instruction engineering — rules that survived Quality

1. **Absolute paths** for every in-container file (`/app/README.md`, `/app/build.py`, `/app/dist/budget.pyz`).
2. **Contract pointer**, not contract paste. Long law lives in README.
3. **Symptoms, not diagnosis.** “Figures don’t line up once you nest / expire / transfer / crash / overlap.” Not “fix `would_exceed` in `capacity.py`.”
4. **Constraints without recipes.** “Don’t rename CLI.” “Leave hook env vars alone.” “Selfcheck is not the grader.” “A single global lock is not the answer.”
5. **Readable human tone.** Short sentences. Terminal punctuation. No fake typos.
6. **Exact suffix** required by the platform, own paragraph, nothing after it.
7. **No roleplay H1** that Quality called unnecessary (`# Night-shift notes…` failed another task in this same transcript).
8. **Timeout in the sentence must match** `[agent] timeout_sec` (here 7200).

If you need uniqueness vs Similarity, change **mechanism and incident details**, not grammar quality.

---

# 9. Public docs vs instruction vs metadata

| Surface | Audience | Job |
|---|---|---|
| `instruction.md` | Agent | Situation, contract pointer, rebuild, constraints, suffix |
| `/app/README.md` | Agent | Every reward-deciding law |
| Other `/app/*.md` | Agent | May be stale **if README says it is not authoritative when they disagree** |
| `task.toml` explanations | Reviewers / Run Audit judges | Why it is hard, how the reference thinks, what tests hit |
| Sealed `tests/` | Verifier only | Unseen compositions of public laws |

Never put the only statement of a graded law in `task.toml`. Agents do not get it. Judges do.

Never put the reference algorithm in README.

The line that almost destroyed this task: putting **procedural** “how to implement confirm vs hooks” into README to satisfy specification. Put **laws** in README (“confirm fails if expired”; “hooks run at named barriers”; “commit has not happened at `before-confirm-commit`”). Leave **where to put the if-statement** to the agent.

---

# 10. Verifier and environment hygiene

Practices that passed Quality `verifier execution isolation` and anti-cheat:

- separate verifier image;
- run the **artifact** as uid/gid 65534, `no_new_privs`;
- per-test temp workspaces;
- isolation self-test that `/tests` is not agent-writable/readable as required by the platform;
- binary reward only after all checks;
- CTRF;
- no sleeps as concurrency oracles — use documented hooks;
- timeouts sized for hook + zipapp startup (flaky 50ms sleeps failed locally; bounded polling belongs in **in-repo** selfcheck, not as a hidden timing law).

Do not grade private reference internals. Grade CLI, JSON keys, exit codes, and durable ledger behavior.

---

# 11. Solution / starter split

- Starter: plausible, incomplete architecture.
- Solution: the same public surface, correct global model.
- Shared modules (CLI parsers, build.py) may be identical.
- `solve.sh` must be mechanical: copy reference sources, run build, exit 0.
- Do not bake sealed fixture IDs into the package (Quality and instruction both forbade this).

When hardening, it is valid to **pre-fix** peripheral defects that agents used as a checklist, so the remaining error is architectural. That is the Context 11 lesson applied here: a 20-file checklist is still a checklist.

---

# 12. Minimal-diff playbook for the next task

Copy this checklist into the next session when a pipeline goes red.

1. **Name the single blocker.** If Quality lists one criterion, ignore the advisory n/a rows.
2. **Quote the reviewer’s reason.** Fix that reason, not a nearby aesthetic.
3. **Choose the allowed surface** from the hierarchy in §4.
4. **Diff against the last green ZIP.** If the diff includes tests and the blocker was concision, you made a mistake.
5. **Re-validate oracle/nop and suffix locally.**
6. **Submit.** Do not “also harden a little.”
7. If Easiness later goes 3/3, **revert the last easing surface** (usually README sentences) rather than inventing a new architecture on top of a cookbook.

The LC-MS task in Context 10 passed Run Audit with a **~12-line `difficulty_explanation` append**. Nested-budget’s last Quality pass was an **instruction-only rewrite**. Both are the same discipline: **clinical diffs**.

---

# 13. Fresh-session worksheet (use on every probe)

```text
What did successful agents read first?
What mental model did they freeze?
Which files did every success edit?
Which sealed tests did they pass?
Which single test / invariant did they miss?
Is that miss a public law or a hidden one?
Did they treat selfcheck as the grader?
Did instruction already name the distractors?
Did README already give the patch?

If they succeed at X: X is too locally patchable → harden X.
If they fail at Y and Y is public: keep Y.
If they fail at Z and Z is undocumented: document or drop Z.
```

For nested-budget easiness, X was “implement README accounting + locks as a rewrite,” and Y was “commit-time expiry after a barrier.” The accepted bundle **kept Y** and made X require reconciling a partial refactor plus stale notes **without a defect map**.

---

# 14. What a new chat must not do

- Reskin this ledger, the zipapp, or the confirm-hook test.
- Use `# BUG:` or “this module is a distractor” in agent-visible files.
- Fix Quality by changing tests.
- Fix Run Audit by adding cookbook README bullets that collapse Easiness.
- Fix 3/3 by hiding a law.
- Fix 0/8 by deleting the healthy near-miss test.
- Humanize instruction with run-ons and typos.
- Inflate `expert_time_estimate_hours` as a difficulty signal.
- Continue editing after all gates pass.

---

# 15. What a new chat must do

- Start from a real engineering interaction (state, history, concurrency, recovery) with a public contract.
- Make the starter one coherent near-miss architecture.
- Put every reward-deciding law in agent-visible docs.
- Grade unseen compositions of those laws.
- Read trajectories before touching hardness.
- Harden solves; keep misses.
- Repair named blockers surgically.
- Freeze the ZIP when Easiness is 0–1/3, Difficulty is 1–6/8, and Quality + Run Audit are green.

---

# 16. Relationship to the Science / Run Audit sibling success

The same session also took a Science task that was already in-band on Easiness/Difficulty and failed only Run Audit, then passed with a **minimal** alignment fix. Nested-budget proved the **other** half: after hardness is real, **Quality concision** is also a surgical prose problem, and **over-easing the README to please specification** is the fastest way to lose Easiness.

Together:

```text
Run Audit red, probes green  → metadata / one semantic law / do not retune tests
Quality one criterion red    → that file only
Easiness 3/3                 → harden the shared success, keep remaining misses
Difficulty 0/8, same miss    → ease the public connection to that miss one notch
All green                    → stop
```

That is the platform literacy to reuse on the next task.

---

# 17. Bundle reminder (unchanged platform rules)

Submit a zip of the task directory contents with at least:

```text
instruction.md
task.toml
environment/Dockerfile
solution/solve.sh
tests/test.sh
tests/Dockerfile
```

`environment/` must not reference solution or tests. Verifier is `environment_mode = "separate"`. Category/tags/relevant_experience must be real. `artifacts` must match the graded output.

Official instructions override this file if the platform changes suffix text, timeouts, or schema.

---

# 18. Short memory for the next agent

You are continuing Project Kepler task engineering for Dereje Simion.

The last **approved-pipeline** Software task was `afterquery/nested-budget-ledger`: Easiness **0/3**, Difficulty **3/8**, Quality pass after an instruction-only concision fix, then review.

The method the user wants repeated:

1. Minimal Run Audit repairs.
2. Trajectory-driven hardening after that.
3. **Keep what the model fails; work only on what it succeeds at.**
4. Do not reopen green gates.

Start the next task from official instructions + this file. Do not clone the budget ledger.
