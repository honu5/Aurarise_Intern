# Frontier Bench / Project Kepler — Context 10
## Dual-Lineage Orbit-History Task: Full-Pipeline Success, Hardening Lessons, and Run-Audit Discipline

**Status:** Reusable engineering reference created after the `afterquery/orbit-frame-history` task passed the automated pipeline and moved to review.

**Final calibration reported for the accepted version**
- Similarity: PASS
- Reference verification: PASS — oracle succeeds, no-change baseline fails
- Quality review: PASS on all blocking criteria
- Anti-cheat: PASS
- Easiness: **1 / 3 solved**
- Difficulty: **6 / 8 solved**
- Run Audit: PASS
- Status: under review

**Primary purpose:** Preserve the engineering lessons from the entire task journey so future tasks can reuse the process without reskinning this orbit-determination problem.

---

# 0. The most important lesson

> **Do not make a hard task by stacking obvious defects. Make one plausible engineering model incomplete, then force the system to preserve a public invariant across multiple independent views of evolving state.**

The early versions of this task looked sophisticated but were still easy. Strong agents read the full documentation and source, found a finite list of independent contract mismatches, and patched them one-by-one.

The version that finally calibrated correctly changed the reasoning graph.

Instead of asking the model to fix many unrelated physics/statistics bugs, the starter became mostly correct and encoded one coherent but wrong architectural assumption:

> **The currently best maneuver proposals can be recomputed independently at every view.**

That assumption is locally reasonable. It gives believable residuals and can preserve the same best maneuver. But it is globally incomplete because proposal membership is historical state.

The correct system had to track two different lineages at once:

1. **continuous estimator state** — the selected continuous OD solution carried into the next historical fit as its prior center;
2. **discrete proposal state** — a persistent maneuver-proposal lease that evolves through withdrawals, vacancies, challenger margins, and confirmation streaks.

Those two lineages have different reset rules and must remain consistent across current fit, timeline replay, deletion studies, serialized artifacts, and fresh-process audit.

That is the difficulty mechanism to remember.

Do **not** copy the orbit domain, proposal-lease vocabulary, file names, or exact state machine into another task. Reuse the engineering pattern.

---

# 1. Final task snapshot

The final system was a synthetic but realistic offline orbit-determination/replay package.

Its public surface included:
- a current nonlinear orbit fit;
- maneuver-hypothesis family selection;
- observation publication history;
- station/reference-frame publication history;
- maneuver-candidate publication history;
- historical knowledge cuts;
- model-family information/covariance;
- prediction products;
- selected-model influence;
- nonlinear arc jackknife;
- historical timeline replay;
- fresh-process audit.

The core starter was already substantial and runnable.

That mattered. The task was a **repair/integration problem**, not a greenfield implementation problem.

The final version intentionally pre-fixed many peripheral defects that earlier agents had been using as an easy checklist. The starter was therefore wrong mainly in one coherent cross-process architectural model rather than in a dozen obvious one-line bugs.

---

# 2. Final observed calibration

The accepted version landed at:

```text
Easiness:   1 / 3
Difficulty: 6 / 8
```

This is a strong benchmark shape.

It is not necessary to target exactly 6/8. The useful general target remains:

```text
Easiness:   0–1 / 3
Difficulty: 1–6 / 8
```

A healthy middle may often be 3–5/8, but once every pipeline passes, **freeze the task**. Do not make post-hoc edits just to chase a prettier solve count.

The final difficulty result also showed that maximum-effort frontier agents could solve the task with enough sustained work, while medium-effort agents frequently stopped at a coherent near miss.

That is what we want.

---

# 3. The journey: why earlier versions were too easy

## 3.1 Early hardening mistake — many independent bugs

