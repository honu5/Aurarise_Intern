# General.md
# Frontier Bench / Project Kepler — General Engineering Handbook
## What Four Approved / Full-Pipeline Engineering Tasks Taught Us

**Purpose:** This is the broad, reusable engineering handbook for a new expert or a new chat session. It is derived from the four successful task bundles reviewed together in this session:

1. `atomic-build-cache`
2. `exception-aware-optimizer`
3. `online-index-audit`
4. `live-link-patch`

This file is deliberately **more general than `context_9.md`**. `context_9.md` is the newest pipeline/calibration playbook, with special focus on Easiness, Difficulty, and Run Audit. `General.md` is the cross-task engineering handbook: how to think about benchmark construction, invariants, state models, concurrency, fixed points, histories, independent verification, starter design, public contracts, test design, hardening/easing, anti-cheat, packaging, and reviewer alignment.

Use both.

> **Do not reskin any of the four tasks. Reuse the engineering discipline, not their mechanisms.**

---

# 0. The one-sentence philosophy

> **A strong engineering benchmark is a realistic repair where one public invariant must survive several legitimate views of the system, and where plausible local fixes fail because those views interact over time, state, process boundaries, or representation changes.**

Everything else in this handbook follows from that sentence.

---

# 1. What the four successful bundles actually represent

These tasks are valuable because they span four different difficulty mechanisms rather than four versions of the same problem.

| Task | Domain | Language | Primary difficulty mechanism |
|---|---|---|---|
| `atomic-build-cache` | Software / Systems | Rust | process concurrency + atomic publication + generation fencing + crash recovery |
| `exception-aware-optimizer` | Software / Languages | Go | concrete execution + structural control flow + forward facts + backward liveness + exceptions + fixed-point optimization + journal replay |
| `online-index-audit` | Software / Databases | Go | MVCC + online maintenance + independent logical revision + crash durability + canonical history + offline replay + checkout |
| `live-link-patch` | Software / Languages | Go | logical/physical identity + recursive folding + placement/encoding fixed point + staged publication + old-code liveness + independent audit |

They prove a crucial point:

> **There is no single “approved-task formula.”**

The reusable pattern is not:
- use Go;
- add an auditor;
- add a hash;
- write 100 tests.

The reusable pattern is:
- identify a real failure mode;
- define a complete public contract;
- provide a substantial imperfect system;
- make several parts of the system carry different truths;
- force the repair to preserve those truths together;
- verify independently;
- calibrate against real trajectories.

---

# 2. Comparative anatomy of the four bundles

The four attached bundles differ substantially in size and structure.

## `atomic-build-cache`

Approximate bundle characteristics:
- 13 files;
- one main Rust source file in the starter;
- one replacement source file in the reference;
- short README;
- short but explicit incident/task instruction;
- 10 main behavioral verifier tests;
- deterministic scheduling hooks;
- crash injection;
- separate verifier;
- explicit anti-cheat notes.

The reference changes roughly:
```text
+148 / -42 lines
```
in the main implementation.

**Lesson:** A task can be genuinely hard even with one implementation file if difficulty comes from concurrency and temporal interaction. File count is not the source of hardness.

---

## `exception-aware-optimizer`

Approximate bundle characteristics:
- 40 files;
- 21 starter Go source files;
- 9 reference-overlaid source files;
- large language/semantics README;
- 66 verifier test functions;
- multiple analysis modules;
- deterministic optimization journal and replay;
- independent semantic reconstruction.

The reference changes roughly:
```text
9 semantic modules
+382 / -155 lines
```

**Lesson:** A large repository can be hard when different modules implement distinct semantic views, but it can still be solvable because most infrastructure is already present.

---

## `online-index-audit`

Approximate bundle characteristics:
- 29 files;
- 13 starter Go source files;
- 5 reference-overlaid source files;
- extensive database contract plus separate history specification;
- two verifier modules;
- roughly 176 Python test functions, expanding to the final 199-test sealed suite;
- live database model + independent history model;
- deterministic maintenance hooks;
- crash injection;
- source database deletion during audit/checkout verification.

The reference changes roughly:
```text
5 central modules
+587 / -449 lines
```

**Lesson:** A hard benchmark can require major semantic work while still leaving most architecture intact. The reference does not replace the entire codebase.

---

## `live-link-patch`

Approximate bundle characteristics:
- 34 files;
- 10 starter Go source files;
- 6 reference-overlaid source files;
- README plus seven focused domain documents;
- independent Python `refmodel.py`;
- roughly 82 test functions expanding to the 120-test sealed suite;
- legal noncanonical implementations deliberately accepted by audit tests.

The reference changes roughly:
```text
6 central modules
+437 / -136 lines
```

**Lesson:** Difficulty can come from coordinating independent source-level, physical-layout, temporal-publication, and audit views while still accepting multiple valid implementation strategies.

---

# 3. The most important cross-task discovery

The four tasks gradually exposed the distinction between:

```text
more code
```

and:

```text
more reasoning dimensions
```

These are not the same.

A benchmark becomes harder when the model must preserve a property across **different representations or lifecycle phases**.

Examples from the four tasks:

### Cache

```text
staged bytes
vs
visible metadata
vs
generation
vs
recovery state
```

### Optimizer

```text
runtime state
vs
structural reachability
vs
must-constant facts
vs
backward liveness
vs
optimized program
vs
journal snapshots
```

### Index

```text
MVCC sequence
vs
logical revision
vs
active generation
vs
standby generation
vs
pending-build snapshot
vs
pin snapshot
vs
exported archive
vs
reconstructed historical database
```

### Linker

```text
logical symbol
vs
fold representative
vs
stable public entry
vs
physical body
vs
relocation bytes
vs
mixed publication cut
vs
old-code retention state
```

This is the key reusable skill:

> **Look for two things that engineers commonly conflate but the real system must distinguish.**

That distinction is often the seed of a frontier-level task.

---

# 4. Skill 1 — invariant extraction

Before writing tests, define the invariant.

Not a feature list.

Bad:

```text
support build
support lookup
support invalidate
support recover
```

Good:

> A cache entry is visible only if its immutable object is committed and its manifest belongs to the current target generation, regardless of concurrent build completion or supported crash position.

Bad:

```text
support link
support patch
support audit
```

Good:

> Every observable mixed-generation publication cut must execute only protocol-compatible call paths, while retained old allocations remain available until no later legal cut can execute them.

The invariant should be expressible without mentioning:
- source file names;
- reference functions;
- test fixture names;
- implementation technique.

If the invariant cannot be stated clearly, the benchmark is not ready.

---

# 5. Skill 2 — model the system as several views

For each task, draw the system as views.

Example abstract template:

```text
          public input
              |
              v
        logical state
        /     |     \
       v      v      v
 physical  history  analysis
       \      |      /
        \     |     /
          verifier
```

Ask:
- what does each view know?
- what identity does it use?
- what time/clock does it use?
- which information is intentionally absent?
- how can two views be individually plausible but jointly inconsistent?

This is where strong tasks come from.

---

# 6. Skill 3 — distinguish identity domains

Many difficult engineering failures are really identity bugs.

Useful identity pairs:

```text
semantic identity vs execution identity
logical object vs physical allocation
revision vs sequence
public entry vs implementation body
source identity vs encoded bytes
attempt ID vs logical job ID
schema ID vs storage layout
principal ID vs capability token
checkpoint ID vs current machine state
```

The benchmark becomes interesting when a local implementation uses the wrong identity in one subsystem.

Example:
- a linker uses public entry address where PC-relative body address is required;
- a history system uses `head_seq` where logical revision is required;
- a cache accepts a completed artifact from an obsolete generation.

Identity mistakes are especially valuable because:
- the code often looks reasonable;
- simple tests pass;
- composed histories expose the error.

---

# 7. Skill 4 — separate clocks

A single “version number” is often too easy.

Real systems frequently have several clocks:

```text
data sequence
logical revision
build generation
validation sequence
policy version
publication epoch
checkpoint number
lease term
```

Ask:

> What operation changes one clock without changing another?

That is a rich source of hard test histories.

`online-index-audit` used:
- `head_seq`;
- logical revision;
- build IDs;
- build start sequences;
- validation freshness;
- historical cuts.

The task became substantially harder because a maintenance-only success could create a logical revision without changing `head_seq`.

General lesson:

> **Hard tasks often require proving that two clocks are related, but not interchangeable.**

---

# 8. Skill 5 — temporal correctness

Simple benchmarks verify final state.

Harder benchmarks verify:

```text
before
during
after
```

or:

```text
generation N
cut 1
cut 2
...
generation N+1
```

Examples:
- cache lookup during publication;
- optimizer journal at intermediate cutoffs;
- database crash after history commit but before state publication;
- linker mixed old/new publication cuts.

The strongest question is:

> Can the endpoint be correct while an intermediate state is wrong?

If yes, verifying only the endpoint is insufficient.

---

# 9. Skill 6 — linearization and commit points

For stateful systems, identify the commit point.

A commit point is where the operation becomes durable/visible according to the public law.

Cache example:
```text
stage object
→ commit immutable object
→ atomically publish manifest
```

Database history example:
```text
derive candidate state
→ append durable successful revision
→ publish materialized state
```

A task becomes difficult when:
- crash can occur around the commit point;
- concurrent actor observes the system;
- recovery must decide whether to replay, roll forward, or discard.

The public contract must specify the semantic commit position if tests depend on it.

---

# 10. Skill 7 — crash consistency

Crash tests should not be random process kills.

Use supported deterministic crash points.

Good:

```text
CRASH_POINT=after-object
```

or:

```text
exit 86 after durable history commit
```

This allows the verifier to reason precisely about:
- what is durable;
- what is visible;
- what recovery must preserve;
- what must not happen twice.

Crash safety usually creates three obligations:

1. no half-applied visible state;
2. previously committed state survives;
3. recovery is idempotent.

Harder version:

4. a committed-but-not-materialized operation is recovered exactly once.

---

# 11. Skill 8 — deterministic concurrency

Do not test races with timing luck.

Use:
- hook files;
- barriers;
- named pause points;
- deterministic event schedules;
- separate processes.

`atomic-build-cache` used hook files such as:
```text
target.after-stage.reached
target.after-stage.release
```

`online-index-audit` used public maintenance rendezvous.

The verifier can then create exact histories like:

```text
worker A pauses
worker B commits
worker A resumes
```

This is much stronger than:
```text
sleep 100 ms and hope
```

---

# 12. Skill 9 — concurrency without accidental serialization

A tempting repair to any race is:

```text
global lock
```

A strong benchmark explicitly checks independent progress where global serialization would be wrong.

This turns concurrency from:
```text
avoid corruption
```

into:
```text
avoid corruption while preserving allowed parallelism
```

That is much more realistic.

General pattern:

> **Make the overly conservative solution fail only when the public contract genuinely requires concurrency.**

---

# 13. Skill 10 — fixed-point reasoning

Several successful tasks require repeated convergence rather than one pass.

Optimizer:
```text
rewrite
→ facts change
→ liveness changes
→ more rewrite becomes legal
→ repeat
```

Linker:
```text
placement choice
→ relocation bytes
→ encoding digest
→ reuse legality
→ placement changes
→ repeat
```

Fixed points are strong difficulty sources because local one-pass implementations often look correct.

Useful fixed-point questions:
- is the process monotone?
- what is the order/lattice?
- what stops?
- what is canonical when multiple moves are possible?
- can one change reopen another transformation?

---

# 14. Skill 11 — forward and backward analyses

`exception-aware-optimizer` demonstrates an important pattern:

```text
forward facts
+
backward liveness
```

Forward analysis asks:
> What must/may be true when execution reaches here?

Backward analysis asks:
> What future use makes this earlier state relevant?

These analyses can disagree in precision while both being correct.

Example:
- runtime index is precise;
- structural audit intentionally over-approximates;
- must facts distinguish known/unknown;
- liveness uses conservative may-use semantics.

A benchmark becomes hard when the model incorrectly forces all analyses to share one precision rule.

General lesson:

> **Different views may intentionally have different abstractions. “Consistency” does not mean identical information.**

---

# 15. Skill 12 — must vs may semantics

A common abstract-interpretation mistake is confusing:

```text
must be X
```

with:

```text
may be X
```

Examples:
- must-constant value fact;
- may-reach handler;
- may-use any local through indirect access;
- must-not-kill because indirect destination is unknown.

When designing analyses, explicitly document:
- lattice values;
- join;
- transfer;
- strong vs weak update;
- unknown behavior;
- impossible/unreachable state.

This produces difficult but fair tests.

---

# 16. Skill 13 — exceptional control flow

Normal control flow is often too easy.

Exceptions, cancellation, deferred cleanup, rollback, retries, and aborts create alternate paths.

The optimizer task uses:
- call frames;
- handlers;
- deferred cleanup;
- exceptions raised inside cleanup;
- replacement of suspended completion;
- side effects already performed.

General pattern:

```text
normal path
+
alternate completion
+
cleanup that itself can fail
```

This forces the model to reason about:
- which context is still live;
- which handler is eligible;
- which side effects survive;
- what continuation is replaced.

---

# 17. Skill 14 — cleanup is its own state machine

