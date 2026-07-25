# Hardening Frontier-Bench Engineering Tasks
## A trajectory-driven playbook from the `fix-boot-recovery` hardening journey

**Purpose.** This document is a practical reference for experts and future sessions that need to turn an engineering task that strong agents solve repeatedly into a benchmark-grade task whose difficulty comes from real reasoning rather than hidden rules, bad tooling, or arbitrary verifier traps.

This playbook is based on the hardening path that eventually produced `afterquery/fix-boot-recovery`, after several earlier versions of the same codebase repeatedly failed Easiness at 3/3. It focuses specifically on **hardening**: making the agent's natural shortcut incomplete, making the instruction less cookbook-like, adding fair distractors and near misses, composing state across multiple files and processes, reading trajectories, and calibrating the task without breaking `task specification` or `difficulty crux` in Run Audit.

The central lesson is:

> **Do not make a task hard by hiding a rule. Make it hard by making a plausible model of the system incomplete.**

A strong agent should be able to read every reward-deciding rule. It should still fail often because preserving those public rules across multiple representations, histories, processes, and lifecycle phases is genuinely difficult.

---

# 1. What “hard” means in this benchmark setting

A task is not hard merely because:

- there are many files;
- the codebase is large;
- there are hundreds of tests;
- the instruction is vague;
- the docs are long;
- the verifier is strict;
- the timeout is small;
- the environment is awkward;
- one exact output field is easy to miss.

Those can increase friction without increasing reasoning depth.

A benchmark-grade hard task instead has a property like this:

```text
one public invariant
    must remain true across
multiple legitimate views of state
    while
state changes over time
    across
process boundaries / crashes / retries / compaction / reconstruction
```

The best difficulty is created when several local interpretations are individually reasonable but only one global model makes all of them consistent.

For the final boot/recovery architecture, the relevant truths were deliberately different:

```text
physical firmware bytes
!= deployment progress
!= rollback progress
!= boot selection
!= boot candidate generation
!= boot attempt sequence
!= recovery phase
!= historical boot-lineage origin
```

A local fix that treats any one of those as authoritative can look correct and still fail the composed lifecycle.

---

# 2. The first diagnostic question: why are agents succeeding?

When Easiness is 2/3 or 3/3, do **not** immediately add tests.

Read every successful trajectory and ask:

1. What did every agent read first?
2. What mental model did each agent form?
3. Did their final summaries list almost the same fixes?
4. Did they rewrite the same small group of modules?
5. Did they all build the same kind of private model or fuzzer?
6. Was one abstraction sufficient to explain every command?
7. Did they ever have to revise their mental model?
8. How much time remained when they finished?
9. Which system distinction was never needed?
10. Which information did their private model throw away?

A repeated 3/3 is usually telling you something specific.

## 2.1 Example: the rollback task before boot/recovery hardening

The rollback version looked complex. It included:

- incomplete forward deployment;
- NOR page erase and restore;
- exact physical cuts;
- compacted deployment history;
- reverse execution;
- fresh-process verification;
- exported reconstructed images;
- a later update.

Yet all three Easiness agents converged on essentially the same repair:

```text
capture physical bytes, not replayed logical bytes
+ expand compacted forward history
+ re-derive rollback plan independently
+ fix one first-call state bug
```

They wrote private harnesses and passed in roughly half an hour or less.

The task was not easy because it lacked complexity. It was easy because **one rollback abstraction explained the entire problem**.

The correct response was not “add 20 rollback edge cases.”

The correct response was:

> What real system actor exists that the rollback model cannot represent?

That led to the independently durable bootloader state.

---

# 3. The strongest hardening operation: make the clean model incomplete

Suppose every successful agent builds a model like:

```text
forward journal + current flash bytes -> rollback state
```

Do not merely make the journal larger.

Add a real-world truth that cannot be represented by that model:

```text
forward journal
+ current flash bytes
+ independently durable boot selection
```

Now the old model is not wrong. It is **incomplete**.

This distinction is extremely powerful because the agent's previous solution strategy still works on many local cases, which creates a natural near miss.

## 3.1 Good missing truths