Earlier versions contained defects such as:
- disabled/incorrect J2 behavior;
- dropped range/Doppler correlation;
- incorrect frame-publication precedence;
- wrong state convention at maneuver epochs;
- candidate-history mistakes;
- prior-center handoff problems;
- station-clock design issues;
- family-temperature mistakes;
- candidate-local information mistakes;
- diagonal-only covariance;
- missing prior contribution in influence;
- incomplete jackknife;
- stale/incomplete audit validation.

This looked complex.

It was not difficult enough.

Why?

Because the agents could form this mental model:

```text
read contract
→ inspect every module
→ compare code against explicit rule
→ patch each mismatch
→ generate synthetic checks
→ finish
```

The defects were independent enough that the model never had to revise its architecture.

A 20-file checklist is still a checklist.

---

## 3.2 Documentation distractors did not solve the problem

We experimented with:
- historical incident notes;
- plausible stale hypotheses;
- neutralized filenames;
- less source-shaped equations;
- comments explaining old implementation choices.

Some of this helped briefly.

But stronger models quickly learned:

```text
README ticket notes = non-normative
docs = authoritative
```

Then they read all docs and source anyway.

Worse, loud “legacy” comments sometimes became **negative hints**: the model learned that anything described as historical was exactly what it should distrust.

Lesson:

> **Prose distractors are secondary. The strongest distractor is usually a coherent working architecture.**

Do not expect wording alone to turn 3/3 into 0–1/3 when the underlying repair is still a finite local checklist.

---

## 3.3 First architectural hardening — station-balanced support board

The next attempt introduced a proposal/refinement boundary.

Every open maneuver hypothesis received a cheap network-support score. Only the best proposals entered expensive nonlinear OD.

The intended near miss was:
- correct system: every station receives equal influence;
- starter: a dense station effectively dominates the candidate board.

This was better architecturally, but still too easy.

Why?

Because the model could read `support.md`, inspect `screen.py`, replace the local ranking rule, and continue.

The new feature still behaved like:

```text
one public formula
→ one obvious implementation module
→ one local fix
```

It expanded the checklist rather than changing the reasoning graph.

The next hardening had to make candidate selection **stateful**.

---

# 4. The successful hardening: durable proposal state

## 4.1 Instantaneous evidence is not proposal membership

The final task separated:

```text
candidate evidence at one knowledge cut
```

from:

```text
which candidates are currently leased into the nonlinear family
```

A candidate can rank well right now without immediately entering the model family.

Proposal membership evolves historically.

The public state machine includes concepts such as:
- current incumbents;
- candidate withdrawal;
- vacancy filling;
- challenger qualification;
- a required switch margin;
- consecutive confirmation counts;
- at most the allowed replacement behavior per cut.

The exact orbit-specific rules are not the reusable lesson.

The reusable lesson is:

> **Create two legitimate views that are equal on ordinary cases but diverge after history evolves.**

A competent engineer can reasonably write the simpler stateless implementation after testing one clean campaign.

It only becomes wrong after a composed sequence.

---

# 5. The dual-lineage architecture

The winning reasoning graph was:

```text
publication histories
      │
      ├── observation view
      ├── frame view
      └── candidate view
              │
              ▼
      instantaneous evidence
              │
              ▼
      durable proposal lease
              │
              ▼
      nonlinear model family
              │
              ▼
      selected continuous solution
              │
              └── becomes next historical prior
```

But there are really **two state channels**:

```text
A. continuous numerical lineage
   selected continuous solution
   → next cut prior center

B. discrete decision lineage
   proposal lease
   → next cut incumbent/challenger state
```

This is much harder than a single replay variable because a correct implementation must know:
- what is carried;
- what is recomputed;
- what is reset;
- what is historical;
- what is current-only;
- which artifacts prove each state.

---

# 6. The strongest asymmetry: current fit resets one lineage but not the other

A particularly useful hardening technique is an **asymmetric reset**.

In this task:
- historical cuts carry the previous selected continuous solution as the next continuous prior center;
- the standalone current/final fit resets its continuous prior to the manifest prior;
- but current proposal membership still comes from replaying the historical discrete proposal lease.