Do not model cleanup as a `finally` boolean.

Cleanup often has:
- a stack;
- current completion;
- remaining cleanup actions;
- frame ownership;
- cancellation;
- exceptions raised by cleanup;
- outer handler eligibility.

This applies outside compilers:
- workflow compensation;
- transaction rollback;
- resource teardown;
- distributed saga compensation;
- job cancellation.

---

# 18. Skill 15 — logical vs physical state

`live-link-patch` shows why semantic identity and physical bytes cannot always be collapsed.

A function can be logically unchanged while its bytes change because a relocation target moved.

A public entry can remain at the same address while its implementation body moves.

A fold class can change without changing source text.

General benchmark insight:

> **A source-level no-op may not be a physical no-op.**

Analogues:
- schema unchanged but page layout changed;
- model graph unchanged but quantization layout changed;
- routing policy unchanged but shard ownership moved;
- logical task unchanged but execution context changed.

---

# 19. Skill 16 — recursive equivalence

Safe identical-code folding is not merely:
```text
same bytes → same function
```

Recursive graph equivalence may depend on:
- local shape;
- relocation kind;
- target equivalence class;
- address observation;
- protocol metadata.

This is a general graph-partition pattern.

Useful elsewhere:
- deduplicating expression DAGs;
- state minimization;
- schema compatibility groups;
- dependency equivalence;
- plan memoization.

---

# 20. Skill 17 — partial orders and SCCs

Staged publication introduced precedence constraints.

Example:
```text
A must publish before B
B must publish before C
```

Cycles:
```text
A before B
B before A
```

imply atomic publication of the strongly connected component.

This is a general engineering technique:
1. derive dependency graph;
2. condense SCCs;
3. topologically order components;
4. preserve canonical ordering where required.

Useful in:
- migrations;
- deployment waves;
- dependency upgrades;
- distributed ownership transfer;
- feature rollout.

---

# 21. Skill 18 — final state vs safe transition

A task can have:
```text
correct final object
```
and still be wrong because:
```text
transition to it was unsafe
```

This distinction is one of the strongest task-hardening mechanisms discovered.

Examples:
- final linked image is valid but mixed publication cuts violate protocol;
- final database state is correct but crash history claims a different commit;
- final optimized program executes correctly but journal cutoffs are inconsistent.

Whenever the domain supports staged transition, ask:
> What would an observer see halfway through?

---

# 22. Skill 19 — liveness and reclamation

Reclamation is often harder than creation.

Question:
> When is old state not merely unused by the final state, but permanently unreachable from every future legal transition?

Examples:
- stale cache staging;
- old bytecode locals/cleanup paths;
- MVCC versions protected by pins/build snapshots;
- old linked allocations still executable by old callers.

General rule:

```text
dead in target state
!=
safe to reclaim now
```

---

# 23. Skill 20 — retention unions

When several readers/builds/pins exist, retention is usually a union.

A common bug:
```text
keep oldest one
```
or:
```text
keep newest one
```

Correct may be:
```text
for each object/row, keep the union of versions required by every active consumer
```

This creates realistic multi-consumer difficulty.

---

# 24. Skill 21 — replay from public history

`online-index-audit` demonstrates a powerful verifier/benchmark pattern:

```text
live system produces public history
→ source DB disappears
→ independent process replays history
→ historical cuts are reconstructed
```

This proves history is not decorative telemetry.

A strong replay contract asks:
- can we derive result?
- can we derive status?
- can we derive state fingerprint?
- can we reconstruct a named cut?
- can we continue operating from it?

---

# 25. Skill 22 — semantic replay, not hash checking

A valid hash chain proves internal byte consistency, not semantic truth.

Adversarial test:
1. modify a historical result;
2. recompute every affected hash;
3. submit internally consistent archive;
4. audit must reject because replayed semantics disagree.

This is a major general lesson:

> **Cryptographic integrity is not semantic integrity.**

Useful for:
- event sourcing;
- audit logs;
- build provenance;
- model lineage;
- ledgers;
- deployment records.

---

# 26. Skill 23 — reconstruct and continue

A reconstructed state should not merely look right.

Strong test:
```text
checkout historical revision
→ destroy source
→ open new state in fresh process
→ query
→ resume pending operation
→ commit next event
→ export new history
```

This verifies that reconstruction restores the real lifecycle, not a snapshot-shaped imitation.

---

# 27. Skill 24 — canonicalization

Canonical output is useful but dangerous.

If exact canonical bytes are graded, public docs must define:
- object fields;
- omitted vs null;
- key order/canonical encoder;
- list order;
- numeric representation;
- string escaping;
- defaults;
- hash projection;
- genesis value;
- chain relationship.

Canonicalization is a valid engineering requirement only when it is truly part of the public artifact contract.

---

# 28. Skill 25 — know when NOT to require canonicality

`live-link-patch` deliberately checks an important principle:

> Audit must accept a physically legal noncanonical layout and a safe noncanonical epoch partition where the contract permits alternatives.

This prevents the reference implementation from becoming a hidden oracle.

General rule:

- producer may be canonical;
- verifier/auditor should accept all public-legal alternatives unless canonicality itself is required.

This is essential for anti-overconstraint.

---

# 29. Skill 26 — legal conservative implementations

When writing tests, construct a conservative implementation.

Ask:
> Is this behavior safe and permitted even though reference chooses something more aggressive?

Examples:
- larger safe publication epoch;
- legal different physical layout;
- extra diagnostic fields if schema is extensible;
- retaining an object longer if contract permits it.

If verifier rejects legal conservative behavior, the benchmark is overfitted.

---

# 30. Skill 27 — reference implementation is not law

Repeat this often:

> **Reference code is evidence of one solution, not the specification.**

Before grading a behavior:
1. locate public rule;
2. decide exact vs flexible;
3. test legal alternatives.

Many Run Audit failures come from unconsciously treating reference behavior as mandatory.

---

# 31. Skill 28 — independent expected models

Each successful task uses strong independent verification.

### Cache
Process-level behavioral model:
- filesystem state;
- hook-controlled concurrency;
- crashes/recovery.

### Optimizer
Independent interpretation of:
- execution;
- structural audit;
- facts;
- liveness;
- journal.

### Index
Independent:
- MVCC/index model;
- archive canonicalization;
- history replay.

### Linker
Independent Python refmodel for:
- resolution;
- folding;
- layout;
- patch reuse;
- publication;
- release.

General principle:

> **Submitted artifacts are claims. The verifier must re-derive truth.**

---

# 32. Skill 29 — verifier should inspect behavior, not source shape

Avoid:
- checking function names;
- requiring particular packages;
- requiring one lock filename;
- requiring one private DB layout;
- requiring one algorithm.

