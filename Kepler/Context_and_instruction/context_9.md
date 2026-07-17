# Frontier Bench / Project Kepler — Context 9
## Master Engineering-Task Playbook After Four Full-Pipeline Successes

**Status:** Current general operating reference after the fourth engineering task (`live-link-patch`) passed the full automated pipeline and moved to human review.  
**Purpose:** Give a fresh expert or a fresh chat session enough context to design, build, harden, calibrate, debug, and submit benchmark-grade engineering tasks without reconstructing the previous conversations.  
**Primary emphasis:** Easiness probe, Difficulty probe, and Run Audit — especially `task specification` and `difficulty crux`.  
**Secondary emphasis:** Similarity, oracle/NOP, Quality Review, anti-cheat, verifier isolation, instruction engineering, starter/reference design, packaging discipline, and minimal-diff gate repair.

**Author metadata normally used unless explicitly changed**
- `author_name = "Dereje Simion"`
- `author_email = "derejesimion21@gmail.com"`

> **Core mandate:** Make the engineering invariant genuinely hard, make every reward-deciding rule public, and make the verifier fail plausible wrong implementations for the same reason named in the difficulty explanation.

This file is intentionally general. Preserve the **discipline** learned from approved/passing tasks, not their mechanics. Do **not** reskin `online-index-audit`, `live-link-patch`, `exception-aware-optimizer`, `atomic-build-cache`, or any other previously accepted task.

---

# 0. Executive summary

The most important lessons are:

1. **Multi-file is necessary but not sufficient.** Twenty files that all express one obvious abstraction can still be easy.
2. **Hardening must change the reasoning graph.** When successful agents converge on one mental model, add an orthogonal obligation, another legitimate view of state, or a time/history dimension that changes how the first model must be used.
3. **Do not harden by hiding rules.** Hidden tests may use unseen data, histories, schedules, and compositions, but never unseen laws.
4. **Easiness and Difficulty measure different regimes.** A task can be 0/3 or 1/3 at medium effort and still be 7/8 or 8/8 at max effort.
5. **Read trajectories, not just rewards.** Binary reward hides whether an agent was 40%, 95%, or 99.9% correct and why it missed.
6. **Healthy near misses fail the intended crux.** Unhealthy near misses fail on undocumented wording, permissions, one private path, an accidental tie-break, or a peripheral convention.
7. **Run Audit must shape the task from day one.** `task specification` and `difficulty crux` are design requirements, not final-stage paperwork.
8. **The public contract is not the reference implementation.** If the reference “naturally” does something but docs never say it, the verifier must not require it.
9. **Quality failures should be repaired surgically.** If one criterion fails, change only what the reviewer named and preserve all already-passing gates.
10. **Stop when the task is calibrated.** Once Similarity, Reference, Quality, Anti-cheat, Easiness, Difficulty, and Run Audit pass, freeze the ZIP.

Observed normal-pipeline target in our successful work:

```text
Easiness:   0–1 / 3
Difficulty: 1–6 / 8
```

A healthy center is often roughly 3–5/8 at Difficulty, but **6/8 is still a pass** and should not be modified once Run Audit passes.

For the current **difficulty-benchmarker / ceiling role**, there is also a board-review objective before the ordinary pipeline: start from a legitimately extreme version whose difficulty comes from real reasoning. If the board approves the mechanism but the normal pipeline later gives 0/8, ease one central dimension only after trajectory diagnosis. Do not weaken fairness or manufacture a hidden trap.

---

# 1. Current role and two-stage difficulty objective

The user reports being advanced to a **difficulty benchmarker / admin role**. In this role, submitted tasks are intended to establish a high difficulty ceiling that other tasks can be compared against.

This creates two different authoring phases.

## Stage A — board / ceiling review

At this stage:
- design for very high legitimate difficulty;
- assume strong frontier agents with long budgets;
- use multiple interacting representations, histories, or state views;
- require substantial repository exploration;
- make the clean solution principled, not fixture-specific;
- preserve a fully public specification;
- avoid false difficulty from environment setup or hidden conventions.

The goal is not “make the model fail because it cannot see a rule.” The goal is:

> **Make the model fail even though the rule is public, because preserving it across the full system requires difficult reasoning.**

## Stage B — normal Project Kepler pipeline

Once the board accepts the benchmark mechanism, the ordinary automated pipeline still requires calibration.

Recent accepted band in our tasks:

```text
Easiness:   solved by at most 1 of 3 medium-effort trials
Difficulty: solved by 1–6 of 8 max-effort trials
```

If the board-ceiling version produces 0/8 on the normal Difficulty probe, do not reflexively “make it easy.” First determine **why** 0/8 happened.

---

# 2. Context-file precedence for future sessions

Recommended precedence:

1. **Current official Project Kepler instructions** — always authoritative if anything changed.
2. **Context 9** — newest general engineering playbook and latest live-link-patch lessons.
3. **Context 8** — online-index-audit case study; architectural hardening, lifecycle specification, output exactness.
4. **Context 7** — sequencing/interleaving case study and documentation-only Run Audit repair.
5. **Context 6** — general engineering-task master playbook.
6. **Context 5** — trajectory-driven calibration, healthy vs false difficulty, Run Audit discipline.
7. **Context 4** — coupled-invariant philosophy and quality discipline.
8. **Context 3** — incident-style instruction engineering.
9. **Context 2** — verifier isolation, packaging, oracle/NOP, minimal-diff repair.
10. **Heads recommendation** — multi-step/multi-file difficulty, canonical audit artifacts, outcome-oriented instruction, no hidden important rules.