So:

```text
current continuous prior = reset
current discrete proposal state = historical replay result
```

That is easy to get wrong because “current fit” sounds like one unified state.

A simpler implementation may:
- reset both;
- carry both;
- recompute both;
- reuse a previous family.

All can look locally reasonable.

This is a powerful general pattern for future tasks:

> **Give two state channels different lifecycle/reset rules.**

Examples in other domains might involve:
- data state vs authorization state;
- physical state vs logical ownership;
- deployment state vs compatibility state;
- cache content vs generation identity;
- current configuration vs historical entitlement.

Do not copy the proposal lease itself.

---

# 7. Why the starter near miss was strong

The final starter was not obviously broken.

Its mental model was:

> “At every campaign view, compute the currently best proposals from visible evidence.”

That is professionally plausible.

It can:
- select the same best maneuver as the reference;
- produce quiet residuals;
- produce a believable final orbit;
- pass ordinary current-state checks.

But it fails composed lifecycle behavior because it forgets durable proposal state.

This is a much stronger near miss than:
- `return 0`;
- `f = 0`;
- `previous = None  # BUG`;
- wrong schema version in one obvious line;
- a TODO in the exact target function.

General rule:

> **The starter should be internally coherent under a smaller model of the system.**

The correct solution should require recognizing why that smaller model fails after state evolves.

---

# 8. Make reconstructed state re-enter the lifecycle

One of the most important hardening lessons from this task is:

> **Do not reconstruct history only for reporting. Use the reconstructed state again.**

The final task reused history in multiple consumers.

## Current fit

The current family must be built from the terminal proposal lease, not simply from the final instantaneous top-K ranking.

## Timeline

Each cut must:
- reconstruct visible publications;
- compute evidence;
- advance durable proposal state;
- solve the candidate family;
- carry continuous state separately.

## Jackknife

Deleting an arc is not:

```text
delete rows
→ reuse current proposal family
→ recompute metric
```

It is:

```text
delete that arc from every historical view
→ replay the proposal lifecycle from the beginning
→ rebuild the reduced terminal lease
→ refit the reduced family
→ recompute withheld metrics
```

This is a major difficulty multiplier because the deletion can change historical decisions, not merely final residuals.

## Fresh audit

The auditor must reconstruct semantics from raw campaign inputs and serialized artifacts.

It cannot simply trust:
- producer claims;
- current family membership;
- timeline receipts;
- copied jackknife history.

This makes cross-process agreement load-bearing.

---

# 9. Canonical history receipts were important

A terminal answer alone is often too weak.

The final task serialized the **history that produced the answer**.

For example, model-family artifacts carried proposal history rather than only the final candidate pair.

This prevents a solver from getting lucky:

```text
wrong historical algorithm
→ same terminal pair
→ accidentally passes
```

A good canonical history receipt can include:
- input/view identity;
- previous state identity;
- removed identities;
- admitted identities;
- challenger counters;
- current membership;
- decision provenance.

General lesson:

> **If the history itself is part of the invariant, verify the history—not only the endpoint.**

But every field that can fail reward must be publicly defined.

---

# 10. The most important Run-Audit lesson: a 14/17 failure exposed an authoring defect

This task produced an extremely instructive failure.

Two agents:
- found the correct durable lease architecture;
- implemented withdrawal/vacancy/margin/confirmation behavior;
- threaded it through fit, timeline, jackknife, and audit;
- passed 14 of 17 hidden tests.

All three failing tests stopped on the same first-cut assertion:

```text
challenger_streaks == {}
```

versus:

```text
challenger_streaks == {"HYP...": 0}
```

Everything important about lease membership already matched.

The difference had no effect on the observed membership in those cases.

That was the critical signal:

> **Three binary failures were not evidence of three hard mistakes. They were one specification/serialization ambiguity repeated three times.**

