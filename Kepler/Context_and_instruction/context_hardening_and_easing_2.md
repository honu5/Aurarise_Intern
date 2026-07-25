# Frontier Bench / Project Kepler — Context Hardening & Easing 2
## Documentation-Calibrated Difficulty, Trajectory-Driven Easing, and Run-Audit-Safe Task Engineering

**Status:** Primary working reference for future engineering-task hardening and easing  
**Updated:** 2026-08-29  
**Evidence base:** the accumulated Context 2–9 playbooks plus the latest decoder worker-transfer task, which moved through an over-hard version, an over-eased version, and a midpoint documentation calibration that ultimately passed the automated pipeline and moved to review.

---

# 0. Why this document exists

This file captures the most important new lesson from the latest successful task:

> **Once the engineering core is genuinely difficult, do not keep changing code, tests, or the verifier just to tune solve rate. Treat `instruction.md` and the public Markdown contract as a calibrated difficulty surface.**

The latest task demonstrated this unusually clearly:

- the hard version was strong enough that frontier agents repeatedly solved the real migration bugs but still missed one subtle semantic lifecycle rule;
- an over-eased documentation version made that rule too explicit and immediately became **3/3 solvable at medium effort**;
- a midpoint documentation version restored the intended reasoning burden while keeping the rule public and fair;
- the final calibration produced **Easiness 0/3**, **Difficulty 1/8**, and **Run Audit PASS**;
- all earlier validity, quality, similarity, reference, and anti-cheat gates stayed green.

This is a major operating rule for future tasks.

The goal is no longer simply:

```text
make hard code
→ run probes
→ add more code if easy
→ delete tests if too hard
```

The better workflow is:

```text
build a genuinely hard, fair engineering core
→ prove oracle / verifier / anti-cheat correctness
→ freeze the difficulty mechanism
→ use trajectories to identify the decisive reasoning gap
→ calibrate how explicitly the public docs expose that gap
→ make the smallest documentation-only or contract-only change
→ rerun
```

This preserves both **benchmark integrity** and **pipeline stability**.

---

# 1. Precedence: what a fresh session should trust

When this file is used in another chat or by another expert, apply this precedence:

1. **Current official Project Kepler / Frontier Bench instructions** — always authoritative.
2. **This file, `context_hardening_and_easing_2.md`** — newest hardening/easing and documentation-calibration operating model.
3. **Context 9** — general engineering-task playbook, board-ceiling vs normal calibration, trajectory analysis.
4. **Context 8** — deep architectural hardening and multi-view state/history case study.
5. **Context 7** — documentation-only Run Audit recovery and the 0/3 + 1/8 lesson.
6. **Context 6** — general engineering discipline, instruction/docs split, verifier isolation.
7. **Context 5** — trajectory-driven calibration, healthy vs unhealthy near misses.
8. Earlier context files — historical examples and bundle hygiene.
9. Final approved/passing ZIPs — process references, **never templates to reskin**.

If any old context conflicts with current project rules, current project rules win.

---

# 2. The one-line mandate

> **Make the real engineering interaction hard, make every reward-deciding law public, and calibrate solve rate by controlling how directly the documentation exposes the key semantic relationship—not by hiding rules or repeatedly mutating the implementation.**

A second formulation is useful:

> **Hardness comes from reasoning across public truths. Easing comes from helping the agent connect those truths. Unfairness comes from withholding a truth.**

That distinction should govern every future iteration.

---

# 3. The latest successful calibration — the key evidence

The final decoder worker-transfer task reached:

| Gate | Final result |
|---|---|
| Similarity | PASS |
| Reference verification | PASS |
| Quality review | PASS on all blocking criteria |
| Anti-cheat | PASS |
| Easiness | **0/3 solved** — PASS |
| Difficulty | **1/8 solved** — PASS |
| Run Audit | **PASS** |
| Status | moved to review |

The Quality reviewer gave only one advisory note: the root `README.md` was too trivial to be useful. That did not block the task, but it is a useful improvement for future bundles: **if a root README exists, make it contribute real development/reviewer context rather than merely repeat the slug.**

The important calibration story was not the final number alone. It was the path:

```text
HARD VERSION
0/3 medium
0/8 max
agents repeatedly solve the deep migration bugs
but miss / reinterpret one lifecycle rule

        ↓ ease docs too much

OVER-EASED VERSION
3/3 medium
explicit wording tells agents what bookkeeping not to derive
agents converge quickly

        ↓ roll halfway back

MIDPOINT VERSION
0/3 medium
1/8 max
Run Audit passes
all other gates remain stable
```

This is the clearest evidence yet that **documentation precision itself is a controllable difficulty dimension**.

---

# 4. The new rule: separate engineering hardness from documentation calibration

Future task development should explicitly have two phases.

## Phase A — build the hard engineering mechanism

Before calibration, make the actual task difficult through legitimate engineering reasoning:

- interacting state machines;
- historical state vs current state;
- multiple valid views of one execution;
- logical identity vs physical realization;
- lifecycle boundaries;
- replay / reconstruction / migration;
- cross-process consistency;
- ordering and durability;
- canonical public artifacts;
- corruption handling;
- non-commuting transitions;
- old-state liveness;
- independently reconstructable truth.

During this phase it is acceptable for the task to be **too hard**, provided the specification is fair and the reference/verifier are correct.

## Phase B — calibrate how much guidance the public docs give

Once trajectories show that agents are doing the intended work, stop redesigning the task casually.

Tune:

- how much `instruction.md` points at the decisive relationship;
- whether a lifecycle invariant is stated generally or field-specifically;
- whether a doc explains a rule as an abstract semantic law or gives a near-implementation recipe;
- how directly the docs connect two already-public facts;
- whether examples make the intended inference obvious;
- whether the instruction names the exact failure or only the observable symptom.

The goal is not to remove information. The goal is to avoid converting the task into a patch recipe.

---

# 5. “Vague” does NOT mean hidden, incomplete, or unfair

This distinction is now central.

## 5.1 Good vagueness: implementation-vague, semantically complete

Good:

> A cut is still a live boundary. Moving state to another process should not change when bookkeeping becomes visible; the terminal report is a different lifecycle point.

This tells the agent the law:

- migration must preserve lifecycle semantics;
- cut-time and finish-time views are not interchangeable;
- process transfer must not change visibility timing.

But it does **not** tell the agent:

- which field is the trap;
- which function to inspect;
- which counter must remain zero;
- whether to modify snapshot loading, stats, journal replay, or engine finish;
- what exact patch to write.

