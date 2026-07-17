# Frontier Bench / Project Kepler — Context 8

**Status:** Current case-study + operating playbook after `online-index-audit` passed every automated pipeline and moved to human review  
**Final task:** `afterquery/online-index-audit`  
**Submitted ZIP:** `online-index-audit.zip`  
**SHA-256:** `86f6bb3dc2540b62010986c5b29fe4e89b2425e282abc7e260790beccbde154e`  
**Bundle files:** 29  
**Primary artifact:** `/app/indexctl`  
**Language:** Go 1.24  
**Category:** Software / Databases  
**Author metadata:** Dereje Simion — `derejesimion21@gmail.com`

**How to use this file:** Give `context_8.md` together with the current official `context.md`, `context_6.md`, `context_7.md`, and the final `online-index-audit.zip` to a fresh chat session before authoring or repairing another engineering task. This file is the newest evidence: how a task moved through repeated “too easy” failures, quality alignment failures, substantial architectural hardening, and finally landed at **Easiness 1/3 + Difficulty 6/8 + Run Audit PASS**.

This is not a template to reskin. Preserve the engineering discipline, not the online-index mechanism.

---

# 0. The final result

The final submitted task reached:

| Pipeline | Final result |
|---|---|
| Similarity | **PASS** |
| Reference verification | **PASS** — 3/3 oracle = 1, 3/3 nop = 0 |
| Quality review | **PASS** — all blocking criteria green |
| Anti-cheat probe | **PASS** — adversarial agent reward 0 |
| Easiness probe | **PASS — 1/3 solved** |
| Difficulty probe | **PASS — 6/8 solved** |
| Run Audit | **PASS** |
| Current status | **Human review** |

Observed calibration:

```text
Easiness:  1 / 3  (accepted <= 1)
Difficulty: 6 / 8 (accepted 1–6)
```

The task sits at the **upper edge** of the accepted Difficulty band. It is valid. Do not edit it after all gates have passed just to chase a prettier 3–5/8 midpoint.

The final task had **199 sealed tests** across:

- `tests/test_index.py`
- `tests/test_history.py`

including verifier isolation.

---

# 1. Where Context 8 fits

Use the context files together.

| File | Main role |
|---|---|
| `context.md` | Current official Project Kepler / Frontier Bench rules. Always wins if anything conflicts. |
| `context_2.md` | Verifier isolation, anti-cheat, bundle layout, oracle/NOP discipline, packaging hygiene. |
| `context_3.md` | Bug-oriented instruction voice, avoiding cookbook prose, permission/environment traps. |
| `context_4.md` | Coupled invariants, multi-process difficulty, quality-review discipline, Run Audit alignment. |
| `context_5.md` | Trajectory-driven calibration, real vs false difficulty, healthy near misses, composed histories. |
| `context_6.md` | General engineering-task master playbook: orthogonal reasoning layers, hardening/easing, Run Audit by construction. |
| `context_7.md` | Sequencer/interleaving case study: hard task + binary near miss + documentation-only Run Audit repair. |
| `context_8.md` | **This file:** online-index-audit case study — why repeated multi-file hardening stayed easy, why canonical durable history + semantic offline replay + checkout finally changed the reasoning graph, and the final lessons from Quality + Run Audit. |

Recommended precedence:

1. current official project instructions;
2. Context 8 for the latest evidence and database/history case study;
3. Context 7 for sequencer / hook / documented-interleaving failures;
4. Context 6 for general engineering design;
5. Context 5 for calibration and near-miss diagnosis;
6. Context 4 for coupled-hardness philosophy;
7. Context 3 for instruction voice;
8. Context 2 for isolation and packaging.

---

# 2. The mandate

> **Make the engineering invariant genuinely hard, make every reward-deciding rule public, and make the verifier fail plausible wrong implementations for the same reason named in the difficulty explanation.**

The staff hardening guidance remains correct:

- require work across multiple files/folders and multiple steps;
- keep `instruction.md` outcome/bug-focused rather than telling the agent where/how to patch;
- require multiple modules plus canonical audit artifacts across separate processes and multiple cutoffs;
- do not hide important rules;
- harden the reasoning graph, not the prose;
- treat `task specification` and `difficulty crux` as non-negotiable Run Audit design constraints.

The most important refinement learned here is:

> **Multiple files are only useful when they carry different but coupled truths.**

A model that can replace six packages with one clean state machine may still solve the task quickly.

---

# 3. Final task snapshot

`online-index-audit` is a persistent MVCC user store with an online-rebuilt unique secondary index on:

```text
(tenant, normalized_email)
```

The public database model includes:

- MVCC row histories;
- tenant-specific normalization policy;
- desired base key mode;
- active index generation;
- rollback standby generation;
- up to two overlapping pending builds;
- immutable build start snapshots;
- transaction-sized catch-up;
- per-row source watermarks;
- per-build policy materialization;
- pins containing historical sequence + logical policy view;
- exact vacuum retention;
- build-generation fencing;
- validation freshness;
- concurrent maintenance rendezvous;
- logical history revision independent of MVCC `head_seq`;
- canonical successful-event records;
- a hash-chained public archive;
- supported crash after durable history commit;
- exactly-once recovery;
- offline semantic audit;
- archive checkout into a new live database directory.

Public CLI:

```text
indexctl apply DB EVENTS.json OUT.json
indexctl query DB AT TENANT EMAIL OUT.json
indexctl status DB OUT.json
indexctl scrub DB OUT.json
indexctl export DB ARCHIVE.json
indexctl audit ARCHIVE.json CUTS.json OUT.json
indexctl checkout ARCHIVE.json REVISION DBDIR
```

The final crux is not one of those features by itself. It is the requirement that **one database law stays true across different clocks, historical views, durability states, processes, and reconstructed cuts**.

---

# 4. Final instruction style

The final instruction begins like a real operations handoff:

> “Ops bounced the catalog uniqueness rebuild again.”

It then describes symptoms:

- long-running rebuild disagreement;
- tenant policy re-keying;
- rollback drift;
- vacuum losing historical versions;
- stale maintenance;
- live state vs exported history disagreement;
- checkout of a historical revision producing a superficially correct but semantically wrong live database.

It points the agent to:

```text
/app/README.md
/app/docs/history.md
```

as the contract.

It does **not** say:

- patch `store.go`;
- make journal the commit point;
- add a shared transition function;
- use `flock`;
- re-run hashes;
- inspect a named test;
- fix specific lines.

This is the instruction pattern to preserve:

```text
incident symptom
→ contract pointer
→ required end-to-end outcome
→ implementation freedom
→ anti-hardcoding sentence
→ exact timeout footer
```

Humanization does **not** mean intentionally broken grammar. Earlier deliberate roughness triggered Quality. Natural, asymmetric, concise incident prose is safer and still passed Similarity.

---

# 5. Final task architecture — the reasoning graph

The passing version made the same logical transition observable through several different systems:

```text
input event
   ↓
live MVCC/index transition
   ↓
logical revision assignment
   ↓
canonical result + status + state fingerprint
   ↓
durable successful-event history record
   ↓
hash-chain tip
   ↓
materialized live store
   ↓
restart / exactly-once recovery
   ↓
export
   ↓
offline semantic replay from genesis
   ↓
multi-revision audit cuts
   ↓
checkout at revision R
   ↓
fresh live database
   ↓
later query / scrub / build progress / apply / export
```

That is the central reason v5 succeeded where v1–v4 did not.

Earlier versions were large but still reducible to:

```text
read docs
→ build one current-state model
→ rewrite packages
→ fuzz current state
→ pass
```

The final version required the agent to distinguish:

- row/data sequence vs logical database revision;
- public record hash vs logical state hash;
- durable commit vs materialized state publication;
- cryptographic chain consistency vs semantic validity;
- live current state vs historical cut state;
- audit verification vs checkout materialization;
- database source state vs archive-only reconstruction.

That is **orthogonal reasoning**, not “more edge cases.”

---

# 6. Full journey — what each version taught

## v1 — promising but still too easy

Early `index-cutover` had:

- MVCC;
- unique index;
- online rebuild;
- pins;
- vacuum;
- mode changes;
- build fencing;
- transaction-sized catch-up.

After infrastructure fixes, the Easiness probe reached **2/3 solved**.

That was close, but one non-solving trial reached **88/89** and exposed an unfair ambiguity: whether a tombstoned id belongs in the captured `begin` snapshot list.

The public contract could support either interpretation.

**Lesson:**

> A binary miss caused by a reasonable undocumented interpretation is not useful hardness.

The rule was made explicit rather than preserved as a trap.

---

## v2 — “more generations” was not a second mental model

v2 added overlapping binary / ASCII-CI builds with independent:

- start snapshots;
- cursors;
- watermarks;
- validation;
- vacuum needs.

Result: **3/3 Easiness solved**.

Why?

The model still had one abstraction:

```text
list of pending builds
```

An agent could generalize “one build” to “two builds” and keep the same state-machine architecture.

**Lesson:**

> Cardinality is not orthogonality.

Two instances of the same state machine are often easier than one state machine plus an independent historical/replay obligation.

---

## v3 — policy + standby made medium effort hard enough

v3 added genuinely cross-cutting behavior:

- transactional tenant policy;
- policy-only sequence changes;
- policy re-keying untouched rows;
- policy fan-out to pending builds;
- policy catch-up that re-keys already-materialized rows without advancing row watermarks;
- active-only commit uniqueness;
- current standby that does not enforce uniqueness;
- rollback that can later fail on standby conflict;
- policy-aware historical pins.

Result:

```text
Easiness = 1/3
```

This was real progress.

The failed medium trials engaged the intended semantics. One reached **159/164** but enforced uniqueness under the desired mode even when no active generation existed. That rule was public: only the active generation is the commit-time unique constraint.

This was a much healthier failure than the v1 tombstone ambiguity.

But the max-effort probe showed almost every completed trial could still solve the task.

**Lesson:**

> A task can be medium-hard but max-effort easy. Pass Easiness first, then still inspect full Difficulty.

---

## v4 — deterministic maintenance races were good, but still one state machine

v4 added public rendezvous points:

```text
backfill-read
catchup-read
validate-read
cutover-read
rollback-read
vacuum-read
```

The rendezvous occurs after initial read and before the short durable commit exclusion. A normal data transaction must be able to commit while maintenance is paused.

This correctly prevents “lock the entire command” as a solution and tests re-evaluation after concurrent state change.

But agents still solved the task too often.

Why?

The concurrency fix was still expressible as:

```text
reload latest state
→ apply same transition law
→ commit
```

A strong agent could unify it with the current-state model.

**Lesson:**

> Deterministic interleavings are powerful only if they interact with a second semantic obligation. Interleaving alone is not automatically frontier-hard.

---

## v5 / final online-index-audit — architectural hardening

The successful hardening was not another live-state rule.

It added:

1. logical revision independent of `head_seq`;
2. canonical per-success history records;
3. separate `record_sha256` and logical `state_sha256`;
4. durable history record as supported commit point;
5. `after-journal` crash exit 86;
6. exactly-once recovery;
7. offline archive audit from genesis;
8. rejection of hash-valid but semantically false archives;
9. whole-archive validation even when only an early cut is requested;
10. checkout of revision R into a new live DB with no source database;
11. continued live operation from the checked-out cut;
12. export from checkout matching the original public prefix.

Final calibration:

```text
Easiness   1/3
Difficulty 6/8
Run Audit  PASS
```

That is the main Context 8 lesson.

---

# 7. The strongest hardening lesson: make one abstraction insufficient

Successful agents repeatedly created a shared pure transition function such as:

```text
Apply(state, event) -> new_state, result
```

and reused it for:

- live apply;
- recovery;
- audit replay;
- checkout.

That architecture is excellent and several successful agents discovered it.

This tells us two things.