A failing agent had read the contract reasonably: the public replay text described the initial lease separately and placed challenger rules under later cuts.

The verifier/reference still expected first-cut challenger streak entries.

This is exactly the situation Run Audit is designed to catch.

---

# 11. Run Audit: `task specification`

The central question is:

> Could a careful expert derive every behavior that can decide reward from the public task surface?

For every strict verifier assertion, ask:

```text
What public sentence or equation makes this required?
```

If you cannot answer, the assertion is unsafe.

## Dangerous signs

- an exact JSON map must contain zero-valued entries but docs only describe meaningful entries;
- a first-step lifecycle rule differs from later-step rules without explicit wording;
- ordering is required but only the set is documented;
- the verifier assumes a schema nuance because the reference naturally emitted it;
- the reference and truth-model share the same private helper;
- a tolerance exists in the manifest but no public rule explains the check;
- an error code or canonical byte order decides reward without being documented.

## The fix

Do **not** weaken the central lifecycle.

Do **not** delete a good historical test.

Instead:
- document the exact reward-deciding boundary;
- or make the verifier accept all contract-legal representations;
- or remove the assertion if it is not semantically important.

This task eventually passed because the public contract and the grading interpretation were brought into alignment without removing the durable-state challenge.

---

# 12. Run Audit: `difficulty crux`

The second major question is:

> Did agents succeed or fail because of the difficulty mechanism described by the task, or because of an incidental blocker?

Your `difficulty_explanation`, starter misconception, reference repair, verifier, and observed near misses should all point to the same idea.

For the successful version, the central crux was:

```text
instantaneous maneuver evidence
≠
durable proposal membership
```

and that discrete lineage had to compose with:
- publication history;
- continuous-prior handoff;
- current-fit reset behavior;
- jackknife deletion replay;
- fresh-process audit.

Healthy failures should miss part of that.

Unhealthy failures look like:
- one undocumented zero field;
- one chmod bit;
- one private path;
- one arbitrary ordering;
- one exact float convention not required by the public math.

If most failures cluster on one peripheral assertion while the hard architecture passes, **fix the task, not the agent**.

---

# 13. Near-miss classification

## Healthy near miss

A healthy near miss:
- follows a plausible professional model;
- passes ordinary cases;
- fails only after a composed history/state transition;
- violates a documented central invariant;
- requires understanding the intended architecture to fix.

Example shape:

```text
current state looks correct
but
historical identity/state is wrong
and that historical state is later reused
```

## Unhealthy near miss

An unhealthy near miss:
- solves the core architecture;
- loses only on an under-specified field;
- fails several tests because the same cosmetic assertion is duplicated;
- would pass after a one-line serialization tweak unrelated to real behavior.

The first-cut `challenger_streaks` problem was an example of a near miss that initially looked difficult but exposed a specification weakness.

## Rule

Always inspect:
- exact passed/failed test counts;
- common root cause;
- whether the failed assertion changes behavior;
- whether the public contract pins it.

Binary reward alone is not enough.

---

# 14. Hardening after Easiness 2/3 or 3/3

When medium-effort agents solve repeatedly:

**Do not immediately add more tests.**

Read trajectories and ask:

1. What did every successful agent read first?
2. What mental model did they all form?
3. Did they list almost identical fixes?
4. Could the problem be described as a finite mismatch checklist?
5. Did they ever have to revise their model?
6. Which system state/view was never needed?
7. What information did their implementation throw away without consequence?
8. Did one helper/formula explain every command?
9. Did they have large timeout headroom?
10. Did self-generated variants still use the same abstraction?

If the answer is “one model explained everything,” then hardening must **change the reasoning graph**.

Good hardening:
- add another legitimate view of the same state;
- add historical identity;
- make reconstructed state feed later operations;
- separate two clocks/identities;
- add lifecycle transitions;
- require an independent replay/audit;
- create asymmetric reset/carry behavior.