Prefer:
- process behavior;
- public outputs;
- persistent state;
- accepted/rejected artifacts;
- restart behavior;
- independent reconstruction.

This keeps the implementation path open.

---

# 33. Skill 30 — metamorphic tests

A metamorphic test does not need a single fixture answer; it compares related inputs.

Examples:
- reorder input objects → canonical logical result unchanged;
- source formatting changes → canonical program/hash unchanged;
- restart process → persistent behavior unchanged;
- equivalent maintenance order → same fixed point;
- safe epoch regrouping → audit still accepts.

Metamorphic properties are powerful because they defeat hardcoding.

---

# 34. Skill 31 — mutation tests

Take a valid artifact and make one meaningful change:
- wrong hash;
- duplicate phase member;
- missing epoch member;
- modified historical result then re-chain;
- retire live old code;
- skip journal phase;
- change source/encoding digest.

Then verify rejection.

Mutation tests prove:
- validator is independent;
- hashes are recomputed;
- all fields matter for the right reasons.

---

# 35. Skill 32 — seeded generated compositions

A few named examples are easy to overfit.

Use deterministic seeded generators for:
- program control-flow graphs;
- patch histories;
- online index maintenance histories;
- recursion/fold graphs.

Benefits:
- unseen cases;
- reproducibility;
- broad interaction coverage;
- lower hardcoding risk.

Seeds must be deterministic.

---

# 36. Skill 33 — focused tests + composed tests

A strong suite has both.

## Focused test
Proves one public rule.

Example:
```text
stale builder cannot publish after invalidate
```

## Composed test
Combines several rules.

Example:
```text
pin
+ policy change
+ overlapping builds
+ vacuum
+ rollback
+ restart
```

Focused tests improve diagnostics.

Composed tests create frontier difficulty.

A suite of only composed tests is hard to debug.
A suite of only focused tests is easy to solve piecemeal.

---

# 37. Skill 34 — the partial-repair matrix

Before submission, construct deliberate partial repairs.

Examples:
- fix concurrency but not crash recovery;
- fix runtime but not liveness;
- fix final linked image but not publication;
- fix live DB but not history replay.

Expected:
```text
reward = 0
```

This proves the verifier requires the whole cross-layer invariant.

Also record *which tests fail*. Ideally they fail on the central crux.

---

# 38. Skill 35 — negative controls

Every task needs a clear NOP failure.

But also useful:
- constant output;
- “always miss” cache;
- “audit always ok” tool;
- “delete all state and recover empty”;
- “relink cold instead of hot patch”;
- “trust recorded hashes” auditor.

These are real shortcut probes.

---

# 39. Skill 36 — anti-hardcoding

Use:
- unseen identifiers;
- generated source values;
- shuffled input order;
- seeded histories;
- multiple process restarts;
- source formatting variants.

Do not expose tests as examples in the environment.

Instruction may explicitly say not to special-case repository examples.

---

# 40. Skill 37 — anti-cheat isolation

Across the bundles, the verifier pattern converges on:

```text
/tests             root-only
/logs/verifier     root-only
reward.txt         root-owned 0600
submitted process  uid/gid 65534
supplementary groups cleared
no-new-privs
```

The submitted artifact must not:
- read tests;
- write reward;
- see solution;
- replace trusted expected state.

This is not optional polish. It is benchmark integrity.

---

# 41. Skill 38 — verifier self-test

A verifier-isolation test is valuable.

It should prove the submitted identity cannot:
- open sealed test module;
- write reward path.

This turns isolation from assumption into verified behavior.

---

# 42. Skill 39 — kill process groups

Stateful agents can spawn children.

A robust verifier may:
- use `setsid`;
- enforce timeout;
- kill process group after pytest;
- ensure delayed children cannot influence reward.

This is especially useful for adversarial anti-cheat probes.

---

# 43. Skill 40 — binary reward discipline

Always initialize reward pessimistically:

```text
0
```

Run verifier.

Only on complete success write:
```text
1
```

Test harness itself should still exit cleanly enough for Harbor to collect artifacts.

Never let a verifier crash accidentally leave stale success.

---

# 44. Skill 41 — default-fail CTRF

A robust `test.sh` can pre-create a failing CTRF report before pytest.

Then:
- if pytest runs, replace it;
- if something fails early, reporting still exists.

This improves pipeline robustness.

---

# 45. Skill 42 — environment/toolchain correctness

The task container must contain the build toolchain.

Examples:
- Rust task → Rust toolchain;
- Go task → Go toolchain.

Do not make missing compiler a challenge.

Build the broken starter during image creation so NOP has a runnable artifact where appropriate.

---

# 46. Skill 43 — starter must be substantial

The reference deltas across the four tasks show a useful pattern:

```text
reference fixes selected semantic modules
```

not:

```text
reference replaces entire application
```

This is important for Quality Review.

A realistic expert task is:
- repair;
- redesign some central logic;
- integrate.

It is not:
- implement 5,000 lines from scratch in two hours.

---

# 47. Skill 44 — plant coordinated defects, not random TODOs

Bad starter:
```text
TODO implement everything
panic("not implemented")
```

Good starter:
- compiles;
- ordinary cases work;
- several modules encode a coherent but wrong simplified model.

Examples:
- one-pass optimization instead of fixed point;
- current mode used where active mode is needed;
- final target reachability used where old execution reachability matters;
- shallow ownership instead of transitive ownership.

These defects teach the model a real engineering lesson.

---

# 48. Skill 45 — make wrong code plausible

A planted bug is best when an engineer could reasonably write it.

Examples:
- use desired mode because it “looks current”;
- reuse bytes when source digest matches;
- reclaim state when target graph no longer references it;
- trust signed/hash-valid archive;
- use local ICF signatures without recursive partition refinement.

Plausible bugs produce meaningful trajectories.

---

# 49. Skill 46 — documentation architecture

The four tasks demonstrate different public-contract structures.

## Small contract — cache

```text
instruction.md
+ short README
```

## Formal semantic language — optimizer

```text
short instruction
+ large README
```

## Broad subsystem with one deep new dimension — index

```text
README for live DB
+ history.md for durable history/audit/checkout
```

## Several domain concepts — linker

```text
README
+ object-model.md
+ resolution.md
+ folding.md
+ layout.md
+ patching.md
+ publication.md
+ audit.md
```

General rule:

> Split documentation by concept when a single README would become unreadable, but keep one clear source-of-truth hierarchy.

---

# 50. Skill 47 — instruction vs docs

`instruction.md` should answer:
- what broke?
- what artifact to repair?
- where is the contract?
- what end-to-end outcomes matter?
- what implementation freedom exists?

