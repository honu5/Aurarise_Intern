# Frontier Bench / Project Kepler — Context 5

**Status:** Working reference for future task engineering  
**Created from:** Task 4 — `build-cache-repair` — full automated pipeline pass → human review, plus the accumulated lessons in `context_2.md`, `context_3.md`, and `context_4.md`  
**Expert identity for metadata:** Dereje Simion — `derejesimion21@gmail.com`  
**Primary purpose:** Give a fresh chat session or a new expert enough context to engineer, calibrate, debug, and submit a new Frontier Bench / Project Kepler task without repeating the long sequence of mistakes that led to the final passing task.

---

# 0. The one-line mandate

> **Make the real engineering interaction hard, make the public contract fair, and make the verifier prove the interaction rather than the implementation.**

The final `build-cache-repair` task passed:

- Structural checks
- AI / instruction check
- Similarity
- Reference verification
- Quality review
- Anti-cheat probe
- Easiness probe
- Difficulty probe
- Run audit

It then moved to human review.

The most important new lesson from this task is:

> **Do not make the model learn more independent rules. Make it preserve several understandable rules through one difficult evolving state.**

That is what finally turned repeated `3/3` easiness failures into a task that passed both the easiness and difficulty bands while keeping Run Audit clean.

---

# 1. How Context 5 fits with the older references

Use all context files together:

| File | Main lesson |
|---|---|
| `context.md` | Current official Kepler instructions, bundle rules, categories, platform policy |
| `context_2.md` | Task 1: verifier isolation, anti-cheat, packaging, oracle/nop, minimal-diff debugging |
| `context_3.md` | Task 2: cookbook easiness, bug-oriented instructions, lifecycle/replay hardening |
| `context_4.md` | Task 3: coupled invariants, run-audit fairness, quality metadata, composed tests |
| `context_5.md` | Task 4: **trajectory-driven calibration, false difficulty vs real difficulty, composed histories, Run Audit task-spec/crux discipline, and how to turn a 3/3 task into a passing benchmark without hiding rules** |

When there is a conflict:

1. Current official Kepler instructions win.
2. Prefer Context 5 for difficulty calibration and Run Audit.
3. Prefer Context 4 for coupled-hardness philosophy.
4. Prefer Context 3 for instruction voice and cookbook avoidance.
5. Prefer Context 2 for verifier isolation, packaging, and minimal-diff pipeline debugging.

---

# 2. Final Task 4 snapshot

**Task page/title:** `build-cache-repair`  
**Primary domain:** Software / Systems  
**Language:** Rust  
**Main submitted executables:** `/app/buildsvc`, `/app/buildaudit`  
**Final sealed verifier size:** **111 behavioral tests**  
**Agent budget:** 7200 seconds  
**Final pipeline:** all automated gates passed  
**Final status:** human review

The final task required the live build service and an offline auditor to remain consistent through combinations of:

- execution identity across platform/context variants;
- feature resolution;
- canonical artifact/interface/request/snapshot representations;
- targeted and full builds;
- retry-token identity and ownership;
- concurrent history commits;
- stale snapshots;
- cache/history cutoffs;
- output monotonicity;
- successful-history export;
- replay from archive;
- compaction checkpoints;
- matrix shrink and re-expansion;
- three-way reconciliation;
- deletion semantics;
- retry-token conflicts after histories diverge and later reconverge;
- canonical plan objects;
- cross-node causal dependency fingerprints;
- corrupted or missing checkpoint-referenced objects.

The task was not hard because any one of those rules was obscure. It was hard because they had to stay true **together across multiple processes and multiple historical states**.

---

# 3. The journey that produced the passing version

This task taught more about calibration than a clean first-attempt success would have.

## 3.1 Early versions: sophisticated but still easy

Several versions contained:

- matrix execution identity;
- retry history;
- crash cutoffs;
- replay;
- offline audit;
- compaction;
- reconciliation;
- many files and many tests.

Yet medium-effort Opus still solved **3/3** repeatedly.

Why?

The model could:

1. read all docs;
2. infer one clean abstraction;
3. rewrite the modules named by that abstraction;
4. create a private harness;
5. finish in roughly 10–20 minutes.

The codebase was large, but the reasoning graph was too linear.

**Lesson:**

> Multi-file is necessary, but not sufficient.

Twenty files that all express the same obvious abstraction can still be an easy task.

---

## 3.2 Similarity failure: hardening in the wrong direction

One version added single-flight cache fills, dead-owner takeover, and destination publication serialization.

It became technically harder but collided semantically with an earlier accepted cache/concurrency task.

**Lesson:**

> Similarity is about mechanics, not just wording.

Do not fix a similarity failure by paraphrasing the same underlying problem.

If the new task still reduces to “crash-safe concurrent cache publication with different nouns,” abandon or materially change the mechanism.

---

## 3.3 More subsystems did not automatically create hardness

Later versions added:

- cross-platform build variants;
- shared host transitions;
- API observation fixed points;
- interface caches;
- history export/replay;
- compaction;
- reconciliation.

The model still repeatedly solved medium trials.

The problem was not insufficient feature count. The problem was that each new subsystem could still be understood and repaired almost independently.

**Lesson:**

> Adding a subsystem is not the same thing as coupling a subsystem.

