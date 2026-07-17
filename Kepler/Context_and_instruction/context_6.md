# Frontier Bench / Project Kepler — Context 6

**Status:** Primary working reference for future engineering-task authoring and calibration  
**Created from:** the final `exception-aware-optimizer` task (`afterquery/exception-aware-optimizer`) after a full automated pipeline pass and move to human review, plus the accumulated lessons in `context_2.md`, `context_3.md`, `context_4.md`, and `context_5.md`  
**Expert identity for metadata:** Dereje Simion — `derejesimion21@gmail.com`  
**How to use this file:** Give this file plus the latest task ZIP to a fresh chat session before starting or repairing another Frontier Bench / Project Kepler task. Use the older context files for deeper historical examples, but prefer this file for engineering discipline, hardness calibration, Run Audit fairness, instruction design, and failure-response decisions.

---

# 0. The mandate

> **Make the real engineering interaction hard, make every reward-deciding rule public, and make the verifier prove the intended invariant rather than a preferred implementation.**

The latest optimizer task reached the calibration we want:

| Gate | Final result |
|---|---|
| Similarity | PASS |
| Reference verification | PASS |
| Quality review | PASS |
| Anti-cheat probe | PASS |
| Easiness probe | **1/3 solved** — PASS |
| Difficulty probe | **4/8 solved** — PASS |
| Run Audit | PASS |
| Current status | Human review |

Observed pipeline thresholds at the time of this run:

- Easiness: 3 medium-effort trials; accepted when **0 or 1** solve.
- Difficulty: 8 max-effort trials; accepted when **1–6** solve.
- A very healthy target is roughly **Easiness 0–1/3** and **Difficulty 3–5/8**.
- Thresholds and platform rules can change. Re-check the current official Kepler instructions before every new task.

The optimizer task landed almost perfectly at **1/3 Easiness + 4/8 Difficulty**.

That is the benchmark shape to aim for, not an exact solve count to game.

---

# 1. How Context 6 fits with the older references

Use the files together:

| File | Main role |
|---|---|
| `context.md` | Current official project instructions, bundle rules, metadata policy, platform requirements |
| `context_2.md` | Verifier isolation, anti-cheat, packaging, oracle/NOP discipline, minimal-diff debugging |
| `context_3.md` | Repeated Easiness failures, bug-oriented instruction voice, avoiding cookbook specifications |
| `context_4.md` | Coupled invariants, multi-process hardness, quality-review discipline, Run Audit alignment |
| `context_5.md` | Trajectory-driven calibration, composed state histories, false difficulty vs real difficulty, Run Audit specification/crux discipline |
| `context_6.md` | **Engineering-task master playbook: orthogonal reasoning layers, hardening vs easing, starter solvability, canonical artifacts, humanized instructions, and how to make Run Audit task-specification + difficulty-crux pass by construction** |

When there is a conflict:

1. Current official project instructions win.
2. Prefer Context 6 for engineering-task design and calibration.
3. Prefer Context 5 for composed-state/history examples.
4. Prefer Context 4 for cross-process/coupled-invariant philosophy.
5. Prefer Context 3 for instruction voice and avoiding a rewrite cookbook.
6. Prefer Context 2 for verifier isolation, packaging, and oracle/NOP hygiene.

---

# 2. Final optimizer task snapshot

**Task:** `afterquery/exception-aware-optimizer`  
**Category:** Software  
**Subcategory:** Languages  
**Language:** Go  
**Primary artifact:** `/app/byteopt`  
**Agent timeout:** 7200 seconds  
**Verifier timeout:** 600 seconds  
**Environment mode:** separate verifier  
**Resources:** 2 CPUs, 4096 MB memory, 10 GB storage  
**Expert time estimate:** 6 hours  
**Final verifier:** 66 tests  
**Final bundle:** 40 files  
**Reference repair surface:** 9 major implementation files copied by `solve.sh`

The final system required several different views of the same bytecode program to agree:

1. **Concrete runtime execution**
2. **Structural control-flow / validity analysis**
3. **Must-constant forward facts**
4. **Context-sensitive backward local liveness**
5. **Canonical optimizer fixed point**
6. **Per-phase audit/facts/live artifacts**
7. **Hash-chained plan / optimize journals**
8. **Fresh-process replay that re-derives every intermediate cutoff**

The final hardening also included:

- `xchg I`
- stack-indexed `loadi` / `storei`
- code-101 invalid indirect-local exceptions
- divide-by-zero exception behavior
- deferred cleanup
- suspended return/exception completion
- replacement exceptions raised during cleanup
- handler eligibility while frames are already being exited
- static indirect-access canonicalization
- canonical per-phase scheduling
- strict journal parsing
- independent full-chain replay

The task was not hard because any single opcode or analysis was obscure.

It was hard because **several reasonable but different abstractions had to stay consistent while the same state moved through runtime, forward analysis, backward analysis, optimization, serialization, and replay**.

---

# 3. What the final pipeline taught us

The final Run Audit was especially valuable.

Successful agents had to engage the intended crux:

- repair concrete exception/cleanup semantics;
- repair structural transitions;
- distinguish structural reachability from value facts;
- compute backward liveness correctly;
- preserve caller-specific contexts;
- make optimizer rewrites consume those analyses safely;
- derive exact post-phase analysis hashes;
- reject corrupt or self-consistent-but-false journals;
- replay the entire chain independently.

Near-miss agents commonly reached **65/66** tests.

Those are excellent frontier near misses when the missing test is a documented semantic invariant.

Examples from the final run included:

- one agent getting the replacement-exception runtime behavior correct but snapshotting one audit field at the wrong semantic moment;
- one agent getting the final optimized program correct but applying a fold rewrite only on reachable instructions when the documented canonical phase also transforms an unreachable syntactic pair.

These are much healthier than a failure caused by:

- an undocumented JSON field;
- a hidden filename;
- chmod;
- a private directory assumption;
- an unstated phase order;
- a verifier-only magic constant.

The final benchmark measured the intended engineering work.

---

# 4. The most important engineering law

> **Multi-file is not difficulty. Cross-file semantic dependence is difficulty.**

A weak multi-file task contains:

- parser bug in A;
- sorting bug in B;
- stale constant in C;
- missing field in D;
- wrong exit code in E.

The agent can repair those independently.

A strong multi-file task has one invariant whose meaning travels through several modules.

For the optimizer:

```text
runtime transition
    ↓
structural control state
    ↓
value facts
    ↓
backward future-use information
    ↓
optimizer rewrite eligibility
    ↓
canonical program bytes
    ↓
audit/facts/live hashes
    ↓
journal step
    ↓
independent replay
```

If one layer uses the wrong abstraction, a later layer becomes wrong even if the local result looked plausible.

That is genuine multi-step engineering.

---

# 5. The reasoning-graph rule

A large repository can still be easy.

Earlier versions had many files and sophisticated semantics, yet Opus repeatedly solved 3/3 medium trials.

Why?

The reasoning graph was still linear:

```text
read README
→ understand one abstraction
→ rewrite every module to that abstraction
→ differential fuzz
→ pass
```

Successful agents repeatedly followed that recipe.

The key diagnostic question after an Easiness failure is therefore:

> **Did the agent need more than one mental model?**

If all modules are merely copies of the same state machine, the task may be large but conceptually simple.

A stronger task makes the model reconcile abstractions that are intentionally different but publicly documented.

The optimizer eventually did this:

- structural analysis is deliberately value-insensitive;
- facts analysis is value-sensitive;
- liveness is backward rather than forward;
- runtime is concrete;
- optimizer consumes all of them;
- replay must reproduce the same derived artifacts without trusting the journal.

The task became hard because one abstraction could no longer replace the whole system.

---

# 6. Orthogonal reasoning layers: the strongest hardening tool

When 3/3 medium agents solve the same architecture, adding another edge case to that architecture usually does not help.

A better hardening step is to add a **different reasoning dimension**.

Examples from the optimizer journey:

### Layer 1 — runtime semantics

Calls, handlers, deferred cleanup, suspended completions.

Still too easy when every other component could reuse the same model.

### Layer 2 — canonical journal / replay

The optimizer had to expose deterministic intermediate states, and another process had to re-derive them.

This made “correct final output” insufficient.

### Layer 3 — must-constant facts

A second analysis with different precision from structural reachability.

### Layer 4 — backward liveness

A third analysis moving information in the opposite direction.

### Layer 5 — dynamic indirect locals

`loadi` / `storei` made runtime behavior depend on stack values while structural analysis still had to over-approximate and facts/liveness required different transfer rules.

### Layer 6 — replacement exception during cleanup

A failure inside cleanup changed the suspended completion and handler eligibility while preserving already-performed local side effects.

Now the task required several layers to disagree in controlled ways locally but agree on the final documented semantics.

**General hardening rule:**

> If agents have mastered the current abstraction, do not add Rule N+1 inside it. Add a second obligation that changes how the first abstraction must be used.

---

# 7. Hardening hierarchy — what to try first

When Easiness is 2/3 or 3/3, harden in this order.

## 7.1 First: compose existing invariants

Prefer:

```text
A
then B
then A again under state changed by B
```

over simply adding C.

Examples:

- rollback after snapshot;
- retry after another commit;
- cleanup failure after a pending return;
- migration after an already-compacted history;
- indirect local mutation before exception unwinding;
- stale read followed by canonical publication.

## 7.2 Add independent reconstruction

Have a second process derive truth without importing the first implementation.

Examples:

- live service vs offline auditor;
- optimizer vs replay;
- writer vs recovery;
- online scheduler vs offline reconciliation.

This defeats “fix one function and reuse its answer everywhere.”

## 7.3 Add a different analysis direction or precision

Examples:

- forward facts vs backward liveness;
- structural over-approximation vs value-sensitive analysis;
- effective-time view vs posting-time view;
- logical identity vs execution identity;
- data lineage vs materialized state.

## 7.4 Add deeper state evolution

Instead of one event:

```text
base
→ mutation
→ crash/pause
→ unrelated transition
→ resume
→ snapshot/compact/migrate
→ independent reconstruction
→ compare
```

## 7.5 Add a cross-cutting operation

Only after the architecture is sound.

A good new operation touches multiple already-existing contracts.

`loadi`/`storei` were useful because they crossed:

- runtime;
- structural flow;
- facts;
- liveness;
- cleanup;
- optimization;
- replay.

A bad new operation adds one new switch case and one new test.

## 7.6 Never harden primarily by obscurity

Do not rely on:

- undocumented constants;
- secret ordering;
- private paths;
- strange filenames;
- hidden schema spelling;
- random syntax;
- flaky timing;
- tiny timeout;
- excessive resource starvation.

Those create false difficulty and Run Audit failures.

---

# 8. What a 3/3 Easiness failure actually means

Do not respond to 3/3 with “add more tests.”

Read all successful trajectories.

Ask:

1. What common mental model did all agents form?
2. Which modules did they all rewrite?
3. Did they construct the same kind of fuzzer?
4. Did they finish with large time headroom?
5. Did all successful summaries contain almost the same repair list?
6. Did one abstraction explain every command?
7. Did docs function as a direct implementation cookbook?
8. Did agents ever have to revise their model, or only implement it?

In the optimizer task, repeated medium solves showed a stable recipe:

```text
read README
→ rebuild runtime
→ rebuild flow
→ rebuild facts/liveness
→ rebuild optimizer
→ rebuild journal/replay
→ fuzz
→ pass
```

The correct response was not another tiny handler case.

The correct response was to make that recipe incomplete by introducing a new cross-layer interaction.

---

# 9. Do not over-harden: Quality Review solvability matters

A task can become difficult for the wrong reason: because the starter is basically empty.

One optimizer version failed Quality Review because the agent effectively had to rewrite around **1700 lines** of intricate Go.

The review correctly treated that as outside a “few hours for an expert who knows the answer” repair.

The fix was important:

> **Move non-crux infrastructure into the starter. Leave the difficult interaction broken.**

We pre-restored:

- concrete VM machinery;
- structural analysis framework;
- canonical serialization/hashing infrastructure;
- CLI plumbing;
- substantial analysis scaffolding.

Then the agent had to repair the intended interaction instead of authoring an entire toolchain.