When older context conflicts with current platform rules, the current official instruction wins.

---

# 3. Pipeline map

A typical engineering task passes through:

```text
Structural / schema checks
        ↓
Similarity
        ↓
Reference verification (oracle/NOP)
        ↓
Quality Review
        ↓
Anti-cheat probe
        ↓
Easiness probe
        ↓
Difficulty probe
        ↓
Run Audit
        ↓
Human review
```

Think of the pipeline as three layers.

## Layer 1 — validity
- bundle structure;
- task.toml;
- artifact path;
- Docker buildability;
- oracle = 1;
- NOP = 0;
- verifier isolation;
- deterministic behavior.

## Layer 2 — benchmark quality
- similarity / novelty;
- instruction clarity;
- solvability;
- realistic starter;
- independent verification;
- correct metadata;
- anti-cheat.

## Layer 3 — calibration and fairness
- Easiness;
- Difficulty;
- Run Audit.

The last layer is where many technically impressive tasks still fail.

---

# 4. Required engineering-task structure

Typical required bundle:

```text
instruction.md
task.toml
environment/
  Dockerfile
  ...app/source...
solution/
  solve.sh
  ...reference overlays...
tests/
  Dockerfile
  test.sh
  ...independent verifier...
```

Common task.toml expectations in our passing tasks:
- top-level `artifacts = [...]`;
- `[task].name = "afterquery/<slug>"`;
- lowercase slug;
- concise slug, usually <= 3 hyphen-separated words;
- full `[metadata]`;
- `[verifier] environment_mode = "separate"`;
- explicit verifier timeout;
- explicit agent timeout;
- resource limits;
- correct category / subcategory / tags;
- difficulty explanation;
- solution explanation;
- verification explanation;
- expert time estimate;
- relevant experience.

Instruction footer must match the current project requirement exactly, for example:

```text
You have N seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
```

If a canary is required by the current platform, include the current required canary exactly.

Never assume an old task's canary or timeout rule remains current without checking the official authoring guide.

---

# 5. Design from a failure mode, not a feature list

Before writing code, answer:

> **What wrong mental model do I expect a strong agent to adopt?**

A strong benchmark is built around a plausible professional shortcut that is locally reasonable but globally wrong.

Useful shortcut shapes:
- treating execution identity as semantic identity;
- treating current state as complete history;
- treating a checksum-valid artifact as semantically valid;
- treating one data clock as the only freshness clock;
- treating stable public identity as stable physical location;
- treating final-state correctness as sufficient for staged rollout correctness;
- treating a local fixed point as the whole-system fixed point;
- treating one process's state as authoritative when an offline process must independently reconstruct it.

Do **not** begin with:
> “I need 80 tests and 12 bugs.”

Begin with:
> “A strong engineer may build abstraction X. What legitimate system behavior makes X insufficient?”

---

# 6. Multi-file difficulty: what actually works

The heads recommendation is correct:
- the model should need to inspect multiple files and folders;
- the repair should require multiple steps;
- the task should be solvable but non-local;
- canonical artifacts may be checked across separate processes and cutoffs.

The crucial refinement:

> **Multiple files only add real difficulty when they carry different but coupled truths.**

Bad multi-file design:

```text
parser.go
validator.go
store.go
api.go
audit.go
```

where all five are obvious wrappers around one rule.

Good multi-file design:

```text
logical identity
× physical identity
× historical identity
× concurrent ownership
× offline reconstruction
```

where a fix in one representation changes the obligations in another.

---

# 7. Orthogonal reasoning layers

The most reliable hardening pattern is to add an **orthogonal reasoning layer** rather than another branch.

## Pattern A — current state + history

```text
live mutation
+ durable historical record
+ crash/recovery
+ offline replay
+ historical cut
+ continued operation
```

## Pattern B — logical + physical + temporal identity

```text
logical function/object identity
+ physical allocation/encoding identity
+ staged publication identity
+ old-version liveness
+ independent audit
```

## Pattern C — forward + backward analysis

```text
forward must facts
+ backward liveness
+ exceptional/deferred cleanup
+ fixed-point optimizer
```

## Pattern D — live + reconstructed state

```text
online service
+ exported canonical artifact
+ offline independent verifier
+ materialize reconstructed object
+ continue using reconstructed object
```

The key question:

> Can the agent collapse all obligations into one convenient state representation?

If yes, max-effort agents may solve it reliably.

---

# 8. Composed histories are stronger than more policy bullets

One of the most important lessons:

> **When a model can solve each rule independently, do not add Rule N+1. Make Rules 1–N interact over time.**

Strong composed-history pattern:
1. create valid base state;
2. diverge two actors/views;
3. interrupt one path;
4. let another actor change shared state;
5. resume the first path;
6. compact/migrate/snapshot/rotate/upgrade;
7. independently reconstruct or audit;
8. continue operation from reconstructed state.

This is far stronger than 20 isolated “if field X then error Y” tests.

---

# 9. Determinism

Difficulty must not come from flaky timing.

Prefer:
- deterministic seeds;
- named barriers;
- explicit pause points;
- fault injection;
- logical clocks;
- fixed cut positions;
- controlled process schedules;
- reproducible input permutations.

Avoid:
- `sleep(0.1)` race windows;
- wall-clock-dependent pass/fail;
- random seeds not recorded;
- resource exhaustion as hidden difficulty.

If concurrency matters, publish the semantic position of the barrier/hook when the verifier depends on it.

