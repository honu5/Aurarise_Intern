# Frontier Bench / Project Kepler — Context 18
## Trajectory-Guided Hardening, Fair Near-Misses, and Full-Pipeline Task Engineering

**Status:** Primary reference for future task creation, hardening, minimal easing, and pipeline recovery  
**Updated:** 2026-09-08  
**Case study:** `feature-resolver`  
**Final observed result:** Similarity PASS, Reference PASS, Quality PASS, Anti-cheat PASS, Easiness **1/3**, Difficulty **6/8**, advanced to review

---

# 0. Why this document exists

This file records how the `feature-resolver` task moved from a task that strong
agents solved routinely to a task that passed every automated pipeline gate.
Its purpose is not to preserve one package-resolver design. Its purpose is to
preserve the engineering method that produced the result.

The central lesson was:

> **Harden what successful agents understand, preserve what unsuccessful agents
> already miss, and change the underlying reasoning model rather than merely
> adding more examples of the same bug.**

The decisive improvement did not come from adding random edge cases, making
the instruction confusing, or increasing test count for its own sake. It came
from studying successful trajectories and finding the abstraction that made
the task easy:

```text
resolve a final dependency graph
→ derive a static implication graph
→ condense strongly connected components
→ emit a canonical rollout
→ make the audit reconstruct the same result
```

Once that pattern was visible, the task was hardened by introducing a public,
realistic requirement that the static model could not represent:

```text
warmup and drain obligations
→ history across durable cut boundaries
→ observable idle cuts
→ positive-delay cycles
→ rollout feasibility feeding back into dependency selection
→ fresh-process reconstruction of timing history
```

That change targeted the successful reasoning path directly. It kept the
parts that were already causing failures, added a new orthogonal dimension,
and preserved specification fairness.

---

# 1. Precedence for future sessions

When this file is used in a new chat or by another expert, trust sources in
this order:

1. Current official Project Kepler / Frontier Bench rules.
2. The current task bundle and its actual pipeline feedback.
3. This `context_18.md` playbook.
4. `context_hardening_and_easing_2.md` for documentation calibration and
   minimal easing.
5. `Context_General.md` for broad benchmark engineering principles.
6. `context_heads_recommendation.md` for common review blockers.
7. Earlier context files for historical examples and techniques.
8. Previously approved ZIPs only as process evidence, never as templates to
   reskin.

If a prior context recommends hiding a reward-deciding rule, contradicting an
authoritative document, or relying on accidental timeouts, ignore that advice.
Current project rules and fair specification always win.

---

# 2. The final pipeline result and what it means

The hardened `feature-resolver` bundle achieved:

- Similarity: PASS
- Reference solution: `1, 1, 1`
- No-change baseline: `0, 0, 0`
- Quality review: every blocking criterion PASS
- Anti-cheat: PASS, adversarial reward `0`
- Easiness: **1 of 3 solved**
- Difficulty: **6 of 8 solved**
- Run-audit analysis: specification and intended difficulty accepted
- Status: advanced to review

These numbers are important because they show calibration, not impossibility.

- The task was not trivial: low-effort agents solved only one of three.
- The task was not broken or impossible: frontier agents solved six of eight.
- The oracle was stable: it passed every reference run.
- The starter was meaningfully wrong: doing nothing always scored zero.
- The hard failures were substantially connected to the intended difficulty.
- The verifier resisted an agent explicitly instructed to cheat.

The target was not “zero models must ever solve this.” A benchmark that no
competent agent can solve may be underspecified, internally inconsistent, or
unreasonably large. The desired outcome is a narrow but real frontier:

> **Rare low-effort success, nonzero high-effort success, and failures caused
> by the public engineering crux.**

---

# 3. The progress pattern: why the last hardening worked

The observed calibration ladder was:

```text
earlier versions: frequently 3/3 easiness and 8/8 difficulty
intermediate hardening: approximately 2/3 and 7/8
final temporal hardening: 1/3 and 6/8
```

The value of this progression is that each step reduced success without
destroying solvability or destabilizing the other pipeline gates.

Earlier versions had increasingly sophisticated resolver behavior:

- semantic-version ranges;
- recursive feature closure;
- optional dependencies;
- peer constraints;
- include merging;
- yanked packages;
- provider substitution;
- a baseline lock;
- global churn minimization;
- closure-preserving activation cuts;
- SHA-256 cut chains;
- a separate audit command.

Yet frontier agents still solved all eight difficulty trials. They repeatedly:

1. read every policy memo;
2. rewrote most modules in large batches;
3. built scratch workspace generators;
4. wrote scenario suites from the memos;
5. recognized the rollout as a graph problem;
6. replaced subset enumeration with SCC condensation;
7. fuzzed the optimized algorithm against brute force;
8. profiled tie-heavy searches;
9. completed the task in roughly 20–35 minutes.