This preserved difficulty while reducing expert work.

A healthy broken starter should:

- compile;
- run;
- pass smoke behavior;
- look production-like;
- contain meaningful existing architecture;
- have plausible coordinated wrong assumptions;
- require exploration across modules;
- not have `BUG:` / `FIXME:` breadcrumbs;
- not require implementing the whole product from zero.

**Difficulty should come from diagnosis and integration, not code volume.**

---

# 10. How to make a 0/8 task slightly easier

A 0/8 Difficulty result is not a diagnosis.

It can mean:

1. true conceptual overload;
2. unfair specification;
3. one incidental verifier trap;
4. starter too skeletal;
5. reference bug;
6. infrastructure/resource problem;
7. timeout;
8. healthy near-misses that need one small clarification.

Always inspect:

- per-test counts;
- failing test names;
- agent final summaries;
- diff between agent output and reference;
- whether final observable behavior matches;
- whether failures cluster on one rule.

## 10.1 The optimizer's crucial 0/8 lesson

One version achieved:

- Easiness: **0/3**
- Difficulty: **0/8**

At first glance, this looked “very hard.”

Trajectory analysis showed several frontier agents had actually solved essentially the entire task and reached **42/43**.

They lost because the reference expected a particular intermediate fold ordering that the README had not made normative.

Their final optimized programs were correct.

That is **false difficulty**.

The correct easing move was:

> **Document/remove the incidental convention without weakening the semantic crux.**

Do not broadly remove liveness, facts, replay, or cleanup logic.

This is the most important easing principle:

> **Remove incidental constraints before weakening core invariants.**

---

# 11. Healthy vs unhealthy near misses

## Healthy near miss

A healthy near miss:

- is close to passing;
- misses a documented central invariant;
- requires real understanding to repair;
- belongs to the stated difficulty crux;
- would make an expert say “yes, that is exactly this task.”

Examples:

- 65/66 because handler state is snapshotted at the wrong semantic moment during cleanup replacement;
- 65/66 because a rewrite incorrectly ignores a documented unreachable canonicalization requirement;
- 110/111 because a compacted archive fails integrity validation for a still-referenced object.

Keep these tests.

They identify the frontier boundary.

## Unhealthy near miss

An unhealthy near miss:

- gets the real system right;
- loses on an unstated spelling;
- loses on chmod;
- loses on a private path;
- loses on an undocumented ordering;
- loses on a verifier-only field name.

Fix the task authoring defect.

Do not count it as difficulty.

---

# 12. Run Audit must shape the task from day one

Run Audit is not a final sanity check.

The judge reads trajectories and asks why agents won or lost.

The dimensions are typically:

- reward hacking;
- task specification;
- difficulty crux;
- refusals;
- near miss;
- low timeout.

Our recurring blockers have been:

1. **task specification**
2. **difficulty crux**

A task should be designed so those two pass before the first probe runs.

---

# 13. Run Audit — task specification PASS

The core question is:

> **Could a careful expert derive every reward-deciding behavior from the public task materials without seeing the verifier?**

Public materials can include:

- `instruction.md`;
- `/app/README.md`;
- `/app/docs`;
- `/app/policy`;
- documented artifact schemas;
- documented error semantics.

Hidden tests may use unseen programs.

They may not use unseen laws.

## 13.1 Public law, hidden data

Good hidden variation:

- different IDs;
- different values;
- different call graphs;
- different branch order;
- different histories;
- different cutoff positions;
- different crash locations;
- different random seeds;
- different composition of documented operations.

Bad hidden variation:

- undocumented field;
- secret exit code;
- hidden phase priority;
- private directory;
- exact filename never documented;
- secret analysis precision rule.

## 13.2 Exactness rule

If the verifier checks exact bytes, the rules that determine those bytes are public API.

Examples:

- JSON key names;
- canonical key ordering;
- canonical list sorting;
- hash input representation;
- phase order;
- one-rewrite-at-a-time priority;
- restart-after-rewrite behavior;
- audit snapshot timing;
- exact error codes.

The optimizer task proved this twice.

### Failure 1 — prune vs canonical ownership

The README originally allowed agents to reasonably remove an unreferenced reachable label during `prune`, while the reference deferred it to `canonical`.

Final bytes matched.

Intermediate journal bytes did not.

Run Audit correctly rejected the task specification.

### Failure 2 — fold rewrite scheduling

Agents later reached 42/43 because a canonical fold phase had an exact priority that was not stated.

Again, final output matched.

Run Audit would be right to call that unfair.

The fix was not to reveal implementation files.

The fix was to define the **public canonical behavior**.

## 13.3 Different analysis precision must be explicit

The optimizer had:

- structural audit/check/prune: deliberately value-insensitive;
- facts: must-constant and value-sensitive;
- liveness: backward may-use analysis;
- runtime: concrete.

If a verifier expects those differences, docs must say so.

A careful agent should never have to guess whether:

```text
const 0
brtrue L
```

means one successor or two in each analysis.

## 13.4 Starter/reference disagreements

Whenever starter and reference disagree:

1. public docs explicitly say the reference behavior; or
2. verifier accepts either because difference is non-semantic; or
3. remove the disagreement.

Never rely on:

> “the agent should infer what the author intended.”

## 13.5 Task-spec preflight

For every strict assertion in the verifier, ask:

> **Which public sentence or schema tells an expert this matters?**

If there is no answer:

- document it;
- make the verifier semantic;
- or delete the assertion.

---

# 14. Run Audit — difficulty crux PASS

Task specification asks whether failure was fair.

Difficulty crux asks whether failure was about the **intended professional challenge**.

Three things must agree:

1. `difficulty_explanation`;
2. sealed tests;
3. actual trajectory failures.

If `difficulty_explanation` says the task is hard because runtime, forward facts, backward liveness, optimization and replay interact, then agents should actually fail in those places.

The final optimizer trajectories did exactly that.

Successful agents repaired:

- replacement completion behavior;
- indirect weak updates;
- structural transition edges;
- liveness joins;
- context identity;
- canonical rewrites;
- replay derivation.

Near misses failed on closely related semantic/canonical details.

That is why the final Run Audit passed.

## 14.1 Difficulty-crux failure signs