Docs should answer:
- exact semantics;
- schemas;
- lifecycle;
- ordering;
- hashes;
- errors.

Do not put the complete formal spec into instruction.

---

# 51. Skill 48 — incident-style instruction

A natural incident voice reduces template similarity and improves realism.

Examples of shapes:

```text
something went wrong in the rollout
```

```text
Ops bounced the rebuild again
```

```text
Release found a patch that is only correct after rollout finishes
```

Then:
- point to contract;
- require repair/rebuild;
- describe end-to-end consistency;
- avoid implementation recipe.

---

# 52. Skill 49 — do not intentionally damage grammar

Humanized does not mean garbled.

A previous Quality blocker was caused by:
- run-on sentences;
- missing spaces;
- ambiguous “an/and” typo;
- missing canary.

The correct similarity strategy is:
- natural prose;
- original mechanics;
- non-template structure.

Not deliberate unreadability.

---

# 53. Skill 50 — complete public schemas

If verifier checks exact structured data, document it.

Define:
- keys;
- types;
- required/optional;
- extras;
- order where relevant;
- errors;
- exit codes.

If exactness is unnecessary, verifier must be semantic.

---

# 54. Skill 51 — error precedence

When several things are wrong, which error wins?

If verifier cares, public docs must say.

Do not hide:
```text
first check schema, then generation, then completeness
```
inside reference unless that ordering is public API.

---

# 55. Skill 52 — lifecycle boundaries

Always inspect:
- empty state;
- missing path;
- first object;
- zero-work success;
- failed mutation;
- restart;
- stale worker;
- replacement generation;
- already-completed operation;
- invalid cut;
- genesis history.

Many “near perfect” agent failures come from unspecified boundaries.

---

# 56. Skill 53 — atomic batch semantics

Batch operations should often be tested at final transaction state.

Questions:
- does sequence advance once?
- does failed batch change anything?
- is uniqueness checked on final set or row-at-a-time?
- is one batch one pending delta transaction?
- are side effects all-or-nothing?

This is a general transactional difficulty source.

---

# 57. Skill 54 — retry and stale-worker fencing

Any long-running worker should carry an identity/fence.

Test:
```text
worker from generation A pauses
A is aborted/replaced by B
old worker resumes
```

It must not mutate B.

General applications:
- migrations;
- rebuilds;
- background compaction;
- checkpoint workers;
- distributed leases.

---

# 58. Skill 55 — independent progress

When multiple generations/builds coexist:
- one should not accidentally advance the other;
- abort one should not release another's retention;
- cutover one should not invalidate another unless shared rule says so.

This is a rich interaction source.

---

# 59. Skill 56 — public diagnostic hooks

Diagnostic hooks are legitimate public test interfaces.

Rules:
- document them;
- make them deterministic;
- do not change normal semantics;
- use them only to select interleavings/crash positions.

They allow concurrency tests without implementation-shape inspection.

---

# 60. Skill 57 — source-order independence

Input order is a classic hidden shortcut.

Test:
- object order permutation;
- atom order;
- branch order;
- source whitespace.

If logical result should be canonical, reorder and compare.

This catches algorithms that accidentally use encounter order.

---

# 61. Skill 58 — semantic vs physical canonicality

A system may require:
- canonical logical ordering;
- noncanonical legal physical layout.

Do not conflate them.

Example:
- symbol resolution representative canonical;
- hot patch allocation may have multiple legal layouts.

The contract should say which layer is canonical.

---

# 62. Skill 59 — state fingerprints

Hash a documented **logical projection**, not private storage bytes.

A good logical fingerprint:
- independent of lock files;
- independent of temporary filenames;
- stable across equivalent persistence layouts;
- sufficient to identify public state.

This keeps verifier implementation-agnostic.

---

# 63. Skill 60 — public history records

A good public event history should contain enough information for independent semantic replay but not leak private recovery state.

Distinguish:
```text
public archive record
```
from:
```text
private crash-recovery snapshot/journal
```

They serve different purposes.

---

# 64. Skill 61 — exactly-once recovery

For a supported committed-before-materialized crash:
- restart must install committed revision once;
- repeated restart must not duplicate it;
- next commit must extend same chain.

This pattern applies broadly to durable systems.

---

# 65. Skill 62 — persistent restart testing

Never let a stateful task run only within one process.

Use:
```text
command
process exits
fresh process
command
```

This catches accidental in-memory state.

---

# 66. Skill 63 — delete the source before offline verification

If audit/checkout claims to be independent, remove the live source.

Then verify.

This is one of the strongest independence tests.

---

# 67. Skill 64 — validate late data even for early queries

An auditor asked for an early cutoff should not stop validating the rest of the archive if contract requires the archive to be globally valid.

This catches:
```text
validate only what caller asked to materialize
```

General principle:
- query scope and validation scope may differ.

---

# 68. Skill 65 — reviewer-facing difficulty explanation

The difficulty explanation is not instruction.

It must be understandable by a non-specialist reviewer.

Include:
1. practitioner;
2. real problem;
3. hard discovery;
4. hard implementation;
5. interacting components;
6. why local patch fails;
7. synthetic vs real environment.

Avoid unexplained jargon chains.

---

# 69. Skill 66 — reviewer-facing verification explanation

Explain:
- what independent model computes;
- what process boundaries are exercised;
- what mutation/adversarial cases exist;
- what implementation details verifier does **not** inspect;
- how anti-cheat isolation works.

A reviewer should understand why success means the real work was done.

---

# 70. Skill 67 — reviewer-facing solution explanation

Explain the reference architecture as a coherent strategy.

Do not write:
```text
fix test A by...
fix test B by...
```

Write:
```text
the reference separates X from Y, commits at Z, re-derives W...
```

This signals principled construction.

---

# 71. Skill 68 — realistic expert-time estimate

Expert estimate should reflect:
- repository exploration;
- semantic modeling;
- implementation;
- testing.

Do not inflate for difficulty theater.

Do not claim 24 hours for a 20-line fix.

---

# 72. Skill 69 — difficulty is not test count

Observed suites range from around 10 tests to around 199.

All can be legitimate.

What matters:
- coverage of invariants;
- composition;
- independent verification;
- unseen variation.

A 10-test concurrency task can be harder than a 200-test schema task.

---

# 73. Skill 70 — difficulty is not repository size

`atomic-build-cache` proves this.

A single implementation file can encode:
- commit protocol;
- crash state;
- generation fencing;
- concurrency.

A huge repo can be easy if one grep reveals the TODO.

---

# 74. Skill 71 — difficulty is not obscure syntax

Do not use:
- weird parser trivia;
- esoteric language feature;
- malformed fixtures;
- missing dependencies.