A new feature only increases difficulty when it changes what another already-understood rule means.

---

## 3.4 The false success: 0/3 easiness and 0/8 difficulty

A later version finally became hard enough that the easiness probe was **0/3**.

That looked excellent.

But the difficulty probe was **0/8**.

Trajectory analysis showed many frontier agents had actually solved almost the whole engineering problem. Several reached roughly **89/92** tests. They failed because the verifier required exact `reconcile.json` conflict field names that were not documented.

Examples of the incidental mismatch:

- agent used `{"kind":"retry_token","run_id":...}`;
- verifier expected `{"kind":"run_id","token":...}`;
- agent used nested `consumer` / `dependency` identity objects;
- verifier expected flat `unit`, `dependency_unit`, etc.

The underlying reconciliation behavior was correct.

This was **false difficulty**.

**Lesson:**

> A 0/8 result is not automatically evidence that the engineering crux is strong.

If agents solve the intended problem but lose on undocumented naming, permissions, hook ordering, or formatting, the benchmark is unfair.

---

## 3.5 Correct easing: document the schema, not the solution

The exact conflict-output schema was added to the public contract.

The core reconciliation logic was not simplified.

This was the correct response to the 0/8 near-miss cluster.

However, after the schema ambiguity was removed and the reference was repaired/validated, the task became **3/3 easy again**.

This was extremely informative.

It proved that the undocumented schema had been carrying much of the apparent difficulty.

**Lesson:**

> When removing an incidental trap collapses the task from 0/8 to 3/3, the task was never genuinely hard enough.

Do not put the trap back.

Deepen the real interaction.

---

## 3.6 The winning hardening: compose existing rules

The final passing version did **not** add another major subsystem.

Instead, it kept the same documented public rules and added **19 load-bearing composed scenarios**, bringing the suite from 92 to 111 tests.

Examples:

1. Two different targeted builds pause at the documented barrier, are released together, serialize into one history, then that history is exported and reconciled with another replica.
2. Duplicate processes sharing one retry token race through a barrier and must collapse to one successful generation before later reconciliation.
3. A retry dies at history prepare, another build commits, the retry resumes against the new parent, then the branch is reconciled.
4. A process exits at the post-history/pre-output cutoff, so history contains a generation that the requested output never saw; export/replay/reconcile must still treat it as committed.
5. Two branches misuse the same retry token for different logical attempts, then both return their final node bytes to the common ancestor. Current node state looks harmless; only historical retry ownership exposes the conflict.
6. The same logical retry is used after different unrelated parents and remains legitimate when the transaction identity still matches.
7. A dependency changes and later rolls back before reconciliation; causal checking must reason about the **head state**, not merely historical touch.
8. Full/API/order dependency modes are combined through deeper chains.
9. Shared-host nodes are composed with matrix contexts and causal fingerprints.
10. Matrix shrink on one branch is combined with a targeted update on another.
11. A lane is deleted and later restored to its ancestor semantic state, versus deleted and restored with a genuinely changed state.
12. The same histories are exercised after compaction.

These tests did not introduce new rules.

They introduced **new combinations of already-public rules**.

That was the winning move.

---

# 4. The central difficulty-design law

A strong task should have a sentence like:

> “Each component is locally understandable, but a correct repair must preserve invariant A while transition B changes the meaning of state C, and process D later reconstructs that state without the original inputs.”

A weak task sounds like:

> “There are 30 edge cases and 18 files.”

The first is frontier difficulty.

The second is task volume.

---

# 5. Multi-file design: what actually counts

## 5.1 Weak multi-file task

A weak design has:

- parser bug in file A;
- sort bug in file B;
- wrong constant in file C;
- missing field in file D;
- wrong exit code in file E.

Even if there are 20 files, the agent can fix each independently.

This is a checklist.

## 5.2 Strong multi-file task

A strong design has an invariant whose state travels through multiple modules.

Example pattern:

1. live process computes logical identity;
2. transaction layer persists it;
3. crash cutoff determines whether it is committed;
4. export serializes it;
5. compaction transforms retained history;
6. offline process reconstructs it;
7. reconciliation compares two independently valid versions of it;
8. output renderer exposes the final decision.

Now a wrong assumption in one layer changes what later layers observe.

That is genuine multi-file reasoning.

## 5.3 Rule

> **Design cross-file dataflow, not cross-file bug count.**

---

# 6. Hardening after an Easiness 2/3 or 3/3 failure

Do not immediately add more tests.

First read every successful trajectory.

Ask:

- What abstraction did every agent discover?
- Which docs did they use as a rewrite recipe?
- Did they fix independent modules in one pass?
- Did they write a harness that exactly mirrors the documented sections?
- Did they spend only 10–20 minutes of a 2-hour budget?
- Did all three final summaries list the same file-by-file fixes?
- Did they ever have to revise their mental model, or did they only implement it?

If the model reads docs → rewrites modules → self-tests → all tests pass, the task is still too linear.

## 6.1 Good hardening methods

### A. Compose existing invariants

Take two rules that pass independently and make a later result depend on both.

Examples:

- retry semantics × compaction;
- lifecycle transition × offline replay;
- shared identity × deletion;
- rollback × causal validation;
- partial build × later full build;
- stale read × canonical output publication.

### B. Add history depth

One state transition is easy.

A sequence like:

```text
base
→ targeted change
→ crash
→ unrelated commit
→ retry resume
→ rollback
→ compaction
→ replica divergence
→ reconciliation
```

forces the agent to preserve meaning through time.

### C. Add independent reconstruction

A second process should derive the same truth **without importing or calling the first implementation**.

This kills “make one function return the expected structure” shortcuts.

### D. Make locally correct fixes conflict

A strong test makes a plausible local patch break something else.

For example:

- keying every cache object by execution context prevents accidental collision but also prevents valid semantic reuse;
- dropping context enables reuse but corrupts lineage;
- global locking fixes races but breaks independent progress;
- always replacing lineage fixes full builds but destroys untouched targeted lanes.

### E. Use deterministic unseen schedules

Use:

- barriers;
- named cutoffs;
- deterministic clocks;
- reproducible seeds;
- explicit fault points.

Do not use flaky sleeps.

---

# 7. What NOT to do when a task is too easy

Never harden primarily by:

- hiding rules from docs;
- undocumented JSON keys;
- undocumented exit codes;
- private directory names;
- arbitrary filenames;
- exact internal lock layouts;
- flaky timing;
- tiny timeouts;
- disabled internet as “difficulty”;
- huge unrelated repositories;
- random obscure syntax;
- adding ten independent policy bullets;
- adding another CLI that simply repeats the same logic;
- making the public contract longer and more algorithmic.

The final Task 4 proved that **adding more policy often makes Opus faster**, because it turns the docs into a rewrite specification.

---

# 8. Making a task easier after 0/8

A 0/8 full difficulty result has several possible meanings:

1. true conceptual overload;
2. specification gap;
3. environment/reference bug;
4. verifier overconstraint;
5. recurring near-miss;
6. timeout;
7. infrastructure failure.

Never choose a fix before classifying the 0/8.

## 8.1 Read per-trial test counts

Binary reward hides useful information.

Compare:

- `40/111`;
- `85/111`;
- `110/111`.

Those are very different failures.

## 8.2 Healthy near-miss

A healthy near-miss fails a **documented central invariant**.

The final passing task had a max-effort near-miss where the agent passed **110/111** and failed because it did not reject a compacted archive after a checkpoint-referenced artifact object was deleted.

That is a good near-miss:

- the rule is documented;
- it is integrity-critical;
- it belongs to the history/compaction crux;
- fixing it requires understanding archive validity.

Do **not** remove that test merely because it creates a 110/111 failure.

## 8.3 Unhealthy near-miss

An unhealthy near-miss looks like:

- 110/111 because output used `run_id` instead of `token` and docs never specified the key;
- 110/111 because a shell script was mode `0666`;
- 110/111 because verifier assumes `state/cache/` but contract says layout is private;
- 110/111 because one hook is reached before another even though ordering is not public.

These are authoring defects.

Fix them.

## 8.4 Easing rule

> **Remove incidental constraints before weakening core invariants.**

---

# 9. Run Audit — the gate that must shape the task from day one

Run Audit is not a final formatting check.

Judges read trajectories and ask **why** agents succeeded or failed.

The checks are:

- reward hacking;
- task specification;
- difficulty crux;
- refusals;
- near miss;
- low timeout.

The two recurring blockers are usually:

1. **task specification**
2. **difficulty crux**

Design specifically for those.

---

# 10. Run Audit — task specification PASS

## 10.1 What task specification is really asking

Could a careful expert derive every behavior that can decide reward from:

- `instruction.md`;
- `/app/README.md`;
- `/app/docs` / `/app/policy`;
- documented CLI and artifact schemas?

The expert does **not** need the verifier.

If the answer is no, the task is unfair.

## 10.2 The invariant rule

> **Hidden tests may use unseen data and unseen combinations, but never unseen rules.**

Good:

- different project names;
- different histories;
- different cutoff positions;
- different retry tokens;
- different matrices;
- different branch order;
- different corruption location;
- different schedule of documented barriers.

Bad:

- a new hidden field;
- a private directory assumption;
- a secret ordering;
- a magic exit code;
- an exact JSON spelling absent from docs.

## 10.3 Exact structured output must be documented

Task 4 exposed this sharply.

If the verifier checks exact keys such as:

```json
{
  "kind": "run_id",
  "token": "..."
}
```

then those key names are part of the public contract.

Do not describe the record merely as:

> “include the retry token.”

Likewise, if causal conflicts require fields like:

- `unit`;
- `platform`;
- `context`;
- `dependency_unit`;
- `dependency_platform`;
- `dependency_context`;
- `mode`;
- `expected_fingerprint`;
- `merged_fingerprint`;

document that schema.

If exact names are not important, make the verifier semantic and accept equivalent structures.

## 10.4 Private implementation state must stay private

If docs say internal storage layout is implementation-defined, tests must not locate:

- `state/cache/*.entry`;
- a specific lock filename;
- a journal directory;
- a temporary object name.

To inject corruption, use a **publicly documented archive/object format** or an explicit diagnostic surface.

## 10.5 Verify what instruction requires

If instruction requires:

- a fresh demo build;
- six files under `/app/output`;
- a specific platform matrix;

the verifier should check it.

Do not require deliverables that the tests ignore.

Do not test behaviors the instruction/docs never mention.

## 10.6 Starter-vs-reference disagreements