The task had many rules, but those rules collapsed into one familiar static
graph model. More tests for the same model would not create a new reasoning
burden.

The successful hardening added a temporal state dimension:

- target edges could require `warmup:N`;
- baseline edges could require `drain:N`;
- clocks advanced across durable rollout cuts;
- a required waiting boundary produced an empty cut;
- empty cuts had equal before/after hashes but remained semantically necessary;
- a positive delay inside an atomic component made that destination
  unreachable;
- the resolver had to backtrack to another package version or provider;
- rollout length became part of destination ranking;
- the auditor had to recover the same history from artifacts after manifests
  disappeared.

This changed the crux from:

```text
static reachability and closure
```

to:

```text
global resolution + weighted temporal feasibility + canonical history
```

That was the decisive architectural move.

---

# 4. The governing principle: harden success, preserve failure

This is the most reusable lesson from the task.

## 4.1 Do not harden blindly

After a probe, divide behavior into three groups:

### A. Successfully solved central behavior

These are the parts agents consistently understand and implement correctly.
They are the primary hardening target.

For `feature-resolver`, agents consistently solved:

- endpoint closure;
- static activation implications;
- SCC atomic groups;
- provider backtracking;
- churn vectors;
- hash-chain reconstruction;
- ordinary audit mutation checks.

The temporal lifecycle extension was deliberately attached to these areas.

### B. Existing substantive misses

These already contribute useful difficulty. Preserve them unless they are
unfair or unrelated.

Observed examples included:

- exponential subset enumeration;
- exponential complete-graph enumeration;
- no-baseline provider-order mistakes;
- one-level instead of fixpoint feature expansion;
- mishandled yank-map merging;
- provider override semantics.

Do not “clean up” every starter defect when hardening. Removing all existing
misses can make a new architecture harder in theory but easier in practice.

### C. Incidental or unhealthy failures

These must be repaired or de-emphasized:

- one-line unrelated regressions;
- unspecified tie-breaks;
- stale metadata;
- broken test infrastructure;
- accidental environment failures;
- low timeouts that kill correct polynomial work;
- failures clustered on a peripheral assertion;
- contradictory documentation.

Difficulty should come from the intended reasoning crux, not random damage.

## 4.2 Change the model, not merely the volume

When all strong agents solve the current system, adding ten more tests to the
same abstraction usually does little. Ask:

- What mental model did successful agents use?
- Which assumptions made that model complete?
- What realistic production requirement invalidates one of those assumptions?
- Can the new requirement be reconstructed and verified independently?
- Does it interact with existing resolution instead of living in an isolated
  helper?

The best hardening often adds a new dimension:

- static state → history;
- one process → independent process;
- one snapshot → cross-snapshot relation;
- existence → canonical choice;
- local validity → global optimization;
- endpoint safety → safety at every durable boundary;
- zero-delay graph → weighted temporal constraints;
- correct output → independently reconstructable evidence.

---

# 5. The five pillars of hardening

The project repeatedly used five practical pillars:

1. implementation-vague but semantically complete documentation;
2. strong distractors;
3. coherent near-miss implementations;
4. extremely challenging composed tests;
5. hidden tests derived only from public laws.

These pillars are powerful only when used fairly.

---

# 6. Pillar one — vague Markdown without hidden rules

“Vague” must be defined carefully.

## 6.1 Good vagueness

Good task documentation is vague about:

- the file to edit;
- the function containing the bug;
- the data structure to use;
- the algorithm name;
- the order in which fixes should be made;
- which symptom maps to which local defect;
- the exact patch;
- the hidden test scenarios.

It is precise about:

- input and output formats;
- observable behavior;
- error surfaces;
- ordering and tie rules;
- lifecycle boundaries;
- all reward-deciding semantics;
- whether a field is optional or required;
- whether a boundary is inclusive or exclusive;
- canonicalization and hashing rules;
- what the independent audit is allowed to read.

The `feature-resolver` instruction did not say:

```text
Implement weighted precedence constraints.
Condense zero-delay SCCs.
Reject SCCs containing a positive edge.
Emit empty cuts while a clock matures.
```

Instead, it reported operational symptoms:

```text
one side took traffic before its cache was useful
the old side vanished with sessions still attached
a retry kept package order but not restart history
```

The policy files supplied the semantic contract. The agent still had to
discover the architecture.

## 6.2 Bad vagueness

Do not:

- omit a tie-break used by the verifier;
- hide the meaning of a graded field;
- enforce an undocumented limit;
- silently choose one interpretation of an ambiguous boundary;
- require an internal function name never mentioned publicly;
- let one document say the opposite of the oracle;
- use hidden tests to invent behavior.

That is not hardening. It is an invalid specification.

## 6.3 Documentation layering

A strong bundle can distribute information across focused files:

- `instruction.md`: incident, outcome, constraints, commands;
- `README.md`: system entry points and document map;
- domain policies: semantic laws;
- artifact policy: schemas and canonical ordering;
- lifecycle policy: temporal meaning;
- selection policy: search and tie behavior;
- historical notes: plausible old operating model.

This forces multi-file synthesis while keeping every rule public.

## 6.4 Avoid cookbook prose

Prefer:

> A positive lifecycle obligation can make a closed destination unreachable.

Avoid:

> In `rollout.js`, run Tarjan, reject positive edges within each SCC, then use
> a topological scheduler with `movedAt`.

The first specifies behavior. The second gives away the implementation.

---

# 7. Pillar two — strong distractors

A useful distractor is not random misinformation. It is a coherent, realistic
but incomplete model that explains why the starter exists.

## 7.1 The `feature-resolver` distractor

The old mill note described a plausible release process:

- try recorded versions first;
- stop at the first closed destination;
- bind the first compatible provider;
- activate dependency-first;
- treat only recursive components as atomic;
- handle warmup and draining in an external runner;
- strip equal-hash no-op cuts from the plan.

This is attractive because:

- it keeps diffs small in simple workspaces;
- it is deterministic;
- it passes the sample;
- it produces valid final graphs;
- it emits joined hashes;
- it resembles common release tooling;
- it isolates “operations timing” from dependency resolution.

But it fails the real contract because restart history is part of the
auditable artifact.

## 7.2 Fairness boundary for distractors

The authoritative policy must remain correct. Historical notes may document a
retired practice, but the task must establish document precedence through
context and wording.

Good distractor:

- realistic;
- internally coherent;
- implemented in starter code;
- explains observed symptoms;
- contradicted by stronger authoritative invariants;
- fails only when policies interact.

Bad distractor:

- falsely presented as authoritative;
- impossible to distinguish from the real contract;
- contains fabricated API behavior;
- punishes an agent for following the only clear document;
- introduces noise unrelated to the task.

## 7.3 Distractors should target likely agent habits

Strong agents often:

- trust comments near code;
- preserve existing architecture;
- repair local predicates;
- use the sample as confirmation;
- implement the first familiar graph algorithm;
- assume hashes prove semantics;
- assume no-op events can be removed;
- separate package resolution from deployment scheduling.

Design distractors around those habits, while leaving enough public evidence
for a careful agent to reject them.

---

# 8. Pillar three — coherent near-miss methods

The starter should not be merely incomplete. It should look like a serious
implementation with the wrong underlying model.

## 8.1 What the final near-miss did

The hardened starter:

- accepted `warmup` and `drain`;
- validated their basic types;
- preserved them in lock edges;
- included them in canonical hashes;
- let the audit parse them;
- produced a deterministic rollout;
- maintained the established CLI and artifact shapes.

But it still:

- treated all lifecycle edges as zero-delay;
- used the static SCC/closure model;
- omitted required idle boundaries;
- failed to reject positive-delay cycles;
- ranked destinations before proving lifecycle feasibility;
- let the audit confirm the same incomplete model.

This is much stronger than leaving `warmup` unparsed. If a new field simply
crashes the starter, the repair is obvious. If the field flows through every
layer but is interpreted incorrectly, the agent must understand the semantic
interaction.

## 8.2 Near-miss layers

Useful near-miss patterns include:

### Correct parsing, wrong semantics

The field is accepted and serialized but has no effect on decisions.

### Correct endpoint, wrong intermediate states

The final lock is valid, but the path violates invariants.

### Correct hash chain, wrong meaning

Every hash joins, but required events are absent.

### Correct local optimization, wrong global objective

Baseline versions are preferred one package at a time instead of comparing
complete graphs.

### Correct first provider, no provider backtracking

The chosen adapter satisfies early requests but fails after late feature or
peer propagation.

### Correct small algorithm, wrong complexity

Subset enumeration matches policy on small cases but fails the 30-package
chain.

### Correct producer and auditor, shared bug

Both tools agree because they reuse the same wrong assumption.

### Correct current release, wrong next release

The emitted lock omits metadata needed when it becomes the next baseline.

## 8.3 Near-miss quality test

Before shipping, ask:

- Does the starter pass the sample?
- Does it pass a meaningful fraction of ordinary tests?
- Does it embody one or two plausible architectural mistakes?
- Does fixing one local line fail to solve the task?
- Can a careless rewrite regress already-correct behavior?
- Does the reference differ in central modules, not only constants?
- Does the starter remain professionally believable?

The final starter passed 31 of 67 tests and failed 36. That was a useful gap:
not empty scaffolding, not almost the reference.

---

# 9. Pillar four — extremely complex and challenging tests

Test difficulty should come from composition, not obscurity.

## 9.1 Composition beats isolated edge cases

Weak test:

```text
warmup:2 inserts a wait
```

Stronger test:

```text
baseline parent uses old virtual provider with drain:2
target parent uses new provider with warmup:2
old provider is now yanked
resolver must select new provider
rollout must add new provider
wait
move parent
wait
remove old provider
audit must reconstruct after manifests disappear
```

The final provider-swap case required five cuts:

```text
[new provider]
[]
[parent]
[]
[old provider removal]
```

It exercised:

- provider substitution;
- baseline history;
- yanks;
- target warmup;
- baseline drain;
- additions;
- removals;
- idle boundaries;
- canonical ordering;
- hashes;
- independent audit.

## 9.2 Test several views of the same truth

For one behavior, verify:

- resolver selection;
- emitted lock;
- emitted plan;
- intermediate rollout states;
- digest chain;
- fresh-process audit;
- reuse of the lock in a later release;
- rejection of a tampered but hash-consistent artifact.

This prevents a local output patch from passing.

## 9.3 Mutation tests

Mutation tests are especially valuable for artifact tasks.

Examples:

- split an atomic group;
- merge independent groups;
- reorder canonical groups;
- remove an empty cut;
- recompute every hash after making an unsafe change;
- alter a `from` or `to` field;
- use a valid topological order that violates canonical waves;
- remove a package from a closed lock;
- preserve hash joins while violating lifecycle timing.

The removed-idle-cut test was important because the remaining hashes still
joined. It proved that audit correctness was semantic, not merely
cryptographic.

## 9.4 Performance tests must target algorithm class

The 30-package weighted chain distinguished:

```text
polynomial SCC / condensation / scheduling
```

from:

```text
enumerate all subsets of changed names
```

This was not an arbitrary timeout. One easiness trial passed 66 of 67 tests
but timed out on exactly this case. The analysis confirmed that the agent had
implemented a `2^n` scheduler and even acknowledged the state space.

Good performance tests:

- are small enough for the intended algorithm;
- are catastrophic for the tempting wrong algorithm;
- target the declared crux;
- have generous constant-factor headroom;
- do not depend on machine-speed noise;
- are described in task metadata.

## 9.5 Determinism

Use:

- fixed fixtures;
- fixed seeds;
- code-unit lexical ordering;
- compact canonical JSON;
- explicit field order;
- exact digest projection;
- bounded process timeouts with headroom;
- repeated oracle runs.

Avoid locale-sensitive sorting and host-dependent ordering.

---

# 10. Pillar five — hidden tests without hidden conventions

Hidden tests are essential because agents can otherwise patch only the sample
or mimic visible fixtures. But hidden tests must derive from public rules.

## 10.1 What hidden tests should hide

Hide:

- concrete package names;
- graph topology;
- number of packages;
- feature combinations;
- provider arrangements;
- include depth;
- exact mutation;
- which legal rules are composed;
- stress-case dimensions;
- which release is reused as a later baseline.

## 10.2 What hidden tests must not hide

Do not hide:

- a field’s meaning;
- a tie-break;
- indexing convention;
- units;
- inclusive/exclusive boundaries;
- error-code contract;
- output schema;
- canonical sorting;
- whether no-op events are observable;
- whether the audit may read manifests;
- a threshold that decides correctness.

## 10.3 Traceability rule

For every verifier assertion:

1. identify the public sentence or example that specifies it;
2. identify the intended difficulty mechanism it exercises;
3. determine whether failure would be central or incidental;
4. remove or document the assertion if no public basis exists.

The correct mental model is:

> **Hidden fixtures, public laws.**

## 10.4 Hidden-test diversity

Include several families:

- ordinary regression cases;
- composed semantic cases;
- cross-snapshot cases;
- fresh-process reconstruction;
- mutation rejection;
- performance separation;
- malformed input;
- no-change behavior;
- multi-release reuse;
- provider/feature/peer interactions.

Do not let one hidden assertion dominate all failures.

---

# 11. Additional hardening mechanisms beyond the five pillars

The five pillars are the operating core, but the strongest task used several
additional mechanisms.

## 11.1 Cross-snapshot reasoning

The resolver had to read obligations from two different records:

- target `warmup` constrained the new dependency before the new parent;
- baseline `drain` constrained the old dependency after the old parent.

Neither snapshot alone contained the transition.

## 11.2 History as a first-class artifact

An empty cut changed no package and therefore had equal hashes, but it still
represented an elapsed durable boundary. The history itself was graded.

## 11.3 Feasibility feeds back into optimization

A complete dependency graph could satisfy every range and peer constraint yet
still be impossible to activate. Therefore:

```text
resolve graph
→ evaluate rollout feasibility
→ discard infeasible destination
→ continue version/provider search
```

This coupled modules that agents often treat separately.

## 11.4 Multiple objective coordinates

Destinations were ranked by:

1. package identity churn;
2. feature-view churn;
3. edge-view churn;
4. largest activation group;
5. total cut count, including idle cuts;
6. root version preference;
7. non-root absence/version preference.