Unless that is genuinely the domain.

Difficulty should be semantic.

---

# 75. Skill 72 — difficulty is not timeout

Never tune solve rate by starving agents.

A clean near miss should stop voluntarily with time remaining.

If productive work is killed, fix budget/resources.

---

# 76. Skill 73 — difficulty is not hidden rules

Never make agent guess:
- private filename;
- secret JSON key;
- unstated ordering;
- magic error code.

That causes Run Audit failure.

---

# 77. Skill 74 — difficulty is not “more requirements”

Adding many independent requirements can make the task easier because docs become a checklist.

Prefer a smaller number of strongly interacting laws.

---

# 78. Skill 75 — identify the agent's abstraction

After successful trajectories, write:

```text
Agent abstraction:
```

in one sentence.

Examples:
- “one pending build state machine”;
- “one whole-program abstract interpreter”;
- “one final linked target state.”

Then ask:
> What real system obligation is missing from that abstraction?

Hardening starts there.

---

# 79. Skill 76 — hardening ladder

When task is too easy, prefer this order:

### Level 1 — deeper composition
Use same laws across longer history.

### Level 2 — second identity/clock
Separate two things agent currently conflates.

### Level 3 — independent observer
Add audit/replay with less information.

### Level 4 — intermediate state
Verify during transition, not only final.

### Level 5 — reconstruction and continuation
Materialize history and keep operating.

### Level 6 — deterministic concurrency/crash
Add exact interleavings.

Do not jump first to hidden edge cases.

---

# 80. Skill 77 — easing ladder

When task is 0/8:

### First remove false difficulty
- undocumented exactness;
- permissions;
- missing compiler;
- bad fixture;
- one irrelevant parser edge;
- accidental private-path dependency.

### Then improve starter
Move boilerplate/non-crux infrastructure into starter.

### Then clarify public contract
Only if trajectories show genuine ambiguity.

### Finally reduce one central reasoning dimension
Only if failures are broad conceptual overload.

---

# 81. Skill 78 — use test counts diagnostically

Binary reward is too coarse.

Interpret:
```text
20/120
80/120
105/120
119/120
```
differently.

Ask:
- same failed tests across agents?
- central or peripheral?
- one root cause or many?

---

# 82. Skill 79 — healthy solve distribution

Normal pipeline target:
```text
Easiness <= 1/3
Difficulty 1–6/8
```

Do not chase exact 4/8.

Once within band and Run Audit passes, stop.

---

# 83. Skill 80 — medium vs max effort

`live-link-patch` proved:
```text
Easiness 0/3
Difficulty 7/8
```
can happen.

Meaning:
- task blocks fast solutions;
- but max-effort agents can eventually derive complete model.

Therefore:
> Easiness pass is not proof of final difficulty.

---

# 84. Skill 81 — trajectories are design data

Read:
- what docs were read;
- source exploration pattern;
- modules rewritten;
- private test harnesses;
- reasoning decisions;
- final caveats.

A solved trajectory is a blueprint of the benchmark's weakness.

A failed trajectory is evidence of where the frontier boundary lies.

---

# 85. Skill 82 — analyze successful trajectories first when too easy

If 8/8 solved, do not stare at tests.

Study what every success had in common.

Question:
> What one model let them solve the whole system?

Then invalidate that model with a legitimate missing dimension.

---

# 86. Skill 83 — analyze failed trajectories first when 0/8

Do not assume “too hard.”

Classify:
- broad misunderstanding;
- one repeated central miss;
- one repeated spec gap;
- timeout;
- infrastructure.

The fix depends on classification.

---

# 87. Skill 84 — Run Audit must be designed early

The two dangerous criteria:
- `task specification`;
- `difficulty crux`.

Do not wait until after Difficulty.

Before tests, ask:
> If this assertion fails, can I point to public law and to the stated crux?

---

# 88. Skill 85 — task specification proof

For every strict assertion, record:

```text
assertion
→ public sentence
→ schema/ordering rule
→ why reward should depend on it
```

If no public sentence:
- document;
- relax;
- delete.

---

# 89. Skill 86 — difficulty crux proof

Write:

```text
difficulty_explanation:
A, B, C interact

central tests:
compose A+B+C

plausible failure:
agent gets B wrong

trajectory evidence:
B actually caused reward 0
```

This is strong alignment.

---

# 90. Skill 87 — near miss as benchmark evidence

A good near miss is valuable.

Example shape from linker:
- final linked images correct;
- only multi-generation retention/release wrong;
- public rule explicit;
- instruction names cleanup;
- 105/120.

Do not “help” it away.

This is evidence the task separates strong but imperfect solutions.

---

# 91. Skill 88 — bad near miss as authoring defect

Bad:
- 119/120 because output extra field rejected though docs allow extras;
- 119/120 because missing directory treated differently with no spec;
- 119/120 because file mode wrong.

Fix these.

---

# 92. Skill 89 — anti-cheat notes are useful design documents

The `cheat/README.md` files force the author to think adversarially.

Write down:
- constant-output attack;
- global-lock shortcut;
- trust-producer attack;
- hardcoding attack;
- reward-file attack.

Then make sure verifier rejects them.

---

# 93. Skill 90 — separate process boundaries

When behavior must persist or be independently checked, use fresh processes.

Examples:
- optimizer replay;
- DB restart;
- archive audit;
- checkout;
- cache build/lookup across processes.

This defeats accidental global state.

---

# 94. Skill 91 — one task can have several truth engines

A strong benchmark may have:
- runtime interpreter;
- static analyzer;
- optimizer;
- replay engine;
- auditor.

They should not all call the same trusted helper if independence matters.

But code reuse is not inherently bad; the verifier must remain independent from submitted code.

---

# 95. Skill 92 — avoid over-sharing with the agent

Public docs should define behavior.

They should not:
- include reference patches;
- label bugs;
- explain test cases;
- name exact failing functions.

The agent must diagnose architecture.

---

# 96. Skill 93 — avoid under-sharing with the agent

Do not hide:
- schemas;
- error precedence;
- canonicalization;
- lifecycle behavior;
- diagnostic hook semantics;
- exact artifact requirements.

Fairness and difficulty are compatible.

---

# 97. Skill 94 — verification should tolerate implementation freedom

The four tasks generally allow:
- different internal layout;
- different algorithms;
- different source organization.

As long as public behavior matches.

This is essential for agentic quality.

---

# 98. Skill 95 — verify persistence, not just response

For stateful systems:
- inspect later command behavior;
- restart;
- recover;
- export;
- replay.

One successful command output is not enough.

---

# 99. Skill 96 — verify internal consistency across outputs

If tool exposes:
```text
query
status
scrub
export
audit
```

They should tell the same story.