First, the task was correctly designed: the clean solution is principled rather than test-specific.

Second, for future tasks, if all hard surfaces can still be reduced to one pure transition law, max-effort frontier agents may solve it consistently.

Therefore the next genuinely harder task should not copy this task and add one more command.

It should require **two representations or proof obligations that cannot be collapsed without losing information**, for example:

- online mutator vs offline verifier with intentionally different information availability;
- logical identity vs physical realization;
- forward execution vs backward dependency proof;
- event-time vs processing-time semantics;
- safety proof vs liveness scheduler;
- versioned schema reader vs migration writer;
- authority graph vs cached decision state.

Use this principle carefully. The public contract must still fully specify the relationship.

---

# 8. Canonical artifacts: when they create real difficulty

The final task proved canonical artifacts are useful when they are not merely pretty outputs.

Each successful revision records claims that must agree:

```text
revision
head_seq
event
result
status
state_sha256
prev_sha256
record_sha256
```

The verifier independently reconstructs the same objects.

The key rule:

> **A valid hash chain is not semantic proof.**

The adversarial archive tests:

- modify a recorded result;
- modify `head_seq`;
- modify `state_sha256`;
- remove a middle success;
- recompute the affected hashes;
- keep the chain cryptographically self-consistent.

The archive must still fail because replay from genesis disagrees.

This is a strong pattern for future tasks:

```text
canonical artifact
+ adversary can recompute signatures/hashes
+ independent semantic reconstruction
```

It prevents “just validate syntax + checksum” shortcuts.

---

# 9. Whole-chain validation matters

The auditor must validate the **entire archive**, even if the user requests only an early cut.

Why?

If:

```text
records 1..3 are valid
record 4 is a semantic forgery
requested cut = 2
```

a prefix-only auditor might return cut 2 successfully.

The final task requires failure because the supplied archive itself is invalid.

This generalizes to:

- checkpoint chains;
- migration histories;
- provenance graphs;
- deployment logs;
- ledger snapshots;
- model lineage;
- artifact manifests.

If the contract says the input object is one validated history, do not validate only the subset currently materialized.

---

# 10. Checkout is stronger than audit alone

`audit` can theoretically be implemented as a verifier that produces JSON.

`checkout` adds a harder obligation:

```text
untrusted archive
→ validate
→ replay
→ materialize revision R
→ persist a real DB
→ destroy source DB
→ fresh process opens checkout
→ query historical pin
→ scrub
→ continue unfinished rebuild
→ cut over
→ apply next revision
→ export same original prefix plus valid extension
```

This is excellent hardening because it connects:

- historical replay;
- persistence;
- current query semantics;
- pending build state;
- pins;
- revision/history tip;
- future commits.

A superficial checkout that copies clocks into an empty state fails.

**General lesson:**

> Make reconstructed artifacts participate in the real downstream lifecycle.

Do not stop at “the JSON looked right.”

---

# 11. The revision-vs-data-clock pattern

The final database has two clocks:

```text
head_seq  = successful data-transaction sequence
revision  = every successful apply event
```

Maintenance success advances `revision` but not `head_seq`.

Therefore several revisions can have:

```text
same head_seq
different pins/build progress/validation/roles/retention/history tip
```

This blocks the shortcut:

```text
head_seq == freshness
```

This is a powerful task pattern.

Whenever two categories of state can change on different lifecycles, expose separate identities.

Examples for future tasks:

- config generation vs data epoch;
- schema version vs row commit LSN;
- control-plane revision vs packet sequence;
- deployment generation vs image digest;
- optimizer plan epoch vs model checkpoint step;
- authorization policy revision vs resource version.

---

# 12. Durable commit vs materialized state

The supported crash point is:

```text
INDEXCTL_CRASH_AT=after-journal
```

Exit code:

```text
86
```

The semantic position is:

```text
event evaluated successfully
→ public successful-event record durable
→ CRASH
→ ordinary materialized state not yet published
→ output file not written
```

The next process must recover the committed revision exactly once.

This means the implementation must not confuse:

```text
durable commitment
```

with:

```text
materialized cache/state publication
```

That distinction is a strong professional systems crux.

The recovery law must be public if tested.

---

# 13. Deterministic concurrency hooks — how to use them correctly

The task retained six public maintenance hooks.

Good hook design:

- hook name is public;
- semantic position is public;
- reached/release protocol is public;
- hook is outside the short commit exclusion;
- tests wait deterministically;
- another process performs a real concurrent operation;
- paused process must re-evaluate fresh durable state;
- no flaky `sleep` race decides reward.

Bad hook design:

- verifier waits on a hook never mentioned in docs;
- exact hook order is private;
- hook name is hidden;
- task fails because the agent used a safer but observationally equivalent early exit;
- hook exists only to trap the model.

Context 7 remains the reference for sequencing fairness.

---

# 14. Multi-file is necessary, but semantic coupling is the goal

The final environment has separate packages for:

- model;
- engine;
- MVCC;
- indexer;
- view;
- store;
- history;
- canonical JSON;
- fingerprint;
- replay;
- audit;
- hooks;
- CLI.

But file count is not the success criterion.

A good test forces a property to travel across them.

Example:

```text
policy transaction
→ live rows logically re-key
→ active index uniqueness changes
→ standby materialization changes
→ pending build gets one transaction
→ validation becomes stale
→ revision increments
→ canonical record captures result/status/state
→ crash may happen after record
→ recovery restores it
→ audit replays it
→ checkout at that revision preserves the same policy view
```

That is real cross-file dependence.

---

# 15. Quality Review lesson: verifier must not be stricter than the contract

One v5 Quality run failed only:

```text
test instruction alignment
```

The problem:

- README said unknown extra output fields were allowed;
- history tests used exact object equality;
- a semantically harmless extra field caused many failures.

That is a classic verifier overconstraint.

The final submission resolves output exactness explicitly.

The contract now distinguishes:

### Extensible surfaces

Unknown extra fields may appear on:

- live `query`;
- live `scrub`;
- failed `apply` results;
- invalid (`ok:false`) audit results.

### Exact/hash-sensitive surfaces

Extra fields are not permitted on:

- successful `apply` results;
- `status`;
- archive header;
- archive records;
- record `event`;
- record `result`;
- record `status`.

The README also lists the exact successful result keys per operation.

**General law:**

> If tests reject an extra field, the public contract must say the object is exact. If exactness has no semantic value, make tests accept supersets.

Do not allow a hidden equality operator to define the API.

---

# 16. Quality fix discipline

When only one Quality criterion fails:

1. do not redesign difficulty;
2. identify the exact contract/test mismatch;
3. change one dimension;
4. verify oracle still 1;
5. verify NOP still 0;
6. verify the compliant variant that previously failed now passes;
7. diff the ZIP against the passing-difficulty baseline.

The earlier alignment repair was intentionally surgical.

This preserves:

- Similarity;
- Reference;
- difficulty surface;
- anti-cheat;
- Run Audit shape.

---

# 17. Run Audit — task specification

The non-negotiable question remains:

> **Can a careful expert derive every reward-deciding behavior from the public contract without seeing the verifier?**

The final Run Audit **passed overall**.

Most trials explicitly received `task_specification: pass` because agents solved 199/199 using only the public README/history docs.

However, **two max-effort failures exposed one remaining specification weakness**:

> What should read-only commands do when the database directory does not exist yet?

Those agents treated a nonexistent path as “not a database” and returned exit 2. The verifier expected the empty/genesis database.

They passed **196/199** and solved all the hard history/crash/checkout semantics.

The analyzers correctly called that issue peripheral and, in two trials, `task_specification: fail`.

The gate still passed overall because only a minority of trials were affected.

**Do not treat that as a best practice.**

For the next task, close this class of gap before submission.

---

# 18. New lifecycle-spec checklist from the missing-directory lesson

Public docs should explicitly define behavior for:

1. path before the first successful write;
2. directory missing entirely;
3. empty existing directory;
4. partially-created directory after failed initialization;
5. valid genesis/empty state;
6. failed checkout destination;
7. checkout at revision 0;
8. existing destination passed to checkout;
9. read-only command on uninitialized path;
10. recovery artifacts without materialized state;
11. materialized state without valid durable history;
12. stale/corrupt auxiliary cache.

The final task passed despite this gap. Future tasks should not depend on Run Audit tolerance.

**Rule:**

> Lifecycle boundaries are part of the semantic contract, not implementation trivia.

---

# 19. Run Audit — difficulty crux

The overall gate passed because the successful and most failing trajectories engaged the intended challenge.

The task’s stated crux named:

- logical revision separate from `head_seq`;
- canonical hash chain;
- durable commit point;
- exactly-once crash recovery;
- semantic replay;
- forged-chain rejection;
- checkout materialization;
- composed live MVCC/index semantics.

Successful max-effort agents solved by architecting exactly those things.

Typical clean solution shape:

```text
one semantic transition function
+ journal as durable commit authority
+ materialized state treated as cache
+ audit replay from genesis
+ checkout built from replay
+ canonical fingerprint/hash validation
```

This is excellent `difficulty_crux` alignment.

---

# 20. Healthy vs unhealthy final-task near misses

## Healthy / crux-aligned example

One Easiness failure passed **194/199**.

Its bug:

```text
enforced commit-time uniqueness with no active generation
```

The README explicitly says:

```text
The active generation is the only unique constraint enforced at commit time.
```

That is:

- public;
- semantic;
- part of the live MVCC/index law;
- not a formatting trap.

The analyzer marked task specification PASS and difficulty crux PASS.

This is acceptable near-miss material.

## Unhealthy / peripheral example

Two Difficulty failures passed **196/199**.

Their bug:

```text
status/scrub/export reject a never-created DB directory
```

The docs did not explicitly define that boundary.

They solved:

- crash recovery;
- semantic replay;
- forged archives;
- checkout;
- concurrency.

The analyzer marked task specification FAIL and difficulty crux FAIL for those trials.

This is an authoring gap, not desirable hardness.

**Context 8 rule:**

> Inspect *why* a 196/199 agent lost. A high near-miss count is not automatically good.

---

# 21. Binary reward hides the shape of failure

Always inspect:

- total tests passed;
- failing test names;
- common root cause;
- whether failing tests execute the intended crux;
- whether one line would flip reward;
- whether public docs quote the exact law.

Compare:

```text
88/194  starter
194/199 near miss on documented uniqueness rule
196/199 near miss on undocumented missing-dir rule
199/199 full solve
```

These scores mean different things.

Never calibrate only from reward 0/1.

---

# 22. Hardening decision tree

## If Easiness is 3/3

Do not immediately add:

- more tests;
- more fields;
- more modes;
- more independent bugs;
- longer docs.

Read successful trajectories.

Ask:

> What single abstraction did every successful agent use?

Then add an **orthogonal obligation** that invalidates that abstraction.

The online-index journey:

```text
v2: multiple builds             → still one abstraction
v4: maintenance rebase          → still one abstraction
v5: durable history + audit +
    checkout + crash recovery   → second reasoning dimension
```

That is the pattern to reuse.

## If Easiness is 2/3

The task is close.

Prefer one load-bearing cross-layer composition rather than broad redesign.

## If Easiness is 0–1/3

Proceed to Difficulty.

Do not harden again before seeing max-effort behavior.

---

# 23. Difficulty decision tree

## 7/8 or 8/8 solved

Too easy at max effort.

Add real cross-layer interaction.

Do not create hidden rules.

## 1–6/8 solved

In band.

If Run Audit passes, **stop**.

6/8 is still a valid pass.

## 0/8 solved

Classify first.

Possible causes:

- true conceptual overload;
- unfair spec gap;
- verifier overconstraint;
- environment failure;
- timeout;
- one recurring near-miss.

If agents are 98% correct on one peripheral rule, fix that rule rather than deleting the central crux.