That is excellent benchmark wording.

## 5.2 Over-explicit / cookbook wording

Too easy:

> Do not rebuild public stats from the audit trail at a cut. `cow_clones` must remain 0 until normal finish, where it is recomputed from the carried journal.

This may be perfectly clear, but it removes the key reasoning step. The agent can grep for `cow_clones` and `finish`, patch locally, and move on.

When the task is already close to the difficulty threshold, wording at this level can turn 0/3 into 3/3.

## 5.3 Bad vagueness: hidden rule

Unfair:

> Preserve the snapshot correctly.

while the verifier secretly requires one counter to remain 0 before finish and the public docs imply that all counters are cumulative at the cut.

That is not difficulty. That is a specification defect.

## 5.4 The rule

> **Be vague about implementation, local patch location, and which visible symptom maps to which internal cause. Be precise about reward-deciding semantic law.**

This is the meaning of “vague instruction / subtle docs” that should be carried into future work.

---

# 6. Hidden tests are allowed; hidden laws are not

The safest formulation remains:

> **Hidden tests may use unseen data, unseen histories, unseen schedules, unseen combinations, and unseen corruption points. They must not introduce an unseen semantic rule.**

Good hidden variation:

- different IDs;
- different ordering;
- different event boundaries;
- different legal physical placements;
- different restart/cut counts;
- foreign numbering namespaces;
- different cache pressure patterns;
- different branch/fork composition;
- different invalid snapshots under a documented validity law;
- different concurrency schedule under documented barriers;
- longer state histories.

Bad hidden variation:

- secret JSON field;
- undocumented exact string;
- private path assumption;
- hidden tie-breaker;
- magic exit code;
- undeclared filesystem permission contract;
- secret lifecycle phase;
- verifier dependence on an implementation detail the docs say is private.

---

# 7. The “documentation difficulty surface”

Treat public text as an engineering surface with several layers.

## 7.1 `instruction.md` — the incident envelope

The instruction should normally contain:

- what broke;
- what artifact/binary/service must be repaired;
- symptoms observed in real operation;
- where the public contract lives;
- end-to-end outcomes that must agree;
- implementation freedom;
- anti-hardcoding expectation if useful;
- exact required timeout/footer.

It should normally **not** contain:

- broken filenames;
- function names;
- a numbered patch plan;
- internal state tuples;
- algorithm pseudocode;
- test-by-test behavior;
- exact hidden cases;
- the precise one-line bug if discovering it is part of the challenge.

A strong shape is:

```text
incident symptom
→ contract pointer
→ end-to-end consistency requirement
→ one subtle operational clue if calibration needs it
→ implementation freedom
→ timeout footer
```

## 7.2 `/app/README.md` — public model and navigation

Use the application README to explain:

- what the system models;
- public commands;
- high-level domain concepts;
- which docs define which subsystem;
- source-of-truth hierarchy;
- externally visible invariants.

Do not turn it into a solution diff.

## 7.3 `/app/docs/*.md` — normative semantic law

Docs should define whatever reward depends on:

- schemas;
- lifecycle;
- ordering;
- validity;
- error precedence;
- canonicalization;
- hashes;
- process/restart semantics;
- ownership;
- public identity;
- phase boundaries;
- public counters;
- exact structured formats when exactness matters.

The docs can be separated by concept so that discovering the interaction requires real exploration.

This is **not hiding** if:

- the instruction points to the docs as the contract;
- every needed rule is present;
- the hierarchy is understandable;
- a careful expert can derive the answer without access to tests.

## 7.4 `task.toml` metadata — reviewer-facing crux

The `difficulty_explanation` should explain:

- what interacting truths make the task hard;
- why a local fix fails;
- what professional reasoning is required;
- why multiple files/processes/state views matter.

It should **not** reveal the exact planted bug in a way that becomes an agent recipe if metadata is exposed to the agent environment.

The `verification_explanation` should explain what the verifier proves at the semantic level.

Keep instruction and reviewer metadata conceptually aligned but not duplicated word-for-word.

---

# 8. The three documentation levels: hard, midpoint, easy

When a task is technically stable, create a mental three-position slider.

## Level H — hard but fair

State the semantic contract, but require the agent to connect it to the implementation.

Example pattern:

> A handoff must preserve the live execution state and continue the existing history. A cut is not terminal cleanup.

This may be enough if the code itself makes the lifecycle distinction discoverable.

## Level M — midpoint / calibrated

Add **one bridge sentence** that connects the failing concept to the observable lifecycle without naming the fix.

Example pattern:

> Compare the transferred state with the uninterrupted worker at the same event boundary; moving it to another process must not change when bookkeeping becomes visible.

This is the successful style from the latest task.

## Level E — easy / too explicit

Name the exact operation to avoid, exact field, or exact implementation behavior.

Example pattern:

> Do not derive snapshot counters from journal history; keep `cow_clones` in its pre-finish form until `finish()`.

This may be appropriate only if the rule is otherwise impossible to infer and Run Audit requires explicitness. But if Easiness jumps to 3/3, it is too much guidance for the benchmark.

---

# 9. The “documentation binary search” method

This is the most important new calibration technique.

Suppose:

```text
Version H = 0/3 Easiness, 0/8 Difficulty
Version E = 3/3 Easiness
```

Do **not** invent Version X by editing seven files.

Instead:

1. keep H and E as immutable reference points;
2. diff them;
3. identify the wording that directly collapsed the reasoning step;
4. restore the hard baseline;
5. add only half of the conceptual hint;
6. keep implementation/tests/reference unchanged;
7. rerun probes.

Conceptually:

```text
HARD                           EASY
|------------------------------|
        ↑
      choose one midpoint
```

If the midpoint is still 0/8:

```text
H ----- M -------------------- E
        |
        → add one more semantic bridge
```

If midpoint becomes 2–3/3 medium:

```text
H ---------- M --------------- E
             |
             → roll back part of the hint
```

This is safer than adding/removing implementation defects because:

- prior passing gates are protected;
- reference verification stays stable;
- anti-cheat stays stable;
- Quality is less likely to regress;
- Run Audit remains interpretable;
- calibration is attributable to one variable.

---

# 10. Hardening a task that is too easy

A task is too easy when medium or max-effort agents repeatedly converge on a working solution.

Do not immediately add random features.

## 10.1 First read successful trajectories

For every successful trial record:

- what docs were read first;
- what mental model the agent built;
- which files it changed;
- what local harness it created;
- which invariants it identified;
- whether it built one central transition model;
- what information that model ignored;
- how long it took;
- whether it solved by understanding or by following a recipe.

Then ask:

> **What simplifying assumption did all successful agents make that happened to be sufficient?**

## 10.2 Hardening option A — add an orthogonal reasoning layer

If all agents use one current-state abstraction, add a public historical obligation.

If all agents use one identity, distinguish:

```text
logical identity != physical realization
```

If all agents validate one producer, require an independent auditor.

If all agents prove final state, require intermediate-cut correctness.

If all agents operate from one process, require portable state consumed by another process.

If all agents trust hash validity, require semantic validity after recomputed hashes.

## 10.3 Hardening option B — compose existing rules

Prefer:

```text
A × B × restart
```

over:

```text
new feature C
new feature D
new feature E
```

The strongest tasks usually fail because two individually understandable rules interact.

Examples of good composition:

- prefix reuse × COW × trim × process transfer;
- historical snapshot × cleanup × restart;
- canonical archive × semantic replay × checkout;
- active identity × old-state liveness × delayed publication;
- concurrent commit × retry identity × audit reconstruction.

## 10.4 Hardening option C — reduce cookbook leakage

If the core is already strong but all agents solve quickly because docs practically narrate the repair:

- remove implementation hints;
- remove patch filenames;
- remove exact function names;
- turn field-specific guidance into a general public invariant;
- move details from instruction into the appropriate domain doc;
- preserve exact reward law.

This is **documentation hardening**, not rule hiding.

## 10.5 What NOT to do

Never harden primarily by:

- deleting necessary documentation;
- making grammar confusing;
- secret filenames;
- private storage assumptions;
- flaky sleeps;
- tiny timeouts;
- missing compilers;
- excessive repository size;
- arbitrary obscure syntax;
- forcing a specific implementation;
- adding many independent policy bullets;
- adding another CLI that repeats the same state model.

---

# 11. Easing a task that is too hard

A Difficulty result of 0/8 is not enough information.

First classify it.

## 11.1 Classification categories

A 0/8 can mean:

1. genuine conceptual overload;
2. one recurring central near-miss;
3. public specification gap;
4. verifier overconstraint;
5. reference bug;
6. environment/permission problem;
7. timeout/resource problem;
8. anti-cheat interference;
9. agents repeatedly solving the core but making one plausible wrong design decision.

These require different fixes.

## 11.2 Read test counts, not only reward

Binary reward destroys useful information.

Treat these differently:

```text
0 reward, 12/50 pass  → broad misunderstanding
0 reward, 31/50 pass  → significant partial solve
0 reward, 49/50 pass  → one decisive rule
```

In the decoder task, many agents reached **31/50**, and all 19 failures repeatedly traced to one field/lifecycle decision while the deep request/page/audit semantics were correct.

That is not “task impossible.” It is a calibration signal.

## 11.3 If the miss is peripheral or undocumented

Fix the authoring defect:

- document the rule clearly;
- relax/remove the verifier assertion;
- make equivalent outputs legal;
- move non-crux work into starter;
- fix permissions/environment;
- fix the reference.

Do **not** preserve unfairness merely because it generates 0/8.

## 11.4 If the miss is central and documented

This is the ideal easing target.

The agent is solving almost everything but misreading one central semantic relationship.

Ease by one step:

- add one sentence connecting the two public facts;
- add one lifecycle example without naming the fix;
- clarify which phase two statements refer to;
- add an invariant that eliminates one plausible but wrong interpretation;
- point the instruction toward the relevant comparison boundary.

Do not immediately change starter code or tests.

## 11.5 If all agents fail broadly

Then documentation-only easing may be insufficient.

Consider:

- reducing one orthogonal reasoning layer;
- making one subsystem already correct in starter;
- providing a helper/parser;
- removing non-crux infrastructure;
- reducing the number of simultaneously active invariants;
- shortening the history while preserving composition.

---

# 12. Decoder task case study — what exactly worked

The decoder worker-transfer task is a reusable **calibration case study**, not a task template.

## 12.1 Core engineering difficulty

Agents had to reason across:

- live paged-KV state;
- request prefill/decode state;
- prompt-prefix reuse;
- saved branches/marks;
- copy-on-write ownership;
- logical lease identity;
- physical slot placement;
- retired lease high-water;
- content-addressed snapshot objects;
- process transfer;
- audit-chain continuation;
- replay;
- foreign legal lease namespaces;
- damaged-snapshot rejection;
- repeated cuts and multi-process continuation.

The important point is that the hard task was not “find a bug in snapshot.py.”

It was:

> keep several different representations of the same live execution mutually consistent across process boundaries.

## 12.2 What max-effort agents repeatedly solved

Repeated trajectories independently fixed the real structural bugs:

- rebind all audit event producers to the adopted journal;
- restore content-deduplicated objects as distinct mutable leases;
- derive the `next_lease` high-water from all historically minted leases, not only live ones;
- treat `restore_place` as an atomic placement-only operation rather than a sequence of logical relocations;
- handle COW / pressure interactions;
- reject corrupt state.

That proved the task was not failing because agents could not understand the domain.

## 12.3 The recurring wrong decision

Agents then often decided that a counter being materialized only at finish was a bug and “improved” it into a live cumulative counter.

Their reasoning was locally reasonable:

```text
journal already contains cow events
→ true count is derivable
→ snapshot should carry the true cumulative value
→ make counter live
```

But the intended public lifecycle was:

```text
live boundary
→ preserve live reporting lifecycle
→ migration does not turn cut into finish
→ terminal finish may derive/report values that are not live-maintained
```

This was a great difficulty discriminator because it was a **plausible professional redesign** rather than a random syntax miss.

## 12.4 Why the first docs were too hard / unfair

Earlier wording around cumulative snapshot counters could be read as requiring a true cut-time cumulative value. Run Audit therefore reasonably questioned whether the decisive behavior was an undocumented implementation quirk.

That is a specification problem even if the reference had always behaved that way.

The fix was to make the **lifecycle law** public.

## 12.5 Why the next docs were too easy

An easing attempt effectively told the agent not to rebuild public stats from the audit trail.

That removed the design judgment.

Medium-effort result became:

```text
3/3 solved
```

The task crossed from hard to below the difficulty bar in a single documentation change.

## 12.6 Why the midpoint worked

The final wording kept the law public but abstract:

> a cut is still a live boundary; compare it with the uninterrupted engine at the same event boundary; moving state to another process should not change when bookkeeping becomes visible; terminal reporting is a different lifecycle point.