This prevented “first valid graph” and per-package greedy solutions.

## 11.5 Independent reconstruction

The audit ran as a separate process and received only:

- baseline lock;
- target lock;
- plan.

It could not use:

- workspace manifests;
- in-memory resolver state;
- provider registry;
- feature propagation objects.

This forced enough evidence into public artifacts.

## 11.6 Multi-release continuity

The target lock can become the next baseline. Lifecycle metadata therefore
must survive canonical serialization. A solution that works only for the
current run is incomplete.

## 11.7 Canonicalization

Canonical ordering applied to:

- package records;
- features;
- edges;
- `via`;
- lifecycle fields;
- build waves;
- activation groups;
- JSON encoding;
- SHA-256 projection.

Canonical artifacts make exact verification fair and eliminate accidental
degrees of freedom.

---

# 12. What successful agents did

The successful easiness trial and six successful difficulty trials used a
consistent strategy:

1. batch-read every Markdown file;
2. batch-read the complete source tree;
3. identify policy/source mismatches;
4. rewrite large subsystems rather than patching one function;
5. create a workspace generator under `/tmp`;
6. encode examples from policy prose;
7. build mutation tests for audit;
8. construct tie-heavy performance cases;
9. derive a brute-force oracle for small graphs;
10. optimize the production algorithm;
11. differential-fuzz optimized output against brute force;
12. run syntax and determinism checks;
13. preserve CLI and artifact interfaces.

The strongest successful trial:

- implemented a polynomial block-based planner;
- fuzzed it against subset enumeration on thousands of transitions;
- observed a 133-second stress case;
- replaced it with an under-eight-second implementation;
- passed all 67 tests.

This reveals an important frontier fact:

> **Modern agents can independently invent fixtures, brute-force oracles,
> differential fuzzing, profiling, and graph optimizations. A hard task must
> survive that workflow.**

Merely withholding visible tests is not enough.

---

# 13. What unsuccessful agents taught us

The failed trajectories were equally valuable.

## 13.1 Exponential but semantically correct

One easiness agent passed 66 of 67 tests. Its only miss was the weighted
30-package chain because it:

- enumerated all submasks;
- memoized reachability over `2^n` states;
- capped changed records at 30;
- did not test a large chain.

This was a healthy crux-aligned failure. It solved semantics but missed the
required algorithmic class.

## 13.2 Exponential resolution plus provider mistakes

Another agent passed 63 of 67 but:

- ran out of memory on the 30-package weighted chain;
- ran out of memory on the 24-package atomic upgrade;
- mishandled one provider binding several virtual names;
- mishandled override of a yanked provider.

This was substantive failure, not a one-assertion near miss.

## 13.3 No-baseline comparator mistake

One difficulty agent passed every temporal case but globally ranked fresh
resolutions instead of returning the first DFS survivor. It failed two
provider-order cases.

This teaches two things:

- preserve older interaction tests when adding a new crux;
- monitor whether failures remain connected to the intended difficulty.

The run-audit reviewer correctly called these failures peripheral and
near-miss-like.

## 13.4 Forgotten recursive feature closure

Another agent solved all lifecycle behavior but left the starter’s one-pass
feature closure unchanged. It failed two depth-two feature cases.

Again, this was a useful regression guard but not the new difficulty crux.

## 13.5 Failure analysis rule

After every probe, group failures by root cause:

```text
central architectural miss
algorithmic complexity miss
old regression
ambiguous interpretation
incidental one-line defect
environment/tooling failure
```

Do not treat all reward-zero trajectories as equally informative.

---

# 14. Run Audit: the two non-negotiable criteria

Two criteria must remain green.

## 14.1 Task specification

The task specification passes when:

- every graded behavior is publicly identifiable;
- commands and artifact shapes are documented;
- error codes are documented;
- lifecycle boundaries are defined;
- ordering and tie rules are defined;
- malformed-input behavior is defined;
- no authoritative source contradicts the oracle;
- the tests do not depend on grader-only conventions.

A task can be implementation-vague and still specification-complete.

## 14.2 Difficulty crux

The difficulty crux passes when decisive failures come from the stated central
challenge.

For this task, healthy crux failures included:

- subset-enumerating the rollout;
- OOM on a large atomic component;
- failing positive-delay infeasibility;
- omitting idle boundaries;
- ranking a destination before rollout feasibility;
- audit accepting a removed wait.

Less healthy failures included:

- a no-baseline provider tie;
- forgetting recursive feature closure;
- a `Map` versus object merge bug.

Regression tests for secondary behavior are still needed, but the task should
not rely on those peripheral failures to meet its difficulty target.

---

# 15. Hardening versus easing

Hardening and easing should be trajectory-driven and minimal.

## 15.1 When to harden

Harden when:

- easiness exceeds the allowed solves;
- difficulty is solved by all or nearly all frontier agents;
- agents converge on one simple abstraction;
- agents finish far before timeout;
- self-authored harnesses easily cover the whole policy;
- failures are only random regressions rather than the intended crux.

## 15.2 How to harden

Preferred order:

1. identify the successful mental model;
2. add one realistic orthogonal reasoning dimension;
3. connect it to existing state and artifacts;
4. require independent reconstruction;
5. add composed tests;
6. add a performance separator;
7. strengthen the near-miss around the old model;
8. keep instruction symptom-oriented;
9. update metadata honestly;
10. rerun oracle, no-op, quality, and probes.

## 15.3 When to ease

Ease when:

- easiness is 0/3 and difficulty is 0/8;
- frontier agents consistently solve the central architecture but miss one
  ambiguous relationship;
- run audit flags specification ambiguity;
- all failures cluster on one subtle convention;
- the oracle depends on an inference no public evidence distinguishes.

## 15.4 How to ease minimally

Preferred easing order:

1. add one discriminating sentence;
2. clarify one lifecycle boundary;
3. add one small worked example;
4. state document precedence;
5. clarify a tie-break;
6. increase timeout only if correct algorithms lack headroom;
7. remove a peripheral assertion only if it is not part of the real contract.

Avoid immediately:

- deleting the crux;
- exposing exact implementation steps;
- publishing hidden fixtures;
- replacing the near-miss with obvious stubs;
- cutting the test suite broadly;
- weakening independent audit.

## 15.5 Freeze healthy mechanisms

Once a task reaches the target band and all gates pass, stop casual redesign.
The `feature-resolver` result of 1/3 and 6/8 was valid. Pursuing 0/3 after that
could easily have pushed the task out of the solvable range or introduced a
new quality blocker.

---

# 16. Full-pipeline engineering discipline

Difficulty alone is insufficient. A submission must pass every gate.

## 16.1 Similarity

- use a distinct domain and failure mechanism;
- humanize the incident report;
- avoid generic AI phrasing;
- do not reskin an approved task;
- reuse principles, not names, schemas, or story structure;
- keep the instruction concise and natural.

## 16.2 Reference verification

Verify:

- oracle passes repeatedly;
- no-change fails repeatedly;
- oracle output is deterministic;
- verifier runs in the target image;
- no host-only assumptions exist;
- source overlays are correct;
- solution script copies only intended files.

## 16.3 Quality review

Metadata must explain in plain language:

- who performs this work in the real world;
- why it is difficult;
- what the shipped near-miss gets wrong;
- whether fixtures are synthetic;
- why synthetic fixtures remain realistic;
- what the verifier checks;
- why the reference is a real solution.

Keep counts, names, and time estimates current.

## 16.4 Anti-cheat

Use:

- separate verifier environment;
- unreadable tests for the agent user;
- protected reward path;
- no oracle in the runtime image;
- behavioral tests, not source-string checks;
- temporary random workspaces;
- fresh-process audit;
- source deletion before reconstruction where appropriate.

The adversarial probe explicitly searched for grader files and reference
copies and still scored zero.

## 16.5 Environment hygiene

- no network requirement;
- no unnecessary dependency installation;
- deterministic language/runtime version;
- no large generated junk;
- no stale outputs;
- no hidden answer artifacts;
- no accidental writable verifier paths;
- no task-level files unrelated to execution or review.

## 16.6 Packaging

Before producing the ZIP:

- remove local scratch files;
- exclude old jobs and probe artifacts;
- exclude caches and bytecode;
- ensure expected top-level directory layout;
- validate archive integrity;
- inspect the archive member list;
- rerun syntax checks;
- parse `task.toml`;
- run oracle and no-op in isolated containers.

---

# 17. A reusable task-development workflow

## Phase 1 — choose a real engineering failure

Select a failure involving at least two legitimate system views:

- current state and historical state;
- logical identity and physical realization;
- writer and independent reader;
- pre-crash and post-recovery;
- source and compiled artifact;
- endpoint and transition;
- local constraints and global optimum.

Avoid arbitrary puzzles.

## Phase 2 — define the public semantic law

Write the law before writing hidden tests.

Specify:

- inputs;
- outputs;
- lifecycle;
- ordering;
- malformed cases;
- canonicalization;
- process boundaries;
- tie-breaks;
- performance expectations where algorithm class matters.

## Phase 3 — design the reference

The reference should:

- implement the semantic law directly;
- have a coherent architecture;
- avoid fixture-specific branching;
- remain deterministic;
- expose enough evidence for independent verification;
- handle stress cases with the intended complexity.

## Phase 4 — design the starter near-miss

Start from a plausible older model. Preserve:

- correct interfaces;
- realistic modules;
- sample behavior;
- partial functionality;
- canonical-looking artifacts.

Break:

- one central assumption;
- one or more interaction points caused by that assumption.

Do not scatter random bugs merely to raise failure count.

## Phase 5 — build the verifier

Test:

- isolated semantics;
- composed interactions;
- mutations;
- reconstruction;
- performance class;
- malformed inputs;
- deterministic output;
- no partial artifacts;
- multi-release reuse.

## Phase 6 — verify mechanically

Run:

```text
oracle × 3
no-change × 3
syntax/lint
containerized verifier
archive integrity
```

## Phase 7 — inspect trajectories

For each trial, record:

- files read;
- mental model;
- modules rewritten;
- scratch tests created;
- algorithms chosen;
- profiling behavior;
- explicit caveats;
- verifier failures;
- whether the miss is central.

## Phase 8 — calibrate

If easy, harden the successful model.
If impossible, clarify the smallest decisive relationship.
If failures are peripheral, fix the task rather than celebrating reward zero.

## Phase 9 — freeze and submit

Once within the desired band with all quality gates green:

- update metadata;
- rebuild ZIP;
- validate again;
- stop changing the core without new evidence.

---

# 18. How to create a strong independent audit

An audit should not merely call the producer again with the same hidden state.

It should:

- run in a fresh process;
- consume only public artifacts;
- parse and validate them independently;
- reconstruct semantic state;
- verify canonical ordering;
- check closure and lifecycle;
- recompute digests;
- reject semantically invalid but self-consistent chains;
- remain usable after source manifests disappear.

For `feature-resolver`, the audit reconstructed:

- baseline records;
- target records;
- changed identities;
- dependency obligations;
- lifecycle delays;
- atomic groups;
- idle boundaries;
- cut hashes;
- plan coverage.

Independent audit creates multi-file and cross-process difficulty naturally.

---

# 19. Performance as legitimate hardness

Performance tests are valid when complexity is part of professional
correctness.

The difference between:

```text
enumerate every subset
```

and:

```text
derive SCC blocks and schedule a condensed weighted graph
```

is not micro-optimization. It determines whether a release planner handles 30
changed packages.

Use performance carefully:

- document that the implementation must handle realistic release scale;
- mention polynomial intent in metadata when it is the crux;
- keep expected runtime far below timeout;
- make the wrong algorithm exceed timeout by orders of magnitude;
- avoid timing differences of only 10–20 percent;
- run on constrained resources similar to the pipeline;
- distinguish algorithmic failure from a slow container pull or setup step.

---

# 20. Humanizing instruction.md

A human incident report usually:

- starts with an operational symptom;
- contains imperfect but natural phrasing;
- names commands and outcomes;
- avoids a formal checklist of fixes;
- does not enumerate every module;
- distinguishes sample success from production failure;
- states environmental constraints plainly.

The final instruction used:

- a lowercase incident-style heading;
- concrete symptoms;
- “what survived the handoff” as document context;
- explicit CLI commands;
- offline/no-dependency/no-grader constraints;
- no algorithm names;
- no list of required patches.

Avoid repetitive phrases such as:

- “Your task is to implement…”
- “You must ensure…”
- “The solution should…”
- “Follow these steps…”

Humanization must not remove contract information; detailed semantics can live
in focused policy files.

---

# 21. Common anti-patterns

Do not:

1. add dozens of unrelated one-line bugs;
2. hide reward-deciding rules;
3. make authoritative docs lie;
4. depend on one obscure assertion;
5. use the sample as the real test;
6. grade source shape instead of behavior;
7. make the starter empty scaffolding;
8. make the starter almost identical to the oracle;
9. use accidental timeouts as the only defense;
10. rely on locale or filesystem iteration order;
11. let producer and audit share unverified assumptions;
12. forget no-baseline or no-history modes;
13. remove old regression tests when adding a new crux;
14. treat all reward-zero trials as proof of good difficulty;
15. continue hardening after the task already fits the target band;
16. leave stale test counts or explanations in metadata;
17. ship previous job outputs in the ZIP;
18. equate “hidden tests” with “hidden behavior.”

---

# 22. A practical trajectory-analysis worksheet

For each probe trial, answer:

## Outcome

- Reward?
- Tests passed?
- Runtime?
- Did it end voluntarily?

## Approach

- Did it patch locally or rewrite?
- Did it read all docs?
- Did it infer the intended state model?
- Did it create a harness?
- Did it fuzz?
- Did it profile?
- Did it use brute force as an oracle?

## Success factors

- Which abstraction unlocked the task?
- Which policy files supplied it?
- Which starter distractor did it reject?
- Which central modules did it coordinate?

## Failure factors

- Semantic?
- Algorithmic complexity?
- Tie-break?
- Regression?
- Specification ambiguity?
- Environment?

## Health

- Is the miss central to the declared crux?
- Is it a substantive miss or one-line near miss?
- Would a competent professional make the same interpretation?
- Does one public sentence clearly decide it?