Weak hardening:
- add ten independent bugs;
- add more files expressing the same abstraction;
- add more equations to docs;
- add a second CLI that repeats the same logic;
- add obscure terminology;
- reduce timeout.

---

# 15. Easing after 0/8

A 0/8 difficulty result can mean:
- genuinely too hard;
- specification gap;
- verifier overconstraint;
- recurring healthy near miss;
- environment issue;
- timeout;
- reference issue.

Do not ease until you classify the failures.

## If failures are broad conceptual failures

Consider clarifying one relationship in the docs.

## If failures are 99%-correct near misses on a central invariant

The task may already be healthy. Do not automatically remove the invariant.

## If failures cluster on one peripheral assertion

Fix the authoring defect.

## If the rule is public but too hidden across prose

Add a concise connective sentence, not a patch recipe.

## If the rule is missing

Document it explicitly.

General easing rule:

> **Remove incidental constraints before weakening the core invariant.**

---

# 16. Documentation is a difficulty surface

The best version of this task confirmed an important lesson from earlier successful tasks:

> **The implementation can be frozen while documentation controls how directly the model sees the semantic relationship.**

But this only works after the engineering core is genuinely hard.

There are three documentation states:

## Over-explained

The docs become a rewrite recipe.

Agents map each public formula directly to one source line.

Result: Easiness often becomes 3/3.

## Under-specified

A strict verifier rule cannot be derived.

Result: Run Audit `task specification` fails.

## Calibrated

All laws are public, but the agent must connect them across:
- concepts;
- files;
- lifecycle phases;
- process boundaries.

This is the target.

---

# 17. Instruction design

The final instruction style should be:

```text
incident symptom
+ affected public product
+ pointer to authoritative contract
+ end-to-end consistency requirement
+ implementation freedom
```

Do not put the solution in `instruction.md`.

Avoid:
- “fix proposal.py”;
- “carry previous lease_state”;
- “use switch_margin here”;
- named helper functions;
- patch ordering;
- complete algorithm pseudocode.

The contract docs can contain exact semantics.

The instruction should describe **what is broken**, not **how to repair it**.

## Humanization

Humanized means:
- natural incident voice;
- original phrasing;
- domain-specific symptoms;
- varied sentence structure.

It does **not** mean:
- deliberate typos;
- run-on sentences;
- missing punctuation;
- corrupted imperative verbs.

We previously hit a Quality blocker by over-humanizing into broken prose.

Never repeat that.

---

# 18. Similarity strategy

Similarity is not solved by hiding contract rules.

The safest strategy is:
- genuinely different mechanism;
- different operational story;
- different task identity;
- human incident voice;
- non-template structure;
- unique naming;
- unique data/story.

Do not:
- reskin this proposal-lease task;
- copy another approved task and rename entities;
- preserve the same distinctive filenames/phrases;
- change only GUID/tags.

The next task should use a **different core failure mechanism** while keeping the same engineering discipline.

---

# 19. Quality Review lessons

## Difficulty explanation

Write it for a technically literate reviewer who is not a domain specialist.

It must explain:
- the real-world practitioner;
- what makes the repair hard;
- why a plausible wrong model survives ordinary testing;
- how the hidden compositions expose it;
- whether the data are synthetic;
- why the synthetic data are realistic.

Avoid one 80-word jargon sentence.

## Expert time estimate

The final Quality review gave an advisory that 72 hours was implausible relative to:
- the actual reference change size;
- the working starter;
- a 9000-second agent timeout.

Future task metadata should use a credible expert estimate, usually single-digit or low double-digit hours for this style of repair unless the deliverable genuinely justifies more.

Do not use an inflated human estimate as a difficulty signal.

---

# 20. Verifier engineering lessons

A strong verifier must reconstruct semantics rather than trust producer artifacts.