Cross-command disagreement is a strong bug surface.

---

# 100. Skill 97 — don't let one surface be an oracle for another

If verifier checks `audit`, do not simply compare audit output to producer's own status/hash.

Re-derive.

---

# 101. Skill 98 — use semantic invariants to generate tests

Instead of hand-picking 100 examples, derive tests from invariants.

Example:
```text
any write after validation invalidates every pending build predating the write
```

Generate:
- one build;
- two builds;
- policy-only write;
- batch;
- failed write;
- restart.

This gives systematic coverage.

---

# 102. Skill 99 — separate focused schema tests from semantic tests

Schema tests:
- unknown field;
- malformed type;
- invalid mode.

Semantic tests:
- stale worker;
- old-code reachability;
- fixed-point convergence.

Do not let schema count dominate benchmark difficulty.

---

# 103. Skill 100 — centrality weighting

Internally classify tests:

```text
C0 = infrastructure
C1 = public schema
C2 = local semantic rule
C3 = cross-layer composition
C4 = full crux history
```

Difficulty should mostly come from C3/C4.

If 80% of failures are C0/C1, the task is wrong.

---

# 104. A general task-engineering workflow

## Phase 1 — choose failure mode
Write one paragraph.

## Phase 2 — define public invariant
No implementation details.

## Phase 3 — identify coupled views
At least two.

## Phase 4 — define tempting shortcut
What will a strong model likely do wrong?

## Phase 5 — design starter
Substantial, compiling, plausibly wrong.

## Phase 6 — design reference
Coherent, general.

## Phase 7 — design independent verifier
No submitted-code trust.

## Phase 8 — write public docs
Every reward rule public.

## Phase 9 — build focused tests
One per law.

## Phase 10 — build composed tests
Histories/interleavings.

## Phase 11 — build adversarial mutations
Legal vs illegal alternatives.

## Phase 12 — build partial repairs
Reference=1, starter=0, shortcuts=0.

## Phase 13 — anti-cheat isolation
Seal tests/reward.

## Phase 14 — local validation
Build/lint/test.

## Phase 15 — probe
Easiness/Difficulty.

## Phase 16 — trajectory analysis
Root causes.

## Phase 17 — minimal harden/ease
One dimension.

## Phase 18 — Run Audit preflight
Task spec + crux.

## Phase 19 — package
Only after all checks.

## Phase 20 — freeze after pass
No cosmetic edits.

---

# 105. Task ideation checklist

Before committing to an idea:

- Is the professional failure realistic?
- Is there an objective verifier?
- Can the starter be substantial?
- Is there at least one plausible wrong architecture?
- Is there a second view/clock/identity/lifecycle?
- Can hidden tests vary data without hiding laws?
- Can an independent model re-derive expected behavior?
- Is the mechanism distinct from approved tasks?
- Can the task be solved in hours, not days?
- Can difficulty come from reasoning rather than scale?

If several answers are “no,” choose another idea.

---

# 106. Invariant worksheet

Fill:

```text
Public invariant:
Actors:
Persistent state:
Transient state:
Clocks:
Identities:
Commit point:
Failure points:
Recovery rule:
Legal concurrency:
Illegal concurrency:
Canonical outputs:
Flexible outputs:
Independent observer:
```

This single worksheet prevents many later inconsistencies.

---

# 107. Shortcut worksheet

Fill:

```text
Likely agent shortcut:
Why it passes simple tests:
Which composed history breaks it:
Which public rule explains failure:
Which module/view must change:
```

If you cannot name the shortcut, difficulty may be accidental.

---

# 108. Documentation worksheet

For each reward-sensitive behavior:

```text
where documented?
exact?
error?
ordering?
lifecycle?
```

Add sections only when needed.

Documentation is complete when a careful expert can derive the answer, not when it is long.

---

# 109. Verifier worksheet

For each test ask:

```text
What trusted inputs does verifier use?
Can submitted code influence them?
Does verifier inspect private source/layout?
Could constant output pass?
Could audit trust producer?
Could legal alternative be rejected?
```

---

# 110. Hardening worksheet

When too easy:

```text
common successful abstraction:
information it erases:
real-world missing dimension:
new public rule:
new composed history:
new partial-repair mutant:
expected affected tests:
```

Do not harden before writing this.

---

# 111. Easing worksheet

When 0/8:

```text
per-trial pass counts:
common failing tests:
documented?
central?
timeout?
environment?
reference bug?
```

Then choose smallest valid easing.

---

# 112. Run Audit worksheet

## Task specification
Can every reward-deciding behavior be derived publicly?

## Difficulty crux
Do failures match difficulty explanation?

## Reward hacking
Can agent touch tests/reward/trusted expected data?

## Near miss
Is close failure central?

## Refusals
Any safety-trigger wording?

## Low timeout
Did agents stop voluntarily?

---

# 113. Quality worksheet

Check:
- agentic;
- binary reward;
- separate verifier;
- deterministic;
- novel;
- solvable;
- interesting;
- instruction concise;
- difficulty explanation readable;
- solution explanation coherent;
- verification explanation independent;
- category/tags correct;
- environment clean;
- task.toml valid;
- artifact path correct;
- resource budget defensible.

---

# 114. Packaging worksheet

- [ ] correct ZIP root
- [ ] required files
- [ ] POSIX paths
- [ ] executable shell scripts
- [ ] no caches
- [ ] no logs
- [ ] no solution leak
- [ ] Dockerfiles valid
- [ ] task.toml parses
- [ ] artifact path correct
- [ ] canary current if required
- [ ] instruction footer exact
- [ ] oracle = 1
- [ ] NOP = 0
- [ ] author-side Run Audit proof complete

---

# 115. What each task taught that the others did not

## `atomic-build-cache`
Unique lesson:
> Correctness can live in the order of filesystem visibility and process interleaving, not in algorithm complexity.

Key reusable skills:
- commit protocol;
- per-target locking;
- crash points;
- deterministic hooks;
- stale generation rejection;
- preserve independent concurrency.

---

## `exception-aware-optimizer`
Unique lesson:
> Several analyses can be mutually consistent while intentionally using different abstractions.

Key reusable skills:
- concrete interpreter;
- structural control flow;
- must facts;
- liveness;
- exceptional completion;
- cleanup stack;
- fixed point;
- deterministic journal;
- replay at cutoffs.

---

## `online-index-audit`
Unique lesson:
> Current state is not history, a sequence is not a revision, and a hash-valid archive is not semantic proof.

Key reusable skills:
- multiple clocks;
- durable history;
- exactly-once recovery;
- semantic replay;
- historical cuts;
- checkout into a live system;
- source destruction;
- canonical event chain.

---