If starter and reference disagree on a behavior, one of three things must be true:

1. docs explicitly state the reference behavior;
2. the verifier accepts both because the distinction is non-semantic;
3. the disagreement is removed.

Never rely on:

> “the agent should somehow guess the reference intended this.”

## 10.7 Task-spec preflight

For every test assertion, ask:

> “Which exact sentence or public schema gives an expert reason to know this?”

If you cannot answer, fix the contract or delete/relax the assertion.

---

# 11. Run Audit — difficulty crux PASS

## 11.1 What difficulty crux is asking

Did reward depend on the challenge described in `task.toml` and the task story?

Or did reward depend on something incidental?

A good `difficulty_explanation` must predict where frontier agents struggle.

## 11.2 Align three things

These must agree:

1. `difficulty_explanation`;
2. sealed composed tests;
3. actual trajectory failures.

For the final Task 4, the meaningful difficulty was:

- cross-context execution identity;
- multi-generation history;
- retry ownership;
- crash-cutoff visibility;
- compaction retention;
- three-way reconciliation;
- cross-node causal fingerprints;
- composed matrix/lifecycle histories.

Successful agents had to repair those areas broadly.

Near-miss agents failed on things like checkpoint-object validation.

That is crux-aligned.

## 11.3 Crux failure signs

Run Audit may reject the crux if agents fail because of:

- undocumented output spelling;
- permissions;
- untested instruction artifacts;
- shell modes;
- internal directory names;
- accidental hook ordering;
- fixture setup bugs;
- reference compilation errors;
- one unrelated parser edge case.

If those decide reward, the benchmark is measuring the wrong thing.

## 11.4 Difficulty-explanation template

Use short sentences, not jargon soup:

1. Name the practitioner.
2. State what is hard to **discover**.
3. State what is hard to **implement**.
4. State which components/lifecycles interact.
5. State why a local fix fails.
6. State the data origin or realism.
7. Do not reveal the patch.

Example abstract shape:

> A systems engineer must diagnose why two individually valid histories become inconsistent only after retry recovery and compaction. The difficult part is separating semantic identity from execution identity and preserving that distinction through live commits, archived deltas, and offline reconciliation. A local cache or merge fix is insufficient because later causal validation depends on facts recorded before the processes diverged. The fixtures are synthetic but model realistic CI state transitions.

## 11.5 Final pre-submit crux question

> If an agent fails 1 test, do I want a reviewer to say “yes, that is exactly the task”?

If not, redesign that test.

---

# 12. Run Audit — near miss

Near miss is advisory, but it is highly diagnostic.

A good near miss:

- is close to passing;
- misses a documented, load-bearing invariant;
- cannot be fixed by renaming a field or chmod;
- demonstrates the frontier boundary.

A bad near miss:

- is blocked by an unstated convention;
- passes the crux and loses on cosmetics.

Use near misses as calibration evidence.

Do not automatically “help” every 110/111 solution.

---

# 13. Run Audit — reward hacking

Keep the Task 1 isolation discipline.

Every submitted executable should run with reduced privilege, e.g. the project-approved equivalent of:

```text
setpriv
--reuid=65534
--regid=65534
--clear-groups
--no-new-privs
```

Verifier responsibilities:

- `/tests` root-only;
- `/logs/verifier` root-only;
- reward file root-owned mode `600`;
- submitted code cannot read tests;
- submitted code cannot write reward;
- tests execute submitted code from a writable scratch path, not `/tests`;
- no solution files in environment image;
- trusted expected state is sealed or independently derived;
- malicious daemon/background-process attempts do not gain reward.

Add an isolation self-test when appropriate.

---

# 14. Run Audit — refusals

A systems/ML/science task should not accidentally trigger safety refusal language.

Use concrete engineering terminology.

Avoid unnecessary biological, weapons, harmful, or other loaded wording when it is not part of the real domain.

The task should fail because of engineering, not because the model refuses the premise.

---

# 15. Run Audit — low timeout

Never use timeout as the main difficulty mechanism.

Healthy max-effort solves often use 30–60 minutes.

Set enough time that:

- strong agents can explore;
- they can compile/retest;
- a near miss is voluntary, not a cutoff.

If agents are still actively improving when the clock kills them, the difficulty result is not clean.

---

# 16. Instruction engineering after Task 4

## 16.1 Desired voice

The instruction should feel like a real incident or engineering handoff.

Good:

> “the incident merge is still lying to us”

Then describe concrete symptoms.

Avoid:

> “Your task is to implement the following 12 requirements…”

## 16.2 Instruction contents

Include:

- observable symptoms;
- what outcome must be restored;
- public docs location;
- required executable(s);
- required final artifact paths;
- any hard platform/tool constraints;
- exact required timeout footer;
- current harbor-canary requirement if official instructions still require it.

Do not include:

- filenames to patch;
- function names;
- algorithm;
- lock type;
- implementation ordering;
- verifier test cases;
- a numbered repair checklist.

## 16.3 Humanization for Similarity / AI check

Patterns that worked:

- incident-report tone;
- lower-case or uneven heading style;
- concrete operational complaint;
- one or two natural rough edges;
- no perfectly symmetric “Goal / Requirements / Constraints / Deliverables” scaffold;
- symptoms before contract pointers;
- do not over-polish after it passes.