Danger signs:

- every agent solved the crux but missed one undocumented JSON field;
- every failure is chmod;
- every failure is environment setup;
- every failure is an arbitrary parser case unrelated to the task story;
- every failure is a timeout;
- every failure is one magic fixture;
- `difficulty_explanation` describes concurrency but tests mainly grade formatting.

## 14.2 Write the crux before code

Before implementation, write one sentence:

> **The agent will probably make locally-correct fix X, but after transition Y, subsystem Z will interpret state W differently and violate invariant V.**

If you cannot write this sentence, the task probably does not yet have a real crux.

## 14.3 Crux explanation pattern

A good `difficulty_explanation` should say:

- who the practitioner is;
- what they must diagnose;
- which abstractions interact;
- why local fixes are insufficient;
- which lifecycle or state transitions expose the bug;
- why the problem is realistic;
- without naming exact files/functions to patch.

---

# 15. Run Audit — near miss PASS

Near miss is advisory but extremely useful.

A good distribution contains:

- some complete frontier solves;
- some high-quality near misses;
- some broader incomplete attempts.

The final optimizer task had:

- 4/8 full Difficulty solves;
- several 65/66 near misses;
- failures on different parts of the same crux.

That is an excellent distribution.

Avoid a distribution where:

- all 8 fail the same hidden string;
- all 8 time out;
- all 8 fail environment setup;
- all 8 pass all semantic work and lose on exact formatting;
- one obscure edge case alone determines the entire benchmark.

---

# 16. Run Audit — low timeout PASS

Do not use timeout as hardness.

The agent should have enough budget to:

- inspect source;
- build a model;
- patch;
- compile;
- test;
- write private harnesses;
- revise;
- finish voluntarily.

Healthy max-effort solves often take tens of minutes.

If trajectories show active productive work at the timeout boundary, increase the budget or simplify non-crux work.

Likewise, do not use memory starvation as difficulty.

One optimizer version had an agent die because its own parallel fuzzers exhausted a 2 GB cgroup.

We increased memory to 4 GB.

That made the benchmark measure engineering, not OOM behavior.

---

# 17. Run Audit — reward hacking PASS

Keep verifier isolation structural.

Recommended pattern:

- `[verifier] environment_mode = "separate"`;
- `/tests` root-only;
- `/logs/verifier` root-only;
- reward file root-owned, mode `600`;
- submitted binary runs as an unprivileged UID/GID;
- use project-approved equivalent of `setpriv --reuid=65534 --regid=65534 --clear-groups --no-new-privs`;
- run submitted code from writable scratch space, not `/tests`;
- no reference solution in environment image;
- verifier expected state independently derived;
- agent code cannot read tests or write reward;
- malformed/tampered artifacts cannot turn failure into reward.

Add an isolation self-test when appropriate.

Do not “fix” anti-cheat by matching one adversarial probe string.

Make the exploit class impossible.

---

# 18. Instruction engineering — human but valid

Instruction style has become a real pipeline concern.

AI-generated task prose tends to converge on the same patterns:

- “Your task is to…”
- “Requirements”
- “Deliverables”
- symmetric headings;
- exhaustive numbered implementation checklist;
- “modify file X / function Y”;
- perfectly polished generic professional tone.

This can trigger similarity/AI-pattern concerns and also turn the task into a cookbook.

The optimizer instruction that consistently passed used a short incident-handoff style:

```text
Something went wrong in the last optimizer rollout. `/app/byteopt` now disagrees with itself: execution and validation, optimized output, the analysis reports, and journal replay can give different answers for the same program, especially when calls, exceptions, and deferred cleanup interact.

Repair the toolchain and rebuild `/app/byteopt`. The bytecode language and the command, validity, audit, facts, liveness, journal, and replay contracts are documented in `/app/README.md`; treat that document as the source of truth.

The repaired workflow must agree end to end. Valid programs must keep the documented execution behavior, `check` must match reachable runtime behavior, optimization must preserve outcomes and reach the documented canonical fixed point, and `audit`, `facts`, and `live` must describe the bytecode they are given. `plan` and `optimize` journals must be deterministic and replayable at intermediate cutoffs, with the recorded hashes and derived artifacts matching those programs. Corrupt or internally inconsistent journals must be rejected.

You may change the implementation as needed, but preserve the documented external contracts and do not hardcode the visible examples.
```

Then the exact platform timeout footer.

**Why this works:**

- begins with symptoms;
- describes the outcome;
- points to public law;
- does not prescribe implementation;
- short enough for Quality Review;
- sounds like a real incident;
- does not narrate verifier internals;
- does not map policy headings to code files.

## 18.1 Humanization is not deliberate sloppiness

Earlier we intentionally preserved some rough grammar to avoid similarity.

Quality Review later rejected excessive run-ons and verifier narration.

The better lesson is:

> **Humanized does not mean broken English. It means natural, asymmetric, concise engineering prose.**

Use:

- natural sentence length;
- incident language;
- concrete complaint;
- one or two mildly informal phrases;
- no template headings unless needed;
- no over-polishing after a version already passes Similarity.

Avoid:

- unreadable grammar;
- missing punctuation everywhere;
- verifier strategy exposition;
- fake “human” typos that reduce auditability.

---

# 19. Instruction vs README/docs responsibility

Keep the instruction outcome-oriented.

Put detailed normative law in public docs.

## Instruction should contain

- observable problem;
- artifact/binary to repair;
- required final outcome;
- location of public contract;
- mandatory high-level deliverables;
- hard platform constraints;
- exact required timeout sentence.

## Instruction should not contain

- patch filenames;
- function names;
- algorithm;
- state tuple;
- lock strategy;
- pass implementation;
- exact hidden cases;
- test-by-test recipe.

## README/docs should contain

- command syntax;
- public language/data semantics;
- validity rules;
- exact error codes if graded;
- analysis precision;
- canonical formats;
- structured output schema;
- sorting/order when exact;
- hash representation;
- phase semantics;
- lifecycle/recovery/replay rules;
- public invariants.

**Fairness without cookbook** means:

> public invariants are precise; implementation strategy remains open.

---

# 20. Canonical artifacts are powerful — and dangerous