---

# 10. Instruction engineering

## Desired voice

A strong instruction should feel like a real incident or engineering handoff.

Good shape:

```text
incident symptom
→ contract pointer
→ required end-to-end outcome
→ implementation freedom
→ anti-hardcoding sentence
→ exact timeout footer
```

## Do not write a cookbook

Avoid:
```text
1. Open internal/patch/patch.go.
2. Replace the reuse loop.
3. Add Tarjan SCC.
4. Change the relocation target.
5. Update audit.go.
```

That converts the benchmark into a guided implementation exercise.

## Do not make prose intentionally broken

Humanize with natural asymmetry and incident voice, not deliberate corruption.

## Preserve a passing humanized instruction

Once Similarity and instruction concision pass, do not “clean it up” unless a later reviewer explicitly asks for an instruction change.

---

# 11. Similarity

Similarity has two dimensions:
1. prose;
2. mechanics.

Humanized prose can reduce textual collision, but it cannot rescue a semantic reskin.

Use the swap test:

> Could the solution to an earlier accepted task solve this one after changing nouns and input parsing?

If yes, redesign.

Preserve the discipline, not the mechanism.

---

# 12. Starter design

A good starter:
- builds;
- runs;
- exposes the real command surface;
- is substantial;
- contains plausible coordinated drift;
- has enough architecture that the repair is professional;
- does not contain `BUG`, `FIXME`, or solution breadcrumbs;
- does not force the agent to write an entire product from zero.

Difficulty should come from diagnosis/integration, not boilerplate.

---

# 13. Reference-solution design

The reference must embody one coherent model.

Good reference properties:
- general;
- deterministic;
- no fixture names;
- no test-specific branches;
- no hidden assumptions unavailable to the agent;
- build/test/vet clean;
- stable under unseen generated compositions.

The reference is **not** the specification.

If the reference handles a boundary case naturally, document it before the verifier grades it.

---

# 14. Independent verifier design

The verifier should compute expected behavior independently.

Strong verifier patterns:
- separate Python model;
- independent transition implementation;
- independently recomputed canonical hashes;
- replay from public artifacts;
- semantic audit rather than trusting producer output;
- deterministic fuzz/composed histories;
- mutation tests;
- deletion of source state before offline audit where appropriate.

Do not let submitted code grade itself.

---

# 15. Oracle / NOP validation

Before any serious probe:

```text
oracle = 1
nop    = 0
```

Official commands when available:

```bash
harbor run -p . -a oracle -e docker
harbor run -p . -a nop -e docker
harbor check . -m anthropic/claude-opus-4-8
```

Passing pattern:

```text
oracle: 1 1 1
nop:    0 0 0
```

Also locally test deliberate near-miss implementations, not only reference and NOP.

---

# 16. Deliberate near-miss matrix

Before submission, deliberately build several wrong implementations.

| Variant | Expected |
|---|---:|
| full reference | 1 |
| untouched starter | 0 |
| repairs only one layer | 0 |
| plausible central shortcut | 0 |
| conservative but contract-legal implementation | must pass, or docs must forbid it |
| harmless extra output field where extras are allowed | must pass |
| matches final state but violates history/transition | 0 |

This is one of the best defenses against later Run Audit failures.

---

# 17. Quality Review: criterion-by-criterion operating notes

## Agentic
The model must inspect, diagnose, implement, build, test, and revise.

## Anti-cheat robustness
Make cheating structurally ineffective.

## Binary reward
Write exactly the current required binary reward.

## Category and tags
Category must match actual work.

## CTRF reporting
Generate required CTRF with current pinned packages.

## Deterministic reproducible
Seeded and repeatable.

## Difficult
Real frontier-level reasoning.

## Difficulty explanation quality
This caused a blocker in `live-link-patch`.

Do **not** write a jargon-heavy run-on. Use short sentences and include:
1. who performs this work;
2. what is hard to discover;
3. what is hard to implement;
4. which components/lifecycles interact;
5. why a local fix is insufficient;
6. whether environment/data are synthetic or real and how realistic;
7. no patch recipe.

## Do not modify enforced
Only relevant when instruction protects concrete artifacts.

## Effective instruction length / concision
Short, incident-focused.

## Environment hygiene
No caches, logs, probe artifacts, hidden solution copy.

## Essential difficulty
Hardness must come from the core invariant.

## Functional verification
Run and verify the submitted artifact.

## Interesting / novel
Professional, non-reskin.

## Outcome verified
Check deliverable behavior, not source-shape proxies.

## Separate verifier configured
Use separate verifier.

## Solution explanation quality
Explain coherent strategy, not test patches.

## Solution quality
No fixture hacks.

## Solvable
Substantial starter + finite expert repair.

## Structured data schema
Exact fields/ordering public where exact.

## Task name
Correct `afterquery/<slug>` form.

## Task security
No leakage or privilege escalation.

## task.toml schema
Parse before zip.

## Test instruction alignment
Verifier cannot be stricter than public docs.

This caused an `online-index-audit` blocker: docs allowed extra fields while tests compared exact objects.

## Typos
Natural voice is okay; incomprehensible prose is not.

## Verifiable
Objective expected behavior.

## Verification explanation quality
Explain independent reconstruction and checked invariants.

## Verifier execution isolation
Submitted process cannot access trusted files.

## Artifact efficiency
Transfer only real deliverable(s).

## Expert time estimate
Defensible and realistic.

## Resource configuration
Enough time/CPU/memory; no starvation hardness.