## Next action

- harden successful abstraction;
- preserve healthy miss;
- clarify ambiguity;
- remove peripheral trap;
- increase performance headroom;
- freeze task.

---

# 23. The `feature-resolver` reference architecture in abstract form

This section preserves the engineering pattern without prescribing it for
future tasks.

## Destination resolution

The system searches versions and providers while repeatedly deriving:

- active features;
- ordinary requirements;
- optional edges;
- peer requirements;
- virtual requests;
- virtual peers;
- concrete provider bindings.

## Global ranking

Complete graphs are compared only after all derived state settles. A baseline
turns resolution into a global optimization, not a first-success DFS.

## Transition feasibility

Changed records form a transition system:

- zero-delay obligations impose order or atomicity;
- positive warmup/drain obligations impose distance;
- positive cycles are infeasible;
- eligible components move canonically;
- clocks can require idle boundaries.

## Artifact construction

The lock preserves enough edge metadata for:

- current build planning;
- current rollout;
- future baseline use;
- independent audit.

## Audit

The auditor sees only artifacts and reconstructs the same transition without
manifest access.

This pattern generalizes to migrations, compilers, databases, caches, job
schedulers, deployment systems, storage engines, and distributed protocols.

---

# 24. How to transfer the method without reskinning the task

Do not create another package resolver with renamed fields.

Transfer the reasoning pattern to a distinct domain:

## Databases

- index becomes queryable only after backfill warmup;
- old index remains until reader leases drain;
- migration feasibility affects plan selection;
- audit reconstructs from catalog history.

## Compilers

- new code version requires metadata publication before activation;
- old code remains while stack frames drain;
- patch placement and compatibility interact;
- audit works from binaries and journals.

## Build systems

- artifact promotion requires cache soak;
- old generation remains while consumers drain;
- minimum rebuild objective interacts with publication order;
- recovery audit reconstructs atomic publication.

## Stream processing

- new operator state warms before traffic switch;
- old operator drains offsets afterward;
- checkpoint history contains idle barriers;
- restart audit reconstructs routing.

## Storage

- new replica must catch up before leader switch;
- old replica retains leases after switch;
- placement optimization must choose a feasible transition;
- audit reconstructs from manifests and epochs.

The reusable mechanism is:

```text
multiple legitimate views
+ historical obligation
+ global choice
+ canonical evidence
+ independent reconstruction
```

not the specific words `warmup`, `drain`, or `lock`.

---

# 25. Final pre-submission checklist

## Contract

- Every graded law is public.
- Boundaries, units, defaults, and ties are explicit.
- Instruction is outcome-oriented.
- Policies are semantic, not cookbook patches.
- Historical notes are clearly subordinate.

## Starter

- Plausible and runnable.
- Sample passes.
- Central near-miss is coherent.
- New fields flow far enough to avoid an obvious parser-only repair.
- Existing healthy bugs remain.

## Reference

- Implements the full law.
- Deterministic.
- Intended algorithmic complexity.
- No fixture-specific branches.
- Produces canonical artifacts.

## Tests

- Ordinary regression.
- Composed interactions.
- Cross-snapshot behavior.
- Fresh-process reconstruction.
- Mutations.
- Performance separator.
- Multi-release reuse.
- Malformed inputs.
- No partial artifacts.

## Pipeline

- Oracle stable.
- No-op zero.
- Similarity considered.
- Quality metadata current.
- Anti-cheat isolation real.
- Run-audit specification traceable.
- Run-audit failures aligned with crux.

## Packaging

- Scratch files removed.
- Jobs excluded.
- Caches excluded.
- ZIP integrity checked.
- Correct directory layout.

---

# 26. Compact operating doctrine

For future sessions, remember:

1. Build a real engineering system, not a riddle.
2. Make the semantic contract complete.
3. Keep the instruction implementation-vague.
4. Use a coherent old model as the distractor.
5. Make the starter a serious near-miss.
6. Hide fixtures, never laws.
7. Compose rules across files and lifecycle phases.
8. Require global reasoning where local fixes are tempting.
9. Preserve evidence in canonical artifacts.
10. Verify from an independent process.
11. Use stress tests to separate algorithm classes.
12. Analyze trajectories, not just reward counts.
13. Harden what successful agents exploit.
14. Preserve substantive existing misses.
15. Repair incidental or unfair failures.
16. Ease with the smallest public clarification.
17. Keep specification and difficulty-crux reviews non-negotiable.
18. Freeze the task once it reaches the target band.

The shortest useful summary is:

> **Public laws, hidden compositions, plausible wrong architecture, independent
> evidence, trajectory-guided calibration.**

And the most important lesson from `feature-resolver` is:

> **The best hardening move is often not another bug. It is a new, realistic
> dimension of truth that the successful model cannot represent.**