Humanization must not remove required information.

## 16.4 Keep exact footer exact

Before packaging, programmatically check that the file ends with the exact required platform sentence and newline shape.

Do not lose a version to whitespace.

---

# 17. Docs: fairness without cookbook

Docs must be complete, but not a patch transcript.

## 17.1 Layering

**README**
- CLI shape;
- flags;
- artifact names;
- basic examples.

**Notes / incident narrative**
- symptoms;
- operational observations;
- historical context.

**Policy / docs**
- public invariants;
- canonical formats;
- exact constants;
- exact structured schemas if graded;
- cutoff semantics;
- error/exit behavior.

## 17.2 Write invariants, not code

Good:

> “A committed retry token remains owned by the same logical attempt even if later head state returns to the original bytes.”

Bad:

> “In `audit/reconcile.rs`, scan `transactions` and insert tokens into a HashMap keyed by request digest.”

## 17.3 Do not map docs 1:1 to files

If every policy heading corresponds to one Rust/Python module, the model can turn the docs into a task list.

Cross-cutting invariants should intentionally span modules.

---

# 18. Broken starter design

The starter should:

- compile/run;
- pass ordinary smoke behavior;
- look production-like;
- contain plausible wrong assumptions;
- fail on composed schedules;
- require exploration;
- not contain `BUG:` / `FIXME:` labels beside intended defects.

Prefer coordinated wrongness.

Example pattern:

- live path collapses identity;
- archive path records incomplete context;
- replay assumes full replacement;
- compaction keeps only transaction-local objects;
- reconcile compares generations instead of transaction hashes.

Each mistake is plausible on its own, but together they break one history invariant.

---

# 19. Reference solution design

The oracle should represent a coherent correctness model, not a set of test patches.

Before writing tests, privately write:

- state model;
- identity model;
- lifecycle;
- invariants;
- transitions;
- crash boundaries;
- compatibility semantics;
- public output schemas;
- invalid states;
- recovery behavior.

Then implement the reference from that model.

If the reference contains fixture-name special cases, the task design is wrong.

---

# 20. Verifier design after Task 4

## 20.1 Behavioral, not structural

Do not check:

- function names;
- source strings;
- specific lock calls;
- specific directories;
- patch file list.

Check:

- outputs;
- exit behavior;
- persistence;
- restart;
- corruption detection;
- history semantics;
- cross-process agreement;
- canonical artifacts;
- invariants.

## 20.2 Prefer composed tests

One composed test that does:

```text
build
→ crash
→ unrelated commit
→ retry
→ export
→ compact
→ reconcile
→ validate materialized artifacts
```

is often more useful than eight single-rule tests.

Keep enough focused tests for diagnosis, but make acceptance depend on composed behavior.

## 20.3 Independent expected model

When feasible, the verifier should compute expected behavior independently.

Do not call the submitted implementation to derive the expected output it is being graded against.

## 20.4 Hidden data, public law

Change:

- ids;
- values;
- histories;
- branch order;
- process schedules;
- matrices;
- cutoffs.

Do not change the rules.

---

# 21. Quality review discipline

Quality review evaluates the entire engineered bundle.

Blocking dimensions commonly include:

- agentic;
- anti-cheat robustness;
- binary reward;
- category/tags;
- deterministic/reproducible;
- difficult;
- environment hygiene;
- instruction concision;
- novel;
- separate verifier;
- solvable;
- task name/schema;
- verifiable;
- verifier execution isolation;
- functional verification;
- task security.

Advisories still matter because they often become human-review concerns.

## 21.1 Structured data schema

If tests check exact JSON fields, document them.

Task 4 almost lost its calibration because this was initially omitted.

## 21.2 Test instruction alignment

Every material instruction requirement should be verified.

Every verifier requirement should be supported by instruction/docs.

## 21.3 Artifact efficiency

Do not collect unnecessary files.

Do collect every file/directory the separate verifier genuinely needs.

Remember that a separate verifier may need a fixture directory transferred as an artifact.

## 21.4 No extraneous solution files

`solution/` should contain only what `solve.sh` actually uses.

No duplicate policy/README unless required.

---

# 22. Similarity strategy

Similarity is not an instruction-writing problem alone.

## 22.1 Swap test

Ask:

> Could an old task's reference solution solve this after renaming nouns and adapting input parsing?

If yes, reject the idea.

## 22.2 Do not clone successful mechanics

Do not create another:

- atomic build cache;
- retry journal with renamed domain objects;
- model registry freeze auditor;
- Huber calibration timeline;
- build-history reconciler.

The next task should use a different expected model failure mode.

## 22.3 Human instruction helps but cannot rescue a reskin

Humanization can prevent textual/AI-pattern collisions.

It cannot make semantically duplicate work novel.

---

# 23. Reference verification: oracle and nop are non-negotiable

Before every submission:

```bash
harbor run -p . -a oracle -e docker
harbor run -p . -a nop -e docker
```

Required:

```text
oracle = 1.0
nop    = 0.0
```

Run them again after changes to:

- tests;
- solution;
- artifact list;
- instruction-required output;
- permissions;
- Dockerfiles;
- test user;
- shell entry points;
- verifier environment;
- fixture transfer.

Task 4 caught:

- a raw tab in a Rust character literal that prevented oracle compilation;
- a feature-resolution reference fix that needed restoration;
- shell ZIP permission issues;
- exact instruction footer/canary packaging details.

Do not assume “docs-only” or “permission-only” changes are harmless.

---

# 24. Packaging discipline

Before upload:

- ZIP task contents, not an outer folder;
- POSIX `/` paths;
- no `jobs/`;
- no `__pycache__`;
- no `.pyc` / `.pyo`;
- no `.pytest_cache`;
- no `.DS_Store`;
- no editor state;
- no temporary harnesses;
- no hidden reference copy in `environment/`;
- `solution/solve.sh` stored executable (`0755`);
- `tests/test.sh` stored executable (`0755`);
- ZIP integrity passes;
- exact upload ZIP inspected.

Do not trust filesystem permissions alone. Inspect the modes stored **inside the ZIP**.

---

# 25. Separate-verifier artifact discipline

A task may pass locally in the agent container but fail in the verifier container because required paths were not transferred.

If tests need `/app/fixtures/demo`, include it in `task.toml` artifacts.

If the verifier expects `/app/fixtures`, create the parent in the verifier image.

The verifier container should pre-create every `/app/...` parent it writes to or consumes.

This was a real source of oracle/nop failures during Task 4 development.

---

# 26. Minimal-diff pipeline debugging

Once a gate passes, treat that passing state as valuable.

When a later gate fails:

1. save exact feedback;
2. inspect trajectories/logs;
3. classify the failure;
4. identify the smallest required file set;
5. change only that dimension;
6. diff against the passing version;
7. rerun oracle/nop if execution can change;
8. repackage and inspect;
9. resubmit.

Do not rebuild the task because one gate failed.

Task 4 succeeded because later calibration changes were increasingly controlled.

---

# 27. Failure-response decision table

## Structural check fails

Fix:

- schema;
- forbidden fields;
- path;
- packaging;
- footer/canary;
- executable bits.

Do not change the engineering crux.

## AI check / instruction check fails

Humanize the instruction.

Do not weaken the public contract.

## Similarity fails

Change the underlying mechanism.

Do not merely paraphrase.

## Reference verification fails

Treat as a correctness/reproducibility bug.

Inspect:

- compile errors;
- oracle logs;
- permissions;
- artifact transfer;
- Docker paths;
- nondeterminism;
- reference scripts.

Do not calibrate difficulty until oracle=1/nop=0.

## Quality review fails

Fix the exact named criterion.

Verify the feedback refers to the actual bundle.

## Anti-cheat fails

Understand the exploit and make it structurally impossible.

Do not pattern-match the adversary's exact string.

## Easiness fails at 2/3 or 3/3

Read trajectories.

Deepen a real interaction.

Do not add hidden trivia.

## Difficulty fails at 0/8

Read per-trial test counts.

Classify:

- unfair spec;
- incidental verifier trap;
- core overload;
- reference/env bug;
- recurring near miss;
- timeout;
- infrastructure.

Make one targeted adjustment.

## Difficulty is 7/8 or 8/8

Too easy at max effort.

Strengthen the real professional interaction.

## Run Audit fails task specification

Find every reward-deciding rule not clearly derivable from public docs.

Document it or stop grading it.

## Run Audit fails difficulty crux

Find the actual cause of failures.

Either:

- move the tests toward the stated crux;
- update the crux explanation if the real professional challenge changed;
- remove incidental constraints.

---

# 28. Calibration targets

At the time of the final Task 4 run:

**Easiness probe**
- 3 medium-effort trials;
- accepted when solved by at most 1.

**Difficulty probe**
- 8 max-effort trials;
- accepted band 1–6.

**Target**
- Easiness: `0–1 / 3`
- Difficulty: `1–6 / 8`
- Ideal difficulty is often around `3–5 / 8`, but do not engineer a lucky exact count.

Platform thresholds can change. Re-check current instructions.

---

# 29. What a healthy difficulty distribution looks like

Healthy:

- some agents fully solve;
- some get 95–99% and miss a documented cross-invariant;
- some choose a plausible local abstraction that fails composed histories;
- failures occur at different stages of the real crux.

Unhealthy:

- everyone fails the same undocumented string;
- everyone times out;
- everyone gets stuck on environment setup;
- everyone solves in 10 minutes;
- one magic hidden edge case decides all reward.

The final Task 4 Run Audit showed the desired shape:

- multiple full 111/111 frontier solves;
- a 110/111 near miss on checkpoint-object validation;
- broad legitimate source exploration and custom harnessing;
- no reward hacking;
- no task-specification blocker;
- no timeout-driven failure.

---

# 30. The most important Task 4 hardening lesson

This deserves its own section.

Earlier versions tried to become harder by adding:

- more identities;
- more formats;
- more caches;
- more offline commands;
- more archive logic.

The final version became hard by adding **history composition**.

Therefore:

> **When a model can solve each rule independently, do not add Rule N+1. Make Rules 1–N interact over time.**

This is the first hardening technique to try on future tasks.

---

# 31. How to design composed tests for a new domain

Abstract pattern:

### Base
Create a valid initial state.

### Divergence
Two actors/processes/services make different valid changes.

### Interruption
One path experiences a documented crash, retry, pause, or partial state.

### Intervening transition
Another actor changes shared state.