Useful orthogonal truths include:

- stable identity vs physical realization;
- current state vs historical identity;
- forward state vs backward liveness;
- logical commit vs materialized state;
- producer state vs independently reconstructed audit state;
- one actor's clock vs another actor's clock;
- final correctness vs intermediate-cut safety;
- current owner vs stale consumer still holding a reference;
- semantic validity vs checksum validity;
- deployment progress vs execution eligibility;
- source state vs reconstructed state reused by a later operation.

The key is not to copy these mechanically. Pick one that belongs naturally to the domain.

---

# 4. Compose invariants over time instead of adding independent rules

A common weak hardening pattern is:

```text
Rule A
Rule B
Rule C
Rule D
```

The agent implements four handlers independently.

A stronger pattern is:

```text
A
-> B changes state
-> crash / pause
-> C observes that changed state
-> A must now hold again under the new state
-> compact / migrate / recover
-> independent process reconstructs truth
-> continue real operation
```

In shorthand:

> **A -> B -> A again under state changed by B.**

## 4.1 Composed-history template

A strong deterministic history often looks like:

```text
create valid base
-> start operation X
-> stop at a meaningful durability cut
-> let actor Y change a different public state
-> resume X
-> compact / checkpoint / migrate
-> delete original source state
-> independently reconstruct
-> continue with operation Z from reconstructed state
```

This is much stronger than testing 30 independent field mutations.

## 4.2 The boot/recovery composition

The useful hardening path became:

```text
A firmware installed
-> A->B deployment starts
-> boot candidate registered before deployment finishes
-> deployment progresses
-> candidate armed
-> boot trial begins
-> power cut between boot writes
-> recovery requested
-> recovery journal published
-> selector parking intent published
-> boot state parked into rescue mode
-> flash rollback progresses under NOR rules
-> boot commit restores base selection
-> recovery completes
-> original journals are gone
-> reconstructed image exported
-> a different OTA starts from that image
```

The difficulty comes from the cross-product of cuts, not from any one step.

---

# 5. Multiple files only help when they carry different truths

“Make it multi-file” is useful guidance only when interpreted correctly.

Weak multi-file structure:

```text
parser.go -> service.go -> helper.go -> output.go
```

All files implement the same model.

Strong multi-file structure:

```text
deploy journal      = updater's durable view
boot state          = boot ROM's durable view
recovery state      = coordination protocol
flash bytes         = physical materialized truth
rollback artifact   = reverse reconstruction truth
offline verifier    = independently derived truth
```

The agent must inspect multiple modules because no single module contains the complete answer.

## 5.1 Practical rule

Before adding a file, ask:

> What truth exists in this file that cannot be replaced by reading another file?

If the answer is “none,” the file is probably adding size, not difficulty.

---

# 6. How to make `instruction.md` vague in the *right* way

A hard task often benefits from an instruction that does not tell the agent how to solve it.

But there are two very different kinds of vagueness.

## 6.1 Good vagueness: implementation ambiguity

Good instruction:

```text
We have returned devices whose firmware bytes look restored, but the boot ROM state
cannot be reconciled with the recovery that produced them. One failure happened while
an image was still being written; another happened in the middle of a boot trial.

The recovered device has to remain safe across another power loss and must be usable
as the base of a later update.

/app/README.md and /app/docs are the contract. Repair the updater and rebuild /app/linkctl.
```

This tells the agent:

- what failed;
- what end-to-end outcome is required;
- where the public contract is;
- what artifact to deliver.

It does **not** tell the agent:

- which source file is wrong;
- which function to replace;
- what data structure to add;
- which algorithm the reference uses;
- the exact intended patch order.

That is healthy ambiguity.

## 6.2 Bad vagueness: hidden semantics

Bad instruction/docs:

```text
Recovery should be valid.
```

while the verifier secretly requires:

```text
embedded invalid boot_source -> exit 2
standalone invalid boot state -> exit 3
```

with no public basis.

That is not training difficulty. It is an authoring bug.

## 6.3 The rule

> **Be vague about the repair path. Be precise about reward-deciding behavior.**

