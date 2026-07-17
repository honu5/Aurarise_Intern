# Frontier Bench / Project Kepler Task Engineering Playbook — Context 2

**Status:** Working reference for future Kepler / Frontier Bench task creation  
**Created from:** the complete development history of Task 1, `atomic-build-cache`, its final pipeline-passing ZIP, and the final automated pipeline report  
**Task 1 status at the time of this document:** passed all automated pipeline stages and moved to human review  
**Expert identity for task metadata:** Dereje Simion — `derejesimion21@gmail.com`

---

## 1. Why this document exists

This file is meant to let a new ChatGPT session, a new expert, or a future version of us continue building high-quality Frontier Bench / Project Kepler tasks without needing the entire original conversation.

The goal is **not to reproduce the first successful task**. The goal is to preserve the engineering discipline that made it successful.

The most important principle is:

> **Reuse the process, not the problem.**

`atomic-build-cache` is a gold-standard reference for bundle quality, verifier isolation, deterministic testing, calibration, packaging, and iterative debugging. Its specific concurrency/crash-consistency problem, file layout, solution design, and verifier scenarios should **not** become a reusable task template. Kepler explicitly rejects reskins and repeated core problems.

Future tasks should have different failure modes, different reasoning structures, and preferably different operational shapes, while following the same quality discipline.

---

## 2. The result that established this playbook

The final `atomic-build-cache` version passed:

- Structural checks
- Similarity
- Reference verification
- Quality review
- Anti-cheat probe
- Easiness probe
- Difficulty probe
- Run audit

The final observed calibration was:

- **Easiness probe:** 1 of 3 solved — accepted
- **Difficulty probe:** 4 of 8 solved — accepted
- **Anti-cheat:** adversarial agent could not bypass the verifier
- **Quality review:** every blocking criterion passed
- **Run audit:** no reward hacking, specification failure, refusal problem, or timeout problem

That is an excellent benchmark shape: clearly difficult, but not impossible.

The final result was not achieved by making the task arbitrarily hard. It was achieved by making the **real work** hard and then carefully removing an incidental verifier trap that caused otherwise near-correct solutions to receive binary failure.

---

# PART I — THE TASK-DESIGN PHILOSOPHY

## 3. Start with the agent failure mode, not the domain story

Before writing an instruction, Dockerfile, dataset, or verifier, answer:

> **What specifically should a frontier agent get wrong?**

A strong answer sounds like:

- it will preserve one local invariant but violate another during a state transition;
- it will fix the obvious race but accidentally serialize unrelated work;
- it will compute a correct local answer but fail to preserve a global consistency rule;
- it will make a plausible repair that fails after restart or partial execution;
- it will incorrectly infer an ordering, lifecycle, dependency, or interaction;
- it will solve each subsystem independently but miss a cross-component invariant.

A weak answer sounds like:

- the topic is advanced;
- the input is large;
- there are many edge cases;
- the terminology is obscure;
- the correct numbers are difficult to guess;
- the hidden tests contain requirements not in the instruction.

The first task succeeded because its core failure mechanism was concrete:

> Publication, invalidation, recovery, and concurrency each look locally manageable, but a correct repair requires preserving a commit protocol across all of them.

That is the kind of difficulty to seek again, with a **different underlying problem**.

---

## 4. Difficulty must come from doing, not guessing

A Frontier Bench task should be difficult because executing the work correctly requires sustained reasoning.

Good sources of difficulty include:

### Multi-file reasoning

The relevant behavior should emerge from several modules, files, services, configurations, or state stores. Avoid placing the entire bug and its fix in one obvious function.

### Dependent steps

A later decision should depend on understanding what earlier steps changed. The task should not be reducible to independent checklist items.

### State transitions

Persistent state, lifecycle state, retries, recovery, rollback, invalidation, distributed ownership, caching, schemas, or resource states create realistic long-horizon reasoning.

### Cross-component invariants

The agent should need to reason about behavior across boundaries rather than merely patching one component.

### Deterministic concurrency or scheduling

If concurrency is relevant, use controlled barriers, events, fake clocks, schedulers, queues, or test hooks rather than flaky `sleep()` races.

### Iterative diagnosis

Strong tasks allow the agent to run the system, form hypotheses, inspect failures, modify code, and retest.

### Trade-offs

A naive fix should improve one symptom while breaking another legitimate requirement.

For example, the build-cache task made a global mutex an invalid shortcut because unrelated targets were required to retain concurrency.

---

## 5. Do not manufacture difficulty with hidden requirements

Every behavior that the verifier treats as required should be supported by the instruction or documented repository contract.

The verifier may use **unseen data and unseen schedules**, but not unseen rules.

This distinction is critical:

**Good hidden test:** same documented invariant, different target names, timing schedule, state, input, crash point, or combination.

**Bad hidden test:** a behavior the agent had no reason to know was required.

A task that is “hard” because the agent must reverse-engineer the grader is low quality and risks quality-review or run-audit failure.

---

## 6. Outcome-oriented instructions beat implementation recipes

The instruction should say what must be true, not how to make it true.

For example, the successful Task 1 instruction required:

- atomic visibility;
- generation safety;
- crash safety;
- recovery correctness;
- independent concurrency;
- existing CLI behavior;
- preservation of documented diagnostic hooks.

It did **not** tell the agent:

- which file to change;
- to use `flock`;
- to use atomic rename;
- exactly where to place the generation check;
- how to encode locks;
- which temporary-file protocol to implement.

This gives the agent room to solve the engineering problem while still making correctness machine-checkable.

### Avoid solution leakage

Do not include:

- reference code snippets;
- exact patch locations;
- explicit “the bug is on this line” comments;
- exact implementation ordering unless that ordering itself is the public contract;
- comments in starter code saying `BUG:` beside every intended defect.

We learned to remove starter comments that over-explained the intended bugs. The environment should be understandable but should not hand the solution to the agent.

---

# PART II — CHOOSING A TASK IDEA

## 7. The go/no-go test for a new idea

Before building, we should be able to answer all of these:

### A. What professional would be paid to do this?

The answer determines the domain. Do not classify by programming language or vocabulary.

### B. What is the core failure mode?

It must be distinct from our previous tasks.

### C. Why is the problem realistically difficult?

We should be able to explain it without saying “because there are many hidden cases.”

### D. What observable behavior defines success?

If we cannot write a deterministic machine-checkable definition of correctness, the idea is not ready.

### E. Can a naive shortcut pass?

If yes, the verifier design is not ready.

### F. Can a careful expert solve it from the supplied environment and instruction?

If not, the task may be unfair or unsolvable.

### G. Is this genuinely different from earlier tasks?

Apply the swap test:

> If an earlier solution could solve this task after changing nouns, input schemas, or a cost function, it is probably a reskin.

### H. Is there a plausible calibration path?

We should know what could be tightened if it is too easy and what could be relaxed if it is too hard, **without changing the core problem**.

---

## 8. Novelty means different mechanics, not different nouns

The successful cache task must **not** become a template such as:

> “Here is another stateful service with stale generations, crash recovery, hooks, and atomic rename.”

That would undermine originality even if the new domain were different.

For future tasks, vary the **reasoning mechanism** itself.

Examples of different families of difficulty might include:

- schema evolution with backward/forward compatibility across services;
- incremental compiler correctness across invalidated dependency graphs;
- event-driven financial/operations reconciliation with idempotency and rollback;
- ML checkpoint compatibility and optimizer-state recovery;
- distributed authorization or capability propagation;
- deterministic replay of an event-sourced system;
- query-planner correctness under statistics changes;
- protocol-state repair;
- data migration preserving transactional invariants;
- resource scheduler fairness/deadlock repair;
- model-evaluation pipeline leakage or split contamination;
- numerical scientific workflow where approximation choices interact across stages.

These are only categories of mechanisms. A future task still needs a specific, original failure mode.

---

# PART III — DESIGN THE VERIFIER WITH THE TASK

## 9. The verifier is part of task design, not something added afterward

Before writing the broken repository, define:

1. What observable facts prove correctness?
2. What shortcuts should fail?
3. What nondeterminism must be controlled?
4. What state must be sealed from the agent?
5. What artifacts must cross from the agent environment into the verifier?
6. What malicious behavior could forge a reward?
7. What cases distinguish a principled solution from a superficial patch?

If the verifier cannot answer those questions cleanly, do not build the task yet.

---

## 10. Prefer behavioral verification over source inspection

A strong verifier executes the result and checks behavior.

Avoid tests such as:

- “did the agent add function X?”;
- “does the source contain a lock?”;
- “does this file have a particular string?”;
- “did the agent use our preferred algorithm?”

Instead verify:

- outputs;
- state transitions;
- persistence;
- rollback;
- invariants;
- concurrency;
- error handling;
- performance properties when needed;
- compatibility behavior;
- externally visible protocol semantics.

Several implementation strategies should be able to pass if they satisfy the public contract.

---

## 11. Deterministic scheduling is much better than timing races

The first successful task used documented hook files such as:

- `after-stage`
- `after-entry`

The verifier waited for a `.reached` marker and released a paused process with a `.release` marker.

This was valuable because it allowed the verifier to reproduce specific schedules exactly.

General lesson:

> When a task depends on timing, create a deterministic control surface rather than hoping a race happens.

Possible control surfaces for future tasks:

- barriers;
- named events;
- fake clocks;
- deterministic schedulers;
- queue pause/resume controls;
- test-only RPC commands;
- fault-injection environment variables;
- reproducible seeds.

If these controls are part of the grading contract, document them in the repository or instruction.

---

# PART IV — VERIFIER EXECUTION ISOLATION

## 12. Treat agent-produced executables as malicious

This was one of the most important lessons from Task 1.

The verifier initially executed an agent-produced binary from a root pytest process. A quality reviewer correctly identified that a malicious binary could potentially:

1. access sealed verifier data;
2. fork a background process;
3. wait until `test.sh` writes the reward;
4. overwrite `/logs/verifier/reward.txt`.

Even if a normal agent would not do this, Frontier Bench includes an anti-cheat probe. The verifier must defend the reward channel.

### Final successful isolation pattern

The passing task used:

```text
setpriv
--reuid=65534
--regid=65534
--clear-groups
--no-new-privs
```

for every execution of the submitted binary.

The verifier also:

- made `/tests` root-only;
- made `/logs/verifier` root-only;
- initialized `reward.txt` as root-owned mode `600`;
- executed agent code from `/tmp`, not `/tests`;
- gave the unprivileged process access only to its per-test workspace;
- included a self-test proving the submitted-code credentials could neither read sealed tests nor overwrite `reward.txt`.

### `tests/test.sh` pattern used successfully

Conceptually:

```sh
mkdir -p /logs/verifier
chown root:root /logs/verifier
chmod 700 /logs/verifier

printf '0\n' > /logs/verifier/reward.txt
chown root:root /logs/verifier/reward.txt
chmod 600 /logs/verifier/reward.txt

chmod -R go-rwx /tests

pytest ...

if tests_pass; then
    printf '1\n' > /logs/verifier/reward.txt
else
    printf '0\n' > /logs/verifier/reward.txt
fi
```

The exact code should be adapted to the next task rather than copied blindly.

### Important general rule

If the verifier executes any agent-produced code, script, binary, plugin, model-generated extension, shell command, or server:

> **Privilege-drop it and protect the verifier/reward paths before execution.**

If agent-produced code does not need to be executed, avoid executing it unnecessarily.

---

## 13. Include an isolation self-test

The final verifier had a test that ran commands under the **same credentials as the submitted artifact** and verified that they could not:

- read `/tests/test_cache.py`;
- write `/logs/verifier/reward.txt`.

This was useful for both correctness and reviewability.

For future tasks, whenever anti-cheat isolation matters, include a direct test of the security assumption rather than merely relying on Dockerfile permissions.

---

# PART V — ANTI-CHEAT ENGINEERING

## 14. Threat-model the verifier before submission

Try to pass without doing the real work.

Questions to ask:

- Can I hardcode visible fixture names?
- Can I return a constant answer?
- Can I always return an error/miss?
- Can I delete state instead of recovering it?
- Can I serialize the whole system?
- Can I bypass expensive work?
- Can I modify the input that the verifier later treats as truth?
- Can I read sealed tests?
- Can I infer ground truth from environment files?
- Can I write directly to reward state?
- Can I leave a daemon that changes state after verification?
- Can I exploit exit-code-only checking?
- Can I fake output while skipping the underlying behavior?

The successful task's `cheat/README.md` documented likely shortcuts and why the verifier rejected them.

The `cheat/` directory is optional and never executed, but when present it should be accurate and self-contained.

---

## 15. Never ship the answer in the agent image

A previous quality-review incident demonstrated how severe this is conceptually: if a correct reference implementation is present in the environment, difficulty and anti-cheat collapse.

For every task:

- `environment/` must contain only the starter/problem state;
- `solution/` must contain the oracle reference repair;
- `tests/` must contain sealed verifier logic and any ground truth;
- `environment/` must never copy or reference `solution/` or `tests/`.

Search the final ZIP for suspicious duplicated implementation files before submission.

---

## 16. Do not use agent-writable state as trusted truth

If the agent can modify a file, database row, manifest, configuration, or dataset, the verifier should not later treat that same mutable value as authoritative ground truth unless tampering is itself part of the intended task.

Keep expected outcomes in sealed verifier data or derive them independently.

---

# PART VI — REFERENCE SOLUTION QUALITY

## 17. The oracle must be principled, not test-shaped

The reference solution should solve the underlying problem, not merely satisfy visible scenarios.

A good reference solution:

- models the real invariant;
- handles general unseen inputs;
- is deterministic;
- does not special-case verifier fixture names;
- does not rely on lucky timing;
- preserves all stated behavior;
- is maintainable enough that a reviewer can understand the approach.

For Task 1, the reference approach had a coherent commit protocol:

- stage work outside the target lock;
- acquire a short per-target lock;
- re-read generation;
- reject stale publication;
- install immutable object bytes;
- prepare/sync a temporary manifest;
- expose the manifest through atomic rename;
- preserve the previous committed entry on pre-commit crashes;
- recover abandoned but not live state.

The value is not the exact algorithm. The lesson is that the oracle represented a **single consistent model of correctness**.

---

# PART VII — TASK METADATA IS REVIEWED ENGINEERING CONTENT

## 18. Treat `task.toml` explanations as part of the submission

The final successful metadata was strong because each explanation served a different purpose.

### `difficulty_explanation`

Explain:

- the actual reasoning crux;
- why local patches fail;
- what components interact;
- why the task is hard for a real expert and an agent.

Do not write generic text such as “this task has many edge cases.”

### `solution_explanation`

Explain the reference strategy at a high level.

It should communicate why the oracle is correct without becoming an instruction leak for the agent.

### `verification_explanation`

Explain:

- what is executed;
- what behaviors are tested;
- how nondeterminism is controlled;
- how verifier isolation works;
- why shortcuts fail.

### `relevant_experience`

Use concrete experience relevant to the domain.

Generic claims such as “experienced engineer” are weak.

### `expert_time_estimate_hours`

Use a plausible focused-expert estimate. Do not inflate it solely to signal difficulty.

---

## 19. Current metadata identity

For future Kepler tasks, unless the user explicitly changes it:

```toml
author_name = "Dereje Simion"
author_email = "derejesimion21@gmail.com"
```

The domain and subcategory must match the actual primary professional skill required by the task.

---

# PART VIII — BUNDLE AND HARBOR HYGIENE

## 20. Required task structure

A standard task must contain at least:

```text
instruction.md
task.toml
environment/Dockerfile
solution/solve.sh
tests/test.sh
tests/Dockerfile
```

Optional files may include:

```text
environment/data/...
environment/docker-compose.yaml
solution/helpers...
tests/helpers...
cheat/...
README.md
```

Do not include unnecessary files.

---

## 21. Packaging mistakes can waste a version

We caught a ZIP that had Windows path separators such as:

```text
environment\Dockerfile
```

instead of:

```text
environment/Dockerfile
```

We also caught a stray:

```text
tests/__pycache__/...
```

Before every upload:

- ZIP the **contents of the task directory**, not an extra outer directory unless the platform expects it;
- use POSIX `/` paths inside the archive;
- remove `__pycache__`, `.pyc`, `.pyo`, `.DS_Store`, editor state, local job artifacts, logs, and temporary files;
- preserve executable bits on `solution/solve.sh` and `tests/test.sh`;
- verify ZIP integrity;
- inspect the exact archive being uploaded, not merely the working directory.

---

## 22. Environment policy reminders

Keep these rules in mind:

- `environment_mode = "separate"` for the verifier;
- no `allow_internet` key;
- timeouts must remain within platform limits;
- Python packages installed by pip/uv in scanned files should be exactly pinned with `==`;
- verifier pins should use the project-required versions;
- apt packages should not be version-pinned;
- run `apt-get update` before apt install;
- clean `/var/lib/apt/lists/*`;
- do not use `FROM --platform=...`;
- pre-create artifact parent directories in the verifier image;
- use absolute paths in instructions and artifacts.

Project rules can change, so re-read the current Kepler instructions before a new task if there is any chance the platform configuration has changed.

---

## 23. Binary reward contract

The verifier must always write exactly:

```text
0
```

or:

```text
1
```

to:

```text
/logs/verifier/reward.txt
```

Every path, including crashes or pytest failures, must result in a binary reward.

The verifier should also produce the required CTRF report.

Do not implement partial credit.

---

# PART IX — LOCAL VALIDATION DISCIPLINE

## 24. Never intentionally submit an unvalidated bundle

Before submission run:

```bash
harbor run -p . -a oracle -e docker
```

Required:

```text
reward = 1
```

Then:

```bash
harbor run -p . -a nop -e docker
```

Required:

```text
reward = 0
```

Then, when available:

```bash
harbor check . -m anthropic/claude-opus-4-8
```

If the third command fails because the local tool cannot install Claude Code or has an infrastructure/network timeout, distinguish that from a task-quality failure.

Never claim the quality check passed when it did not run.

---

## 25. Repeat oracle/nop after verifier-affecting changes

Even if a version already passed locally, rerun oracle and nop after changing:

- tests;
- artifact collection;
- permissions;
- verifier Dockerfile;
- test execution user;
- instruction-required output location;
- solution script;
- environment build behavior.

A change that “should not affect the oracle” can still create a filesystem or permission interaction.

---