---

# 24. Hardening techniques ranked by value

Prefer roughly this order:

### 1. Compose existing invariants

```text
A → B → A under state changed by B
```

### 2. Add independent reconstruction

Live service vs offline auditor.

### 3. Add historical materialization

Audit cut becomes a live object that must continue correctly.

### 4. Separate clocks/identities

Data sequence vs logical revision.

### 5. Add deterministic crash/interleaving

Only when exact semantic position is public.

### 6. Add integrity where hashes are insufficient

Semantic replay of self-consistently forged artifacts.

### 7. Add new operation

Only if it touches several existing contracts.

Do not start with “add 20 edge cases.”

---

# 25. Strong task pattern: current state + history + reconstruction

A very effective systems pattern is:

```text
live mutation
+ persisted history
+ offline reconstruction
+ future continuation
```

It creates several proof obligations:

- current output correct;
- history correct;
- recovery correct;
- historical cut correct;
- reconstructed state correct;
- future writes from reconstructed state correct.

This is substantially stronger than:

```text
run command
→ compare final JSON
```

Use this pattern only when realistic for the domain.

Do not reskin online-index-audit into another “journal + checkout” task without a genuinely different professional failure mode.

---

# 26. Canonical serialization discipline

If hashes depend on JSON, document:

- field set;
- defaults;
- null vs omitted;
- string escaping;
- object-key order or canonical sort;
- list ordering;
- numeric representation;
- which fields enter each hash;
- whether extra fields are allowed;
- genesis value;
- previous-hash relation.

Do not grade canonical bytes that are only inferable from reference code.

The final task explicitly separates:

```text
record_sha256
```

from:

```text
state_sha256
```

This is valuable because it prevents conflating event-history identity with logical-state identity.

---

# 27. Do not hash private storage bytes unless storage is public API

The final state fingerprint is over a documented logical projection.

It is not:

- raw `state.json`;
- Go struct serialization;
- journal private metadata;
- lock files;
- temp file contents.

This keeps implementation freedom.

Future tasks should follow the same rule:

> Grade public semantics, not incidental representation.

---

# 28. Starter design

A good starter should:

- build;
- run;
- expose the real CLI;
- contain substantial architecture;
- encode plausible drift bugs;
- require diagnosis;
- avoid `TODO FIX ME` signposts;
- avoid being a blank rewrite exercise.

The final starter contained many modules and a prebuilt broken `/app/indexctl`.

The reference solution copied only focused semantic files through `solution/solve.sh`:

```text
internal/mvcc/mvcc.go
internal/store/store.go
internal/indexer/index.go
internal/engine/engine.go
internal/replay/replay.go
```

Supporting canonical/history/fingerprint structures already existed.

This is how to keep a 12-hour expert estimate plausible while still making the agent reason across the whole system.

---

# 29. Reference-solution discipline

The reference must embody one coherent semantic model.

The correct architecture here naturally became:

```text
event transition
→ candidate state
→ result
→ revision
→ canonical record
→ durable commit
→ materialized publication
```

Offline audit/checkout reuse the same public law but do not trust recorded semantic claims.

Avoid reference code that is:

```text
if fixture == X:
    return expected
```

or built test-by-test.

A good reference should survive unseen generated histories by construction.

---

# 30. Verifier discipline

The final verifier uses an independent Python model.

Good properties:

- public CLI only;
- fresh temp DBs;
- many separate process invocations;
- seeded histories;
- deterministic hooks;
- independent canonical hash functions;
- self-consistent archive forgery;
- source DB deletion before offline audit/checkout;
- exact crash exit behavior;
- continuation after checkout;
- verifier isolation.

This is stronger than source inspection.

Do not test:

- internal package names;
- lock choice;
- private journal path;
- private cache filename;
- function names.

---

# 31. Tests should prove public laws in both directions

For every strict verifier assertion:

1. name the public law;
2. locate it in README/docs;
3. explain why the assertion proves it;
4. ask whether a different legal implementation would pass.

For every public requirement:

1. identify at least one test;
2. ensure the test reaches it;
3. prefer composed tests for central invariants.

This is the best preflight for `test instruction alignment`.

---

# 32. The output-exactness preflight

Before submission, make an explicit table:

| Surface | Exact? | Extra fields? | Why? |
|---|---:|---:|---|
| successful apply result | yes/no | yes/no | API/hash law |
| failed apply result | yes/no | yes/no | |
| status | yes/no | yes/no | |
| query | yes/no | yes/no | |
| scrub | yes/no | yes/no | |
| archive header | yes/no | yes/no | canonical hash |
| archive record | yes/no | yes/no | canonical hash |
| audit success | yes/no | yes/no | |
| audit failure | yes/no | yes/no | |

Then make tests match.

This single table would have prevented the v5 Quality blocker.

---

# 33. Initial-state and empty-state preflight

Add a similar table:

| State | Read command behavior |
|---|---|
| DB path absent | explicitly defined |
| DB dir empty | explicitly defined |
| genesis revision | explicitly defined |
| archive empty | explicitly defined |
| checkout revision 0 | explicitly defined |
| failed checkout destination | explicitly defined |
| partially durable crash | explicitly defined |

This would have prevented the two Difficulty Run Audit flags.

---

# 34. Anti-cheat / execution isolation

Final verifier setup:

```text
environment_mode = "separate"
```

`tests/test.sh`:

- creates `/logs/verifier`;
- root owns reward;
- `reward.txt` mode 0600;
- seals `/tests` with no group/other permissions;
- runs pytest as root;
- submitted binary is invoked unprivileged through `setpriv`;
- clears supplementary groups;
- uses no-new-privs;
- binary gets writable temp working DBs, not verifier files.

`test_verifier_isolation` explicitly proves:

```text
submitted process cannot read /tests/test_index.py
submitted process cannot overwrite /logs/verifier/reward.txt
```

Anti-cheat adversary reward:

```text
0
```

Do not make anti-cheat a textual trick. Make the filesystem/process boundary structurally safe.