The supporting doc similarly said to preserve the reporting lifecycle that fields already have during ordinary execution.

This was enough for Run Audit to say:

- task specification: fair;
- difficulty crux: aligned;

but not enough for all agents to infer the exact counter behavior.

Final calibration:

```text
Easiness 0/3
Difficulty 1/8
Run Audit PASS
```

This is the pattern to reuse.

---

# 13. The biggest new lesson: do not reveal the variable that separates correct from plausible

Suppose a task has a subtle distinction:

```text
current vs historical
live vs terminal
logical vs physical
durable vs published
valid hash vs valid meaning
desired vs active
owned vs reachable
```

The docs should clearly define both sides.

But the instruction does not always need to say:

> “The bug is that the implementation confuses X with Y.”

That sentence may destroy difficulty.

A better instruction says:

> “The problem appears after restart / at an intermediate cutoff / when the same logical object is realized differently. The transferred/reconstructed result must agree with uninterrupted execution at the same semantic point.”

Then the agent must discover that **X vs Y** is the reason.

---

# 14. Instruction engineering under the new rule

## 14.1 Preferred voice

Use natural incident-style prose.

Good characteristics:

- concrete operational symptom;
- asymmetrical, non-template structure;
- concise;
- slightly informal if natural;
- no giant checklist;
- no artificial “Requirement 1 / Requirement 2 / Requirement 3” unless the task genuinely needs it;
- no verifier narration.

Humanized does **not** mean intentionally broken English.

## 14.2 Good instruction content ratio

A useful rough balance:

```text
30% observable symptom/context
20% contract pointer
35% end-to-end outcome
10% one calibrated clue if needed
5% implementation freedom / footer
```

This is not a formal requirement, only a writing heuristic.

## 14.3 Calibrated clue rule

Only add a clue when trajectory evidence justifies it.

A clue should:

- point at the semantic dimension;
- not identify the exact field/function;
- not give the patch;
- not enumerate hidden tests;
- make Run Audit fairness obvious.

## 14.4 Anti-patterns

Avoid:

- “Fix `engine.py::finish` and `snapshot.py::_stats`.”
- “Make `cow_clones` remain zero until finish.”
- “Deep copy objects in `_load_objects`.”
- “Scan the journal for the maximum retired lease.”
- “Tests will cut at every event boundary.”

Those statements expose the implementation map rather than the public contract.

---

# 15. Markdown contract architecture

A task can be hard even with excellent docs if the docs describe concepts rather than patches.

## 15.1 Split docs by concept when useful

Example:

```text
README.md
  ├─ execution.md
  ├─ worker-transfer.md
  ├─ audit-chain.md
  └─ saved-branches.md
```

This is better than a 500-line README if the system truly has distinct concepts.

## 15.2 Cross-document reasoning is legitimate difficulty

It is fair for the correct solution to require connecting:

```text
execution lifecycle rule
+ snapshot contract
+ audit continuation rule
+ ownership rule
```

provided all four are public and discoverable.

That is different from placing one secret exception in an obscure file.

## 15.3 Do not duplicate every law everywhere

Over-duplication makes the task easier and more templated.

Prefer:

- one canonical definition;
- a short cross-reference where needed;
- an instruction that points to the contract tree.

## 15.4 Use examples carefully

Examples should confirm the law, not reveal the entire hidden scenario.

A tiny wiring example may show command shape without reproducing the longer failure.

That is useful.

---

# 16. How to pass Run Audit by construction

Run Audit must be designed before the task is submitted.

The checks are typically:

- reward hacking;
- task specification;
- difficulty crux;
- refusals;
- near miss;
- low timeout.

The recurring hard blockers are **task specification** and **difficulty crux**.

---

# 17. Run Audit — task specification PASS

Before packaging, answer:

> **Can a careful expert derive every behavior that can decide reward from the instruction, public docs, documented schemas, and the visible starter behavior?**

The expert should not need the verifier.

## 17.1 Specification proof checklist

For every sealed assertion, classify it:

| Assertion type | Must be public? |
|---|---|
| output field name | yes if exact |
| sort order | yes if graded |
| error precedence | yes if graded |
| lifecycle point | yes |
| legal identity equivalence | yes |
| canonical bytes | fully yes |
| hidden input values | no |
| hidden history length | no |
| hidden combination of public transitions | no |
| hidden corruption position | no, if corruption law is public |
| private implementation path | should not be graded |

## 17.2 Baseline behavior can support, not replace, documentation

Visible starter code can make a semantic rule easier to discover.

However:

- do not rely on a quirky implementation artifact as the only specification;
- if a reward-deciding distinction is subtle enough that multiple strong agents rationally “fix” the baseline into another plausible behavior, state the higher-level law in docs.

The decoder task proved this.

## 17.3 Avoid contradictory wording

A common trap is:

```text
Doc A: counters are cumulative at the cut
Doc B: some values are materialized only at finish
```

If both are meant to coexist, explain the scope:

```text
live-maintained counters remain cumulative;
finish-derived reporting remains finish-derived.
```

That preserves subtlety without contradiction.

---

# 18. Run Audit — difficulty crux PASS

The judge asks:

> **Did the agent fail because of the difficult thing the task claims is difficult?**

This is where many otherwise excellent tasks fail.

## 18.1 Alignment triangle

These three must match:

```text
task.toml difficulty_explanation
        ↕
sealed verifier failures
        ↕
actual agent trajectories
```

If metadata says the task is hard because of “cross-process state consistency,” but agents fail because a file mode is 0700, Difficulty Crux is weak.

If metadata says the task is hard because lifecycle/accounting must remain consistent across cuts, and agents fail because they convert a finish-only view into a live view, that is strong alignment.

## 18.2 Difficulty explanation should name the family, not the answer

Good:

> Correct recovery requires keeping logical identity, placement, ownership, cumulative/live reporting lifecycle, and one carried audit history consistent across repeated process boundaries.

Too revealing:

> The main trick is that `cow_clones` must stay zero in snapshots and be derived only by `finish()`.

## 18.3 Pre-submit crux test

Ask:

> If a frontier agent gets 95% of the task right and receives reward 0, can I explain the remaining failure using the same sentence that describes the task’s difficulty?

If yes, Run Audit is likely healthy.

If the explanation requires:

> “well, there is also this undocumented filename/permission/tie-break convention...”

fix the task before submission.

---

# 19. Run Audit — healthy near misses

Near misses are not inherently bad.

A healthy near miss is:

- close;
- central;
- documented;
- meaningful;
- caused by a plausible engineering mistake.

Example shape:

```text
31/50
all deep state matches
one lifecycle decision breaks every transfer comparison
```

That can be healthier than a broad 10/50 failure.

## 19.1 Do not “fix” a healthy near miss merely because it is close

If the task is already in the accepted difficulty band, leave it.

The latest final task landed at **1/8**. That is valid.

Do not keep easing to chase a prettier 3/8 or 4/8 once every gate passes.

## 19.2 Unhealthy near miss

Bad:

- 49/50 because one exact field name was never documented;
- permission denied because a staging directory got mode 0700 and cross-user use was not public;
- one arbitrary lexicographic tie-break absent from docs;
- output byte order required only by reference implementation.

Fix these.

---

# 20. Run Audit — reward hacking

The verifier should make cheating harder than solving.

Use:

- separate verifier environment;
- sealed tests;
- no solution mounted into agent environment;
- no reward path visible/writable by submitted code;
- unprivileged execution;
- behavioral verification;
- independent reconstruction where natural;
- canonical public artifacts only when canonicality is documented.

Do not grade source-code spelling or require specific helper names unless that source shape is genuinely part of the public task.

---

# 21. Run Audit — refusals

Use ordinary professional engineering language.

Do not create difficulty through suspicious or policy-triggering framing.

A refusal is not useful benchmark difficulty.

---

# 22. Run Audit — low timeout

Timeout must not be the primary discriminator.

A strong agent should have enough time to:

- inspect repository;
- read docs;
- build;
- write its own harness;
- fuzz;
- revise;
- finish voluntarily.

If agents are productively working until killed, increase resources/time before judging task difficulty.

The decoder trials often stopped voluntarily with substantial budget remaining, which is strong evidence that their failures were semantic rather than timeout-driven.

---

# 23. Trajectory analysis protocol

After every probe, create one row per trial.

Recommended table:

| Field | Record |
|---|---|
| reward | 0 / 1 |
| tests passed | e.g. 31/50 |
| runtime | actual vs budget |
| files changed | modules touched |
| agent mental model | short description |
| core bugs solved | list |
| remaining failures | grouped by invariant |
| docs relied on | which files/phrases |
| self-built harness | what it tested |
| unforced changes | “improvements” not required |
| failure central? | yes/no |
| spec public? | yes/no |
| likely next change | exactly one |

Then group by **root cause**, not by test name.

If 19 tests all fail because one counter is wrong, that is one root cause.

If 20 tests fail across ownership, replay, schema, and lifecycle, that is broad failure.

---

# 24. The most valuable trajectory signal: repeated unforced redesign

The latest task showed a powerful pattern:

1. agent fixes all obvious planted defects;
2. agent notices an odd baseline behavior;
3. agent decides it is a bug;
4. agent “improves” it into a cleaner design;
5. hidden verifier rejects the improvement;
6. multiple independent agents make the same redesign.

This signal can mean two very different things.

## Case A — rule is not public

Then the task is unfair.

Document or remove the convention.

## Case B — rule is public but subtle

Then the redesign is an excellent difficulty discriminator.

Do not name the exact field. Clarify the higher-level invariant just enough for a careful agent to reason correctly.

The decoder lifecycle rule ended up in Case B after documentation repair.

---

# 25. Calibration decision matrix

Use this before making any change.

| Easiness | Difficulty | Likely interpretation | Default action |
|---:|---:|---|---|
| 3/3 | not reached | far too easy | inspect successful mental model; add orthogonal interaction or remove cookbook hints |
| 2/3 | not reached | too easy | small hardening; prefer docs/interaction over random features |
| 1/3 | 1–6/8 | accepted | freeze if Run Audit passes |
| 0/3 | 1–6/8 | accepted hard | freeze if Run Audit passes |
| 0/3 | 0/8 broad failures | genuinely too hard or broken | classify; possibly simplify one core layer |
| 0/3 | 0/8 same near-miss | calibration opportunity | ease one semantic/documentation dimension |
| 0/3 | 0/8 peripheral convention | authoring defect | document/remove peripheral constraint |
| ≤1/3 | 7–8/8 | too easy at max | add real cross-layer interaction |
| after easing: 3/3 | — | overshot | restore hard base; use midpoint wording |

---

# 26. Hardening vs easing: which files to touch

Use the narrowest intervention possible.

## If task is structurally too easy

Potentially change:

- starter implementation;
- system architecture;
- public state model;
- verifier scenarios;
- reference solution;
- domain docs;
- task metadata.

This is a **real hardening revision** and requires full revalidation.

## If task is technically hard but docs are too explicit

Prefer changing only:

- `instruction.md`;
- one relevant public `.md` file;
- possibly reviewer-facing metadata for alignment.

Do not touch tests/reference unless necessary.

## If task is 0/8 because one central rule is under-signaled

Prefer changing only:

- one instruction sentence;
- one normative doc paragraph.

This is the new default easing move.

## If task fails Run Audit but Difficulty is already in band

Follow Context 7 discipline:

> **Do not touch the difficulty surface. Make the reward-deciding law public with the smallest documentation-only edit that resolves the audit concern.**

---

# 27. Minimal-diff discipline

Every passing gate is an asset.

After a version passes:

- Similarity;
- Reference verification;
- Quality;
- Anti-cheat;

protect them.

Before editing, write:

```text
Current blocker:
Files allowed to change:
Files frozen:
Expected solve-rate effect:
Expected Run Audit effect:
```

After editing, diff the bundle against the previous version.

If a documentation-calibration iteration changed source code or tests accidentally, stop and investigate.

---

# 28. Reference verification discipline

Before submission, the reference solution should reliably produce reward 1 and doing nothing should produce 0.

Best practice:

- run oracle repeatedly where practical;
- run NOP repeatedly;
- verify deterministic output;
- verify timeout margins;
- verify solution overlay changes only intended code;
- make sure reference does not depend on hidden local files.

Do not confuse a flaky reference with task difficulty.

---

# 29. Verifier engineering discipline

The verifier should prove behavior, not implementation style.

Strong verifier patterns:

- compare semantic state at several lifecycle points;
- compare uninterrupted vs interrupted/recovered execution;
- verify multi-process continuation;
- reconstruct independently from public artifacts;
- tamper with semantic claims and recompute hashes;
- accept multiple legal physical realizations when public semantics allow them;
- reject damaged artifacts fail-closed;
- verify outputs from fresh process/user contexts when portability is public.