## `live-link-patch`
Unique lesson:
> A final artifact can be perfect while the path to publishing it is unsafe.

Key reusable skills:
- logical/physical identity;
- recursive equivalence;
- relocation-dependent bytes;
- fixed-point reuse;
- mixed-generation execution;
- partial order/SCC;
- old-code retention/release;
- safe noncanonical schedules.

---

# 116. The progression of verifier sophistication

The four tasks form a useful ladder.

## Level 1 — behavioral process verifier
Cache:
- run commands;
- control interleavings;
- inspect behavior.

## Level 2 — independent semantic analyzer
Optimizer:
- execute/analyze independently;
- replay journals.

## Level 3 — historical semantic reconstruction
Index:
- remove source;
- replay archive;
- reconstruct cuts;
- continue lifecycle.

## Level 4 — alternative-solution semantic audit
Linker:
- independently re-derive transition;
- accept safe legal noncanonical solutions;
- reject unsafe schedule even with correct final image.

Future tasks can borrow the *level*, not the mechanism.

---

# 117. The progression of difficulty mechanisms

Another ladder:

```text
concurrency/crash
→ cross-analysis semantic consistency
→ historical identity/reconstruction
→ temporal staged-transition safety
```

The next task should introduce a different mechanism or combine a different pair, not clone this sequence.

---

# 118. The ideal failure shape

The best failed frontier trial looks like:

```text
agent understood most of system
agent implemented a coherent solution
agent passed most tests
agent missed one central documented invariant
reward = 0
Run Audit says:
  task specification PASS
  difficulty crux PASS
```

This is much better than:
```text
agent failed because README omitted a key
```

or:
```text
agent timed out compiling
```

---

# 119. The ideal success shape

A strong success should:
- read the contract;
- explore source;
- form a model;
- make multi-file repairs;
- self-test;
- perhaps build its own model/fuzzer;
- finish voluntarily;
- pass because semantics are correct.

That proves task is solvable.

---

# 120. The ideal benchmark distribution

For the normal pipeline:
```text
medium effort: mostly fail
max effort: some solve, some fail
```

That indicates:
- task is not trivial;
- task is not impossible;
- frontier boundary exists.

---

# 121. What not to copy literally

Do not make another:
- atomic file-manifest cache;
- bytecode cleanup optimizer;
- MVCC unique-index history auditor;
- live linker/ICF hot-patch publisher.

Also avoid cosmetic substitutions such as:
```text
cache → model cache
functions → workflow nodes
index generations → deployment generations
```
if the same state machine remains.

Use a genuinely different professional failure mode.

---

# 122. Mechanisms that remain promising

Distinct future difficulty families:
- schema evolution with old/new readers;
- capability revocation across caches;
- scheduler reservations and rollback;
- stream watermarks/retractions;
- distributed ownership/lease handoff;
- firmware A/B recovery;
- partial-upgrade provenance;
- workflow compensation;
- adaptive query replanning;
- data-lake schema merge;
- ledger posting/effective time;
- dependency solver with staged rollout;
- replicated config convergence with offline attestation.

For each, find its own identity/clock/lifecycle conflict.

---

# 123. New-expert mental model

A new expert should think in this order:

```text
1. What professional system is this?
2. What invariant is broken?
3. What views represent that invariant?
4. Which identities/clocks differ?
5. What tempting shortcut conflates them?
6. What history exposes the shortcut?
7. What public contract makes that history fair?
8. How can verifier independently prove it?
9. What legal alternatives must verifier accept?
10. What failure would demonstrate the intended frontier?
```

Not:
```text
How can I make 150 tests?
```

---

# 124. New-session non-negotiables

A new chat session must know:

1. Current official rules always win.
2. Quality > raw volume.
3. Do not reskin approved tasks.
4. Multi-file alone is not difficulty.
5. Public contract contains every reward rule.
6. Hidden tests vary cases, not laws.
7. Starter must be substantial.
8. Reference must be principled.
9. Verifier must be independent.
10. Submitted code runs unprivileged.
11. Oracle=1, NOP=0.
12. Deliberate central near miss must fail.
13. Read trajectories, not binary reward alone.
14. Hardening changes reasoning graph.
15. Easing removes false difficulty first.
16. Run Audit task specification/crux are designed early.
17. Preserve passing gates with minimal diffs.
18. Once all gates pass, freeze ZIP.
19. Before providing ZIP, run author-side Run Audit preflight.
20. Preserve engineering method, not old mechanism.

---

# 125. Final condensed engineering principles

## Principle A — Couple truths
Difficulty comes from relationships among representations.

## Principle B — Separate identities
Logical, physical, historical, and execution identity may differ.

## Principle C — Make time matter
Intermediate states, crashes, and retries reveal hidden simplifications.

## Principle D — Re-derive independently
Never trust submitted claims as ground truth.

## Principle E — Keep law public
No hidden reward rule.

## Principle F — Accept legal alternatives
Verifier should enforce contract, not reference shape.

## Principle G — Use deterministic adversity
Hooks, seeds, cutoffs, explicit crash points.

## Principle H — Build long histories
Compose rules rather than adding isolated bullets.

## Principle I — Diagnose probe failures
Reward 0 is not enough information.

## Principle J — Freeze success
Do not modify a fully passing bundle.

---

# 126. Final comparative snapshot

```text
atomic-build-cache
  teaches:
    atomic publication
    generation fencing
    deterministic crash/concurrency
    independent-target progress

exception-aware-optimizer
  teaches:
    multiple semantic views
    forward/backward analyses
    exceptional cleanup
    fixed-point optimization
    replayable canonical journal

online-index-audit
  teaches:
    multiple clocks
    durable revision history
    exactly-once recovery
    semantic replay
    historical reconstruction + continuation

live-link-patch
  teaches:
    logical vs physical identity
    recursive equivalence
    encoding/placement fixed point
    staged mixed-generation safety
    release only after permanent unreachability
    safe alternative schedules
```

Together they teach the broader method:

```text
public invariant
× multiple legitimate views
× time/history/process boundaries
× independent verifier
× deterministic composed tests
× trajectory-driven calibration
```

That is the reusable engineering formula.

---

# 127. Closing rule

When authoring the fifth task, do not ask:

> “How can I make something as complicated as the previous four?”

Ask:

> **“What different real-world engineering mistake would remain plausible after a strong agent reads the entire repository, and what second view, clock, lifecycle, or observer forces that mistake to reveal itself?”**

Then build the task so:
- every rule is public;
- every central failure is meaningful;
- the verifier independently proves the invariant;
- the starter is realistic;
- strong agents can solve it;
- not all strong agents solve it.

That is the standard established by the four successful tasks.

**End of General.md**