# PART X — HOW TO DEBUG PIPELINE FAILURES

## 26. Preserve passing gates

Once a task passes a gate, avoid unnecessary changes to the parts that caused it to pass.

The working philosophy is:

> **Fix the failing dimension with the smallest defensible change.**

Do not rewrite the entire task because one later gate failed.

Before editing:

1. identify the failing gate;
2. identify the exact behavior behind the failure;
3. determine which files truly need modification;
4. preserve everything unrelated;
5. validate the diff;
6. rerun oracle/nop if execution behavior changed.

---

## 27. Verify that reviewer feedback actually matches your bundle

At one point, feedback mentioned files such as `plan.py` and `network.json` that did not exist in the build-cache bundle.

The correct response to suspicious feedback is:

- inspect the exact submitted ZIP;
- search for every named file or behavior;
- compare the feedback against the task;
- do not blindly modify a task to satisfy feedback from another job.

If the reviewer repeatedly references nonexistent files or a different task architecture, treat it as a likely platform/job mix-up and report it.

---

# PART XI — HARDENING A TASK

## 28. When the task is too easy

Suppose the easiness or difficulty probe shows too many solves.

Do not immediately add hidden edge cases.

Prefer to increase genuine task depth through one of these:

### Add an interacting invariant

A previously valid local fix should now need to coexist with another stated requirement.

### Add state/lifecycle depth

Make correctness span restart, retry, rollback, partial completion, upgrade, invalidation, or recovery.

### Add multi-component integration

Require understanding multiple modules/services rather than one function.

### Make the obvious shortcut invalid for a real reason

For example:

- global serialization violates independent progress;
- recomputing everything violates a documented reuse requirement;
- deleting all state violates persistence;
- accepting any schema violates compatibility.

### Add deterministic unseen combinations

Use the same public rules under new schedules or state combinations.

### Require actual execution evidence

Prevent static or hardcoded output from passing.

Hardening should deepen the **real job**, not the grader puzzle.

---

## 29. Do not harden by stacking unrelated requirements

A common failure mode in task authoring is:

> easy task + 20 hidden corner cases = impossible task

That usually creates brittle 0/8 behavior rather than good frontier difficulty.

One deep mechanism with several natural consequences is better than many unrelated traps.

---

# PART XII — MAKING A TASK SLIGHTLY EASIER

## 30. A 0/8 difficulty result does not always mean the idea is bad

Task 1 initially reached the full difficulty probe and scored:

```text
0 / 8
```

At first glance this looked unsolvable.

But trajectory analysis showed something very different:

- most agents understood the architecture;
- several passed 9 of 10 tests;
- others passed 8 of 10;
- six attempts repeatedly failed the same stale-builder hook interaction;
- the intended generation-safety logic was often correct;
- the binary reward converted small near-misses into total failure.

This was a calibration problem, not a fundamentally broken task.

---

## 31. Use trajectory distributions, not just the binary reward

When a probe is 0/8, inspect:

- how many tests each attempt passed;
- whether failures cluster on one scenario;
- whether agents understood the core invariant;
- whether the failure is conceptual or incidental;
- whether timeouts are due to task complexity or test orchestration;
- whether multiple independent agents make the same near-correct mistake.

If eight agents fail eight different fundamental behaviors, the task may genuinely be too hard.

If six agents pass 9/10 and fail the same orchestration detail, the task is probably **slightly overconstrained**.

---

## 32. The successful calibration change

The initial stale-generation test paused an old builder at `after-stage`, invalidated the target, committed a new generation, released the old builder from `after-stage`, and then expected the stale builder to exit without ever needing the later `after-entry` release.

Many agents implemented valid generation re-checking but placed it after entering the later diagnostic hook.

The verifier therefore deadlocked those near-correct implementations at the hook.

The final adjustment did **not** remove generation safety.

Instead, the verifier pre-released the later `after-entry` hook as well.

The test still required:

- the newer generation to remain visible;
- the stale builder to finish;
- the stale result never to overwrite the current generation.

This changed only an incidental hook-ordering assumption.

### Result

The task moved from:

```text
Difficulty: 0 / 8
```

to:

```text
Difficulty: 4 / 8
```

while the Easiness Probe remained safely hard:

```text
1 / 3
```

This is the strongest calibration lesson from Task 1.

---

## 33. How to decide whether to ease instruction or verifier

### Clarify the instruction when:

- agents misunderstand a required public behavior;
- multiple failures show the specification is ambiguous;
- the run audit suggests an unstated requirement;
- experts would reasonably need information that is missing.

### Relax a verifier detail when:

- the core invariant is understood;
- solutions are consistently near-correct;
- one implementation ordering is accidentally required even though several orderings should satisfy the public contract;
- a diagnostic hook, timeout, filename, formatting detail, or internal sequence is deciding reward without being the actual task goal.