Instruction says **what is broken** and **what must become true**.

Docs say **the public contract**.

The agent decides **how to repair it**.

---

# 7. Humanizing the instruction without damaging clarity

Similarity systems often see repeated benchmark-template prose.

Humanization should come from voice and structure, not deliberate grammar damage.

Useful techniques:

- start from a concrete incident;
- mention one or two asymmetric field symptoms;
- use natural engineering shorthand;
- avoid repetitive headings such as “Objective / Requirements / Deliverables” when not needed;
- avoid generic phrases such as “Your task is to implement...”;
- vary sentence lengths naturally;
- mention what the operator/support engineer observed, not what the test expects;
- keep the final deliverable sentence short.

Bad humanization:

- random `plus`, `besides`, or filler inserted mid-sentence;
- deliberate misspellings;
- broken punctuation;
- giant run-ons;
- contradictory wording.

The V13/V14 quality failures proved this directly: broken prose was flagged even when the technical content was correct.

A human instruction can still be grammatical.

---

# 8. Distractors: how to confuse the model without lying

Distractors can be extremely effective, but they are also dangerous.

The goal is to create **plausible wrong attention**, not false specifications.

## 8.1 Safe distractor categories

### A. Historical non-normative documentation

Example:

```text
incident.md

The first updater only saw first-hop upgrades, so support tooling assumed the original
boot image and current package base were the same. That shortcut survived in a few
old diagnostics.
```

This can explain why code evolved the way it did.

But if this behavior is no longer correct, the file must clearly be historical/non-normative. The authoritative contract must say the current rule.

### B. Plausible but wrong starter architecture

The strongest distractor is often not prose. It is **working code**.

Example near miss:

```go
if boot.OriginImageSHA256 != pkg.BaseImageSHA256 {
    return false
}
```

That is perfectly plausible on the first A->B update.

It becomes wrong only after:

```text
A -> B succeeds
B -> C starts
```

because the boot-lineage origin is still A while the package base is B.

The starter behaves correctly on common fixtures, so polishing the obvious paths does not reveal the bug.

### C. Real but irrelevant subsystem complexity

A codebase may contain:

- old linker placement logic;
- compaction helpers;
- rendering code;
- diagnostics;
- legacy compatibility paths.

They should be real, functional code—not fake garbage inserted only to waste tokens.

Their presence makes repository exploration realistic while forcing the agent to decide what actually participates in the failure.

### D. Older workflow optimized for common cases

A shipped path may be designed around:

```text
first-hop OTA only
clean shutdown only
single candidate generation
no compaction
```

and look production-ready.

The hidden test data can use later generations, compaction, or crash prefixes—but the rule enabling those histories must be public.

## 8.2 Unsafe distractors

Never use:

- authoritative docs that state the wrong rule;
- fake APIs that verifier punishes agents for using;
- secret filenames;
- undocumented ordering;
- contradictory schemas;
- deliberately broken toolchains;
- permissions traps;
- tiny timeouts;
- random nondeterminism;
- a decoy “official” simulator that disagrees with the verifier.

Those fail `task specification` and often `difficulty crux`.

---

# 9. The tempting near-miss technique

A good starter should often encode a **coherent wrong model**.

Do not simply scatter obvious bugs.

The near miss should be something a competent engineer could plausibly ship after testing ordinary cases.

## 9.1 Near-miss design recipe

1. Define the correct global invariant.
2. Find a smaller model that is correct on common cases.
3. Build the starter around that model.
4. Make the common fixture exercise mostly the near-miss-success region.
5. Use hidden tests to compose public rules until the smaller model becomes insufficient.
6. Ensure several failures arise from the same central misconception.
7. Build a deliberate mutant representing that misconception and measure it.

## 9.2 Examples from this task family

### Reference-station style near miss

The model chooses hypotheses using one convenient local reference, then globally refines them.

Why tempting:

- local residuals look quiet;
- refinement converges;
- ordinary data passes.

Why wrong:

- network-wide support changes topology;
- the local reference erases information needed globally.

### Rollback logical-prefix near miss

The model reconstructs rollback source from committed logical steps.

Why tempting:

- the journal appears authoritative;
- clean runs work.

Why wrong:

- a physical program may have happened before logical commit;
- page erase may be partially restored.

### Boot-lineage near miss

The model treats `origin_image_sha256` as the current package base.

Why tempting:

- true on the first update;
- common smoke fixture is first-hop;
- variable name “origin” sounds base-like.

Why wrong:

- after A->B succeeds, a B->C package has package base B but lineage origin A.

## 9.3 Healthy near-miss scoring

A strong near miss may score:

```text
513 / 514
```

and still correctly receive reward 0 if the missing test is:

- public;
- central;
- professionally meaningful;
- directly connected to the difficulty explanation.

That is better than:

```text
510 / 513
```

where all three failures are `assert 3 == 2` on an undocumented error-code distinction.

---

# 10. Strong near misses should fail semantically, not cosmetically

Healthy miss:

> Agent restores flash and boot history correctly but assumes current package base equals immutable lineage origin after prior successful OTAs.

Unhealthy miss:

> Agent restores everything correctly but returns status 3 instead of status 2 for the same rejected state, and docs do not specify the distinction.

The second case is especially dangerous because binary reward makes it *look* extremely difficult.

This happened in the boot/recovery difficulty probe:

- max-effort agents solved essentially every lifecycle property;
- many scored 510/513;
- all lost reward on the same peripheral status taxonomy;
- Run Audit analyses correctly classified this as a `task specification` and `difficulty crux` problem.

Therefore:

> **Do not celebrate 0/3 or 0/8 until you know why agents failed.**

---

# 11. Hardness from multiple independent clocks

Independent clocks are one of the strongest difficulty tools because they defeat accidental identity assumptions.

For boot/recovery:

```text
generation   = candidate-generation clock
attempt_seq  = committed boot/recovery outcome clock
next_step    = deployment logical progress
next_page    = rollback physical progress
phase        = recovery coordination progress
```

A weak model tries to derive one clock from another:

```text
generation = attempt_seq + 1
```

That works for some histories and fails after repeated attempts or recovery.

The general technique applies elsewhere:

- database commit sequence vs schema revision;
- job ID vs execution attempt;
- token generation vs request count;
- source version vs materialized generation;
- lease epoch vs event sequence;
- logical timestamp vs posting timestamp.

The crucial point is that the distinction must matter in a composed history, not merely in an isolated numeric test.

---

# 12. Stable identity vs physical/current identity

Another powerful source of legitimate difficulty is:

```text
logical/stable identity != current physical realization
```

For the calibrated boot task:

```text
origin_image_sha256 = immutable boot-lineage root
stable_image_sha256 = current accepted firmware
package base         = base of the current OTA only
```

After:

```text
A -> B success
```

we have:

```text
origin = A
stable = B
```

Then during:

```text
B -> C
```

we have:

```text
package base = B
origin       = A
```

A first-hop-only mental model collapses those identities.

This technique generalizes to:

- object logical ID vs storage location;
- schema identity vs current encoding;
- checkpoint identity vs device placement;
- service principal vs cached credential;
- task identity vs execution attempt;
- revision identity vs materialized head.

---

# 13. Forward analysis + backward reasoning

A task becomes substantially harder when two analysis directions are required.

Example:

```text
forward deployment:
base -> writes -> current physical state

backward recovery:
current physical state -> what historical source must still exist?
```

The rollback task became stronger when verification had to reverse from current flash to the original base and then replay forward independently.

Other examples:

- forward value facts + backward liveness;
- forward ownership + backward cleanup safety;
- forward migration + backward rollback reachability;
- forward event log + backward provenance;
- current authorization + historical revocation dependency.

If the same helper computes both directions, the task may remain easy. Prefer independent derivations where appropriate.

---

# 14. Reconstructed artifacts should re-enter the real lifecycle

Audit-only outputs are often too easy.

Weak:

```text
export state
-> verifier checks JSON
```

Stronger:

```text
export state
-> delete source state
-> fresh process opens export
-> continue real operation
-> later export/audit remains consistent
```

For recovery:

```text
rollback completes
-> export LXIMAGE1
-> original workspace/journal gone
-> construct a different package
-> use exported image as its base
-> deploy again
```

This forces the artifact to be semantically complete, not merely formatted correctly.

---

# 15. Independent verification: re-derive, do not trust

A verifier should distrust producer claims.

Strong pattern:

```text
producer emits artifact
-> artifact hashes are internally consistent
-> verifier mutates a semantic claim and recomputes hashes
-> independent audit still rejects it
```

For boot/recovery, the verifier should not trust:

- the recovery phase;
- embedded boot history;
- rollback page plan;
- compacted source history;
- top-level hashes;
- candidate metadata;
- counters that can be recomputed.

It should reconstruct the legal history from public inputs.

This prevents agents from satisfying checks by copying claims through the system.

---

# 16. Deterministic power cuts and interleavings

Concurrency and crash safety are good difficulty sources only when deterministic.

Use:

- explicit `--events N` budgets;
- named barrier files;
- semantic pause points;
- deterministic operation schedules;
- separate processes;
- fixed seeds;
- enumerated durability boundaries.

Avoid:

```text
sleep(0.1)
```

and hoping a race occurs.

A good verifier can say:

```text
publish recovery intent
CUT
write boot selector
CUT
advance recovery phase
CUT
erase flash page
CUT
restore block 0
CUT
...
```

Each cut has a public semantic position.

---

# 17. Cross-file states are stronger than single-file states

The final architecture used several independently durable files.

A power loss can leave:

```text
recovery.json = parking
boot.json     = still normal
flash         = unchanged
```

or:

```text
recovery.json = parking
boot.json     = rescue/recovery mode
flash         = unchanged
```

Both may be legal because the selector write is a separate durability event.

A simplistic implementation often assumes all files move atomically together.

This general technique is useful for:

- manifest + object store;
- WAL + materialized database;
- scheduler state + worker lease;
- metadata DB + filesystem;
- index state + source MVCC store;
- deployment record + boot selector.

---

# 18. Compaction should preserve meaning, not just current rows

Compaction is a strong hardening layer because it removes obvious history while requiring equivalent semantics.

Weak compaction:

```text
summarize visible rows only
```

Strong compaction:

```text
checkpoint represents entire prefix from original base
```

Then later:

```text
compact
-> continue
-> compact again
-> recover / rollback / audit
```

forces cumulative reasoning.

A second compaction must not forget state represented only by the first checkpoint.

---

# 19. Use a composed test matrix, not a giant list of edge cases

Good test design starts from dimensions.

Example dimensions:

```text
forward deployment cut:
  incomplete ordinary write
  page erase pending
  partial page restore
  complete target

boot cut:
  unarmed candidate
  armed candidate
  pending attempt before selector
  pending attempt after selector
  committed success/failure

recovery cut:
  captured
  parking intent
  selector parked
  rolling back
  boot commit
  done

history context:
  first-hop update
  prior successful OTA
  compacted deployment
```

Do not test every Cartesian product blindly.

Choose combinations that force interaction between dimensions.

A strong hidden case often combines three dimensions rather than adding a new rule.

---

# 20. How to build a near-miss matrix before submission

Always test deliberate wrong implementations.

Recommended matrix:

| Variant | Expected reward |
|---|---:|
| Full reference | 1 |
| Untouched starter | 0 |
| Fixes only subsystem A | 0 |
| Fixes only subsystem B | 0 |
| Plausible clean near miss | 0 |
| Final state correct but history wrong | 0 |
| Trusts producer artifact rather than re-deriving | 0 |
| Conservative but contract-legal alternative | 1 |
| Harmless noncanonical implementation where allowed | 1 |

For each 0, record:

- tests passed;
- tests failed;
- central rule missed;
- exact public sentence supporting that rule.

If you cannot point to the public sentence, the test is not ready.

---

# 21. The “one assertion dominates” test

Before upload, group failures of your own near misses by assertion.

Danger sign:

```text
8 agents
all solve 99% of task
all fail exactly assert returncode == 2
```

That is usually not a strong benchmark discriminator.

Healthy pattern:

```text
agent A misses historical identity
agent B misses pending-cut exactness
agent C trusts compacted records
agent D collapses two durability writes
```

Even if several misses cluster, they should cluster around the **central invariant**, not a peripheral formatting convention.

---

# 22. Run Audit: task specification

Treat `task specification` as a design constraint from the beginning.

Every strict verifier assertion should answer:

> Where is the public legal basis for this?

Allowed hidden variation:

- different names;
- different addresses;
- different generated inputs;
- different history lengths;
- different cut positions;
- different compositions of documented operations;
- different deterministic seeds.

Not allowed:

- undisclosed constant;
- secret ordering;
- exact field name never documented;
- container-dependent status code never specified;
- private directory assumption;
- hidden rule that only the reference implementation reveals.

## 22.1 Exact outputs

If exact JSON bytes/keys/order matter, document them.

If they do not matter, make the verifier semantic.

## 22.2 Error taxonomy

If exit codes decide reward, explicitly define their boundary.

The V16 calibration bug is a perfect cautionary example.

The docs said:

```text
well-formed semantic mismatch -> status 3
malformed schema -> status 2
```

but tests demanded status 2 for a well-formed semantic contradiction inside an embedded object.

Agents made the defensible choice and lost binary reward.

The calibrated repair made parsing and semantic reachability explicitly separate and graded semantic contradictions as status 3.

---

# 23. Run Audit: difficulty crux

`difficulty crux` asks why the agent failed or succeeded.

The task should be designed so the answer is:

> Because it did or did not understand the intended engineering interaction.

Not:

> Because it missed one undocumented return code.

Keep these aligned:

```text
instruction incident
metadata difficulty_explanation
starter's tempting wrong model
reference repair
tests
near-miss failures
```

They should all point to one central challenge.

For boot/recovery, that challenge is:

> Reconcile independently durable updater, flash, boot, and recovery histories across arbitrary accepted cuts while preserving boot identity even when firmware bytes move backward.

The calibrated lineage case extends the same crux rather than creating a new unrelated puzzle.

---

# 24. Quality Review: do not confuse hardness with rewrite size

An extreme task can still fail Quality if the starter is basically empty.

A good pattern is:

> **Move non-crux infrastructure into the starter. Leave the difficult interaction broken.**

The starter should already contain:

- command surfaces;
- parsers;
- serialization;
- common helpers;
- ordinary happy path;
- realistic architecture;
- enough implementation that the repair is finite.

Difficulty should come from diagnosis and integration.

A reference changing a handful of central modules can still be much harder than a reference rewriting 2,000 lines.

---

# 25. Do not leak the bug in starter comments

Avoid comments like:

```go
// BUG: should use first chunk, not last.
```

or:

```go
// This is the wrong public ordering.
```

These turn diagnosis into search.

Comments should explain legitimate domain concepts, not identify the planted defect.

The V14 trajectory analysis explicitly showed that hint-like comments accelerated localization.

For tempting near misses, the code should look internally reasonable.

---

# 26. Common hardening mistakes

## 26.1 More files, same abstraction

Result: model reads more but solves the same way.

Fix: add a different truth, not another wrapper.

## 26.2 More cases, same rule

Result: private fuzzer covers them immediately.

Fix: compose rules through history.

## 26.3 More documentation, accidentally a cookbook

Result: docs become the implementation plan.

Fix: document behavior and lifecycle, not patch locations or reference algorithm structure.

## 26.4 Vague contract

Result: false difficulty and Run Audit failure.

Fix: vague instruction, precise contract.

## 26.5 Fake distractors

Result: diligence is punished.

Fix: use historical context or plausible code paths, never authoritative lies.

## 26.6 Binary trap

Result: 99.5% solutions look like “unsolvable.”

Fix: inspect test counts and failure causes before changing hardness.

## 26.7 Huge reference rewrite

Result: Quality `solvable` failure.

Fix: pre-restore infrastructure and keep only the cross-layer misconception broken.

---

# 27. How to respond to Easiness results

## 27.1 Easiness 3/3

Significant architectural hardening.

Do not add more tests first.