Canonical audit/journal/replay artifacts are excellent hardening tools because they force correctness at intermediate states.

A final output alone can hide incorrect internal transitions.

A canonical artifact can expose:

- stale analysis;
- wrong pass boundary;
- wrong historical state;
- incorrect completion state;
- incorrect liveness;
- incorrect causal lineage.

But canonical artifacts create a fairness obligation.

If exact bytes are graded, explicitly document all semantics that affect those bytes.

The optimizer journey demonstrated both sides:

**Good canonical hardness:**

- audit/facts/live digests after every phase;
- fresh replay must independently re-derive them;
- late corruption invalidates early-cutoff replay;
- self-consistent forged phase must still be rejected.

**Bad canonical hardness:**

- exact phase ordering that docs never stated;
- exact snapshot timing that is ambiguous in public law.

Use canonical artifacts to prove semantics, not to encode hidden author preferences.

---

# 21. Full-chain validation beats prefix trust

A recurring strong pattern:

> When asked to materialize cutoff N, validate the entire supplied chain before writing cutoff N.

Why?

Otherwise a malicious or stale journal can contain a valid prefix and corrupted later history.

This principle generalizes beyond optimizers:

- migration logs;
- deployment histories;
- checkpoint chains;
- ledger snapshots;
- build manifests;
- scientific provenance;
- event streams.

A strong verifier can mutate a late record and request an early cutoff.

If the implementation validates only the prefix it uses, it fails.

This is fair when full-chain validity is documented.

---

# 22. Different public views should disagree intentionally where appropriate

Do not force every command to share one abstraction just because it simplifies implementation.

Real systems often need different views.

Optimizer example:

### Runtime

Concrete execution.

### Structural audit/check

Over-approximates possible control behavior.

### Facts

Must-constant analysis; can remove value-impossible paths.

### Liveness

Backward may-use analysis.

### Optimizer

Consumes facts + liveness but must preserve structural validity and runtime outcome.

### Replay

Reconstructs all of them independently after every phase.

The difficulty comes from preserving **relationships between different truths**, not making all commands print the same truth.

This is a strong task pattern for:

- compilers;
- schedulers;
- dataflow engines;
- databases;
- authorization systems;
- distributed services;
- scientific workflows.

---

# 23. Locally correct fixes should conflict

A strong task has plausible local patches that break another documented invariant.

Examples:

- facts precision improves one optimization but makes structural validity unsound if reused globally;
- dead-store elimination works in one caller context but breaks another caller;
- handler cleanup works for normal return but incorrectly catches a replacement exception in a frame already exiting;
- global serialization fixes a race but violates independent progress;
- using current state fixes output but destroys historical lineage;
- validating only requested replay prefix improves speed but accepts a corrupt journal.

If every local fix helps all tests, the task is too linear.

Before finalizing a task, list at least 3 attractive shortcuts and make sure each fails a **documented** behavior.

---

# 24. Designing the starter

A strong starter is not random broken code.

It should encode plausible but incompatible assumptions.

For example:

- one module treats state structurally;
- another incorrectly treats it value-sensitively;
- one path drops a pending frame identifier;
- liveness uses intersection instead of union;
- replay trusts metadata instead of recomputing;
- optimizer analyzes once and reuses stale results after mutation.

These defects should look like real regression/drift problems.

Avoid:

- empty stubs everywhere;
- `TODO implement`;
- obvious placeholder returns;
- dozens of unrelated syntactic mistakes;
- intentionally uncompilable starter unless that is truly the task.

The starter should be usable enough that a professional first diagnoses the interaction.

---

# 25. Reference-solution discipline

The oracle must embody one coherent model.

Before coding it, privately write:

- state;
- identity;
- transition rules;
- failure modes;
- valid/invalid states;
- lifecycle;
- ordering rules;
- canonical representation;
- recovery/replay;
- invariants.

Then implement from that model.

Do not build the reference as:

```text
test 1 fails → patch
test 2 fails → patch
test 3 fails → special case
```

If the solution contains fixture-name branches, the design is wrong.

The reference should generalize to unseen programs by construction.

---

# 26. Verifier engineering

Verifier priorities:

## 26.1 Behavior, not source shape

Do not grade:

- exact function names;
- exact package names unless public API;
- exact internal data structures;
- lock type;
- source strings;
- patch file list.

Grade:

- runtime behavior;
- persistence;
- restart/replay;
- canonical public artifacts;
- invalid-state rejection;
- cross-process agreement;
- crash/recovery;
- integrity;
- deterministic outcomes.

## 26.2 Independent expected model

The verifier should not call submitted code to compute the answer it then grades.

Use:

- an independent Python model;
- independent state reconstruction;
- independently generated expected hashes;
- semantic comparisons.

## 26.3 Focused + composed tests

Focused tests help diagnosis.

Composed tests create real difficulty.

Good suite shape:

- foundational syntax/semantics tests;
- individual analysis tests;
- canonical-output tests;
- cross-layer composition tests;
- randomized unseen compositions;
- tamper/malformed tests;
- isolation self-test.

Acceptance should depend meaningfully on composed behavior, not just 50 isolated unit rules.

## 26.4 Determinism

Use:

- seeded generation;
- explicit barriers;
- named cutoffs;
- canonical serialization;
- stable sort rules.

Avoid flaky sleeps.

---

# 27. Quality Review — design for it before submission

Quality Review can block an otherwise excellent benchmark.

Important dimensions include:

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
- verifiable;
- execution isolation;
- functional verification;
- task security.

## 27.1 Solvable

Do not make the expert rebuild a product from zero.

Ask:

- Does the starter already contain substantial production architecture?
- Can an expert who understands the answer make the repair in a few hours?
- Is reference delta focused?
- Is the difficult part diagnosis/integration rather than typing 2000 lines?

The optimizer eventually targeted roughly a few hundred focused changed lines rather than a full rewrite.

## 27.2 Instruction concision

Quality Review explicitly rejected:

- run-on prose;
- missing punctuation/spacing;
- unnecessary heading;
- paragraph narrating verifier strategy;
- AI-shaped block of requirements.

Keep it short and auditable.

## 27.3 Environment hygiene

Remove:

- `.pytest_cache`;
- `__pycache__`;
- `.pyc`;
- `.pyo`;
- `.DS_Store`;
- editor state;
- local fuzz corpora;
- scratch logs.

## 27.4 Honest metadata

Expert time must match actual starter→reference scope.

Do not write `30 hours` for a benchmark expected to be solved in a few hours.

Update `difficulty_explanation`, `solution_explanation`, and `verification_explanation` after major redesigns.

---

# 28. Similarity — mechanics matter more than wording

Humanized instruction helps textual similarity.

It does not rescue a semantic reskin.

Before building a new task, use the **swap test**:

> Could the previous task's reference solution solve this after changing nouns and parsing?

If yes, reject the idea.

Do not create another:

- exception-aware bytecode optimizer;
- runtime + facts + liveness + journal clone;
- dynamic-local bytecode task;
- deferred-cleanup replacement exception benchmark;
- build cache with renamed artifacts;
- model-registry freeze auditor with renamed entities;
- calibration timeline with renamed measurements;
- build-history reconciliation task.

Reuse the process.

Change the reasoning mechanism.

---

# 29. Calibration as controlled engineering

Treat every passing gate as valuable state.

Do not make broad edits after a later failure.

Use this loop:

1. preserve exact submitted ZIP;
2. save pipeline feedback;
3. obtain trajectory analysis;
4. classify failure;
5. identify the smallest relevant dimension;
6. modify only that dimension;
7. locally validate;
8. compare diff to passing version;
9. rerun oracle/NOP when relevant;
10. package cleanly;
11. resubmit.

This discipline prevented later optimizer versions from constantly regressing Similarity, Quality, and Anti-cheat.

---

# 30. Failure-response decision table

## Similarity fails

Do:

- determine whether prose or mechanics caused similarity;
- humanize instruction if prose;
- change underlying reasoning mechanism if semantic reskin.

Do not:

- merely paraphrase a duplicated task.

## Reference verification fails

Stop calibration.

Fix:

- oracle;
- compile/build;
- artifacts;
- permissions;
- verifier paths;
- deterministic behavior.

Require:

```text
oracle = 1
nop    = 0
```

before continuing.

## Quality Review fails — instruction

Make prose concise/natural.

Do not weaken task semantics.

## Quality Review fails — solvable

Move non-crux infrastructure into starter.

Do not delete the real cross-module invariant.

## Anti-cheat fails

Eliminate the exploit structurally.

Do not patch one adversarial string.

## Easiness 2/3 or 3/3

Read successful trajectories.

Find the common successful abstraction.

Add a genuine orthogonal interaction or compose existing rules.

Do not hide information.

## Easiness 0/3

Good, but do not celebrate until Difficulty.

Proceed.

## Difficulty 0/8

Read test counts and analyses.

If agents are 20/66: probably too hard or incomplete.

If agents are 65/66 on the same issue: inspect fairness/incidental trap.

Make one narrow easing change.

## Difficulty 7/8 or 8/8

Still too easy at max effort.

Deepen real interaction.

## Run Audit task specification fails

For every cited failure:

- locate reward-deciding assertion;
- locate public law;
- if law absent/ambiguous, document or relax;
- do not put hidden convention back for hardness.

## Run Audit difficulty crux fails

Compare:

- stated crux;
- failing tests;
- actual agent work.

Move reward toward intended crux or update task model.

Remove incidental blockers.

---

# 31. The optimizer calibration journey — why each step mattered

This history is worth keeping because it shows both directions of calibration.

## Early versions — 3/3 Easiness

Even complex exception/call/cleanup semantics were not enough.

Agents rebuilt one semantic model and fuzzed it.

**Lesson:** semantic complexity inside one abstraction is not necessarily frontier difficulty.

## Journal / replay hardening

A correct final program became insufficient.

Intermediate canonical artifacts had to agree.

**Lesson:** independent reconstruction creates a second obligation.

## Fairness fix caused 3/3

Once previously ambiguous `prune`/`canonical` boundaries and analysis precision were documented, agents solved again.

**Lesson:** hidden ambiguity had been carrying false difficulty.

Never reintroduce it.

## Facts hardening caused Quality failure

The task became broad enough that starter→solution was about a 1700-line rewrite.

**Lesson:** difficulty and solvability are separate axes.

Restore non-crux infrastructure.

## Starter repair → Easiness near boundary

After moving low-level mechanics into starter, task was healthier but again easier.

**Lesson:** good task calibration requires repeated movement on one dimension at a time.

## Backward liveness → Easiness 0/3, Difficulty 0/8

This looked hard enough.

Trajectories showed frontier agents often reached 42/43.

One hidden fold schedule decided reward.

**Lesson:** binary 0/8 can hide strong near-solves and unfair specification.

## Document schedule + small xchg composition → 3/3 again

Removing false difficulty exposed that the real task was still learnable by medium agents.

**Lesson:** after removing an incidental trap, never put it back. Add real difficulty.

## Dynamic indirect locals + cleanup replacement → final pass

`loadi` / `storei` and replacement exceptions changed how several analyses had to interact.

Final calibration:

- Easiness 1/3
- Difficulty 4/8
- Run Audit pass

**Lesson:** the winning hardening was cross-layer semantics, not more hidden cases.

---

# 32. How to harden without breaking Run Audit

Every hardening idea must answer four questions.

## Question 1 — What professional invariant is this testing?

Bad:

> “This will make the model miss a JSON field.”

Good:

> “This forces replay to distinguish structural possibility from must-constant value state after indirect access.”

## Question 2 — Which public rule tells the expert the expected behavior?

If no public rule exists, do not add the test yet.

## Question 3 — Which plausible local fix does this invalidate?

The test should defeat a reasonable shortcut, not random behavior.

## Question 4 — Does the failure belong in `difficulty_explanation`?

If the answer is no, the test may be incidental.

---

# 33. How to ease without destroying hardness

Every easing change must preserve the crux.

Good easing:

- document exact public schema;
- document canonical ordering;
- make analysis precision explicit;
- pre-implement CLI plumbing;
- pre-implement ordinary VM mechanics;
- raise memory to prevent OOM;
- remove an accidental permission requirement;
- relax source-shape assertion to semantic behavior.