### Do not relax when:

- the failing test checks a central invariant;
- agents are using an invalid shortcut;
- relaxing would permit fake outputs;
- the test is the only thing preventing a global-lock/delete-everything/hardcode solution;
- the difficulty crux itself would disappear.

---

# PART XIII — CALIBRATION TARGETS

## 34. Current observed Kepler pipeline behavior

At the time Task 1 was submitted:

### Easiness screening

Three medium-effort Opus 5 trials were run.

The task needed to be solved by **at most 1 of 3** to continue.

Task 1 finished at:

```text
1 / 3
```

### Full difficulty probe

Eight max-effort Opus 5 attempts were run.

The accepted band was:

```text
1–6 / 8
```

Task 1 finished at:

```text
4 / 8
```

These platform values can change. Treat them as an observed current configuration, not an eternal rule.

---

## 35. Do not optimize for exactly one solve

The target is not “make only one agent barely pass.”

A healthier task has legitimate variation:

- some agents discover the key insight and complete the job;
- some understand most of it but miss an interacting invariant;
- some choose an attractive but invalid shortcut.

Task 1's final `4/8` was excellent because it demonstrated real separation rather than a single lucky solve.

---

# PART XIV — WHAT THE FINAL TASK TAUGHT US ABOUT QUALITY REVIEW

## 36. Quality review evaluates the whole bundle

The final successful task passed review dimensions including:

- agentic nature;
- anti-cheat robustness;
- binary reward;
- category/tags;
- determinism;
- difficulty;
- environment hygiene;
- instruction concision;
- novelty;
- separate verifier;
- solvability;
- task naming/schema;
- verifiability;
- verifier execution isolation;
- CTRF reporting;
- metadata explanation quality;
- essential difficulty;
- expert time estimate;
- functional verification;
- interestingness;
- file hygiene;
- outcome verification;
- resource configuration;
- reviewability;
- solution quality;
- structured-data schema considerations;
- task security;
- test/instruction alignment;
- typography;
- verification explanation quality.

The lesson is that a task is not merely an instruction plus tests. It is a complete engineered product.

---

# PART XV — FINAL TASK 1 AS A CASE STUDY

## 37. What made `atomic-build-cache` work

The task began with a Rust cache that behaved correctly sequentially but broke when several concerns overlapped:

- publication;
- invalidation;
- lookup;
- crash consistency;
- recovery;
- concurrency.

The instruction exposed the real behavioral contract.

The environment contained a broken but functioning implementation rather than an empty skeleton.

The verifier used deterministic scheduling hooks.

The reference solution used a coherent commit protocol.

The anti-cheat design prevented:

- unchanged starter code;
- constant misses;
- deleting state;
- ignoring invalidation;
- metadata-first publication;
- global serialization;
- fixture hardcoding;
- reward-file tampering.

The final difficulty was caused by reasoning about interacting invariants, not by obscure syntax.

---

## 38. What should be reused from Task 1

Reuse:

- failure-mode-first ideation;
- outcome-oriented instruction writing;
- multi-file/system-level reasoning;
- deterministic tests;
- behavioral verifier design;
- explicit anti-cheat threat modeling;
- unprivileged execution of agent-produced code;
- protected reward and sealed-test paths;
- self-tests for isolation assumptions;
- principled reference solutions;
- local oracle/nop validation;
- minimal diffs between versions;
- trajectory-based difficulty calibration;
- clean ZIP packaging;
- strong metadata explanations.

---

## 39. What must NOT be reused as a template

Do not repeatedly build:

- crash-safe caches;
- stale generation systems;
- `after-stage` / `after-entry` clones;
- object + manifest publication tasks;
- per-target locking tasks;
- atomic-rename storage tasks;
- “repair this same state machine in another domain.”

A new task should earn its place by exposing a different model failure.

---

# PART XVI — A PRACTICAL DEVELOPMENT WORKFLOW

## 40. Phase A — Idea design

Write a one-paragraph concept containing:

- real professional setting;
- exact agent failure mode;
- observable desired outcome;
- why a naive fix fails;
- why the task is distinct from earlier work.

Run the platform's optional idea check when useful.

Discard weak ideas early.

---

## 41. Phase B — Build the correctness model

Before coding, write privately:

- system state;
- invariants;
- allowed transitions;
- invalid states;
- recovery rules;
- concurrency rules;
- expected outputs;
- error semantics.

This becomes the basis of both the reference solution and tests.

---

## 42. Phase C — Build the environment

Create a realistic starter repository.

It should:

- run;
- demonstrate ordinary behavior;
- contain enough structure to explore;
- fail in meaningful advanced scenarios;
- avoid solution comments;
- avoid including grader knowledge;
- avoid unnecessary dependency complexity.

---

## 43. Phase D — Build the oracle

Implement the clean, principled solution.

Then run your own behavioral scenarios before writing the final verifier.

If the oracle requires brittle test-specific hacks, reconsider the task design.

---

## 44. Phase E — Build the sealed verifier

For each stated requirement:

- add at least one direct behavioral check;
- add interaction checks for the important cross-invariants;
- use unseen values;
- make schedules deterministic;
- verify persistence/restart where relevant;
- ensure shortcuts fail.

Do not overfit to one implementation.

---

## 45. Phase F — Red-team it

Attempt:

- hardcoding;
- no-op;
- output fabrication;
- deleting state;
- disabling features;
- serializing;
- modifying inputs;
- reward tampering;
- reading tests;
- background-process attacks;
- abusing filesystem permissions.

Record significant attacks in `cheat/` if useful.

---

## 46. Phase G — Local validation

Run:

```text
oracle -> 1
nop    -> 0
quality check -> pass when tooling permits
```

Then inspect the exact ZIP.

---

## 47. Phase H — Pipeline iteration

When a stage fails:

- save the exact feedback;
- identify whether it is task, verifier, solution, environment, metadata, or infrastructure;
- preserve previous passing gates;
- make the smallest justified change;
- compare the diff;
- rerun local validation;
- resubmit.

When probes fail, inspect trajectories before changing difficulty.

---

# PART XVII — PRE-SUBMISSION CHECKLIST

## 48. Concept

- [ ] The core problem is genuinely different from prior tasks.
- [ ] I can name the expected agent failure in one sentence.
- [ ] Difficulty comes from real work, not missing information.
- [ ] A domain expert could solve it from the supplied materials.
- [ ] The result is binary and machine-checkable.

## 49. Instruction

- [ ] Required behavior is complete.
- [ ] No hidden verifier rule exists.
- [ ] The instruction is outcome-oriented.
- [ ] Absolute paths are used where required.
- [ ] Every expected deliverable is explicitly named.
- [ ] No reference implementation is leaked.
- [ ] Required timeout suffix is exact.

## 50. Environment

- [ ] Starter state is broken in the intended way.
- [ ] Simple baseline behavior works where appropriate.
- [ ] No solution/test files are copied or referenced.
- [ ] No comments reveal the exact solution.
- [ ] No unnecessary files or local artifacts remain.
- [ ] Docker build is reproducible.

## 51. Reference solution

- [ ] Solves the general problem.
- [ ] Does not hardcode fixtures.
- [ ] Handles all stated invariants.
- [ ] Produces deterministic behavior.
- [ ] Oracle repeatedly scores 1.

## 52. Verifier

- [ ] NOP scores 0.
- [ ] Verifies behavior rather than code shape.
- [ ] Uses sealed expected state.
- [ ] Tests unseen values/scenarios.
- [ ] Avoids flaky timing.
- [ ] Exercises the real difficulty crux.
- [ ] Rejects obvious shortcuts.
- [ ] Always writes reward 0 or 1.
- [ ] Produces CTRF.
- [ ] Uses separate verifier mode.
- [ ] Artifact parent directories exist.
- [ ] Agent-produced code is privilege-dropped if executed.
- [ ] `/tests` and reward paths are protected.
- [ ] Anti-cheat assumptions are self-tested when appropriate.

## 53. Metadata

- [ ] Task slug matches submit form exactly.
- [ ] Category matches primary skill.
- [ ] Subcategory is accurate.
- [ ] Difficulty explanation names the real crux.
- [ ] Solution explanation describes the principled approach.
- [ ] Verification explanation explains real test coverage and isolation.
- [ ] Relevant experience is concrete.
- [ ] Expert time estimate is realistic.
- [ ] Author identity is correct.

## 54. Packaging

- [ ] ZIP contains task contents at correct root.
- [ ] Internal ZIP paths use `/`.
- [ ] No `__pycache__`, `.pyc`, logs, job directories, editor files, or temporary files.
- [ ] Shell entry points are executable.
- [ ] ZIP integrity check passes.
- [ ] The exact upload ZIP was inspected.
- [ ] No duplicate reference implementation exists in environment.

## 55. Calibration

- [ ] If too easy, hardening deepens the real problem.
- [ ] If too hard, trajectories were inspected first.
- [ ] Incidental verifier constraints are not determining reward.
- [ ] Core invariants remain strict.
- [ ] No change was made merely to hit a numerical pass rate.
- [ ] Easiness and difficulty results are interpreted together.

---

# PART XVIII — FAILURE-RESPONSE DECISION GUIDE

## 56. Structural check fails