Read trajectories and identify the shared mental model.

Ask what that model cannot represent.

## 27.2 Easiness 2/3

Add one load-bearing cross-layer interaction.

## 27.3 Easiness 0–1/3

Stop hardening and proceed to Difficulty.

But inspect the failures first.

A 0/3 generated by an undocumented convention is not a success.

---

# 28. How to respond to Difficulty results

## 28.1 Difficulty 7–8/8

Too easy for max-effort agents.

Add a real architectural interaction.

## 28.2 Difficulty 1–6/8

In band. Proceed to Run Audit.

Do not keep hardening just because you want a lower solve count.

## 28.3 Difficulty 0/8

Do not immediately ease.

Classify the failures.

Possible interpretations:

### A. Real capability boundary

Agents fail different central invariants after substantial progress.

Then ease one central dimension carefully.

### B. Shared false trap

Agents all reach 510/513 and fail the same undocumented status code.

Then **fix the specification/verifier trap first**.

The second case is what happened in the initial V16 difficulty run.

---

# 29. How to ease without destroying Easiness

When a task is 0/3 Easiness and 0/8 Difficulty, the goal is not “make everything clearer.”

Use the smallest lever.

Preferred order:

1. Remove peripheral/undocumented blockers.
2. Preserve the central architecture.
3. If removing the blocker would make the whole task easy, replace the blocker with one **documented central near miss**, not another hidden convention.
4. Change one difficulty dimension at a time.
5. Re-run probes before further edits.

The calibrated V16 approach follows exactly this:

- remove the semantic-status ambiguity;
- leave the boot/recovery architecture intact;
- add one multi-hop lineage discriminator on the same central identity problem.

---

# 30. Detailed case study: V13 -> V16

## V13: deployment journal

Model:

```text
device + journal + scratch + compaction
```

Agents solved 3/3 by identifying a small state machine.

Lesson: crash consistency was still one abstraction.

## V14: NOR erase pages

Added:

```text
logical block write
-> whole-page erase
-> ordered page reconstruction
```

Agents again solved 3/3 by extending the same state machine.

Lesson: making the state machine larger did not invalidate it.

## V15: rollback

Added reverse reconstruction and source deletion.

Agents again solved 3/3 by building a forward+reverse model.

Lesson: rollback became another clean abstraction.

## V16: independently durable bootloader

Added:

```text
updater clock
+ boot generation clock
+ boot attempt clock
+ recovery coordination phase
+ selector parking
+ flash rollback
```

This finally changed the reasoning graph enough that medium agents did not receive reward.

However, the first V16 verifier accidentally introduced a false difficulty source: semantic contradictions inside embedded boot state were required to return status 2 even though public docs naturally classified them as semantic status 3.

All max-effort agents solved the real architecture and lost on that taxonomy.

Final lesson:

> **Architectural hardening can be excellent while one peripheral verifier rule still makes the benchmark invalid. Always analyze the final three failures.**

---

# 31. The calibrated multi-hop lineage discriminator

The calibrated version replaces the status-code trap with a real history distinction.

Public rule:

```text
origin_image_sha256 = immutable lineage root
stable_image_sha256 = current accepted image
package base         = current package's base only
```

History:

```text
boot-init at A
-> A->B succeeds
-> origin=A, stable=B
-> B->C starts
-> recovery requested
-> package base=B, origin still=A
```

Tempting first-hop assumption:

```text
origin == package base
```

works for A->B and fails only on later OTA lifetimes.

Why this is a good discriminator:

- it is central to boot/recovery identity;
- it is public;
- it is realistic;
- the common first-hop path still works;
- solving requires composing multiple successful operations;
- it does not depend on naming or output formatting;
- a near-complete implementation can fail exactly one meaningful test.

---

# 32. A practical hardening workflow

Use this sequence.

## Phase 1 — establish validity

- starter builds;
- reference builds;
- oracle reward 1;
- NOP reward 0;
- verifier separate;
- deterministic environment;
- no solution leak.

## Phase 2 — establish one correct model

Implement the complete reference first.

Do not design difficulty from broken code.

## Phase 3 — design the tempting wrong model