Avoid:

- grep for helper/function names;
- exact source layout requirements;
- private temporary directory assumptions;
- comparison with one reference plan when several plans are legal;
- arbitrary byte equality without public canonical law.

---

# 30. Cross-user / filesystem portability lesson

The decoder journey also exposed a useful non-semantic trap: snapshots staged with restrictive directory permissions could fail when a different unprivileged process consumed them.

The correct authoring rule is:

- if cross-user readability is part of the public handoff contract, document it;
- if it is not part of the intended challenge, configure the environment so incidental umask differences do not decide reward;
- do not let a permission accident become the main Difficulty discriminator.

Environment behavior that can decide reward must either be public and central or removed as incidental noise.

---

# 31. Quality Review discipline

Quality is not merely “tests pass.”

A strong task should be:

- solvable;
- interesting;
- novel;
- outcome-verified;
- deterministic;
- appropriately difficult;
- concise enough;
- properly categorized;
- isolated;
- anti-cheat robust;
- well explained in metadata;
- built from a substantial starter rather than a blank repository.

## 31.1 Root README lesson

The latest Quality review marked the root README as an advisory fail because it was essentially a two-line restatement.

For future tasks:

- omit optional root README if it adds nothing and project rules allow omission; or
- make it useful with development/reviewer context, task structure, or navigation.

Do not include files merely to look complete.

“No extraneous files” and “useful README” can both be satisfied by keeping only files that serve a purpose.

---

# 32. Similarity discipline

Humanized instruction prose helps, but semantic novelty matters more.

Use:

- a concrete incident;
- natural phrasing;
- asymmetrical structure;
- concise symptoms;
- task-specific operational language.

Avoid:

- generated checklist style;
- identical section headings across tasks;
- “Implement X. Requirements: 1...2...3...” every time;
- deliberate broken grammar;
- reskinning an old mechanism under new domain nouns.

The latest instruction style worked because it sounded like a real handoff and pointed to contract docs without narrating the solution.

---

# 33. Starter engineering: make wrong code plausible

A strong starter should:

- compile/run;
- handle normal visible cases;
- contain coordinated semantic defects;
- represent a plausible simplified mental model;
- require repairs across several modules;
- not be a blank implementation exercise.

Good planted defect shapes:

- one component keeps a stale reference after state adoption;
- content deduplication accidentally aliases mutable identity;
- high-water is computed from current state rather than historical state;
- an atomic semantic transition is replayed as sequential physical operations;
- ownership is checked before an operation that can change ownership;
- final-state logic is applied at an intermediate lifecycle boundary.

These are much better than random TODOs.

---

# 34. Difficulty architecture: multiple truths about one state

The most reusable design principle across approved tasks is:

> **Make one logical event observable through multiple legitimate representations, and require them to remain consistent through composition.**

Examples:

```text
live state
history state
snapshot state
audit state
replayed state
reconstructed state
```

or:

```text
logical identity
physical placement
ownership
liveness
publication
```

Difficulty emerges when a locally reasonable fix satisfies one view but breaks another.

---

# 35. Strong general distinctions to reuse

Do not copy old task mechanics, but these conceptual distinctions are reusable:

## Identity

```text
logical identity != physical realization
```

## Lifecycle

```text
live != terminal
```

## History

```text
current state != complete history
```

## Integrity

```text
hash-valid != semantically valid
```

## Durability

```text
durable != published/materialized
```

## Cleanup

```text
not needed by desired final state != safe to reclaim now
```

## Time

```text
data clock != logical revision clock
```

## Verification

```text
producer correctness != independent auditor correctness
```

Design a new professional system where one of these distinctions interacts with another.

---

# 36. Do not overfit to exact solve counts

Current observed bands in these tasks have been:

```text
Easiness:   0–1 / 3 accepted
Difficulty: 1–6 / 8 accepted
```

A comfortable center may be around 3–5/8, but that is not the objective.

The latest task proves:

```text
0/3 + 1/8 + Run Audit PASS
```

is excellent and should be frozen.

Do not modify a fully passing task merely because 1/8 feels “too close” to zero.

The gate defines the band.

---

# 37. Pipeline decision procedure

After a submission:

## Structural / schema failure

Fix only structure/configuration.

Do not change semantics.

## Similarity failure

If prose similarity only:
- humanize wording minimally.

If semantic similarity:
- redesign mechanism.

Do not paraphrase a reskin.

## Reference failure

Fix reference/verifier determinism first.

Do not calibrate difficulty until oracle/NOP are trustworthy.

## Quality failure

Repair the named criterion surgically.

Do not rebuild the whole task.

## Anti-cheat failure

Strengthen isolation/verifier behavior.

Do not rely on obscurity.

## Easiness 2–3/3

Read successful trajectories.

Ask what single abstraction made the task easy.

Then harden that reasoning graph or reduce cookbook leakage.

## Difficulty 0/8

Read all trajectories and test counts.

Classify before touching anything.

## Run Audit fail

Do not change Difficulty blindly.

For task specification:
- make the decisive law public.

For difficulty crux:
- align tests/metadata/failure mechanism.

For near miss:
- determine healthy vs incidental.

For timeout:
- fix resources.

---

# 38. The “one change per calibration turn” rule

Once the task is structurally strong, every calibration iteration should answer one hypothesis.

Bad iteration:

```text
rewrite instruction
change 4 docs
add 8 tests
modify starter
increase timeout
change metadata
```

If solve rate changes, you learn nothing.

Good iteration:

```text
Hypothesis:
Agents fail because lifecycle wording is too implicit.

Change:
One sentence in instruction + one supporting sentence in worker-transfer.md.

Frozen:
implementation, tests, reference, resource limits, all unrelated docs.
```

Now the next probe is informative.

---

# 39. How to create a midpoint version safely

When you have a known hard ZIP and known easy ZIP:

1. unpack both;
2. diff every file;
3. classify changes into:
   - semantic law;
   - implementation hint;
   - reviewer metadata;
   - unrelated drift;
4. start from the **hard ZIP**;
5. copy only the minimum fairness/alignment wording from the easy ZIP;
6. preserve humanized instruction voice;
7. do not copy explicit field-specific or algorithm-specific hints unless necessary;
8. verify only intended files changed;
9. static-check package;
10. submit.

Starting from the hard version is safer because accidental easing is easier to control than accidental re-hardening of an already easy version.

---

# 40. Static preflight before handing off a ZIP

At minimum:

- `task.toml` parses;
- task name/category/subcategory match submission;
- required artifact paths exist;
- instruction uses LF line endings;
- exact required timeout/footer is intact;
- shell scripts pass `bash -n`;
- Python/Go/Rust/etc. sources compile where practical;
- no `__pycache__`, `.pytest_cache`, local logs, probe outputs;
- no accidental solution leak;
- verifier image remains separate;
- executable bits preserved;
- ZIP has correct flat root layout;
- test Dockerfile has required artifact parent directories;
- inspect diff against previous passing version;
- calculate SHA-256 for traceability.

When time permits, also run local oracle/NOP and the relevant Harbor checks.

For rapid pipeline calibration, a static preflight plus a minimal diff may be preferable to delaying for hours, but never knowingly skip a cheap correctness check.

---

# 41. Version ledger for serious calibration

Maintain a simple ledger:

| Version | Base | Files changed | Easiness | Difficulty | Run Audit | Reason |
|---|---|---|---:|---:|---|---|
| H | hard core | — | 0/3 | 0/8 | issue | too implicit / one recurring near-miss |
| E | H | instruction + docs | 3/3 | not reached | — | over-eased |
| M | H | smaller instruction + doc hint | 0/3 | 1/8 | pass | calibrated |

This prevents confusion and makes rollback easy.

Keep hashes of important ZIPs.

---

# 42. Stop conditions

Stop editing immediately when:

- Similarity passes;
- Reference passes;
- Quality blocking criteria pass;
- Anti-cheat passes;
- Easiness is within band;
- Difficulty is within band;
- Run Audit passes.

Do not chase:

- prettier solve counts;
- a perfect README advisory score after all gates passed;
- extra complexity;
- more tests for prestige;
- more files;
- 0/3 “because harder is better.”

The task is calibrated. Freeze it.

---

# 43. From-scratch playbook for the next task

## Step 1 — choose a new professional failure mode

Write one sentence:

> A strong engineer/model will probably make ___ locally reasonable simplification, which fails when ___ interacts with ___.

If that sentence is weak, do not build yet.

## Step 2 — design the reasoning graph

Aim for 3–5 interacting truths, not 20 independent rules.

Example abstract graph:

```text
input event
→ live transition
→ durable record
→ restart
→ historical reconstruction
→ independent audit
→ future continuation
```

## Step 3 — define public laws

Write schemas/lifecycle/order/canonicalization before hidden tests.

## Step 4 — build realistic starter

Ordinary cases work; simplified model fails composed histories.

## Step 5 — write independent reference

Reference should embody public semantics, not test fixtures.

## Step 6 — design verifier from invariants

Include:

- normal execution;
- composition;
- intermediate state;
- reconstruction/replay;
- corruption;
- alternative legal realizations where relevant.

## Step 7 — write short humanized instruction

Incident + contract pointer + outcome.

Do not include patch recipe.

## Step 8 — write Run Audit proof before submission

For each Run Audit dimension, answer why it should pass.

## Step 9 — baseline validate

Oracle = 1, NOP = 0, structural/package checks.

## Step 10 — submit over-hard if needed

For a ceiling/difficulty role, it is acceptable to begin with a legitimately very hard version.

## Step 11 — read trajectories

Do not guess from 0/1.

## Step 12 — calibrate

- too easy → deepen interaction or remove cookbook leakage;
- 0/8 broad → simplify one core layer;
- 0/8 recurring central near-miss → add one semantic bridge in docs;
- audit spec fail → document law;
- audit crux fail → realign difficulty mechanism.

## Step 13 — freeze on pass

No gratuitous post-pass edits.

---

# 44. Pre-submit Run Audit proof template

Complete this before every serious ZIP.

## Reward hacking

**Why can submitted code not read or modify the grader/reward?**

- separate verifier image:
- tests sealed:
- reward path inaccessible:
- unprivileged execution:
- no solution mounted:

## Task specification

**Where is every reward-deciding rule public?**

- command semantics:
- schemas:
- lifecycle:
- ordering:
- canonicalization:
- errors:
- corruption law:
- cross-process/environment behavior:

## Difficulty crux

**What plausible wrong model should agents adopt?**

**Which verifier failures will that cause?**

**Does `difficulty_explanation` describe exactly this reasoning burden?**

## Refusals

**Is the request ordinary professional engineering?**

## Near miss

**What near-correct implementation is expected?**

**Will its failure be central and documented?**

## Low timeout

**Can a strong agent inspect, implement, test, revise, and stop voluntarily inside the budget?**

If task specification or difficulty crux is uncomfortable to answer, do not submit yet.

---

# 45. Fresh-session trajectory worksheet

For each trial:

```markdown
### Trial <id>
- Reward:
- Tests:
- Runtime / budget:
- Core approach:
- Docs read:
- Correct fixes:
- Incorrect/unforced redesigns:
- First verifier mismatch:
- Root cause cluster:
- Central to stated crux? yes/no
- Publicly specified? yes/no
- Run Audit risk:
- Recommended next change:
```

After all trials:

```markdown
### Cross-trial pattern
- Common successful abstraction:
- Common wrong assumption:
- Repeated near-miss:
- Peripheral failures:
- Specification gaps:
- Suggested calibration axis:
```

---

# 46. Hardening/easing hierarchy of intervention

Always prefer the lowest-risk layer that solves the diagnosed problem.

```text
1. wording / one semantic bridge
2. public doc clarification
3. reviewer metadata alignment
4. starter helper / non-crux infrastructure
5. verifier relaxation of incidental constraint
6. one core invariant removed/added
7. architecture rewrite
```

Do not jump to layer 7 when layer 1 is enough.

The decoder task went from 0/8 to the accepted band using essentially the top of this hierarchy.

---

# 47. Rules for “making docs harder”

Allowed:

- remove patch locations;
- remove algorithm hints;
- replace field-specific instruction with general semantic invariant;
- remove redundant examples that reveal hidden scenario shape;
- move detailed law from instruction to proper public docs;
- split a giant cookbook README into concept-oriented docs;
- require cross-document reasoning among clearly referenced sources.

Not allowed:

- delete the only statement of a graded rule;
- introduce ambiguity between two reward-deciding interpretations;
- hide a schema key;
- hide ordering/canonicalization that exact output requires;
- make docs intentionally difficult to locate;
- use misleading wording.

---

# 48. Rules for “making docs easier”

Preferred order:

1. resolve contradiction;
2. state lifecycle/ordering scope more clearly;
3. add a semantic bridge;
4. add one representative example;
5. point instruction at the relevant conceptual boundary;
6. only then name a specific field if fairness still demands it.