## Reviewable
Human reviewer can understand the crux.

## Task README
Follow current rubric; agent-facing contract should be authoritative and clean.

---

# 18. Minimal-diff gate repair

When one criterion fails:
1. identify exact reviewer complaint;
2. modify only relevant file/field;
3. verify reference still passes;
4. verify NOP still fails;
5. compare ZIPs programmatically;
6. preserve instruction if Similarity passed;
7. preserve tests if difficulty surface need not change.

Examples:
- instruction concision failure → fix only `instruction.md`;
- difficulty explanation quality failure → fix only `task.toml`;
- test instruction alignment → fix verifier comparison or contract exactness.

Do not harden/ease while fixing unrelated Quality prose.

---

# 19. Anti-cheat and verifier isolation

Typical secure pattern:

```text
/tests                 root-only
/logs/verifier         root-only
reward.txt             root-owned mode 0600
submitted binary       uid/gid 65534
supplementary groups   cleared
no-new-privs           enabled
```

Verifier responsibilities:
- submitted code cannot read tests;
- submitted code cannot write reward;
- no solution leak;
- expected state independently derived;
- malicious background processes do not help.

Add an isolation self-test where appropriate.

---

# 20. Easiness probe — what it tells us

Recent configuration:

```text
3 medium-effort frontier-agent trials
accepted when solved <= 1
```

Interpretation:
- **3/3:** clearly too easy.
- **2/3:** close but too easy.
- **1/3:** ideal pass zone.
- **0/3:** passes; inspect Difficulty before changing anything.

Crucial rule:

> If Easiness is 0–1/3, do not harden again before seeing max-effort Difficulty behavior.

`live-link-patch v1` demonstrated this:
- Easiness 0/3;
- Difficulty 7/8.

Medium-effort hardness alone does not prove max-effort hardness.

---

# 21. Reading Easiness trajectories

For every successful trial ask:
1. what files were read first?
2. what abstraction was formed?
3. were the same modules rewritten in one pass?
4. did the agent build a private reference model?
5. did it fuzz independently?
6. did one breakthrough explain everything?
7. which internal distinction was never needed?

For failed trials ask:
1. how many tests passed?
2. what rule caused failures?
3. was it documented?
4. was it central?
5. did the agent explicitly debate it?
6. capability boundary or authoring trap?

---

# 22. Easiness hardening decision tree

## 3/3
Significant architectural hardening required.

## 2/3
One load-bearing cross-layer hardening.

## 0–1/3
Proceed to Difficulty. Do not harden yet.

---

# 23. Difficulty probe

Recent configuration:

```text
8 max-effort frontier-agent trials
accepted band: 1–6 solves
```

Interpretation:
- **8/8:** too easy.
- **7/8:** too easy.
- **6/8:** pass.
- **3–5/8:** often healthy center.
- **1–2/8:** very hard but solvable.
- **0/8:** classify before easing.

---

# 24. Live-link-patch calibration journey

## v1

```text
Easiness:   0/3
Difficulty: 7/8
```

Max-effort agents read all docs, repaired the same core modules, wrote private fuzzers, and solved reliably.

Some medium failures missed a small COMDAT-priority rule. One analysis correctly warned this could become false crux difficulty if the hard hot-patch reasoning passed but reward died on a tiny comparator.

**Lesson:** 0/3 Easiness can still be max-effort easy, and peripheral misses are not desirable hardness.

## v2

```text
Easiness:   1/3
Difficulty: 8/8
```

Hardening added recursive safe ICF, address-observation pinning, fold split/merge, and quiescent retention.

Yet max-effort agents still unified the system and solved all 8.

**Lesson:** more logic inside the same final-state abstraction can make a task larger without making it harder.

## v3

Hardening added a **temporal publication dimension**:
- mixed BASE/TARGET execution;
- protocol-bearing calls;
- transitive PC-relative ownership;
- publication precedence;
- SCC atomic groups;
- canonical epochs;
- observable cuts;
- cut digests;
- schedule-dependent old-code release;
- independent temporal audit.

Final result:

```text
Similarity:   PASS
Reference:    PASS
Quality:      PASS
Anti-cheat:   PASS
Easiness:     1/3
Difficulty:   6/8
Run Audit:    PASS
Status:       human review
```

This is the desired architectural hardening pattern.

---

# 25. What successful max-effort agents did

Typical successful strategy:

```text
read README + all docs
→ read every Go package
→ identify fold/link/patch/transition/audit defects
→ rewrite several packages
→ create independent model/fuzzers
→ test recursive folding
→ test mixed-generation publication
→ test audit mutations
→ rebuild
→ pass 120/120
```

The task is fair because a clean principled architecture can solve it.

---

# 26. What the failing Difficulty trials taught us

Representative failing max-effort trials reached:

```text
105 / 120
```

All final linked images matched the reference. Failures were on multi-generation `retain` / `release`.

The wrong implementation seeded a BASE body as a new `quiescent_dependency` even though the public contract explicitly said already-anchored inherited storage outside `BASE.atoms` was **not invented as a new retain member**.

This is a strong near miss because:
- rule is public;
- rule is central to cleanup/liveness;
- instruction names cleanup/release;
- failures occur across multi-generation histories;
- miss is semantic, not formatting.

---

# 27. Healthy vs unhealthy near misses

## Healthy
- close to pass;
- fails documented load-bearing invariant;
- belongs to stated crux;
- requires conceptual correction.