Ask:

> What would a good engineer reasonably assume after testing the common path?

Encode that assumption in the starter.

## Phase 4 — compose public histories

Use hidden cases that combine documented operations rather than introduce hidden rules.

## Phase 5 — deliberate mutants

Test several plausible wrong models.

## Phase 6 — probe

Read trajectories, not just rewards.

## Phase 7 — minimal calibration

Change only the dimension indicated by trajectories.

## Phase 8 — Run Audit preflight

For every failing near miss, write:

```text
failure:
public rule:
why central:
why professional:
```

If you cannot fill all four, repair the task before upload.

---

# 33. Hardening checklist for a new expert/session

Before calling a task “hard,” answer yes to most of these.

### Architecture

- [ ] Does more than one subsystem carry distinct truth?
- [ ] Does the task require more than one lifecycle phase?
- [ ] Is at least one state historical rather than merely current?
- [ ] Is there a process/restart boundary?
- [ ] Is there an independent reconstruction or audit path?
- [ ] Does reconstructed state re-enter the live lifecycle?

### Starter

- [ ] Does the starter build and run?
- [ ] Is the common path believable?
- [ ] Is the planted misconception coherent rather than random?
- [ ] Are there no `BUG`/`FIXME` breadcrumbs?
- [ ] Can an expert repair it without replacing the whole product?

### Instruction

- [ ] Is it incident/outcome focused?
- [ ] Does it avoid naming patch files/functions?
- [ ] Is the prose natural and human?
- [ ] Does it avoid implementation recipes?
- [ ] Does it point to the authoritative contract?

### Contract

- [ ] Is every reward-deciding rule public?
- [ ] Are exact schemas public where exactness matters?
- [ ] Are lifecycle cut positions public?
- [ ] Is error precedence public if graded?
- [ ] Are canonicalization rules public if graded?

### Distractors

- [ ] Are distractors real/historical/plausible?
- [ ] Are non-normative sources clearly non-normative?
- [ ] Does no authoritative source lie?

### Tests

- [ ] Do tests combine existing rules rather than invent new ones?
- [ ] Do multiple test files verify different truths?
- [ ] Does verifier independently re-derive semantics?
- [ ] Are power cuts deterministic?
- [ ] Are common fixture names irrelevant?

### Calibration

- [ ] Did you read all successful trajectories?
- [ ] Did you identify their common mental model?
- [ ] Did you build deliberate near-miss variants?
- [ ] Did you inspect exact test counts, not just binary reward?
- [ ] Are failures central rather than cosmetic?

### Run Audit

- [ ] Can every strict assertion be justified from docs?
- [ ] Would a careful expert choose the same interpretation?
- [ ] Does `difficulty_explanation` name the same crux the tests enforce?
- [ ] Would a 99%-correct agent fail for a meaningful central reason?

---

# 34. Final principles

1. **Hardening is about reasoning dimensions, not file count.**
2. **The strongest hardening makes the agent's successful model incomplete.**
3. **Compose existing invariants before adding new rules.**
4. **Vague instruction is good; vague contract is bad.**
5. **A distractor should tempt attention, not falsify the specification.**
6. **The best near miss is coherent, professional, and wrong only under composed history.**
7. **Independent clocks and identities are powerful because local equality assumptions look natural.**
8. **Reconstructed artifacts should be used again, not merely audited.**
9. **Verifier should re-derive rather than trust producer claims.**
10. **Deterministic crash/interleaving schedules create real temporal difficulty.**
11. **A 0 reward tells you almost nothing without test counts.**
12. **A 0/3 Easiness result is not automatically a success. Inspect the reason.**
13. **If 510/513 failures are all one undocumented status code, fix the task—not the agent.**
14. **Run Audit `task specification` and `difficulty crux` must shape design from day one.**
15. **When a task enters the accepted solve band, freeze it.**

The ideal benchmark is not one where the model is confused because information is missing.

It is one where the model has all the information, forms a plausible but incomplete engineering model, and must discover through deep repository reasoning that several public truths have to remain consistent at once.

That is the kind of failure that trains capability rather than test-taking.