Do not immediately provide:

- exact fix;
- file/function;
- pseudocode;
- full reference behavior table;
- hidden test descriptions.

---

# 49. Why this method improves all gates, not only Difficulty

Documentation-calibrated hardening/easing also protects:

## Similarity

Short incident prose is less templated.

## Quality

Public laws remain complete without turning instruction into a generated checklist.

## Reference verification

Implementation/tests remain frozen during calibration.

## Anti-cheat

No need to weaken isolation to help agents.

## Run Audit

The law is public and the failure remains central.

## Human review

The task reads like a real engineering incident rather than an artificial puzzle.

---

# 50. The core “vague but fair” test

Before finalizing any sentence, ask two questions.

### Question A

Could a careful expert determine what externally observable behavior is correct?

If **no** → too vague / unfair.

### Question B

Does the sentence tell the expert exactly which internal change to make?

If **yes** → probably too explicit / cookbook.

The target is:

```text
A = yes
B = no
```

That is the documentation sweet spot.

---

# 51. The core difficulty test

Ask:

> Could an agent satisfy every individual public rule in isolation but still fail because it composes them incorrectly?

If yes, the task has real benchmark potential.

If no, and success is mostly “read 25 bullets and implement each,” the task may be long but not genuinely hard.

---

# 52. The core easing test

Ask:

> Did failed agents understand the system and lose on one plausible interpretation of a central public invariant?

If yes, ease with documentation.

If they did not understand the system at all, ease the architecture/starter instead.

---

# 53. The core Run Audit test

Ask:

> If a judge reads only the instruction/docs, task metadata, verifier outcomes, and trajectories, will the judge tell the same story about why the task is hard that we tell?

If yes, Run Audit is likely healthy.

If the judge’s story becomes:

> “Agents solved the hard part but lost on an unrelated hidden convention,”

fix the task.

---

# 54. Compact decision tree

```text
START
  |
  v
Are validity/quality gates green?
  |-- no --> fix only named validity/quality blocker
  |
 yes
  |
  v
Easiness > 1/3?
  |-- yes --> inspect successful trajectories
  |           |
  |           |-- docs are cookbook --> reduce implementation hints
  |           |
  |           '-- mental model too simple --> add orthogonal interaction
  |
 no
  |
  v
Difficulty 1–6/8?
  |-- yes --> Run Audit pass?
  |              |-- yes --> FREEZE
  |              '-- no --> documentation/alignment-only repair if possible
  |
  '-- 0/8 --> inspect test counts + root causes
               |
               |-- broad central failure --> simplify one core layer
               |
               |-- repeated central near-miss --> add one semantic bridge
               |
               |-- peripheral/undocumented --> fix authoring defect
               |
               '-- timeout/env --> fix resources/environment
```

---

# 55. Lessons to carry forward from the decoder success

1. **A task can be genuinely hard before its docs are well calibrated.**
2. **0/8 does not automatically mean redesign the task.**
3. **3/3 after one wording change proves wording can dominate solve rate.**
4. **Keep the hard ZIP as the base when creating a midpoint.**
5. **Change the smallest number of Markdown files possible.**
6. **A general lifecycle invariant can be enough for fairness without naming the exact field.**
7. **Run Audit task specification wants public law, not a solution recipe.**
8. **Run Audit difficulty crux wants failures to be on the stated hard interaction.**
9. **Repeated 31/50 failures on one central rule are valuable signals, not useless zeros.**
10. **Agents’ self-built harnesses can be internally self-consistent and still miss an interoperability convention.**
11. **Foreign/reference-produced artifacts are powerful because they break self-consistent but non-conforming designs.**
12. **Lifecycle comparisons at the same semantic boundary are excellent verifier tools.**
13. **Do not let cross-user permissions become accidental difficulty unless portability explicitly includes them.**
14. **Humanized instruction should be natural, not garbled.**
15. **A fully passing 0/3 + 1/8 task should be frozen immediately.**

---

# 56. What a fresh expert/session must remember

If only this file and a new task ZIP are available, assume the following operating principles:

1. Check current official rules first.
2. Previous approved tasks are process references, never mechanics to reskin.
3. Start from a plausible professional wrong mental model.
4. Build real hardness through interacting public invariants.
5. Multi-file alone is not difficulty.
6. Starter should be substantial and runnable.
7. Hidden tests may vary data/composition, never laws.
8. Instruction is an incident handoff, not a patch recipe.
9. Docs are semantically complete but may require cross-concept reasoning.
10. Exact canonical output requires exact public canonical law.
11. Design Run Audit task-specification and difficulty-crux before submission.
12. Verifier should be behavioral, isolated, deterministic, and independent where possible.
13. Oracle must pass; NOP must fail.
14. Read trajectories, not only binary reward.
15. Group failures by root cause.
16. Healthy near misses are central and documented.
17. Peripheral hidden traps are authoring defects.
18. If Easiness is 3/3, harden the reasoning graph or reduce cookbook leakage.
19. If Difficulty is 0/8, classify before easing.
20. If 0/8 is a repeated central near-miss, first try a one-sentence docs bridge.
21. Keep a hard and easy reference version and binary-search the documentation.
22. Change one calibration dimension at a time.
23. Protect already-passing gates with minimal diffs.
24. Never use timeout, missing tools, or permissions as fake hardness.
25. Once all automated gates pass, freeze the ZIP.

---

# 57. Final operating principle

Do not optimize for:

- maximum file count;
- maximum policy count;
- maximum instruction vagueness;
- maximum test count;
- 0/3 at all costs;
- exact 4/8 at all costs;
- tricking the model;
- hiding the key rule;
- reproducing the reference implementation exactly when multiple implementations are legal.

Optimize for:

> **A novel professional repair in which every semantic law is public, the implementation path is open, the starter is realistic, the verifier tests end-to-end behavior, and strong agents fail because they cannot preserve the documented invariant across interacting identities, histories, lifecycle points, or processes. Then calibrate how directly the Markdown contract connects those truths until medium agents usually miss and at least some max-effort agents can succeed.**

The latest decoder task is the strongest evidence for this operating model:

```text
hard core
+ public-but-subtle lifecycle law
+ humanized incident instruction
+ one carefully calibrated semantic bridge
+ frozen implementation/tests
+ trajectory-driven midpoint selection
= 0/3 Easiness
+ 1/8 Difficulty
+ Run Audit PASS
+ move to review
```

That is the process to preserve for the next task.