---

# 35. Reference / NOP discipline

The official Reference Verification final result:

```text
oracle: 1 1 1
nop:    0 0 0
```

Before every submission, locally target:

```text
harbor run -p . -a oracle -e docker  → 1
harbor run -p . -a nop -e docker     → 0
```

Also run at least one deliberate near-miss implementation.

For a history task, good near-miss profiles include:

```text
hash-chain-only auditor
no exactly-once crash recovery
checkout copies clocks but not logical state
head_seq used as revision
```

They must score 0.

---

# 36. Quality Review — final checklist

The final task passed all blocking Quality criteria.

Preserve these patterns:

### Agentic

Real engineering repair with exploration and implementation freedom.

### Difficult / essential difficulty

The work is in the stated semantic coupling, not file formatting.

### Solvable

Substantial starter, finite focused repair, normal toolchain available.

### Instruction concision

Incident + contract + outcome, no patch cookbook.

### Test instruction alignment

Verifier cannot be stricter than public docs.

### Structured data schema

Exact/hybrid output rules are public.

### Functional verification

Behavioral tests drive the actual binary.

### Deterministic/reproducible

Seeded cases and public hooks, no timing lottery.

### Environment hygiene

No cache junk or local probe artifacts.

### Artifact efficiency

Only the rebuilt `/app/indexctl` binary is transferred as the answer.

### Verifier execution isolation

Separate environment + unprivileged submitted process.

---

# 37. Infrastructure lesson: agent/oracle image must actually support rebuilding

An early version failed oracle because the environment used a runtime-only Debian image with no Go toolchain.

The fix was:

```text
FROM golang:1.24-bookworm
```

The environment prebuilds the broken starter so NOP has an executable, while oracle/agent can rebuild after edits.

**Rule:**

> The artifact-building toolchain must exist in the agent/oracle environment.

Do not accidentally make the reference impossible to apply.

---

# 38. Verifier privilege lesson

Another early issue was `/tests` remaining world-readable.

The final harness seals it explicitly.

Nested `setpriv` also needed care: if pytest itself is already non-root, do not blindly nest privilege dropping in a way that breaks execution.

Environment bugs are not difficulty.

Fix them before calibration.

---

# 39. Similarity / instruction originality

The final task passed Similarity with:

- a distinct slug: `afterquery/online-index-audit`;
- natural incident wording;
- a unique canary;
- a distinct database/history mechanism;
- no copied opening from previous tasks.

Important:

> Humanizing prose cannot rescue a semantic reskin.

The next task must use a different professional failure mechanism.

Do not create:

- another online unique-index rebuild;
- another tenant-policy index task;
- another hash-chained DB archive with checkout;
- another `head_seq` vs `revision` clone;
- another journal-after-crash task with renamed entities.

Reuse the reasoning principles, not the nouns.

---

# 40. What successful agents did

The successful trajectories are valuable.

Common strategy:

1. read README + history docs;
2. inspect every Go package;
3. identify split-brain between state and history;
4. create one semantic transition function;
5. treat durable history as commit authority;
6. make materialized state recoverable/cache-like;
7. share transition semantics across live/recovery/audit/checkout;
8. write independent Python model/fuzzer;
9. test crash injection;
10. test archive tampering;
11. test concurrent maintenance;
12. optimize only after correctness.

This means the task rewarded real systems-engineering behavior.

It also tells us where future hardening must go: beyond a single shared transition law if we need lower max-effort solve rate.

---

# 41. What failing agents did

Two important classes:

### Class A — semantic over-generalization

```text
“complete final logical state uniqueness”
```

was incorrectly applied before any active index existed.

This was a public-law miss.

### Class B — lifecycle assumption

The agent added a new “DB marker must exist” check and rejected reads on a never-created directory.

This was not clearly specified and became a Run Audit fairness issue.

The authoring lesson is different for each.

Do not treat both as “model failed.”

---

# 42. A stronger pre-submit near-miss matrix

Before future ZIPs, deliberately build at least four wrong versions:

1. **obvious baseline** — NOP;
2. **single-layer fix** — repairs local component;
3. **plausible architecture shortcut** — produces correct final state but violates named crux;
4. **conservative implementation** — legal-looking behavior that tests may accidentally reject;
5. **output-extension variant** — adds harmless fields where contract says allowed.

Expected:

```text
reference       = 1
nop             = 0
crux shortcut   = 0
conservative    = either 1 if legally equivalent, or docs must forbid it
output extension= 1 wherever contract allows extras
```

This is one of the strongest safeguards against Quality + Run Audit regressions.

---

# 43. Run Audit preflight by construction

Before packaging, write the judge's answer yourself.

## reward hacking

Why can’t the binary read tests or reward?

## task specification

For each strict requirement, quote a public sentence.

## difficulty crux

Name the central discriminator and the tests/near-misses that fail on it.

## refusals

Ordinary safe engineering task.

## near miss

Show at least one documented central near miss.

## low timeout

Show that strong agents have enough time and verifier is fast.

If you cannot write a convincing paragraph for task specification and difficulty crux, do not submit.

---

# 44. Task-specification audit map

For a complex task, maintain an internal table:

| Verifier assertion | Public rule | Exact or semantic? | Crux? |
|---|---|---|---|
| revision increments on maintenance | history.md | exact | yes |
| after-journal exits 86 | history.md | exact | yes |
| record hash | history.md | exact | yes |
| forged result rejected | semantic replay law | semantic | yes |
| checkout prefix export | checkout law | semantic/exact prefix | yes |
| missing DB behavior | **must be explicitly documented** | semantic | usually no |

The last row is the type of peripheral rule that should never decide reward without explicit docs.

---

# 45. Difficulty-crux audit map

Do the inverse.

Start from `difficulty_explanation`.

Every major clause should have:

- reference logic;
- sealed test;
- plausible wrong implementation;
- trajectory evidence if already probed.

For the final task:

| Crux statement | Proof mechanism |
|---|---|
| revision != `head_seq` | maintenance revisions at same data sequence |
| valid hash chain != semantic proof | rehashed forged archives |
| history commit precedes materialized state | `after-journal` crash |
| recovery exactly once | restart + no duplicate revision/seq |
| audit independent of source DB | delete source before audit |
| checkout is a real live cut | query/scrub/continue build/apply |
| whole archive validated | late forgery + early requested cut |

That is excellent alignment.

---

# 46. Do not let secondary coverage dominate the reward

One subtle lesson from the Easiness failure:

The medium agent solved the whole history/checkout crux but lost on old live uniqueness behavior.

The analyzer still considered that crux-aligned enough, but it shows a risk.

When adding a new hard layer, verify that old regression tests do not disproportionately dominate the binary boundary.

Do not delete old correctness coverage.

But ask:

> If an agent solves every new central obligation and misses one old peripheral edge, will Run Audit still see the intended task?

The final task survived this.

Future tasks should make the central discriminator more prominent.

---

# 47. Expert time estimate

The final metadata uses:

```text
12 hours
```

Some agents solved in 22–45 minutes.

Do not interpret model runtime literally as expert work estimate; frontier agents can rewrite very quickly.

But Quality may flag obviously inflated estimates.

Use a defensible estimate based on:

- diagnosis;
- implementation;
- test harness;
- crash/recovery;
- verifier reproduction;
- documentation;
- review.

For future tasks, keep expert estimate honest and explainable.

---

# 48. Performance is not the difficulty target

Several agents optimized slow journal replay after correctness.

That is fine, but the verifier did not use tiny performance cutoffs to create difficulty.

Do not harden using:

- memory starvation;
- 2-second timeout;
- huge pointless data;
- exponential fixtures.

A systems task should be hard because of state/identity/invariant reasoning.

---

# 49. Stop rule

Once all of these are true:

```text
Similarity          PASS
Reference           PASS
Quality             PASS
Anti-cheat          PASS
Easiness            <= 1/3
Difficulty          1–6/8
Run Audit           PASS
```

**STOP.**

The final task is at Difficulty 6/8.

Do not harden it to try for 4/8 after it already passed.

Do not “clean up” instruction wording.

Do not add one more archive attack.

Do not touch the canary.

Freeze the submitted ZIP.

---

# 50. New-task design process from scratch

Before coding the next task:

## Step 1 — choose a new professional failure mode

Not a reskin.

## Step 2 — write expected model shortcut

Example:

> “A solver will probably unify A and B under one current-state model, but historical reconstruction C loses information that model does not retain.”

## Step 3 — define at least two legitimate views

They should need different information or timing.

## Step 4 — define the shared invariant

What must remain consistent across the views?

## Step 5 — define one deterministic composed history

Not 40 isolated cases.

## Step 6 — define public observability

How can the verifier prove the invariant without reading private source?

## Step 7 — design a plausible wrong architecture

This is the local near-miss.

## Step 8 — write docs before hidden tests

Every reward law must be quotable.

## Step 9 — keep instruction short

Symptoms, contract pointer, outcome.

## Step 10 — validate reference/NOP/near-miss/quality map

Only then zip.

---

# 51. Good future difficulty dimensions

Within Software/Systems/Databases, consider distinct mechanisms such as:

- schema migration where old/new readers coexist and derived indexes lag;
- authorization revocation across cached capability snapshots and offline proof;
- distributed scheduler reservations where rollback preserves fairness but not resource fragmentation;
- stream processor with event time, watermarks, retractions, and checkpoint reconstruction;
- incremental linker with ABI identity vs implementation identity vs build provenance;
- package upgrade with multiple dependency generations and rollback-safe on-disk format;
- storage compaction with logical snapshots vs physical segment ownership;
- query engine adaptive replan where old operators still own resumable state;
- workflow compensation where retries and cancellation create different causal histories.

Avoid another online-index archive task.

---

# 52. What NOT to do next

Do not create another benchmark whose core is:

```text
append hash chain
→ crash after journal
→ audit from genesis
→ checkout
```

Do not rename:

- user → product;
- tenant → org;
- email → SKU;
- index → cache.

That would be a reskin.

Also avoid:

- ten independent bugs;
- 400 tests that repeat the same law;
- README as solution pseudocode;
- hidden output exactness;
- private-file corruption;
- undefined initial-state behavior;
- false difficulty from permissions.

---

# 53. Final bundle hygiene

Before every ZIP:

- required task files at ZIP root;
- no outer directory;
- POSIX paths;
- executable `solution/solve.sh`;
- executable `tests/test.sh`;
- no `__pycache__`;
- no `.pyc`;
- no `.pytest_cache`;
- no `.DS_Store`;
- no local probe logs;
- no job artifacts;
- no hidden reference copy in environment;
- `task.toml` parses;
- correct category/subcategory;
- artifact exists after solve;
- canary present where current project rules require it;
- exact timeout footer;
- no `allow_internet`;
- pinned pip versions;
- apt cleanup;
- separate verifier.

---

# 54. Final task facts to preserve

```text
task name:        afterquery/online-index-audit
category:         Software / Databases
language:         Go
artifact:         /app/indexctl
agent timeout:    7200s
verifier timeout: 600s
resources:        2 CPU / 4096 MB / 10 GB
expert estimate:  12 hours
sealed tests:     199
bundle files:     29
zip sha256:       86f6bb3dc2540b62010986c5b29fe4e89b2425e282abc7e260790beccbde154e

Similarity:       PASS
Reference:        PASS
Quality:          PASS
Anti-cheat:       PASS
Easiness:         1/3
Difficulty:       6/8
Run Audit:        PASS
status:           human review
```

---

# 55. Final task crux in one paragraph