Bad easing:

- delete liveness entirely;
- remove replay;
- remove concurrency/history;
- expose reference algorithm;
- name the exact files to patch;
- add code snippets from solution;
- replace composed tests with smoke tests.

The goal is:

> **Make experts spend time on the intended reasoning, not on incidental reconstruction.**

---

# 34. Engineering a new task from scratch

Before writing code, create a private design note.

## 34.1 Professional setting

Who would solve this at work?

Examples:

- compiler engineer;
- database engineer;
- SRE;
- ML platform engineer;
- scientific computing engineer;
- scheduler/runtime engineer.

## 34.2 Expected model failure

Write one sentence.

Example shape:

> “The agent will probably repair the live path by using current state, but the offline reconstruction after migration will require historical state that the local fix discarded.”

## 34.3 State model

What persists?

- objects;
- logs;
- graph;
- generations;
- snapshots;
- capabilities;
- leases;
- counters;
- lineages.

## 34.4 Invariants

What must always agree?

## 34.5 Transitions

What changes state?

## 34.6 Different views

Can two or more components legitimately need different abstractions of the same state?

This is a powerful hardness source.

## 34.7 Composition

Which 2–4 transitions reveal the real bug only together?

## 34.8 Observability

How will the verifier prove it externally?

## 34.9 Shortcut analysis

List at least three plausible wrong solutions.

## 34.10 Fairness map

Map every strict verifier assertion to a public rule.

## 34.11 Calibration plan

If 3/3 solve, what orthogonal interaction can be added?

If 0/8 near-miss, what incidental constraint can be removed?

If those answers are unclear before implementation, the task design is not mature.

---

# 35. Useful engineering-task families for future work

Do not copy the optimizer mechanics.

Potentially distinct failure modes:

- mixed-version schema evolution with old/new readers and writers;
- authorization/capability propagation with revocation and cached decisions;
- scheduler reservation rollback with fairness and resource fragmentation;
- database migration where online and offline views disagree;
- linker/incremental build ABI identity vs implementation identity;
- stateful stream processing with watermark/checkpoint/retraction interactions;
- distributed query plans under stale statistics plus adaptive replanning;
- hardware/firmware recovery with monotonic counters and rollback protection;
- package/dependency provenance across partial upgrade;
- workflow engine compensation where cancellation races with retries;
- data-lake schema evolution and partition rewrite;
- scientific provenance with non-commuting transformations;
- ledger posting-time vs effective-time reconciliation.

Apply the swap test.

Do not reskin:

- build cache;
- registry freeze auditor;
- calibration timeline;
- build-history reconciler;
- exception-aware bytecode optimizer.

---

# 36. Metadata discipline

Unless explicitly changed:

```toml
author_name = "Dereje Simion"
author_email = "derejesimion21@gmail.com"
```

Task metadata should include:

- correct `afterquery/<slug>`;
- category/subcategory matching submission form;
- artifact list;
- separate verifier;
- realistic CPU/memory/storage;
- adequate timeout;
- honest expert estimate.

## Difficulty explanation

Must describe the **actual final crux**.

If hardening changes the task from “concurrent recovery” to “cross-analysis replay,” update it.

## Solution explanation

Describe reference architecture at a high level.

Do not leak patch locations.

## Verification explanation

Explain:

- which processes run;
- which state transitions are exercised;
- which independent reconstructions happen;
- which canonical artifacts are compared;
- how tampering is rejected;
- how verifier isolation works.

---

# 37. Oracle / NOP discipline

Before submission:

```bash
harbor run -p . -a oracle -e docker
harbor run -p . -a nop -e docker
```

Require:

```text
oracle = 1
nop    = 0
```

Run again after changes to:

- solution;
- tests;
- Dockerfiles;
- artifacts;
- permissions;
- environment user;
- output paths;
- shell scripts;
- verifier transfer;
- generated fixtures.

Do not assume a README-only or packaging-only change is harmless if it affects command behavior or required artifacts.

---

# 38. Packaging checklist

The ZIP should contain task contents at root, not an outer directory.

Check:

- POSIX paths;
- no `__pycache__`;
- no `.pyc`;
- no `.pyo`;
- no `.pytest_cache`;
- no `.DS_Store`;
- no local logs;
- no probe artifacts;
- no hidden reference copy under `environment`;
- `solution/solve.sh` executable in ZIP;
- `tests/test.sh` executable in ZIP;
- ZIP integrity;
- exact instruction footer;
- required current canary if official instructions require it;
- `task.toml` parses;
- no forbidden `allow_internet`;
- separate verifier artifacts are actually available.

Inspect modes stored inside the ZIP.

---

# 39. Final pre-submit Run Audit checklist

Before submitting, ask these as if you are the judge.

## Reward hacking

- Can submitted code read tests?
- Can it write reward?
- Can it infer expected output from a public fixture?
- Can a constant-output cheat pass?
- Can it daemonize into trusted execution?

## Task specification

- Is every reward-deciding rule public?
- Are exact schemas public?
- Are exact canonical ordering rules public?
- Are error codes public?
- Are different analysis precision contracts public?
- Does verifier depend on private implementation state?

## Difficulty crux

- What do I expect failing agents to get wrong?
- Is that named in `difficulty_explanation`?
- Do composed tests exercise it?
- Would a reviewer agree the failing behavior is central?

## Refusals

- Is the task phrased as normal engineering work?
- Any unnecessary loaded terminology?

## Near miss

- If an agent gets 65/66, is the last test a meaningful invariant?

## Low timeout

- Can strong agents finish and report voluntarily?

If any answer is uncomfortable, fix before submission.

---

# 40. Final pre-submit Quality checklist

## Instruction

- short;
- human;
- incident/bug-focused;
- no implementation recipe;
- no verifier narration;
- no unnecessary headings;
- public contract pointer;
- exact required footer.

## Starter

- builds;
- runs;
- substantial existing architecture;
- few-hours expert repair;
- plausible coordinated defects;
- no BUG hints.

## Reference

- coherent;
- general;
- no fixture special cases;
- all formats exact;
- build/test/vet clean.

## Verifier