Important checks from the final journey included:
- terminal family receipt comes from the real replayed terminal cut;
- jackknife uses its own reduced replay;
- timeline receipts match reconstruction;
- serialized Jacobian rows are independently recomputed;
- deletion RMS metrics are independently recomputed;
- residual identity columns are validated;
- acceptance/outlier logic does not violate public per-arc floors;
- station clock bounds are enforced;
- candidate count can shrink when fewer candidates are open;
- a station with rows still participates in screening even if the network is small.

General lesson:

> **Every manifest tolerance should correspond to a live verifier assertion, or it should not exist.**

Dead tolerance fields are a warning that the public contract and verifier have drifted.

---

# 21. Independent verification and negative tests

The final repair was stress-tested beyond the working sample.

Useful author-side validation included:
- multiple synthetic campaigns;
- non-zero frame corrections;
- different station networks;
- different anchor station;
- candidate withdrawal/reopen churn;
- real confirmation switches;
- small arcs;
- late publication;
- different numbers of hypotheses/proposal slots;
- artifact tampering;
- repeated fresh-process regeneration.

A particularly strong negative test is:

```text
restore the tempting wrong architecture
```

and verify that the intended central checker catches it.

For this task:

```text
replace durable proposal lease with final instantaneous top-K
```

had to fail as a model-family/history artifact problem.

That proves the verifier is checking the intended crux.

---

# 22. Determinism

Repeat runs should be byte-identical where the public contract expects deterministic artifacts.

Use:
- deterministic synthetic seeds;
- deterministic cut orders;
- deterministic tie-breaking where graded;
- no flaky sleeps;
- no host-dependent concurrency;
- explicit public ordering where exact ordering matters.

If order does not matter semantically, do not overconstrain it.

One final task note was that admitted/removed candidate ordering was not fully pinned in the docs. In future tasks, either:
- define canonical ordering publicly; or
- grade as a set.

Do not let generator and auditor sharing the same private ordering convention hide ambiguity.

---

# 23. Anti-cheat discipline

Difficulty must not rely on:
- hidden tests being readable;
- reward files being editable;
- solution directories being exposed;
- accidental permissions;
- timeout behavior.

Keep:
- separate verifier environment;
- sealed tests;
- unprivileged submitted code;
- binary reward;
- independent semantic recomputation.

The adversarial trial on the accepted task received reward 0 and could not bypass the verifier.

That is the correct anti-cheat posture.

---

# 24. The full future-task workflow

## Phase 1 — idea

Define:
- professional failure mode;
- central invariant;
- tempting smaller model;
- second state/view/history that invalidates the smaller model.

Do this before writing tests.

## Phase 2 — public contract

Document every reward-deciding law.

Separate:
- instruction = incident/outcome;
- docs = exact semantics.

## Phase 3 — reference

Build one general correct implementation.

Verify it on multiple synthetic campaigns.

## Phase 4 — starter near miss

Encode a coherent smaller model.

Prefer:
- production-looking code;
- ordinary cases working;
- no BUG/FIXME breadcrumbs.

## Phase 5 — verifier

Independently reconstruct:
- state;
- history;
- artifacts;
- cross-process consistency.

Add tests that compose public rules.

## Phase 6 — deliberate mutants

Create author-side mutants such as:
- current-state-only;
- stateless history;
- copied producer history;
- wrong reset behavior;
- wrong identity model;
- final-state-correct/history-wrong.

Record which tests each mutant fails.

## Phase 7 — local validation

Always run:
- oracle/reference;
- no-change baseline;
- syntax/build;
- permissions;
- ZIP integrity.

## Phase 8 — probes

Read trajectories, not just rewards.

## Phase 9 — calibration

If too easy:
- change reasoning graph.

If too hard:
- classify failures first.

If Run Audit fails:
- fix the exact spec/crux issue surgically.

## Phase 10 — freeze

Once every gate passes, do not touch the task.

---