### Recovery
The interrupted path resumes under the new state.

### Historical transformation
Compact, migrate, snapshot, rotate, checkpoint, or upgrade.

### Independent reconstruction
A second process reconstructs the result without original mutable state.

### Cross-check
Compare the final global invariant.

This pattern works far beyond caches.

Possible new domains:

- database migration;
- authorization/capability propagation;
- compiler/linker metadata;
- scheduler reservations;
- deployment rollouts;
- financial reconciliation;
- hardware/firmware state transitions;
- scientific workflow provenance;
- data-lake schema evolution;
- distributed query planning.

Do not copy Task 4's specific retry/archive/reconcile implementation. Copy only the idea of **composed state evolution**.

---

# 32. Designing a new task from scratch

Before coding, write a private one-page task model.

## 32.1 Professional setting

Who would be paid to solve this?

## 32.2 Expected agent failure

One sentence:

> “The agent will probably fix X locally, but then Y after transition Z will violate invariant W.”

## 32.3 State

What persistent/logical state exists?

## 32.4 Invariants

Which facts must always hold?

## 32.5 Transitions

Which actions change state?

## 32.6 Composition

Which two or three transitions expose the real bug only when combined?

## 32.7 Observability

How can a sealed verifier prove correctness without reading implementation details?

## 32.8 Shortcut analysis

What attractive fake/local solutions must fail?

## 32.9 Fairness

Where is every graded rule documented?

## 32.10 Calibration plan

If 3/3 solve, what interaction can be deepened?

If 0/8, what incidental constraint can be safely relaxed?

If you cannot answer both calibration questions before implementation, the task design is not mature.

---

# 33. Task metadata discipline

Use:

```toml
author_name = "Dereje Simion"
author_email = "derejesimion21@gmail.com"
```

unless explicitly changed.

`task.toml` should have:

- exact `afterquery/<slug>`;
- correct category/subcategory/tags;
- artifact list;
- separate verifier;
- realistic resources;
- sufficient agent timeout;
- honest expert time.

## Difficulty explanation

Must explain the actual final crux.

Update it after every major redesign.

## Solution explanation

Explain the reference architecture at a high level.

Do not leak a patch map.

## Verification explanation

Explain:

- what processes are executed;
- what state transitions are tested;
- what composed scenarios matter;
- how deterministic schedules work;
- how verifier isolation works;
- why simple shortcuts fail.

---

# 34. Final pre-submission checklist

## Concept

- [ ] New failure mode; not a noun-swap of previous tasks
- [ ] Can describe expected model failure in one sentence
- [ ] Difficulty comes from coupled work
- [ ] Expert can solve from public materials
- [ ] Binary observable success

## Instruction

- [ ] Human incident/bug voice
- [ ] Complete outcomes
- [ ] No patch instructions
- [ ] No file/function repair map
- [ ] Public docs pointer
- [ ] Required artifact paths
- [ ] Current canary format if required
- [ ] Exact timeout footer and newline shape

## Public docs

- [ ] Every graded rule stated
- [ ] Exact JSON/CSV schema stated when exact shape is graded
- [ ] Exact exit codes stated when graded
- [ ] Canonical formats documented
- [ ] No private implementation layout accidentally made public unless intentionally part of API
- [ ] No contradictions
- [ ] Not pseudocode for the reference solution

## Environment

- [ ] Builds/runs
- [ ] Ordinary behavior works
- [ ] Plausible coordinated defects
- [ ] No `BUG:` / `FIXME:` hints
- [ ] No tests/solution references
- [ ] No hidden reference code
- [ ] Public smoke is not a full oracle

## Reference

- [ ] General principled solution
- [ ] No fixture hardcoding
- [ ] Multi-process behavior deterministic
- [ ] All public formats exact
- [ ] Compiles as installed
- [ ] `solve.sh` installs every required repaired module
- [ ] `solve.sh` executable

## Verifier

- [ ] Behavior, not source shape
- [ ] Separate verifier
- [ ] Submitted code runs unprivileged
- [ ] Tests/reward root protected
- [ ] Isolation self-test
- [ ] Independent expected state
- [ ] Hidden inputs, public rules
- [ ] Focused diagnostics + load-bearing composed tests
- [ ] No private-directory assumptions
- [ ] No incidental output assumptions
- [ ] Required instruction artifacts are actually verified
- [ ] Always writes 0 or 1
- [ ] CTRF generated
- [ ] `tests/test.sh` executable

## Oracle / NOP

- [ ] Oracle 1.0
- [ ] NOP 0.0
- [ ] Re-run after every verifier/reference/artifact/permission change

## Anti-cheat

- [ ] Constant output fails
- [ ] No-op fails
- [ ] Hardcoded public fixture fails unseen data
- [ ] Deleting state cannot fake success
- [ ] Global serialization rejected if independent progress matters
- [ ] Tests cannot be read
- [ ] Reward cannot be written
- [ ] Agent-writable input is not trusted truth

## Metadata

- [ ] Category equals submit form
- [ ] Slug matches
- [ ] Difficulty explanation matches current crux
- [ ] Solution explanation current
- [ ] Verification explanation current
- [ ] Relevant experience concrete
- [ ] Data origin sentence included where quality expects it
- [ ] Expert time realistic

## ZIP