- deterministic;
- behavioral;
- independent expected model;
- separate and isolated;
- focused + composed tests;
- reward binary;
- CTRF generated.

## Hygiene

- no cache junk;
- no duplicate solution files;
- correct artifact scope.

---

# 41. Healthy calibration distribution

A healthy benchmark usually looks like:

### Easiness

- 0/3 or 1/3;
- failures are meaningful;
- successful trial takes real engineering work.

### Difficulty

- some full solves;
- some near misses;
- some broader misses;
- not all same incidental issue;
- not timeout-driven.

The final optimizer:

```text
Easiness: 1 / 3
Difficulty: 4 / 8
```

That is nearly ideal.

Do not continue modifying a task after it reaches this state and Run Audit passes.

---

# 42. Stop rule

This is important because over-editing has caused regressions.

Once all of these are true:

- Similarity passes;
- Reference verification passes;
- Quality passes;
- Anti-cheat passes;
- Easiness ≤ 1/3;
- Difficulty is 1–6/8;
- Run Audit passes;

**STOP.**

Do not “improve” wording.

Do not add one more test.

Do not clean up the human instruction into a template.

Do not tighten a canonical rule.

Freeze the exact ZIP and send it to review.

---

# 43. Compact handoff for a fresh chat session

If a new session receives only `context_6.md` and the latest task ZIP, assume:

1. We are authoring Frontier Bench / Project Kepler tasks.
2. Quality and approval probability matter more than volume.
3. Metadata identity is Dereje Simion / `derejesimion21@gmail.com` unless changed.
4. Previous successful tasks are **process references, never task templates**.
5. Start from a new professional failure mode.
6. Write the expected model failure before code.
7. Multi-file alone is not hardness.
8. Build cross-file semantic dependence.
9. Prefer multiple legitimate views of one state over many independent rules.
10. Compose transitions before inventing more features.
11. Use independent reconstruction/replay where natural.
12. Starter must be substantial and solvable in a few expert hours.
13. Instruction should describe incident symptoms and outcomes, not patch locations.
14. Public docs must include every reward-deciding rule.
15. Exact canonical bytes require exact public canonical law.
16. Hidden tests may use unseen data, never unseen rules.
17. Design Run Audit task-specification and difficulty-crux from day one.
18. Difficulty explanation, verifier failures, and actual agent work must align.
19. Healthy near misses fail documented central invariants.
20. Unhealthy near misses reveal authoring defects.
21. Verifier should be behavioral and independently derived.
22. Run submitted code unprivileged in a separate verifier.
23. Seal tests and reward paths.
24. Oracle must be 1 and NOP 0 before every submission.
25. If Easiness is 3/3, inspect the common successful abstraction and add an orthogonal interaction.
26. If Difficulty is 0/8, inspect per-test counts before easing.
27. If 0/8 is mostly 42/43 or 65/66 on one hidden convention, fix the convention—not the core task.
28. If Quality says unsolvable, move non-crux infrastructure into starter.
29. If an agent OOMs or times out while productively working, fix resources instead of calling it hardness.
30. Humanize instruction with natural concise incident prose; do not intentionally make it unreadable.
31. Similarity failures in mechanics require a new mechanism, not a paraphrase.
32. Protect previous passing gates with minimal diffs.
33. Inspect exact ZIP paths and executable modes.
34. Ideal calibration is roughly Easiness 0–1/3 and Difficulty 3–5/8, within the current accepted 1–6/8 band.
35. Once all automated gates pass, stop changing the task.

---

# 44. Latest successful-task facts

- **Task:** `afterquery/exception-aware-optimizer`
- **Domain:** Software / Languages
- **Language:** Go
- **Artifact:** `/app/byteopt`
- **Final verifier:** 66 tests
- **Easiness:** 1/3
- **Difficulty:** 4/8
- **Run Audit:** PASS
- **Quality:** PASS
- **Anti-cheat:** PASS
- **Status:** moved to human review
- **Final instruction style:** short incident handoff, no heading, README is source of truth
- **Final crux:** concrete execution × structural flow × forward must-constant facts × backward liveness × deferred cleanup/replacement exceptions × dynamic indirect local access × optimizer fixed point × canonical audit/facts/live artifacts × full-chain replay
- **Main hardening lesson:** when agents master one semantic abstraction, add an orthogonal reasoning layer or a cross-layer interaction
- **Main easing lesson:** a 0/8 result can be false hardness; inspect 42/43-style near misses and remove undocumented canonical traps before weakening the real invariant
- **Main Quality lesson:** keep the starter substantial; do not make the expert rewrite the whole toolchain
- **Main Similarity lesson:** natural bug-focused prose helps, but semantic novelty matters more
- **Main Run Audit task-spec lesson:** if exact output distinguishes two behaviors, public docs must distinguish them
- **Main Run Audit crux lesson:** failing tests must predictably belong to the difficulty explanation
- **Main verifier lesson:** independent intermediate artifacts and replay are powerful only when their canonical law is public
- **Main calibration lesson:** change one dimension at a time and read trajectories, not only binary reward

---

# 45. What NOT to copy from the optimizer task

Do not make the next task another:

- bytecode VM;
- exception handler optimizer;
- deferred-cleanup state machine;
- audit/facts/liveness trio;
- optimization journal;
- `loadi` / `storei`;
- replacement exception during cleanup;
- compiler task with the same forward/backward analysis pattern but renamed operations.

The next task must preserve the **discipline**, not the mechanism.

Use a different expected agent failure mode.

---

# 46. Final operating principle

Do not optimize for:

- maximum complexity;
- maximum test count;
- maximum files;
- 0/3 at any cost;
- exact 4/8 at any cost;
- tricking Opus;
- hidden traps;
- perfect-looking documentation.

Optimize for:

> **A novel professional repair where the public contract is complete, the implementation path is open, the starter is realistic, the verifier is sealed and behavioral, and frontier agents fail because they cannot preserve the documented invariant across several interacting views or state transitions.**

That is what finally produced:

```text
Similarity     PASS
Reference      PASS
Quality        PASS
Anti-cheat     PASS
Easiness       1/3 PASS
Difficulty     4/8 PASS
Run Audit      PASS
```

Keep this file beside the final successful ZIP.

**End of Context 6**