# 25. Pipeline response table

| Pipeline result | Interpretation | Recommended action |
|---|---|---|
| Similarity fail | identity/prose/mechanism overlap | Change identity/voice first; do not touch difficulty |
| Reference fail | packaging/reference/verifier defect | Fix validity only |
| Quality one blocker | localized authoring problem | Surgical fix only |
| Anti-cheat fail | verifier trusts incidental behavior | Strengthen semantic verification |
| Easiness 3/3 | one simple model explains task | Change reasoning graph |
| Easiness 2/3 | close but still easy | Study successful common shortcut |
| Easiness 0–1/3 | hard enough for full probe | Freeze core; proceed |
| Difficulty 7–8/8 | too easy at max effort | Add orthogonal state/view/history |
| Difficulty 1–6/8 | accepted band | Do not change difficulty |
| Difficulty 0/8 | classify before easing | Inspect exact test counts/root causes |
| Run Audit task-spec fail | hidden/ambiguous reward rule | Make rule public or loosen verifier |
| Run Audit crux fail | failures not caused by intended challenge | Realign starter/tests/metadata |
| Many 99%-correct failures on one field | likely authoring defect | Fix field/spec, not core difficulty |

---

# 26. A four-question Run-Audit preflight

Before uploading, for every important failing mutant or expected near miss, write:

```text
failure:
public rule:
why central:
why professional:
```

Example abstractly:

```text
failure:
current result is correct but historical membership was recomputed

public rule:
membership is durable across cuts and changes only through the documented transition

why central:
that durable lineage is the task's main invariant

why professional:
real downstream consumers reopen historical state and must reproduce the decision path
```

If you cannot fill all four, the failure probably should not decide reward.

---

# 27. The "one assertion dominates" test

Group all failed trials by their first meaningful verifier failure.

If many otherwise-correct agents all die on:

```text
the same exact JSON field
```

ask whether the task is actually hard there.

Check:
- is the field behaviorally meaningful?
- is it fully public?
- does it belong to the crux?
- would a professional care?
- does fixing it require the intended reasoning?

If not, it is an authoring defect.

This lesson was directly demonstrated by the first-cut challenger-streak failure.

---

# 28. What specifically made this task pass

The final success was not caused by:
- more jargon;
- more files;
- more formulas;
- smaller tolerances;
- bigger timeout;
- more random defects.

It passed because the task finally required the model to distinguish:

```text
instantaneous evidence
from
durable proposal identity
```

while also preserving:

```text
continuous numerical handoff state
```

and then reusing those histories through:
- current fit;
- historical replay;
- deletion replay;
- independent audit.

That gave the system multiple legitimate state views that only one global model could reconcile.

---

# 29. What not to copy into the next task

Do not reskin:
- maneuver hypotheses;
- station-balanced screening;
- proposal leases;
- orbit determination;
- knowledge cuts with the same semantics;
- jackknife as the same historical replay trick;
- the exact JSON receipt model.

Instead ask:

> What different professional system has two or more legitimate truths that are equal on the common path but diverge after history, restart, ownership change, recovery, compaction, migration, or partial transition?

Possible abstract directions:
- durable authorization vs current configuration;
- resource identity vs current placement;
- semantic schema identity vs physical storage layout;
- model version eligibility vs current score;
- transaction ownership vs current row content;
- hardware calibration identity vs current register values;
- compiler symbol identity vs final code placement;
- network route entitlement vs current topology.

Choose a mechanism natural to the new domain.

---

# 30. Reusable design principles from this task