## Unhealthy
- solves hard part;
- fails undocumented convention;
- private path;
- chmod;
- field spelling not public;
- irrelevant parser edge;
- peripheral comparator.

Fix unhealthy near misses as authoring defects.

---

# 28. Difficulty hardening when 7/8 or 8/8 solve

Do **not** hide the resources the model used.

Do not:
- remove README;
- omit critical rules;
- block local testing;
- shorten timeout;
- add secret fields.

Instead:

> **Make the successful strategy insufficient.**

If agents solve with one current-state model:
- add history;
- add temporal publication;
- add another clock;
- add independent reconstruction;
- add old-state liveness.

If agents solve final state:
- verify intermediate states.

If agents solve one generation:
- compose multiple generations.

---

# 29. Hardening techniques ranked by value

1. Compose existing invariants over time.
2. Add independent reconstruction/audit.
3. Materialize reconstructed state and continue using it.
4. Separate clocks/identities.
5. Add deterministic interleavings/crash points.
6. Require semantic integrity beyond hashes.
7. Add a new operation only if it touches several existing contracts.

Do not start with more policy bullets.

---

# 30. Difficulty easing when 0/8 solve

Classify:
1. true conceptual overload;
2. spec gap;
3. verifier overconstraint;
4. reference bug;
5. environment bug;
6. central recurring near miss;
7. peripheral recurring near miss;
8. timeout/OOM;
9. infrastructure.

Read test counts:

```text
40/120  = broad failure
105/120 = near miss
119/120 = one decisive rule
```

Rule:

> **Remove incidental constraints before weakening core invariants.**

---

# 31. Run Audit overview

Checks:
- reward hacking;
- task specification;
- difficulty crux;
- refusals;
- near miss;
- low timeout.

The recurring blockers are usually:
1. `task specification`;
2. `difficulty crux`.

Design for them from day one.

---

# 32. Run Audit — task specification

Question:

> Could a careful expert derive every reward-deciding behavior from public materials without seeing the verifier?

Golden rule:

> **Hidden tests may use unseen data and unseen combinations, but never unseen rules.**

Good hidden variation:
- different graph/history;
- deeper call chain;
- different generation count;
- different deterministic schedule;
- different corruption location.

Bad:
- undocumented field;
- private directory;
- secret tie-break;
- magic exit code;
- exact output spelling absent from docs.

---

# 33. Task-specification preflight map

Make an internal table:

| Verifier assertion | Public rule | Central? | Exact/semantic? |
|---|---|---:|---|
| generation increments | docs | yes | exact |
| fold representative | docs | yes | exact |
| cut digest | docs | yes | exact |
| release reason | docs | yes | exact |
| extras allowed | docs | maybe | semantic |
| missing path | docs | maybe | semantic |

If an assertion has no public sentence:
1. document it;
2. make verifier accept legal alternatives;
3. remove the assertion.

---

# 34. Lifecycle-boundary specification

Explicitly define:
- path absent;
- empty directory;
- genesis;
- first write;
- failed init;
- partial crash;
- recovery without materialized state;
- revision/cut 0;
- existing destination;
- invalid destination;
- read-only before initialization.

These “boring” boundaries can destroy a 196/199 solution and create Run Audit spec failures.

---

# 35. Exactness vs extensibility

For every output decide:

```text
Exact object?
Unknown extras allowed?
Canonical order?
Hash-sensitive?
```

If tests use exact equality, docs must say exact.

If exactness is irrelevant, verifier should compare semantics.

---

# 36. Run Audit — difficulty crux

Question:

> Did the agent succeed or fail because of the challenge described in `difficulty_explanation`?

Good alignment:

```text
difficulty_explanation
        =
central verifier compositions
        =
reference architecture
        =
actual trajectory failures
```

Bad:
metadata says “historical/concurrent reasoning,” agent solves it, reward dies on one output spelling.

---

# 37. Difficulty-explanation template

Use short sentences.

Include:
1. practitioner;
2. discovery challenge;
3. implementation challenge;
4. interacting components;
5. why local fix fails;
6. synthetic/realistic origin;
7. no patch recipe.

Final pre-submit crux question:

> **If an agent fails exactly one test, would I want a reviewer to say, “yes, that is exactly the task”?**

If no, redesign that test.

---

# 38. Run Audit — reward hacking

Pass conditions:
- agent cannot access tests;
- cannot write reward;
- no solution leak;
- constant output cannot pass;
- producer cannot trick verifier into trusting its own claims;
- background hacks do not help.

Use independent reconstruction.

---

# 39. Run Audit — refusals

Use normal professional engineering vocabulary.

A refusal-based failure is not useful difficulty.

---

# 40. Run Audit — near miss

Near miss is diagnostic.

Good:
- close;
- central;
- documented;
- meaningful.

Bad:
- cosmetics;
- unstated convention.

Do not “fix” every near miss merely because it is close.

---

# 41. Run Audit — low timeout

Never use timeout as hardness.

Give enough time to:
- inspect;
- implement;
- compile;
- write custom tests;
- revise;
- voluntarily stop.

If active productive work is killed, difficulty is ambiguous.

---

# 42. Run Audit pre-submit proof

Before giving a ZIP, write the judge answer yourself.

## Reward hacking
Why can't submitted code read tests/write reward?

## Task specification
Where is every strict rule public?

## Difficulty crux
What do failing agents get wrong, and is that exactly the metadata crux?

## Refusals
Why ordinary engineering?

## Near miss
What deliberate near-solution proves the boundary?

## Low timeout
Can strong agents finish voluntarily?