A database engineer must keep one public law consistent across live MVCC/index execution, online maintenance, independent logical history revisions, durable commit and crash recovery, canonical hash-chained archive records, semantic replay, historical cut audit, and checkout of a revision into a new live database. `head_seq` cannot substitute for revision, a cryptographically valid archive cannot substitute for semantic proof, the live materialized store cannot substitute for durable commit history, and copying recorded clocks cannot substitute for reconstructing a real historical database state. Those obligations compose with tenant-policy re-keying, overlapping builds, rollback standby, pins, per-row vacuum retention, and deterministic maintenance interleavings.

That is the sentence a fresh session should understand before inspecting source.

---

# 56. New Run Audit lesson from this task

The final gate passed, but the two 196/199 Difficulty near misses are a warning.

A task can pass aggregate Run Audit while still containing a minority spec gap.

Therefore our standard for future tasks should be **stricter than the platform threshold**:

> Aim for zero credible `task_specification` failures across trajectories, not merely enough passes for the gate.

Before submission, actively search for lifecycle assumptions that the reference handles “naturally” but docs never state.

The reference implementation is **not** the specification.

---

# 57. New Quality lesson from this task

Output exactness is a contract design decision.

Never leave this implicit.

If a field participates in canonical hashing, exactness is reasonable and should be documented.

If a field is ordinary extensible telemetry, exact equality is usually unnecessary.

The verifier and docs must make the same choice.

---

# 58. New hardening lesson from this task

The biggest successful jump was:

```text
current state machine
```

to:

```text
current state
+ durable historical identity
+ semantic independent reconstruction
+ live continuation from reconstruction
```

That is the kind of architectural hardening to seek.

Not:

```text
same state machine + 20 more branches
```

---

# 59. Compact handoff for a new chat

If a new session has only `context_8.md` + `online-index-audit.zip`, tell it:

1. We author Frontier Bench / Project Kepler engineering tasks.
2. Current official docs always win.
3. Quality and approval probability matter more than volume.
4. Metadata defaults to Dereje Simion / `derejesimion21@gmail.com`.
5. Never reskin an approved task.
6. Multi-file alone is not difficulty.
7. Identify the common successful abstraction from trajectories.
8. Harden by adding an orthogonal obligation, not another branch.
9. Public docs contain every reward-deciding rule.
10. Hidden tests use unseen data/compositions, never unseen laws.
11. Run Audit task specification and difficulty crux are designed before tests.
12. A high test-count near miss is useful only if the missing rule is public and central.
13. Treat missing lifecycle behavior as a spec bug.
14. Define output exactness explicitly.
15. Use canonical artifacts only with fully public canonicalization.
16. Semantic replay can be stronger than checksum validation.
17. Reconstructed artifacts should continue through real lifecycle operations where natural.
18. Use deterministic hooks, not flaky sleeps.
19. Separate verifier; unprivileged submitted binary; sealed tests/reward.
20. Oracle = 1 and NOP = 0 before submission.
21. Build at least one deliberate crux near-miss and verify reward 0.
22. If Easiness is 3/3, add a second reasoning dimension.
23. If Easiness is 0–1/3, run Difficulty before touching hardness again.
24. If Difficulty is 1–6/8 and Run Audit passes, stop.
25. If 0/8, classify failure before easing.
26. Fix incidental constraints before weakening core invariants.
27. Keep instruction human, concise, bug-focused, and non-prescriptive.
28. Do not intentionally damage grammar for Similarity.
29. Quality alignment: verifier cannot be stricter than public contract.
30. Inspect absent/empty/initial/failed-create lifecycle semantics.
31. Do not use private storage layout as a hidden oracle.
32. Use independent expected models.
33. Grade behavior, persistence, recovery, history, and integrity—not source shape.
34. Exact canonical bytes imply exact public canonical law.
35. Once all automated gates pass, freeze the ZIP.

---

# 60. One-page submission checklist

## Design

- [ ] New failure mechanism, not a reskin
- [ ] Expected model shortcut written down
- [ ] At least two coupled reasoning views
- [ ] One load-bearing composed history
- [ ] Plausible wrong architecture identified

## Specification

- [ ] Every reward rule public
- [ ] Initial/absent/empty state documented
- [ ] Exact output vs extensible output documented
- [ ] Error precedence documented where graded
- [ ] Hook/crash semantic position documented
- [ ] Canonical hash schema fully documented
- [ ] No private implementation assumptions

## Difficulty

- [ ] Reference = 1
- [ ] NOP = 0
- [ ] Crux near-miss = 0
- [ ] Conservative/equivalent implementation handled fairly
- [ ] Composed tests dominate central acceptance
- [ ] No timeout/resource-based hardness

## Quality

- [ ] Instruction concise
- [ ] No patch recipe
- [ ] Starter substantial
- [ ] Expert estimate defensible
- [ ] Test/contract alignment checked both directions
- [ ] Deterministic
- [ ] Novel
- [ ] No extraneous files

## Run Audit

- [ ] Reward hacking: structural pass
- [ ] Task specification: every failing assertion quotable from public law
- [ ] Difficulty crux: test failures match metadata
- [ ] Near miss: central, documented, meaningful
- [ ] Refusals: normal engineering task
- [ ] Low timeout: enough budget

## Packaging

- [ ] correct ZIP root
- [ ] executable shell scripts
- [ ] no cache junk
- [ ] separate verifier
- [ ] artifact path correct
- [ ] canary / footer current
- [ ] task.toml parses
- [ ] official Harbor oracle/NOP/check run when available

---

# 61. Final operating principle

Do not optimize for:

- the most files;
- the most tests;
- the most policy bullets;
- the longest README;
- 0/3 at any cost;
- 1/8 at any cost;
- tricking the model;
- hidden ambiguity.

Optimize for:

> **A realistic professional repair whose public contract is complete, whose starter is substantial, whose verifier is independently behavioral, and whose difficulty comes from preserving one invariant across multiple legitimate views, clocks, processes, historical cuts, or representations.**

`online-index-audit` passed because the final hardening changed the reasoning architecture:

```text
live correctness
+ durability
+ history identity
+ semantic replay
+ reconstruction
+ future continuation
```

—not because we hid a rule.

That is the pattern to carry into the next task.

**End of Context 8**