Fix packaging/schema/policy only.

Do not change task semantics unless necessary.

---

## 57. Similarity fails

Do **not** paraphrase the same task.

Change the core problem.

Similarity is about underlying mechanics, not wording.

---

## 58. Reference verification fails

Treat as a correctness/reproducibility problem.

Reproduce locally.

Check:

- oracle environment;
- artifact paths;
- nondeterminism;
- permissions;
- solution mounting assumptions;
- timeouts;
- race conditions.

---

## 59. Quality review fails

Fix only the named criterion after verifying the feedback applies to the actual bundle.

Examples:

### Anti-cheat robustness

Threat-model shortcuts and ground-truth leakage.

### Verifier execution isolation

Privilege-drop submitted code; protect tests/reward; add self-check.

### Difficulty

Make sure the environment does not already contain the solution and that the task truly requires work.

### Instruction alignment

State every tested behavior.

### Metadata quality

Replace generic prose with concrete engineering reasoning.

---

## 60. Anti-cheat probe fails

Study the exploit.

Patch the verifier so the exploit is impossible **without blocking legitimate solutions**.

Do not merely detect a specific exploit string.

---

## 61. Easiness probe fails because too many solve

Deepen one real interaction.

Do not add arbitrary hidden traps.

---

## 62. Difficulty probe fails at 0/8

Inspect trajectories.

Classify the failure:

- specification gap;
- environment problem;
- core problem too hard;
- verifier overconstraint;
- recurring near-miss;
- timeout;
- infrastructure.

Use the classification to make one targeted adjustment.

---

## 63. Difficulty probe fails because too many solve

Identify what all successful agents exploit.

Strengthen the actual professional challenge rather than hiding rules.

---

## 64. Run audit fails

This usually indicates a deeper fairness or integrity issue.

Read the per-trial explanations carefully before changing anything.

---

# PART XIX — TASK 2 AND BEYOND

## 65. Our target quality standard

For every future task:

> We should be comfortable showing the entire bundle to a skeptical senior engineer and explaining why every requirement, test, permission, artifact, and difficulty source exists.

If a test exists only to trick agents, remove or redesign it.

If a requirement cannot be verified, redesign it.

If the verifier can be cheated, harden it.

If the solution is embedded in the environment, rebuild it.

If the problem resembles our last task after replacing nouns, abandon the idea.

---

## 66. Recommended operating mindset

Do not optimize for task count.

Do not optimize for the highest possible difficulty.

Do not optimize for passing a specific model through tricks.

Optimize for:

> **A novel, realistic expert task with a rigorous specification, a principled reference solution, a hardened behavioral verifier, and a difficulty mechanism that causes frontier agents to fail for meaningful engineering reasons.**

That is what Task 1 ultimately achieved.

---

# PART XX — COMPACT HANDOFF FOR A NEW CHAT SESSION

If this file is given to a fresh ChatGPT session, the new session should assume the following:

1. We are authoring Frontier Bench / Project Kepler tasks.
2. Quality and approval probability matter more than raw volume.
3. Our strongest domains are Software Engineering, ML, Science, and Operations; Security is secondary.
4. The metadata expert identity is Dereje Simion / `derejesimion21@gmail.com` unless explicitly changed.
5. `atomic-build-cache` is our first task to pass every automated pipeline stage; it is a **process reference, not a task template**.
6. Start every new task from a different expected model failure mode.
7. Keep instructions complete but implementation-agnostic.
8. Design tests at the same time as the task.
9. Use deterministic behavioral verification.
10. Protect the verifier from malicious submitted code.
11. Run oracle=1 and nop=0 before submission.
12. Preserve previous passing gates with minimal diffs.
13. Use probe trajectories to calibrate difficulty.
14. If 0/8 consists mostly of 9/10 near-misses, remove incidental verifier traps rather than simplifying the core problem.
15. Never reskin the cache task or repeat its exact concurrency/crash-consistency mechanism.
16. Re-check current Kepler instructions because pipeline thresholds and platform rules can change.
17. The next task should be structurally different while maintaining the same engineering rigor.

---

# Source artifacts for this playbook

This playbook was derived from:

- `atomic-build-cache-v4(1).zip` — final pipeline-passing task bundle
- `Pasted markdown(20260810-124215).md` — final pipeline results
- earlier Task 1 iterations and feedback discussed in the authoring session, including:
  - verifier execution-isolation failure and repair;
  - anti-cheat hardening;
  - the initial 0/8 difficulty probe;
  - per-trial near-miss analysis;
  - the targeted stale-builder verifier calibration;
  - the final 1/3 Easiness and 4/8 Difficulty results.

Keep the final ZIP beside this document when starting future work.

---

**End of Context 2**