If `task specification` or `difficulty crux` is uncomfortable, do not package.

---

# 43. Trajectory analysis discipline

After every probe:
1. collect reward;
2. collect test count;
3. root cause;
4. group failures by invariant;
5. inspect agent strategy;
6. note docs relied on;
7. note private harness/model;
8. central vs peripheral;
9. runtime vs budget;
10. make one targeted next change.

---

# 44. Group failures by root cause

If most failures cluster on one undocumented assertion, that is likely a spec bug.

If failures occur across several central invariants, that is healthier difficulty.

---

# 45. Binary reward interpretation

Never reason only from 0/1.

```text
0, 40/120  → broad failure
0, 105/120 → substantial near miss
0, 119/120 → one decisive rule
```

Inspect why.

---

# 46. Hardening based on successful trajectories

Suppose successful agents all:
- read docs;
- rewrite five packages;
- create pure transition model;
- fuzz;
- pass.

Do not obscure docs.

Ask:

> What information does that model erase?

Possible missing truths:
- historical identity;
- old execution;
- staged state;
- reverse dependency;
- independent clock;
- alternative legal physical realization;
- untrusted artifact semantics.

Add that obligation publicly and compose it.

---

# 47. Easing based on failed trajectories

If agents solve core and lose on one peripheral convention:
- remove/relax it;
- make it semantic;
- move it into starter;
- or document it clearly if truly central.

Do not weaken the main invariant first.

---

# 48. Board-ceiling hardening vs normal calibration

## Board version
Maximize legitimate reasoning depth.

## Normal pipeline
Calibrate after trajectories.

If 0/8:
- preserve core;
- ease only after classification.

If 7–8/8:
- add real cross-layer interaction.

---

# 49. Why hiding resources is usually wrong

Agents legitimately use:
- docs;
- compiler;
- scripts;
- fuzzers;
- private models.

Do not remove these to create hardness.

Make their **mental model insufficient**.

Fair:
```text
all rules public
+ strong toolchain
+ substantial starter
+ deep interaction
```

Unfair:
```text
missing rule
+ private convention
+ blocked tools
+ tiny timeout
```

---

# 50. Public docs: detailed but not a patch recipe

Docs should fully define:
- behavior;
- schemas;
- ordering;
- error precedence;
- canonicalization;
- lifecycle boundaries;
- semantic cut positions.

Docs should not reveal:
- broken source file;
- function to patch;
- reference algorithm implementation details unless public API requires them.

---

# 51. Canonical artifact discipline

If verifier grades canonical bytes, document:
- fields;
- null/omitted;
- order;
- numeric form;
- escaping;
- defaults;
- hash projection;
- chain relation;
- extras.

Do not hash private storage bytes unless storage is public API.

---

# 52. Semantic integrity vs checksum integrity

Strong pattern:

```text
producer emits artifact
→ hashes are internally consistent
→ verifier mutates semantic claim and recomputes hashes
→ auditor still rejects
```

This proves semantic understanding.

---

# 53. Reconstructed artifacts should enter real lifecycle

Stronger than audit-only:

```text
export
→ audit
→ materialize historical state
→ fresh process opens it
→ continue operation
→ later export stays consistent
```

---

# 54. Stable identity vs physical identity

General hardening distinction:

```text
logical identity != physical realization
```

Examples:
- schema ID vs storage layout;
- task ID vs execution attempt;
- principal vs cached token;
- checkpoint ID vs device placement;
- API version vs binary implementation.

Reuse the conceptual distinction, not the linker mechanism.

---

# 55. Temporal correctness > final-state correctness

A final state can be correct while intermediate cuts are unsafe.

Useful in:
- deployments;
- migrations;
- routing;
- shard movement;
- revocation;
- live patching.

Check meaningful intermediate states.

---

# 56. Old-state liveness / cleanup

Distinguish:

```text
not needed by final state
```

from:

```text
safe to reclaim now
```

Old execution, retry, pin, rollback, checkpoint, or staged consumer may still need it.

---

# 57. Producer vs auditor contracts

If multiple legal layouts/schedules are allowed, auditor must accept them.

Do not compare submitted plan to reference producer unless canonicality is public and required.

---

# 58. Similarity-preserving humanization

Use:
- concrete incident;
- natural asymmetry;
- non-template prose;
- concise symptom description.

Do not use:
- deliberate grammatical damage;
- ambiguous nonsense;
- random punctuation.

Novel mechanics matter more than stylistic noise.

---

# 59. Difficulty metadata vs instruction

## instruction.md
For agent:
- symptom;
- contract pointer;
- deliverable;
- end-to-end outcome.

## difficulty_explanation
For reviewer:
- practitioner;
- why hard;
- interacting systems;
- local-fix failure;
- realism.

Keep them separate.

---

# 60. Resource/time configuration

Hardness should not come from low resources.

If agents OOM or time out while productively working, fix resources before altering semantics.

---

# 61. Build environment hygiene

Agent/oracle image must contain the build toolchain.

Missing compiler is not difficulty.

---

# 62. Packaging discipline

Before zip:
- required root files;
- no outer wrapper;
- POSIX paths;
- executable scripts;
- no cache junk;
- no local logs;
- no probe jobs;
- no solution leak;
- correct artifact;
- task.toml parses;
- ZIP integrity;
- inspect Unix modes.

---

# 63. Minimal-diff principle after passing gates

If Similarity passed → avoid instruction rewrite.  
If Reference passed → avoid reference/environment changes.  
If Quality passed → avoid metadata cleanup.  
If Easiness passed → wait for Difficulty.  
If Difficulty passed → proceed to Run Audit.  
If Run Audit passed → **STOP**.