1. **A long checklist is not deep reasoning.**
2. **Pre-fix peripheral bugs once they become agent breadcrumbs.**
3. **Use one coherent wrong architecture.**
4. **Separate current evidence from historical identity/state.**
5. **Carry multiple state channels with different lifecycle rules.**
6. **Use asymmetric reset/carry behavior.**
7. **Make reconstructed history feed later operations.**
8. **Verify history, not only terminal state.**
9. **Require independent fresh-process reconstruction.**
10. **Use synthetic hidden cases to compose public rules, never to introduce private laws.**
11. **Read exact test counts and root causes.**
12. **A 14/17 result can be either excellent difficulty or a spec bug—inspect why.**
13. **Run Audit task specification and difficulty crux must shape design before probes.**
14. **Documentation controls exposure; it must never hide reward-deciding laws.**
15. **Humanized instruction should be natural, not broken.**
16. **Quality metadata must remain plausible and current.**
17. **Anti-cheat should be semantic, not incidental.**
18. **Once calibrated and all gates pass, freeze.**

---

# 31. Checklist for the third task

## Architecture
- [ ] One coherent global invariant.
- [ ] At least two distinct legitimate state views.
- [ ] At least one historical/lifecycle dimension.
- [ ] Reconstructed state is consumed later.
- [ ] At least one process/restart boundary.
- [ ] An independent audit/reconstruction path.
- [ ] Starter's wrong model works on the common path.
- [ ] Hidden cases compose public operations.

## Starter
- [ ] Substantial and runnable.
- [ ] No obvious TODO/BUG markers.
- [ ] Peripheral infrastructure already works.
- [ ] Wrong behavior is coordinated around one misconception.
- [ ] Reference is a repair, not a total rewrite.

## Instruction
- [ ] Incident/outcome focused.
- [ ] Short and human.
- [ ] No patch locations/functions.
- [ ] Points to public contract.
- [ ] No deliberate grammar damage.
- [ ] Unique voice/mechanism.

## Contract
- [ ] Every reward-deciding rule public.
- [ ] Exact schemas public where exactness matters.
- [ ] Initial-state semantics public.
- [ ] Transition semantics public.
- [ ] Reset/carry boundaries public.
- [ ] Ordering public if graded.
- [ ] Tolerances public if graded.
- [ ] Error precedence public if graded.

## Verifier
- [ ] Separate environment.
- [ ] Re-derives semantics.
- [ ] Does not trust producer receipts.
- [ ] Tests terminal state and history where relevant.
- [ ] Every manifest tolerance is live.
- [ ] Deliberate wrong architecture fails.
- [ ] Contract-legal alternative implementations pass.

## Calibration
- [ ] Read successful and failing trajectories.
- [ ] Group failures by root cause.
- [ ] Check whether one assertion dominates.
- [ ] Identify healthy vs unhealthy near misses.
- [ ] Do not tune using timeout.
- [ ] Do not hide rules to force 0/3.

## Run Audit
- [ ] Every strict assertion quotable from public docs.
- [ ] Difficulty explanation names the tested crux.
- [ ] Failed agents fail on that crux.
- [ ] No peripheral convention dominates failures.
- [ ] Synthetic data described as synthetic and realistic.
- [ ] Practitioner/real-world motivation clear.

## Release
- [ ] Oracle = 1.
- [ ] NOP = 0.
- [ ] Quality all blockers green.
- [ ] Anti-cheat green.
- [ ] Easiness 0–1/3.
- [ ] Difficulty 1–6/8.
- [ ] Run Audit green.
- [ ] ZIP integrity.
- [ ] Executable modes.
- [ ] No caches/temporary artifacts.
- [ ] Freeze after pass.

---

# 32. Final operating principle

The most reusable sentence from this entire journey is:

> **A benchmark becomes genuinely hard when a plausible local model remains convincing after ordinary testing, but fails once several public truths must stay consistent across history, identity, process boundaries, and later reuse.**

The model should not fail because information is missing.

The model should fail because it forms a reasonable but incomplete theory of the system.

The verifier should prove that incompleteness through realistic composed behavior.

And when a near-correct agent fails only because the author forgot to specify one exact convention, fix the task instead of calling that difficulty.

That is the engineering discipline to carry into Task 3.