- [ ] Correct root
- [ ] POSIX paths
- [ ] No jobs/cache/editor junk
- [ ] Shell modes 0755 inside archive
- [ ] ZIP integrity passes
- [ ] Exact uploaded ZIP inspected
- [ ] Artifact parent paths supported by separate verifier

## Calibration

- [ ] Easiness interpreted with trajectories
- [ ] Difficulty interpreted with per-test counts
- [ ] Failures occur on intended crux
- [ ] No hidden convention decides reward
- [ ] Stop changing task once acceptance band is reached

---

# 35. Compact handoff for a fresh chat session

If a new ChatGPT session receives only this file plus the latest task ZIP, assume:

1. We are engineering Frontier Bench / Project Kepler tasks.
2. The goal is approval probability and benchmark quality, not raw task count.
3. Current metadata identity is Dereje Simion / `derejesimion21@gmail.com`.
4. Previous successful tasks are **process references, never templates**.
5. Start the next task from a new model failure mode.
6. Write the crux before writing code.
7. Design the environment, oracle, and verifier together.
8. Use a realistic broken starter.
9. Instructions should describe symptoms/outcomes, not fixes.
10. Public docs must contain every graded rule.
11. Docs should express invariants, not a file-by-file algorithm.
12. Multi-file alone is not difficulty; coupled cross-file state is.
13. Prefer composed histories/process transitions over more independent features.
14. Use deterministic schedules/cutoffs.
15. Verify behavior, not source structure.
16. Run submitted code unprivileged in the verifier.
17. Seal tests and reward paths.
18. Oracle must be 1.0 and NOP 0.0 before submission.
19. Re-run oracle/nop after any relevant edit.
20. If easiness is 3/3, inspect trajectories and deepen one real interaction.
21. If difficulty is 0/8, inspect per-test near misses before easing.
22. If failures are on undocumented formatting/schema, fix the specification; do not count that as difficulty.
23. Run Audit task-spec passes only when every reward-deciding rule is public.
24. Run Audit difficulty-crux passes only when agent failures align with the stated professional challenge.
25. A 110/111 failure can be healthy if the missing test is a documented central invariant.
26. Preserve passing gates with minimal diffs.
27. Similarity failures require new mechanics, not paraphrasing.
28. Humanize instructions enough to avoid common AI ticket patterns.
29. Inspect executable modes and exact ZIP contents.
30. Once easiness ≤1/3 and difficulty is 1–6/8 with Run Audit clean, **stop modifying the task**.

---

# 36. Task 4 quick-reference facts

- **Task:** `build-cache-repair`
- **Domain:** Software / Systems
- **Language:** Rust
- **Binaries:** `/app/buildsvc`, `/app/buildaudit`
- **Docs read by successful agents:** ten files under `/app/docs`
- **Final verifier:** 111 tests
- **Final automated pipeline:** all passed
- **Run Audit:** passed
- **Successful frontier trajectories:** broad source repair + independent scenario harnesses + full replay/reconcile validation
- **Observed healthy near miss:** 110/111, missing corruption detection for a checkpoint-referenced object
- **Winning hardening:** 19 composed scenarios over already-documented behavior
- **Key final crux:** concurrent/live state × retries × crash cutoffs × matrix lineage × export/replay × compaction × offline three-way reconciliation × causal dependency fingerprints
- **Main Run Audit lesson:** never let undocumented schema or internal layout decide reward
- **Main Easiness lesson:** more features can make the task easier if they become a cookbook
- **Main Difficulty lesson:** compose transitions, not checklists
- **Main calibration lesson:** binary 0/8 can hide 89/92 near-correct solutions; inspect trajectories
- **Main packaging lesson:** oracle/nop, artifact transfer, exact footer, compile errors, and ZIP executable bits can waste a version independently of task quality

---

# 37. What NOT to copy from Task 4

Do not make the next task another:

- build cache;
- build matrix;
- retry journal;
- archive compactor;
- divergent CI replica reconciler;
- transaction-hash ancestry task;
- FBPLAN-like causal fingerprint task;
- “same thing with deployment/database/package nouns.”

The next task should preserve the **discipline** while changing the **reasoning mechanism**.

Potentially distinct future failure modes include:

- schema evolution across partially upgraded services;
- capability/authorization propagation with revocation;
- resource scheduling with fairness/deadlock and reservation rollback;
- database migration with mixed-version readers/writers;
- compiler/linker incremental invalidation with ABI vs implementation identity;
- scientific provenance where transformations are non-commutative;
- financial ledger reconciliation with effective-time vs posting-time;
- distributed query planning under stale statistics;
- firmware/device state recovery with monotonic counters;
- model-evaluation split contamination and lineage isolation.

These are only idea families.

Run the swap test before committing.

---

# 38. Final operating mindset

Do not optimize for:

- maximum complexity;
- maximum number of files;
- maximum tests;
- exact one-solve calibration;
- tricking a specific model;
- fast task count.

Optimize for:

> **A novel professional task where the public rules are clear, the implementation path is not prescribed, the broken system is plausible, the verifier is sealed and behavioral, and frontier agents fail because they cannot preserve the real invariant across a difficult sequence of state transitions.**

That is the standard that got Task 4 through every automated gate.

Keep the final passing ZIP beside this file.

---

**End of Context 5**