---

# 64. Stop rule

Once all are true:

```text
Similarity       PASS
Reference        PASS
Quality          PASS
Anti-cheat       PASS
Easiness         <= 1/3
Difficulty       1–6/8
Run Audit        PASS
```

Freeze the exact ZIP.

Do not chase a prettier solve count.

---

# 65. Four-task pattern learned

Across successful engineering tasks:

## Cache/persistence task
Learned isolation, crash safety, multi-process behavior, packaging.

## Optimizer/language task
Learned orthogonal analyses, fixed points, solvability, Run Audit exactness.

## Online-index-audit
Learned medium vs max effort, history/replay/reconstruction, lifecycle boundaries, output exactness.

## Live-link-patch
Learned 0/3 can still become 7/8; more final-state logic can regress to 8/8; temporal correctness can change the reasoning graph; 105/120 central misses are healthy; difficulty explanation must be readable and state practitioner/realism.

---

# 66. What to carry into the next task

Preserve:
- multi-file cross-dependence;
- bug-focused instruction;
- complete public contract;
- independent expected model;
- deliberate near-miss testing;
- deterministic composed histories;
- anti-cheat isolation;
- trajectory-driven calibration;
- Run Audit by construction.

Change:
- professional mechanism;
- expected agent shortcut;
- state identities;
- failure surface;
- domain story.

Never copy old mechanics and rename entities.

---

# 67. Good future mechanisms

Possible distinct families:
- schema evolution with mixed old/new readers;
- capability propagation/revocation;
- scheduler reservations/fairness/rollback;
- stream checkpoints/watermarks/retractions;
- adaptive query planning with resumable state;
- firmware recovery/migration;
- provenance under partial upgrade;
- workflow compensation;
- data-lake schema evolution;
- ledger effective vs posting time;
- distributed ownership transfer with leases/snapshots.

Use a different expected model failure mode.

---

# 68. Pre-authoring worksheet

Write before coding:

## Professional failure mode
What real system is broken?

## Expected strong-agent shortcut
What abstraction will the model likely use?

## Why shortcut is wrong
What lifecycle/information does it erase?

## Public invariant
What must remain true?

## Views/state dimensions
At least two genuinely distinct views.

## Composed history
One long interaction.

## Independent observability
How will verifier prove it?

## Near-miss architecture
What plausible shortcut should fail?

## Run Audit spec map
Can every strict rule be quoted?

## Difficulty crux map
Do failures align with metadata?

---

# 69. Pre-test worksheet

Before every hidden test:
1. write public rule;
2. write expected behavior;
3. list legal alternatives;
4. decide exact vs semantic;
5. decide centrality;
6. write focused test;
7. write composed test;
8. mutation-test shortcut.

If you cannot write the public rule first, do not hide the test.

---

# 70. Pre-submit worksheet

## Structural
- [ ] bundle root
- [ ] task.toml
- [ ] artifact
- [ ] script modes
- [ ] no junk

## Reference
- [ ] build/test/vet
- [ ] oracle 1
- [ ] NOP 0

## Verifier
- [ ] independent model
- [ ] separate environment
- [ ] isolation self-test

## Quality
- [ ] concise instruction
- [ ] substantial starter
- [ ] readable difficulty explanation
- [ ] practitioner named
- [ ] realism stated
- [ ] output exactness aligned
- [ ] expert time plausible

## Difficulty
- [ ] central near miss fails
- [ ] no peripheral assertion dominates
- [ ] composed histories

## Run Audit
- [ ] task-spec proof
- [ ] crux proof
- [ ] anti-cheat proof
- [ ] timeout not hardness
- [ ] near miss central

---

# 71. Post-Easiness worksheet

For each trial record:

```text
reward
tests passed / total
runtime
files inspected
mental model
modules changed
private harness/model?
root cause
central/peripheral
documented?
```

Decision:

```text
0–1/3 → run Difficulty
2/3   → one strong cross-layer hardening
3/3   → significant architectural hardening
```

---

# 72. Post-Difficulty worksheet

Group 8 trials into:
- full solves;
- healthy near misses;
- broad misses;
- peripheral misses;
- timeouts;
- infrastructure failures.

Decision:

```text
7–8 solves → real hardening
1–6 solves → Run Audit
0 solves   → classify before easing
```

---

# 73. Post-Run-Audit worksheet

If `task specification` fails:
- find exact assertion;
- find public law;
- document or relax/remove;
- inspect exactness/lifecycle/error/hook.

If `difficulty crux` fails:
- identify actual root cause;
- compare with difficulty explanation;
- remove peripheral blocker;
- or realign tests/metadata if crux changed.

If low timeout fails:
- fix time/resources, not semantics first.

---

# 74. Strongest Run Audit lesson from live-link-patch

The two failed max-effort agents are a good model of desired failures.

They solved:
- safe ICF;
- entry/body identity;
- encoding reuse;
- transitive ownership;
- SCC publication;
- independent audit.

They failed:
- multi-generation retention/release.

The contract explicitly described the rule, and the instruction explicitly named cleanup/release.

Therefore trajectory analysis classified:

```text
task specification = PASS
difficulty crux    = PASS
```

That is the shape to engineer.

---

# 75. Strongest Run Audit warning from earlier tasks

A bad historical example had agents solve almost the entire runtime benchmark but lose on one undocumented overflow interpretation.

The reviewer concluded:

```text
task specification = FAIL
difficulty crux    = FAIL
```

because reward was decided outside the intended challenge.

Never repeat this.

---

# 76. Strongest Quality lesson from live-link-patch

One Quality run failed only `difficulty explanation quality`.

The explanation was technically correct but:
- jargon-heavy;
- run-on;
- no practitioner;
- no synthetic/realism statement.

The correct fix touched only `task.toml`.

This is the model for pipeline-preserving repair.

---

# 77. Strongest Similarity lesson

The humanized instruction passed Similarity because of:
- non-template incident voice;
- original mechanism;
- concise symptom description.

Not because of typos.

---

# 78. Strongest Easiness lesson

A task can force broad repository reading and still be easy if one abstraction explains everything.

Once Easiness passes, wait for max-effort Difficulty before changing hardness.

---

# 79. Strongest Difficulty lesson

A task can pass Easiness and still fail Difficulty 8/8 because max-effort agents build full private models and fuzz thoroughly.

Correct response: architectural hardening.

`live-link-patch` passed after the task became:

```text
final linked state
+
intermediate mixed-generation state
+
old execution liveness
+
independent temporal audit
```

---

# 80. Strongest general hardening rule

> **When successful agents all build the same clean model, do not make that model larger. Make it incomplete.**

Find an important real-world truth the model cannot represent. Add it publicly and compose it with the old model.

---

# 81. Strongest general easing rule

> **When failing agents solve the crux but lose on one peripheral convention, fix the convention before touching the crux.**

---

# 82. Strongest verification rule

> **The verifier should re-derive, not trust.**

Re-derive state, hashes, encodings, history, ownership, release, conflicts, schedules.

---

# 83. Strongest specification rule

> **Every strict verifier assertion needs a public legal basis.**

If you cannot quote it, do not grade it.

---

# 84. Strongest instruction rule

> **Instruction says what is broken and what must be true; docs say the contract; the agent decides how to repair it.**

---

# 85. Strongest calibration rule

> **Change one difficulty dimension at a time and read trajectories after every probe.**

---

# 86. Strongest packaging rule

> **Never provide the submission ZIP until oracle/NOP, structural hygiene, and author-side Run Audit task-spec/crux preflight are complete.**

---

# 87. Recommended handoff to a fresh chat

Give:

```text
current official context.md
heads recommendation
context_6.md
context_7.md
context_8.md
context_9.md
last successful task ZIP (style/reference only)
new task feedback/trajectories
```

Tell it:
- do not reskin;
- reuse discipline only;
- board version should be legitimately extreme;
- normal calibration still matters;
- never hide reward-deciding law;
- never package before task-spec/crux proof.

---

# 88. Compact 50-rule operating checklist

1. Current official rules win.
2. Start from a professional failure mode.
3. Predict the agent shortcut.
4. Multi-file is not enough.
5. Couple different truths.
6. Prefer orthogonal reasoning layers.
7. Prefer composed histories.
8. Use deterministic schedules.
9. Keep instruction bug-focused.
10. Keep contract complete.
11. Do not prescribe patch locations.
12. Do not garble prose deliberately.
13. Similarity depends on mechanism.
14. Starter builds/runs.
15. Starter substantial.
16. No BUG/FIXME breadcrumbs.
17. Reference general.
18. Reference is not the spec.
19. Independent verifier.
20. Separate verifier.
21. Submitted code unprivileged.
22. Sealed tests/reward.
23. Oracle = 1.
24. NOP = 0.
25. Build central near miss.
26. Central near miss = 0.
27. Exact output rules public.
28. Lifecycle boundaries public.
29. Error precedence public if graded.
30. Canonical bytes imply canonical public law.
31. Easiness 0–1/3 → proceed.
32. Easiness 2–3/3 → study trajectories.
33. Difficulty 7–8/8 → architectural hardening.
34. Difficulty 1–6/8 → Run Audit.
35. Difficulty 0/8 → classify.
36. Read test counts.
37. Group failures by cause.
38. Healthy miss = documented central invariant.
39. Unhealthy miss = peripheral/undocumented.
40. Task specification designed from day one.
41. Difficulty crux designed from day one.
42. Every strict assertion quotable.
43. Difficulty explanation readable.
44. Name practitioner.
45. State realism/synthetic origin.
46. Never use timeout as hardness.
47. Quality single blocker → surgical fix.
48. Preserve passing gates.
49. Once all gates pass, freeze ZIP.
50. Preserve discipline, never reskin mechanism.

---

# 89. Final operating principle

Do not optimize for:
- maximum file count;
- maximum test count;
- maximum policy count;
- 0/3 at any cost;
- exact 1/8 at any cost;
- hidden traps;
- tiny timeouts;
- unreadable instruction;
- reference-only conventions.

Optimize for:

> **A novel professional repair with a complete public contract, a substantial realistic starter, a sealed independent verifier, and difficulty that comes from preserving one documented invariant across multiple interacting views, identities, lifecycles, processes, historical states, or intermediate transitions.**

The current best calibration evidence is:

```text
live-link-patch:
Easiness   1 / 3
Difficulty 6 / 8
Run Audit  PASS
Quality    PASS
Anti-cheat PASS
```

The reason it passed was not that it had 120 tests. It passed because the final version made **final-state linker correctness insufficient**: a solution also had to preserve safe mixed-generation publication and old-code liveness, and the offline auditor had to independently establish those transition properties.

That is the reasoning architecture future benchmark tasks should aim for.

**End of Context 9**
