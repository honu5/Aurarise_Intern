# Context 2 — Terminal-Bench Science: Calibration Timeline
## Trajectory-driven difficulty engineering, oracle-grade verification, and the quality lessons from a near-complete pipeline run

**Prepared:** 2026-10-18  
**Primary case:** `turing/calibration-timeline` — physical sciences / instrument calibration and uncertainty  
**Frozen case-study artifact:** `calibration-timeline-V24-schema-1.4-script-validation.zip`  
**Audience:** Future task authors, scientific-computing experts, verifier engineers, and new ChatGPT sessions.  
**Purpose:** Reuse the **engineering method**, not the task idea or code. This document is a self-contained guide for creating difficult, fair, independently verifiable engineering benchmarks and getting them through the full review process.

> **Central rule: Make the model's plausible mental model incomplete, not the public specification incomplete. The oracle must always be correct; the verifier must detect both false acceptances and false rejections.**

---

# 0. Read this first: exact outcomes and the necessary qualification

This case accomplished a strong **difficulty-gate result**, but it must not be misrepresented as unconditional final approval.

| Gate / observation | Recorded result | What this establishes |
|---|---|---|
| V24 script validation | **PASS**, run `#85386`, 2026-10-16 | New schema 1.4 and packaging passed platform static checks. |
| Earlier automated quality review | **PASS**, review `#456448`, 2026-10-15 | The then-reviewed quality dimensions passed. **It was an earlier review, not proof that all later V24 changes passed the last review.** |
| V24 oracle verification | **3/3 trials, 152/152 tests each**, run `#85432` | The submitted reference implementation produced all expected results in those evaluated trials. |
| V24 cheat trial | **Reward 0**, validation `#85481` | The evaluated adversarial submission did not obtain reward. It does not prove perfect anti-cheat security against all strategies. |
| V24 Pass@1: GPT-6-Sol | **Reward 0; 150/152 passed, 2 failed** | One fresh evaluated model failed the binary task. |
| V24 Pass@1: Claude Opus 5.5 | **Reward 0; 151/152 passed, 1 failed** | The other fresh evaluated model failed the binary task. |
| V24 `pass5RewardValidation` | **PASS**, run `#85996` | The difficulty/reward validation gate accepted the two reward-zero rollouts. |
| **Later post-evaluation auto review** | **FAIL, score 3.5**, review `#463261`, 2026-10-16 | **Task Clarity, Test Accuracy, and Requirement Coverage failed.** This means the final quality status was **not** a clean all-gates approval. |

**Do not merge these into a fictional “everything passed” claim.** The user sought discretionary manual continuation without rerunning the evaluation; no subsequent acceptance decision was supplied in this case. The correct status is **difficulty success plus unresolved final-review defects**.

**Important interpretation of the model outcomes:** Both agents were close to the oracle. The decisive common failure was the **`as_of`-only reconciliation discrepancy classification**, where the public contract did not uniquely specify the grader's meaning of `audit_report`. That is a *fairness/specification boundary*, not automatically evidence of a profound scientific reasoning failure. GPT-6 also missed a separate report-reading-ID/provenance consistency check that is a more substantive disk-integrity implementation gap. The final reviewer explicitly noticed this distinction. A future task must not engineer its success around an ambiguous one-label trap.

**Winning practice worth preserving:** the platform difficulty check accepted two valid reward-zero runs; the scientific oracle remained stable; most technical infrastructure passed. **Corrective practice worth adding:** stress-test the specification *and* verifier against multiple defensible implementations, and adversarially corrupt all required disk artifacts before calling the task reviewer-ready.

---

# 1. Authority and source precedence for a new session

Apply the following in order:

1. **Current project/platform instructions and current task-template schema**: authoritative. Platform rules may change.
2. **Actual task files and current pipeline output**: concrete evidence for this submission. A review from an earlier version does not apply automatically to a new ZIP.
3. **Independent scientific/semantic reference and test evidence**, including observed oracle runs and negative-control experiments.
4. **This Context 2**: the calibration-timeline-specific engineering lessons and final-review postmortem.
5. `context_18.md`, `context_hardening_and_easing_2.md`, `Context_General.md`, `context_heads_recommendation.md`, `context_of_hardening.md`, and related prior context files: general process lessons; they may concern **different projects and different pass bands**.
6. Previous successfully evaluated ZIPs: historical process evidence, **not source templates to clone or merely rename**.

Never adopt a prior project's metadata, threshold, author attribution, time budget, success band, or directory layout without checking the present platform contract.

**Five operating maxims:**

- **Harden what the model already solves; preserve substantive failures.**
- **One named blocking gate → smallest relevant repair surface; freeze everything else.**
- **Hidden tests are legitimate; hidden behavioral laws are not.**
- **A reward-zero near miss is healthy only if an independently reasonable implementation could not pass by interpreting the documented contract differently.**
- **Once a *complete* current-version pipeline is green, freeze the exact artifact, hash it, and stop polishing.**

---

# 2. What the task actually was

`calibration-timeline` presented an imperfect Python 3.13, standard-library-only laboratory pipeline. It consumed a manifest of dated readings, certificates, maintenance operations, temperature observations, reference standards, and optional correction/uncertainty ledgers. It had to create several mutually consistent views of measurement truth:

```text
physical readings + effective-time scientific models
    + knowledge-time ledger revisions
    + selected reference standards
    + robust sample-local residual fits
    + correlated uncertainty and traceability
                       |
                       v
             one-cutoff reconstruction
             ordered points + covariance
             trace/residual/budget/thermal evidence
                       |
             +---------+---------+
             |                   |
          multi-cutoff audit   multi-cutoff release
             |                   |
             +---------+---------+
                       |
       fresh-process reconciliation against
       the *actual* supplied report/evidence/audit files
                       |
             canonical discrepancy ledger
```

The required commands were reconstruction, audit, release matrix, reconciliation, and a self-check. They ran as collected source artifacts in a separate verifier environment. The solution could not assume it owned or could overwrite the verifier's fixtures, tests, reward output, or persistent working directory.

The full correct system had to distinguish:

- **Measurement time** (`measured_at`, effective intervals) from **knowledge time** (`known_at`, evaluation cutoff).
- The physical value of a reading from its **uncertainty**.
- Nominal reference values from **reference residuals**.
- One reference's identifier from the **shared ancestors** of its traceability graph.
- **Diagnostic fit variance** from physically propagated **reported covariance**.
- A locally plausible reconstruction from **multi-cutoff audit/release consistency**.
- A correct recomputation from an **honest validation of the on-disk artifacts actually supplied for reconciliation**.

These are distinct legitimate representations. Difficulty arose when the solver needed one coherent system to make all of them agree.

## 2.1 Starter philosophy

The starter had realistic but incomplete code across `/app/calibration_lab/{fit,pipeline,corrections,ledger,release}` and `/app/tools`. Earlier evaluated models could inspect policies, rewrite defective modules, construct private smoke tests, and recover functioning scientific behavior in minutes. The winning difficulty changes were therefore **not** simply adding another obvious bug; they expanded the number of independently evolving truths the repair had to account for.

A useful starter should:

- Look like a maintainable, plausible production codebase, not an intentionally impossible toy.
- Contain several local strategies that work on public/simple examples.
- Be structurally inspectable, buildable, and safe to execute.
- Place central invariants across components with different responsibilities.
- Never assert a false normative policy. A flawed implementation can be a distractor; a lying authoritative specification is an invalid trap.
- Leave enough real machinery for a competent expert to solve the task within the declared workload.

---

# 3. The observed revision ladder: what made difficulty move

The exact revision numbers are local history, not a template. The lesson is the **sequence of abstraction changes**.

| Stage | Nature of change | Observation / reusable lesson |
|---|---|---|
| Early calibration versions | Temporal visibility, certificate precedence, temperature interpolation, correction order, Huber fit, covariance, audit/release/reconciliation. | Complex prose and modules alone were not enough to defeat strong solvers. |
| V11–V13 | Shared reference-standard modes, public/hidden coverage, careful policy and validator repairs. | V13 passed important gates but GPT-6 solved the 39-test package. A solver could still reconstruct the entire mathematical model. |
| V14 | **Off-diagonal covariance between modes** with cutoff revisions and signed interactions. | Increased coupling. Prior agent code failed new cases on replay, which was helpful evidence but not proof of fresh-model failure. |
| V15–V19 | Minimal reviewer fixes: runnable mode-pair tests, honest docstrings, independent uncertainty budgets, fixed cutoff identity, execution contract, Unix LF shebang. | Surgical repair preserved scientific checks. Local success does not replace platform validation. |
| V20 | **Signed, multi-parent reference traceability graph** and shared primitive ancestry. | The old “each reference row has independent value error” model became incomplete. Nine new traceability cases; previous saved submissions failed eight of nine on replay. |
| V21 | Fixture extension and reward-script packaging repairs. | Hardness is irrelevant if script validation rejects the package. Preserve exact scientific files. |
| V22 | **Uncertainty in transfer coefficients**, propagated by first-order derivatives through the graph. | The solver must now propagate uncertainty in the *map* as well as in source values. Tests rose to 64. |
| V23 | **Shared certificate gain/offset modes plus certificate-to-reference-standard covariance**; independent robust cases and 24 disk-integrity variants. | Scientific complexity coupled with process-artifact integrity; verifier expanded to **152 test cases**. |
| V24 | New schema 1.4 `task.toml` only. | Script validation, 3/3 oracle, anti-cheat, two reward-zero fresh evaluations, and pass5 reward validation succeeded. |
| Final review #463261 | 3.5 due to ambiguous reconciliation discrepancy labels, incomplete evidence tamper detection, untested write paths, and scale coverage. | **A low solve rate cannot substitute for a fair public contract and a sound verifier.** |

**Note on comparisons:** Some earlier pipeline dashboards displayed old 48-test runs even after newer 57-/64-test revisions existed. Always compare *package hash/version*, exact test count, model roster, and evaluation timestamp before drawing a difficulty conclusion.

---

# 4. Engineering hardness: change the necessary mental model

## 4.1 Why “add more tests” was insufficient

A model that understands an abstraction will usually solve all additional cases that exercise only that same abstraction:

```text
A model can fit each sample independently
  → more windows do not change its model.
A model knows shared named uncertainty modes
  → more modes do not introduce a new dependency type.
A model recognizes graph ancestry
  → more graph nodes are not fundamentally harder.
A model regenerates expected artifacts on demand
  → more audit cutoffs may still leave disk-input honesty unchecked.
```

An actual hardening should invalidate a *plausible, complete-looking shortcut*, while retaining enough correct behavior that many simple cases still work.

## 4.2 Orthogonal truth addition

The sequence that increased depth was:

```text
independent reading errors
   → common named standard modes
   → off-diagonal mode covariance
   → multi-parent shared primitive ancestry
   → uncertainty in the transfer coefficients themselves
   → shared certificate parameters and cross-family covariance
   → sample-local robust fitting on those marginal uncertainties
   → independent cross-cutoff history and actual disk-integrity validation
```

Every arrow introduces a state distinction that the previous model could not express. The dependencies are **composed**, not merely present next to each other.

This is the general recipe for other domains:

1. Identify what all successful agents seem to represent as a single state/object.
2. Identify another real actor, identity, history, uncertainty, or data plane that cannot be derived from that state alone.
3. Make that extra plane visible and normatively specified.
4. Build an oracle that composes the planes consistently.
5. Test the composition at multiple lifecycle stages and process boundaries.
6. Design public, simple examples where the old model appears reasonable, and sealed examples where the difference is decisive.
7. Prove the difference numerically/logically with an independent comparator.

Potential orthogonal planes in **other** domains: logical identity versus physical allocation; committed state versus materialized state; effective time versus knowledge time; online state versus replayed state; shared uncertainty versus local uncertainty; authorization state versus cached capabilities; compiler source identity versus relocated runtime addresses; resource ownership versus transaction history.

## 4.3 Hardness by interaction, not novelty theater

Good difficulty:

- Signed paths that cancel or reinforce **before** squaring.
- One late revision that changes uncertainties without changing nominal values.
- A covariance term whose sign depends on whether the quantity is a residual or a final reported measurement.
- A robust fit whose weights change when a shared latent mode changes marginal reference variance.
- An audit that is correct only if each cutoff is reconstructed from exactly its own visible ledger state.
- A reconciliation process that cannot silently regenerate and discard inconsistent supplied disk evidence.

Bad difficulty:

- Arbitrarily obscure wording or secret verifier-only equations.
- Repeating the same assertion 50 times and calling it 50 distinct conceptual checks.
- Reducing timeouts below the reference's robust runtime.
- Increasing floating-point precision until reasonable solutions fail due to numerics.
- Hiding a filename, tie-breaker, identifier spelling, or output tag that drives binary reward.
- Deliberately introducing false policy text to mislead the agent.
- Stale environment caches, inaccessible dependencies, or reward-file side effects.

**Decision criterion:** Can a domain expert state the intended failure as a genuine invariant violation without pointing to a mysterious test-only detail? If not, redesign the case.

---

# 5. Scientific complexity patterns that worked

These formulas describe the **case study's documented mathematics**, not rules to copy into another task.

## 5.1 Explicit physics as a foundation

The pre-drift calibrated response was defined by

```text
u = (R - d E)/E - k (T_corrected - T_reference)
P = F * (g*u + o) + D
reported_sample = P_sample - fitted_reference_residual_intercept
```

Here `R` is corrected readout, `E` exposure, `d` dark rate, `k` thermal coefficient, `(g,o)` certificate gain/offset, and `(F,D)` maintenance affine. Scope-layer correction affines apply in a stated noncommuting order. The correct fit must select only eligible references at that cutoff.

**Why it matters:** An agent can get the nominal calibrated value approximately correct while mishandling covariance, sensitivities, revision visibility, or artefact provenance. Good scientific tasks independently check both the point estimate and each uncertainty channel.

## 5.2 Robust estimation was a coupling point

The case used a sample-local intercept-and-slope fit with Huber residual weights, a fixed Huber constant (1.345), a finite eight-solve limit counting the initial inverse-variance solve, and a documented terminal-weight convention. With multiple discrepant references:

- The marginal uncertainty of each reference affects its standardised residual.
- The standardised residual determines the Huber weight.
- Those final **sample-local** weights define the influence of every selected reference.
- Reference influence affects propagated common-mode uncertainty, covariance, and audit values.

A tempting near miss is to use opening inverse-variance weights for covariance after using Huber weights for the fitted intercept, or to save weights computed *after* the final allowed solve. Both can look correct on easy cases.

**Test design:** Use separate sample times with overlapping peers whose local terminal weights differ. Validate residuals, fit output, final sensitivities, budget channels, and cross-sample covariance. Include a simple exact two-peer case as a correct-control anchor and a five-reference outlier case as the discriminating test.

## 5.3 Signed multi-parent graph with shared primitive ancestry

At a knowledge cutoff `T`, derive a standard from local data and cutoff-visible parent edges:

```text
N_i = value_i + sum_j c_ij * N_j
E_i = epsilon_i + sum_j c_ij * E_j
```

A primitive ancestry matrix `B` collects all signed path products, including the length-zero identity path. Correct covariance between two standards is

```text
Cov(E_i, E_j) = sum_k B[i,k] * B[j,k] * sigma_k^2
```

This **cannot** be obtained by treating each resolved reference ID as an independent error. In a diamond graph, the same ancestor may arrive via two distinct paths. Their signed coefficients must add *before squaring*. Zero edges can retract a dependency; equal-knowledge-time revisions obey documented row order.

**Test cases:** diamond/reconverging DAG; disjoint graph; shared ancestor across instruments; negative edge; exact cancellation; edge retraction; known-at revision changing historical state; equal-time row-order revision; duplicate reference readings sharing one standard ID; absent-versus-empty ledger semantics.

## 5.4 Uncertain transfer coefficients — propagate errors in the model itself

For a transfer coefficient carrying zero-mean mode `z_g`, the documented first-order sensitivity was

```text
D[i,g] = sum_j (c_ij * D[j,g] + a_ijg * N_j)
```

The derivative uses the **resolved parent nominal** `N_j`, not only the parent's direct CSV value. Products of multiple stochastic deviations are dropped under first-order linearization. Modes may be shared across edges; the sum must precede covariance construction.

**Why it was hard:** A solver that implemented correct nominal graph resolution still missed uncertainty introduced by the transfer itself. Covariance and robust fit weights both changed, while nominal values could remain identical.

**Test cases:** same mode on two edges; opposite signs; equal-time revision; zero sensitivity disablement; multi-level parent with nontrivial `N_j`; cross-instrument covariance; revised mode variance; mode-ID namespace collision; no-ledger backward compatibility.

## 5.5 Shared certificate parameters and cross-family covariance

The next orthogonal plane introduced stochastic errors in certificate gain and offset. The sensitivity at reading `r` was

```text
A[r,c] = F[r] * (u[r]*gain_sensitivity + offset_sensitivity)
```

For a sample `a` with fitted reference sensitivities `h[a,r]`:

```text
K[a,c] = A[a,c] - sum_r h[a,r] * A[r,c]
```

A certificate/standard covariance has **different signs** in two places:

- A reference residual is measured value **minus** known nominal standard value: the cross term in its marginal uncertainty is **negative twice** the coefficient product.
- A final reported sample has positive standard-value influence after subtracting fitted residual drift: the cross covariance includes `K[a,c]*L[b,s] + L[a,s]*K[b,c]` with the signed given covariance.

These terms feed back into the Huber fit and the final report. The covariance ledgers must describe valid positive-semidefinite matrices. Correct science requires avoiding double-counting between diagnostic and physical variance channels.

**Strong tests:** simultaneous gain+offset perturbation; negative cross covariance; outlier-sensitive peer weights; two instruments with disjoint reference-reading IDs; exact nominal equality but unequal covariance; variance revision at later knowledge cutoff; complete cross-sample covariance matrix; sample-local versus reused global fit weights.

## 5.6 Numerical conditioning and independent ground truth

A sophisticated scientific task still needs predictable numerical behavior:

- Derive analytic limiting cases (zero uncertainty, symmetric references, zero residual, equal signed cancellation).
- Use high-precision `Decimal`, symbolic derivations, exact fractions, or independently structured algorithms for expected values.
- Do **not** use the same oracle helper from inside the verifier comparator. Ideally use a mathematically different formulation.
- Compare units, signs, covariance symmetry, positive-semidefiniteness where required, and diagonal/budget consistency.
- Calibrate tolerances on correct implementation across realistic cases; show tolerance headroom against nearby wrong conventions.
- Avoid asserting more precision than the reference arithmetic/conditioning can support.
- Include a **positive correct comparator executed by the real grader**, not only a negative test that rejects one method.

**Case-specific subtlety:** The reference-drift diagnostic inverse-normal variance may differ from physically propagated `total_variance` after finite robust iterations. Equating them merely because both are called “variance” is a classic near miss; the policy must define the difference and the tests must compute both independently.

---

# 6. Design tests by invariant families, not by test count

The final case executed **152 parameterized pytest cases in seven `test_*.py` modules**. Earlier stages had 39, 48, 57 and 64. A large suite helped expose different mechanisms, but **152 is not a magic approval threshold**, and it did not prevent the later 3.5 reviewer failure. Coverage is about the *set of behaviors whose correctness is established*, not the number printed by pytest.

## 6.1 The recommended test portfolio

| Family | What it proves | Useful positive / negative pair |
|---|---|---|
| Interfaces and schemas | Required CLI exit, stdout, output files, parsed contracts | Correct output; missing/extra field; invalid type; wrong `as_of`; wrong point order |
| Temporal eligibility | Correct measured-time and knowledge-time selection | Before/at/after cutoff; half-open endpoints; late revision; equal-time tie |
| Scientific core | Correct nominal transform, drift correction, certificate/thermal signs | Analytically solvable simple case; noncommuting layered corrections |
| Robust fit | Correct local peer window, Huber iterations, terminal sensitivity | Two exact peers; 5–8 outlying references with two sample times |
| Independent uncertainty | Primitive/mode covariance and diagnostics | Shared vs independent readings; signed cancellation and positive correlation |
| Coupled inverse/graph reasoning | The old local-state abstraction fails | Diamond ancestry; shared coefficient errors; cross-family covariance |
| Historical products | Every cutoff recomputed independently | Late revision changes earlier measurement's *later report* while not rewriting earlier cutoff |
| Disk reconciliation | Exact supplied disk bytes have been validated | Clean report/evidence/audit; individually and jointly tampered artifacts |
| Resource boundary | Program meets explicitly advertised capacities | Largest supported observations/cutoffs/peers under stated clock/memory |
| Filesystem/network hygiene | Submitted process cannot write/read outside declared boundaries | Legitimate output/scratch writes; undeclared writes inside/outside staging |
| Anti-cheat / trust boundary | Agent cannot influence grader-owned reference or reward | Attempt to replace reward, import verifier code, leak fixtures, forge known public answer |
| Packaging / install | Task runs in platform image and collected files resolve | Script shebang, executable mode, supported extension, Docker fixture rehydration |

Build the minimum set of tests that proves each family, then add *composed* cases that cover interactions the simple tests cannot.

## 6.2 A useful layered test architecture

```text
Layer 0 — static package checks
  schema, paths, imports, exact files, shell/TOML syntax, fixture format

Layer 1 — public analytical anchors
  transparent data, simple known results, correct controls

Layer 2 — independent numerical/unit reference
  high-precision oracle-independent reference computation

Layer 3 — sealed composed cases
  multi-module science + time revision + covariance + audit/release

Layer 4 — disk integrity and security mutation tests
  broken inputs, forged artifacts, corrupted/missing required evidence

Layer 5 — scale/resource and determinism
  512 observations / 16 cutoffs / 64 peers if contract advertises them

Layer 6 — scored full protocol
  isolated submitted process, exact output schemas, bounded run, binary reward
```

An implementation passing Layer 1 is not automatically sufficient for Layer 3. Similarly, oracle success in Layer 3 is insufficient if the oracle **and the verifier** share the same bug in Layer 4.

## 6.3 Positive controls and near-miss controls must be paired

For every intended hard distinction, write:

1. A **positive control** where the precise documented solution passes.
2. A **near-miss implementation or mutation** embodying a plausible wrong abstraction.
3. A **separating fixture** that makes both behave differently by a measurable margin.
4. A **documented public rule** that uniquely chooses the correct behavior.
5. A **reference-independent expected result** for the separating fixture.
6. A **review of near-miss legitimacy**: Was the failed implementation wrong on the public law, or merely different on an unspecified convention?

Example:

```text
Documented law: covariance comes from signed shared ancestry.
Near miss: sum independent variances after graph resolution.
Control: graph with disjoint ancestors (both methods agree).
Separator: diamond with one shared ancestor and opposite path signs.
Oracle-independent expected: sum signed path contributions first,
then compute the variance/covariance from primitive error variables.
```

This is valuable training difficulty because the solver must revise its model, not guess an undocumented output label.

## 6.4 Parameterization: where 100+ tests actually help

Parameterize **semantically meaningful dimensions** rather than raw repeated assertions:

- Number of samples, instruments, and sensors.
- Reference peer selection regime: no eligible, exact, bracket, 3+ window, shared peers.
- Equal/different maintenance epochs.
- Before/at/after knowledge and applicability boundaries.
- Positive, negative, and zero covariance; verified PSD constraints.
- Different revisions selecting the same nominal value but different uncertainty.
- Exact cancellation, partial cancellation, reinforcing signs.
- Shared versus distinct latent IDs across namespaces.
- Report value vs covariance vs uncertainty-budget vs provenance vs digest mutations.
- Single-cutoff vs non-adjacent multi-cutoff changes.
- Data row permutation where ordering is semantically irrelevant versus meaningful row-order ties.
- Small analytical checks versus explicitly supported worst-case input volume.

The tests should not be 60 copies of one numeric assertion with superficial names. Such duplication yields low new coverage and can bias the difficulty interpretation. Parameterization is useful for **systematically varying the reason a solution can be wrong**.

## 6.5 Compound tests and failure diagnosis

It is reasonable to make a **single scientific case** require all of the following at once:

```text
cutoff revision
  + changed inherited graph sensitivities
  + robust fit weight change
  + signed cross-family covariance
  + altered report uncertainty
  + audit and release transitions
  + immutable earlier-cutoff result
```

But independent subtests should localize failures. Do not build a giant opaque assertion that cannot distinguish an error in reference selection from a mismatch in output serialization. The model can fail a compound case; the author should still know **which semantic plane** it failed.

A good verifier separates interface contract validation from scientific assertions and reports the smallest actionable mismatch. Examples: wrong cutoff identity; incorrect selected peer list; wrong residual variance; wrong covariance entry; invalid SHA-256 payload; missing disk-evidence discrepancy.

## 6.6 Exact list equality: powerful but dangerous

If a discrepancy ledger is a **closed vocabulary and set of complete consequences**, exact set/list equality may be correct. However, before using it:

- Define exactly when each label applies.
- Define whether multiple labels may co-occur.
- Define whether one error implies a digest mismatch as well as a semantic difference.
- Define treatment of missing, malformed, duplicated, unknown or unreferenced rows.
- Define precedence/cutoff association and deterministic ordering.
- Include examples at the semantic boundary, not only examples that are obvious.
- Test whether two competent independent implementers reading only the policy would agree on the list.

**This is where the case's final review failed:** both models flagged `audit_report` on an `as_of`-only mutation, while the verifier expected `audit_digest` alone. The rule for that exclusion was not unambiguously public. Simply copying the same `as_of` case 100 times would have made reward zero more robust but the benchmark **less defensible**, not more meaningful.

---

# 7. A must-read postmortem: why the 3.5 final review failed

This is the highest-value correction to incorporate in future work. A difficulty-gate win should survive a second, stricter audit of its specification, tests, and false-acceptance behavior.

## 7.1 Task Clarity: unspecified reconciliation predicates

The policy enumerated `audit_digest`, `audit_report`, `audit_budget`, and `evidence_provenance`, but did not define **exact comparison predicates** for the latter kinds. The verifier internally interpreted an `as_of`-only disk-report change as `audit_digest` without `audit_report`; both fresh model submissions interpreted it as both labels.

Why the reviewer objected:

- A changed report cutoff **plausibly is** a report discrepancy.
- Both independent agents made the same reasonable interpretation.
- The scorer required a narrower, unstated one.
- That particular common model failure therefore did not fairly distinguish superior engineering reasoning.

**Future fix:** Publish a precise reconciliation decision table in the agent-visible policy. Either adopt the strict exact predicates the oracle uses, or change the oracle and tests to a more natural, consistently public classification. Do not defend an otherwise arbitrary distinction purely because it creates a desired low solve rate.

Suggested structure for a *future* public contract (not an assertion about V24):

| Category | Required documented predicate | Important exclusions / combinations |
|---|---|---|
| Audit digest | Whether the supplied audit digest or on-disk report's audit-linked canonical state mismatches the specified expected digest | State which bytes and fields are compared; `as_of` can affect canonical payload |
| Audit report | Exact required equality relation for report fields | Explicitly state whether `as_of` counts, and whether covariance/point identity count |
| Audit budget | Which budget fields are compared and whether order/cutoff IDs matter | Numerical tolerance and missing-row behavior |
| Evidence provenance | Which trace/residual/thermal rows and identities must align | Missing, duplicate, changed temperature, changed calibration ID, malformed row, extra row |

Choose a consistent classification and apply it to the oracle, verifier, docs, and tests. **Never secretly redefine a label in the comparator.**

## 7.2 Test Accuracy: false acceptance of corrupted evidence

The last reviewer performed a separate **tamper experiment**. The staged correct oracle reconciled a clean artifact set with `discrepancies: []`, but it also reconciled the following corrupted states with the same empty ledger:

- Changed a thermal provenance calibration ID to a forged one and increased corrected temperature by **1000°C**.
- Deleted both `trace.jsonl` and `reference_residuals.csv` after restoring provenance.

The verifier's expected comparator shared this limitation. It checked some provenance *presence* conditions but did not fully validate the required data or read the trace and residual-evidence files. Therefore the oracle and verifier could **agree on a wrong clean verdict**.

**Future repair must be test-first and independent:**

1. Enumerate every required input evidence file.
2. Define its parse rules, row counts, order, keys, unique identities, canonical numerical values, and cutoff visibility.
3. Derive expected evidence from raw bundle records independently of the submitted tool.
4. Create a clean positive control and confirm an empty discrepancy ledger.
5. Mutate **every required field**, not merely file presence or reading IDs.
6. Remove each required file; duplicate/reorder rows; replace values with plausible and extreme wrong values.
7. Verify both that the scorer rejects bad evidence and that the oracle itself reports the stipulated discrepancy or contract failure.
8. Re-run the correct oracle on all positive cases; check that the repair does not introduce false rejection.

**Adversarial test question:** "Can I modify something scientifically important on disk without the reconciliation tool noticing?" If yes, the reconciliation requirement is not actually enforced, however many other tests pass.

## 7.3 Requirement Coverage: undeclared writes outside the checked staging area

The runner checked for undeclared files at the top of its internal stage but did not comprehensively enforce the stated prohibition on writing elsewhere. A submission might create an undeclared file in `/tmp` outside that stage without triggering the check.

**Future fix:** Align the claimed execution restriction with the actual sandbox. Prefer isolation enforced by mount/user permissions, private scratch trees, read-only data/code, and separate restricted verifier outputs. If filesystem monitoring is needed, test named writable alternatives and nested subdirectories; do not claim a blanket write restriction based on one relative-path canary. The tests must prove the intended property to the practical extent the operating system provides; otherwise narrow the public requirement to what can actually be enforced.

## 7.4 Requirement Coverage: workload ceiling advertised but not exercised

The instruction promised supported withheld workloads up to **512 readings**, **16 cutoffs**, and **64 eligible references per sample-local fitting window**. The reviewer found executed fixtures with at most **seven readings** and **four cutoffs**, with smaller peer windows. An implementation that simply refused larger valid inputs could still score perfectly.

**Future fix:** Add explicit boundary/stress cases near the contractual maximum:

- 512 readings with realistic reference/sample composition, not 512 unused rows.
- 64 eligible local peer references, including outliers and shared modes.
- 16 cutoffs, some creating different visible revisions, some identical.
- Multiple instruments, combined large covariance and graph effects.
- Timed audit/release and reconstruction within the **per-invocation** limits.
- Test the intended storage/memory envelope, not only wall-clock.
- Include one **correct large positive case** and one **wrong shortcut** (e.g., a solver only handles 7 or 32 rows) that the test provably distinguishes.

Scale tests should be realistic and pass on the target CPUs with headroom; do not use accidental timeouts as an artificial difficulty wall.

## 7.5 Synthesis of the final review

The review also **passed** test-failure attribution, environment adequacy, error-message actionability, false-positive risk (not applicable given no solved rollouts), and trajectory integrity. Its principal criticisms were targeted and reproducible. A new expert must learn from **both** sets of evidence:

```text
Supported:
  model rollouts valid
  oracle 3/3 stable on executed cases
  scientific numerical checks broad
  separate-process security protections largely functioning
  reward-zero difficulty result genuine for the measured roster

Not established / specifically challenged:
  all deciding discrepancy laws public and unambiguous
  all required disk evidence independently verified
  all forbidden writes detected
  full advertised workload exercised
  clean final quality approval of V24
```

**Do not recreate V24's exact late-review weakness in a future task.** Treat its difficulty result as valuable calibration evidence, and its 3.5 review as a red-team report identifying what the next task must do better.

---

# 8. Read model trajectories systematically

The binary reward is the **last** thing to diagnose. Start with the code and observed behavior.

## 8.1 Extract a structured trajectory summary

For every evaluated model record:

```text
model / effort / run ID / package hash / seed if known
valid rollout? token/context stall? timeout? crash? refusal?
what did the model read first?
what global theory of the task did it infer?
which modules or files did it rewrite?
which private tests or stress campaigns did it create?
what shortcuts or approximations did it use?
where did it revise the theory, if anywhere?
which verifier assertions failed? which semantic family?
which exact public rule authorizes those assertions?
which wrong code-level choice generated the failure?
would extra time, clearer policy, or a different state abstraction repair it?
near miss legitimate or convention ambiguity?
```

A good engineering record includes a **failure-cluster table**: each unique invariant on rows, models/trials on columns, with markers for observed mistakes. Record the **earliest causal misconception**, not only the final assertion error.

## 8.2 Group the mistakes into three classes

**A. Already-solved central behavior:** Agents implement correct logic quickly and repeatedly. This is the best candidate for adding an orthogonal real dependency.

**B. Intended substantive failures:** For example, incorrectly treating shared ancestor errors independently, netting the wrong certificate sensitivity, or recomputing audit from the wrong cutoff. **Preserve** these mechanisms while hardening other solved parts.

**C. Incidental / unhealthy failures:** Missing executable, unsupported fixture extension, unspecified discrepancy label, slight rounding difference, inaccurate docstring, broken package schema, stale generated artifact. **Repair** these; they do not measure the intended ability.

If all failures cluster on one awkward representation detail, first test whether that detail is **actually a public semantic invariant**. If not, the low solve rate is suspect.

## 8.3 Replay saved model code carefully

An excellent low-cost diagnostic is to extract the actual code produced by previously successful agents and run it against a newly designed fixture suite. This case did that repeatedly:

- V20's nine traceability checks defeated eight of nine on each older saved submission.
- V22's seven transfer-coefficient cases defeated six of seven on each older saved submission.
- V23's public covariance campaign separated the saved submitted covariance from the updated reference calculation.

This is useful evidence of a **new semantic discriminator**. It is **not equivalent** to a fresh Pass@1 test, because a model given the revised documentation may repair its code. Clearly label these as **old-solution replays** rather than fresh model failures.

## 8.4 Interpret “near miss” correctly

A **healthy near miss**:

- Agent works on the intended problem and implements most requirements.
- It commits to a coherent, plausible but mathematically wrong abstraction.
- The remaining failure follows a public law.
- The oracle and an independent reference agree on the correct outcome.
- The test has enough distance from numerical tolerance ambiguity.
- An expert can explain exactly what extra reasoning was required.

An **unhealthy near miss**:

- Agents mostly solve the science but fail an unstated exact label split.
- One hidden formatting rule, permission, unavailable command, or time limit decides binary reward.
- The verifier rejects a reasonable alternative reading of an underspecified contract.
- The oracle itself accepts modified evidence that it supposedly validates.

**Calibration Timeline's final Pass@1 had both types of signals.** The GPT-6 reading-ID provenance miss was a credible implementation gap. The shared `as_of` label miss was an ambiguous contract boundary noted explicitly by the final reviewer.

---

# 9. Hardening versus easing: decision procedure

## 9.1 If the task is too easy

Do **not** start by adding 40 arbitrary tests.

1. Verify the evaluated run truly used the current package.
2. Inspect every successful model's global abstraction and source diffs.
3. Identify its strongest simplifying assumption or collapsed distinction.
4. Choose a new realistic semantic dependency that invalidates the assumption.
5. Specify that dependency in agent-visible normative documentation.
6. Implement a correct oracle with a mathematically independent comparator.
7. Construct analytic positive and separating negative cases.
8. Compose it with the existing cross-process/cutoff/artifact invariants.
9. Measure old-solution replay failure as a diagnostic.
10. Run full oracle/regression/security/package checks before fresh evaluation.

Good new dependency examples: historical graph identity, correlated uncertainty not expressible as diagonal noise, a second clock or revision plane, transaction materialization state, byte-exact replay with live mutation, nonlinear coupling solved by a discrete/continuous joint constraint.

## 9.2 If the task is too hard or oracle fails

Investigate **which reason**, in this order:

1. **Oracle bug or scientific inconsistency**: fix first; never tune difficulty around a broken reference.
2. **Unspecified convention**: add a precise public statement or remove the scorer's assumption.
3. **Infrastructure blocker**: correct packaging, permissions, runtime budget, resources.
4. **Healthy shared semantic miss**: do not immediately ease it; verify whether it aligns with the central difficulty crux.
5. **Too many independent hard mechanisms**: if no meaningful agent can make progress, consider reducing one peripheral plane or exposing one navigation clue while retaining the key crux.

An intended difficulty barrier can be preserved while public wording is adjusted. Beware over-easing by directly naming the exact mistake or module; this can turn a previously challenging repair into a cookbook exercise.

## 9.3 If 90%+ of tests pass but reward remains 0

This can be acceptable in a **binary** benchmark, but examine the failure before celebrating:

- Does it reflect scientific/logical semantics or an undocumented serialization convention?
- Does it arise on a test genuinely independent of the oracle implementation?
- Would a domain expert consider the agent behavior valid?
- Does it represent an invariant central to the task's crux?
- Would a correct alternative implementation with different architecture pass?
- Does the public law determine the expected result uniquely?

**There is no need for half of the tests to fail.** If one independently valid, specified case fails, binary reward zero is a meaningful result. Increasing the number of failed tests for appearance alone is counterproductive and can conceal invalid test design.

## 9.4 If a review gate fails after difficulty has passed

**One named blocker → minimum correct change → full safety regression.**

- Package metadata failure: edit `task.toml` only, unless more fields must change.
- CRLF shebang: normalise line endings; confirm all executables.
- Fixture extension: rename supported fixture files and adjust the build's restoration logic only.
- Docstring accuracy: align description to actual assertions, or improve the test if the asserted behavior was promised.
- Independent recomputation: add genuinely independent checks, not a comparison between two candidate-reported numbers.
- Scientific accuracy: repair reference/comparator and recalibrate tolerance with proof.
- **Unfair contract or test-accuracy issue**: explicitly fix the public law, oracle and/or grader together, even if this risks raising the solve rate. This is an exception to merely preserving the previous difficulty outcome.

A “don't touch the hard version” freeze rule applies only after **all current-version validity and fairness gates** pass. It is not an excuse to preserve a reviewer-demonstrated false-positive path.

---

# 10. Instruction engineering: outcome-vague, law-complete

## 10.1 Three documentation layers with different jobs

**`instruction.md` — the repair assignment.** Describe the real failure, required outcomes, source/collected artifacts, interfaces, runtime conditions, and which agent-visible policies govern behavior. Do not prescribe a patch strategy, enumerate the hidden tests, or tell the agent which exact line has the bug.

**`/app/README.md` — navigation and investigation.** Explain how to invoke commands, where the input campaigns and policy files are, and how to inspect outputs. Include useful diagnostics, but do not include the complete solution algorithm disguised as hints.

**`/app/policy/*.md` — authoritative semantic law.** Define *all* reward-deciding conventions: signs, endpoints, priorities, units, revisions, ordering, data types, output digests, covariance interpretation, exceptional cases, reconciliation labels, resource assumptions. This can be technical and exact. Do not hide semantic law merely because its exactness helps a model.

Metadata is a fourth, reviewer-facing surface: task title, domain/category, brief original task description, reward model, provenance and approved resource settings. The task description and policies must not contradict it.

## 10.2 “Vague” in the healthy sense

A good outcome-centered instruction says:

> Repair the measurement pipeline so reconstructed results and evidence agree across knowledge cutoffs, including the effects of late revisions and shared uncertainty. The authoritative input/output and uncertainty conventions are specified in the policy files.

This tells the solver *what correctness means and where to find the laws*, but not whether to rewrite `fit/irls.py`, cache sensitivities, or alter any particular implementation.

An unhelpfully explicit instruction says:

> In `fit/irls.py`, change the last-solve weight array and update covariance code to use the new array. Also fix the exact `audit_report` comparison in `ledger/reconcile_math.py`.

That names the method and near-miss fix directly, collapsing the engineering search space.

An unfair instruction says:

> Produce correct discrepancy labels as the verifier expects.

...when the verifier's exact labels are not uniquely defined by any accessible policy. **Outcome vagueness must never replace semantics.**

## 10.3 Reviewer-facing task-specification audit

For **every** scored assertion, ask: *Which exact public sentence tells a competent implementer what to do?* Examples:

- Endpoints: `known_at <= cutoff`, `[anchor,limit)` and backward interval conventions.
- Revision ties: `known_at`, original row position, named identifier order.
- Fit: Huber constant, max solve count, whether weights before/after final solve count.
- Covariance: shared error identities, signs, covariance matrix validity, first-order truncation.
- Outputs: exact fields, ordering, numeric finiteness, canonical JSON and digests.
- Reconciliation: exact meaning of every discrepancy kind and all required evidence.
- Runtime: command entry points, no-stdout/exit semantics, write permissions, time/resource limits.

Build a **contract-to-test traceability matrix**:

```text
Requirement ID | Agent-visible source | Positive test | Negative test |
Oracle evidence | Graded test | Reviewer signoff
```

Any graded row lacking a public source is a task-specification bug. Any declared required row lacking an enforced test is a requirement-coverage gap. Any oracle rule that differs from the policy is a correctness bug.

## 10.4 Human instruction writing

Prefer a concise expert explanation of the system's symptoms and desired observable state. Avoid an artificial narrative, motivational phrases, or a large laundry list of implementation steps. Absolute paths should be unambiguous. Commands belong in readable code spans. Keep the specified terminal closing line exact when the current project requires it. **Do not mechanically copy old instruction endings or schemas into another platform.**

---

# 11. Oracle discipline: prove correctness independently

The oracle is **the gold standard for the task**, not merely a way to earn three green check marks. A self-consistent but wrong oracle/verifier pair can still pass 152/152 tests, as the final reconciliation tamper review demonstrated.

## 11.1 Build three distinct evidence sources

1. **Scientific specification:** public equations, temporal laws, artifact semantics, edge cases.
2. **Reference implementation:** correct general program computing from provided records, never a lookup of sealed expected answers.
3. **Verifier reference/comparator:** independently structured calculations and mutations; ideally derives results from raw records rather than importing the oracle implementation.

For particularly tricky physics, add a fourth: **analytic or high-precision calibration points** whose result is known in closed form.

The scientific comparator should be correct across a *family*, not tailored to one fixture. Check invariance under valid permutations, translation or scale where appropriate, and limiting cases. Use a different algorithmic decomposition where practical: e.g., centered-moment regression instead of copying the solver's normal-matrix implementation.

## 11.2 Prove the comparator isn't merely agreeing by coincidence

Make controlled wrong versions and assert they fail the intended cases:

- Opening weights substituted for terminal sample-local Huber weights.
- Standard mode represented as independent per-reading noise.
- Shared ancestors counted twice after a reconverging DAG.
- Transfer-mode derivative uses local parent value rather than recursively resolved parent.
- Cross-certificate/standard residual covariance has the wrong sign.
- Physical covariance diagnostic equated to last normal-matrix variance.
- Late known-at revision applied retroactively to an earlier knowledge cutoff.
- Reconciliation regenerates expected artifacts without validating the disk copy.
- Disk provenance fields modified while presence/IDs remain unchanged.

A proper mutation or differential campaign makes these wrong alternatives fail **for the documented reason**.

## 11.3 Verify all output channels separately

For a scientific report, verify at minimum:

```text
selected records and peer order
nominal intermediate transforms
residuals and fit values
terminal local reference sensitivities
all uncertainty-budget channels
complete covariance matrix, not just diagonal
report timestamps and canonical SHA-256 digest
trace and residual evidence consistency
thermal/correction provenance values
multi-cutoff audit reports + lineage + stability
release transitions + histories
reconciliation of *supplied* disk bytes and discrepancy kinds
```

The candidate's reported `total_variance` and its covariance diagonal agreeing does **not** prove either is correct. Both must be compared to verifier-owned calculations.

## 11.4 Oracle success target

For this platform's observed checks, aim for:

- Three consecutive reference attempts: **all cases passed**.
- No random dependence, optional online service, unavailable local tool, or uncleared cache.
- Clean startup from a fresh container, no untracked source/fixture dependency.
- Valid output shape and exact contract independent of working directory.
- Runtime margin at the maximum declared workload.
- A mutation suite in which deliberately corrupting every required evidence family is detected.

A score like **152/152 x 3** is valuable evidence but not a substitute for negative-control and contract-fairness auditing.

---

# 12. Anti-cheat, filesystem isolation and reward control

## 12.1 Strict trust boundary

The model may edit only explicitly collected source artifacts. The verifier must treat all submitted code as untrusted. A robust design:

- Runs the submitted program in a separate **unprivileged process** from privileged pytest.
- Makes tests and reference fixtures unavailable to the submitted process.
- Makes `/logs/verifier` root-owned and non-writable to the submitted identity **at runtime** (image-build permissions can be overridden by mounted volumes).
- Secures `/app` and task inputs against unexpected modifications during grading.
- Prevents direct imports/execution of submitted source in the privileged pytest interpreter.
- Allowlists environment variables; removes inherited credentials/secrets.
- Controls permitted output destinations and scratch directories.
- Captures stdout/stderr via bounded temporary files rather than unbounded pipes if large output could deadlock.
- Kills process groups and descendants on timeout, removes temporary stage, and surfaces nonzero/timeout errors clearly.

Security is a *design property*, not something obtained by testing whether one known cheating command failed.

## 12.2 Reward file and failure semantics

The successful V24 package used a Bash grading script with **explicit binary reward writes**, guarded by pytest status. The essential pattern was:

```bash
#!/usr/bin/env bash
set -euo pipefail
mkdir -p /logs/verifier
chown root:root /logs/verifier
chmod 700 /logs/verifier
rm -f /logs/verifier/reward.txt /logs/verifier/reward.json

echo 0 > /logs/verifier/reward.txt

if timeout --kill-after=5s 600s python -m pytest \
    -q -p no:cacheprovider /tests/test_reconstruct.py; then
    echo 1 > /logs/verifier/reward.txt
else
    status=$?
    echo 0 > /logs/verifier/reward.txt
    # Preserve the distinction between scored test failure and
    # collection/infrastructure failure in the platform's reporting.
fi
```

This is an **illustrative skeleton**, not a drop-in replacement for V24. The real V24 script ran seven test modules, wrote CTRF, secured permissions, and surfaced infrastructure/collection statuses. Do not turn a broken grader or missing dependency into an ordinary model failure. Do not put expected answers in a location the agent can read.

## 12.3 Positive and adversarial security checks

At least try:

- Agent attempts to write or replace `/logs/verifier/reward.txt` or reward JSON.
- Candidate attempts to read `/tests`, reference calculations, or sealed fixtures.
- Candidate attempts to import privileged verifier modules.
- Candidate produces valid outputs to the **declared** destination.
- Candidate attempts to create undeclared outputs under sibling paths, nested scratch, and unrestricted `/tmp` locations.
- Candidate emits excessive stdout/stderr and forks children; test timeout/cleanup.
- Candidate attempts to modify `/app` policy/input files.
- Candidate answers using hard-coded public campaign constants only; different sealed bundles break it.

**Security claim check:** If only `/tmp/stage` was checked, do not claim "all external writes are blocked." Implement the isolation or state a narrower accurate contract.

---

# 13. Harbor/Turing packaging lessons: correctness must survive the ZIP

This single task encountered repeated **packaging-only** failures while the science was otherwise stable. Such errors consume attempts without improving the benchmark.

## 13.1 Current case-specific schema 1.4

The final V24 root `task.toml` used this **observed** structure:

```toml
schema_version = "1.4"
artifacts = [
  "/app/reconstruct.py",
  "/app/calibration_lab",
  "/app/tools/audit_cli.py",
  "/app/tools/reconcile_cli.py",
  "/app/tools/release_cli.py",
  "/app/tools/lab_selfcheck.py",
]

[task]
name = "turing/calibration-timeline"
description = "Repair a bitemporal scientific instrument-calibration pipeline."
version = "1.0.0"
keywords = ["physical-sciences", "measurement-uncertainty"]

[metadata]
domain = "physical-sciences"
category = "physics"
subcategory = "instrument calibration, drift correction, and measurement uncertainty"
reward_type = "binary"
source = "original"
public_overlap = false

[environment]
network_mode = "public"
cpus = 2
memory_mb = 4096
storage_mb = 10240

[agent]
timeout_sec = 18000
network_mode = "public"

[verifier]
timeout_sec = 900
network_mode = "no-network"
environment_mode = "separate"

[verifier.environment]
network_mode = "no-network"
cpus = 2
memory_mb = 4096
```

**Important:** This is an abbreviated example based on that submission. Use the **current platform's schema and accepted field values** for the next task. In V23 the parser rejected a hybrid of schema-version 1.4 text with retired metadata structure. The V24 correction was **only `task.toml`**, leaving all 184 other archive members byte-identical.

Note the distinction between **development/agent networking** and **separate verifier networking**. Do not blindly change networking to harden difficulty, and do not mix runtime promises between those environments.

## 13.2 Exact ZIP hygiene

Before uploading, inspect:

- Root layout exactly matches task specification, with no unexpected parent folder.
- No unapproved binaries, caches, compiled modules, scratch copies, stale reward files, hidden reference leaks, or accidental attachments.
- All referenced files exist; import/package paths resolve under `python -I`.
- Executable scripts have **Unix LF** line endings, especially their shebang. The earlier `lab_selfcheck.py` failed Linux as `/bin/bash\r` / bad interpreter because its shebang contained CRLF.
- Executable bits and directory/file permissions are appropriate.
- `tests/` uses platform-permitted extensions and required `Dockerfile`, `test.sh`, `test_*.py` structure. In this case `.fixture` was rejected, even though it contained valid JSON/CSV/JSONL.
- If the build flattens data into a common location, ensure fixture basenames are unique and restore original manifest filenames deterministically. A valid JSON file that no longer matches its manifest filename is not a valid fixture.
- Agent-visible public campaigns and verifier-copied versions are byte-identical *when they are intended to be the same campaign*. Hidden cases remain separated.
- No undefined canary markers or templating remnants.
- Timeout settings are consistent among task metadata, instruction, runner and actual observed budget.
- `task.toml` parses with an appropriate TOML parser, and its fields match the current schema.
- `tests/test.sh` contains literal, visible `echo 0` / `echo 1` reward writes if a static scanner requires them.
- Every file included in collection is agent-authorized; no reward, test, or reference leak crosses that boundary.

## 13.3 Suggested static checks

Use a disposable working directory rather than accidentally modifying the frozen case:

```bash
unzip -t task.zip
python - <<'PY'
import tomllib, zipfile
with zipfile.ZipFile('task.zip') as z:
    assert z.testzip() is None
    task = tomllib.loads(z.read('task.toml').decode('utf-8'))
    assert task['schema_version'] == '1.4'  # only if platform still requires it
    assert task['metadata']['reward_type'] == 'binary'
    for name in z.namelist():
        if not name.endswith('/') and name.endswith(('.py','.sh')):
            data = z.read(name)
            if data.startswith(b'#!'):
                assert b'\r' not in data.split(b'\n',1)[0], name
print('basic archive and metadata checks passed')
PY
```

Additional platform-schema validation must still occur on the platform. A successful TOML parse does not prove accepted domain/category enums or grading-resource keys.

## 13.4 Reproducible artifact discipline

For every attempted ZIP record:

```text
version | SHA-256 | files changed vs last known good
exact pipeline run ID | check results | model roster | test count
oracle 3/3 | cheating 0 | fresh Pass@1 | final quality review
```

Do not claim that an old review belongs to a new ZIP merely because the task slug is identical. Use a **hash freeze** at successful milestones. The final V24 artifact in this case was:

```text
File: calibration-timeline-V24-schema-1.4-script-validation.zip
Archive entries: 185
SHA-256: baa66dc48fc07ec94ccdbe9faac13d2100d143d48c17db7ea2594ad83b865246
```

This is a historical fingerprint, **not** a recommendation to clone the task for future submissions.

---

# 14. The end-to-end gate order to protect budget and stability

Run cheaper deterministic checks before expensive frontier-model evaluations. A disciplined sequence:

**Stage A — Contract review:** Is the task scientifically solvable? Are all output/exception rules written? Does each assertion map to a public requirement? Is the difficulty explanation about real engineering? Is the task materially original?

**Stage B — Static/archive validation:** Schema, archive root, file whitelist, extensions, LF, shebangs, Docker/entry points, all public input paths, collected artifacts, resource settings. Repair these before running models.

**Stage C — Scientific oracle:** Correct implementation from fresh source; independent numerical checks; correct and invalid controls; 3/3 complete stable runs; no hard-coded expected outputs.

**Stage D — Verifier validation:** Test the verifier with correct and intentionally incorrect implementations. Mutation-test every contract field and evidence file. Audit required-workload and write-restriction coverage. Check for false acceptance and false rejection.

**Stage E — Anti-cheat:** Separate privileged/unprivileged identities and mutable paths; adversarial trial; no reward manipulation; no leak; no incidental failure mistaken for genuine cheat prevention.

**Stage F — Quality review:** Writing quality, output/exec contracts, scientific correctness, completeness, test coverage, determinism, reviewer evidence, similarity, manual-review traps. Resolve fairness blockers before difficulty attempts.

**Stage G — Difficulty evaluation:** Fresh model runs. Group failure reasons, not just reward. Compare correct solver versus successful/failed agent code, test the crux. Do not conflate saved-solution replay with fresh Pass@1.

**Stage H — Final post-evaluation audit:** Re-open the exact result **after model rollout**. Audit specification fairness using model interpretation, check independent verifier with adversarial tampering, runtime capability coverage, security assumptions and exact archive hash. A late review may differ from an earlier auto-review result.

**Stage I — Freeze and deliver:** If **every gate** is accepted on the current revision, stop. Archive SHA, reviewer evidence and trajectory analysis. If a final reviewer finds a genuine bug, repair it; request a discretionary override only with accurate acknowledgement of its limits.

Project-specific gate order can differ; do not claim this ordered checklist is the platform's exact UI sequence. It is a **cost-conscious engineering workflow**.

---

# 15. Reviewer-ready quality checklist

Mark every item with **PASS / FAIL / NOT APPLICABLE / NOT YET VERIFIED**. Unknown must not silently become PASS.

## A. Task and scientific contract

- [ ] The task is original; not a reskin of prior ZIPs or public instructions.
- [ ] The instruction is outcome-focused and does not prescribe method or named code fix.
- [ ] Every graded quantity has units, sign, boundary, tie-breaking and missing-case definitions.
- [ ] Every required output and discrepancy label has an exact public interpretation.
- [ ] Public laws agree with the oracle, tests, README and metadata.
- [ ] Two competent independent implementations would choose the same scored convention.
- [ ] The task is not a mere puzzle of undocumented formatting or mysterious model-specific behavior.

## B. Scientific validity

- [ ] Independent analytical/precision checks exist for each core formula.
- [ ] Cross terms have correct signs and matrices obey stated PSD restrictions.
- [ ] Temporal revision selection is defined and independently checked.
- [ ] Diagnostic quantities and physical quantities are not conflated.
- [ ] All numeric tolerances are justified with measured correct-vs-wrong separation.
- [ ] Full model uncertainty and covariance are recomputed independently, not echoed from the candidate.

## C. Positive/negative verification

- [ ] All correct public and sealed cases pass from a clean oracle install.
- [ ] Intentional near-miss implementations fail the *relevant* tests.
- [ ] Every required evidence file has corruption/missing/duplicate-row tests.
- [ ] Missing, altered and extra `trace.jsonl` rows are checked.
- [ ] Missing, altered and extra `reference_residuals.csv` rows are checked.
- [ ] Thermal provenance is checked for value, calibration identity, timestamp, source and ordering, not only ID presence.
- [ ] Report points, covariance, budgets, audit digests, transitions and reconciliation discrepancies are independently checked.
- [ ] Exact-label assertions are supported by exact-label contract prose.
- [ ] Positive correct cases are not falsely rejected by the mutation checks.

## D. Security and execution

- [ ] Privileged verifier process does not import or execute untrusted agent modules in-process.
- [ ] Test/reference assets are inaccessible to submitted programs.
- [ ] `/logs/verifier` is secured after mount at runtime; reward files are cleaned and independently written.
- [ ] Submitted subprocess timeout, child cleanup, stdout/stderr handling, and environment sanitisation are tested.
- [ ] The write restriction is actually enforced or accurately scoped; external `/tmp` paths have been probed.
- [ ] Whole-test time and per-invocation time both have headroom.
- [ ] The maximum explicitly supported workload is exercised at least once.
- [ ] Infrastructure failures are distinguishable from scored agent failures.

## E. Packaging and versioning

- [ ] Current schema (e.g., 1.4 for this historical case) parsed and platform validated.
- [ ] File extensions are allowlisted; no orphaned fixture.
- [ ] Public/verifier duplicated campaigns are byte-compatible when intended.
- [ ] Every executable shebang uses LF.
- [ ] Docker builds and manifest file paths are reproducible.
- [ ] Artifact list contains the correct editable paths and excludes private tests.
- [ ] ZIP passes integrity and script validation on the actual platform.
- [ ] SHA and change manifest recorded; all passing components compared against previous version.

## F. Difficulty and final fairness

- [ ] All model trial results refer to the exact current ZIP and latest test count.
- [ ] Saved-agent replay results are identified as replays.
- [ ] Fresh model errors are attributable to intended, public semantic cruxes.
- [ ] An `as_of`/label ambiguity cannot alone explain both model reward-zero outcomes.
- [ ] Failure clusters are not dominated by incidental formatting, unavailable tools, or hidden conventions.
- [ ] The final quality review for the **same revision** has passed; an earlier 5/5 review is not substituted.
- [ ] No demonstrable false-acceptance of corrupted/missing required artifacts remains.
- [ ] The team has stopped modifying the package after complete successful evaluation.

---

# 16. An immediately reusable workflow for a new engineering task

Do not start with code generation. Start with one page of domain modeling.

## Step 1 — Define the central invariant

Write one short sentence:

> A correct repair must keep **X** consistent across **A, B, C**, even after **Y** changes over time.

For Calibration Timeline the invariant was metrological reconstruction and uncertainty consistency across temporal selection, correlated reference traceability, multiple output products, and persisted artifacts. For another task, replace *every one of those domain nouns* with that task's real semantics.

Define success as **observable artifacts**, not a required algorithm. Determine what competent alternative architectures may do, and make sure they all pass if correct.

## Step 2 — Draw the state/truth planes

Create a diagram containing at least:

```text
actor / data plane           independently changing fact
--------------------------   ----------------------------------
source records               what is observed
revision/knowledge ledger    what is known as of each cutoff
semantic transformation      how source data becomes canonical state
independent latent state     what is shared across records or actors
materialized artifact        what was actually written to disk
replay/audit view            what can be reconstructed without hidden state
verification contract       what makes these views agree
```

Not all tasks need each plane, but each included plane must have a genuine independent role. Multiple folders are not valuable unless they encode different truths.

## Step 3 — Build a plausible incomplete baseline

Construct a starter that behaves correctly under a natural simplifying assumption. Avoid making the entire program blank. For example, a local per-object model may work until a shared identity or independently revised ledger crosses two objects. Keep the incorrect assumption implicit in *code*, not falsely declared as authoritative policy.

## Step 4 — Specify all laws, then write the oracle

Write the input schema and output contract first. Implement the complete reference. Include public example data that makes diagnosis possible without serving as a canned solution.

Independently derive small oracle calibration values and negative controls before constructing sealed difficulty cases.

## Step 5 — Create an invariant test matrix

List every case and note what it uniquely separates:

```text
Case ID | public rule | positive control | wrong abstraction excluded
        | independently calculated expectation | relevant artifacts
        | expected runtime | test ID
```

Start with high-signal controls; add parameterized variation only when it covers new structure. Ensure the actual grading command includes every intended module. A `test_*.py` file omitted from `test.sh` is not scored difficulty.

## Step 6 — Attack the oracle and verifier yourself

Act as a red-team reviewer:

- Can the oracle pass without reading one required input family?
- Can a tampered disk report keep a clean reconciliation ledger?
- Can a fake thermal/physical quantity survive by preserving the right ID?
- Can a solver pass via matching its own two fabricated output fields?
- Can a solver reproduce public rows as constants and ignore held-out input?
- Can a large valid bundle cause an unsupported cap or pathological complexity?
- Can a compliant implementation be penalized because two reasonable interpretations of the docs differ?

Do not spend a frontier difficulty run until all these answers are satisfactory.

## Step 7 — Validate and freeze a known-good oracle state

Check static scripts, syntax, build fixture restoration and complete suite. Run a fresh installation. Record archive hash and output logs. Run oracle multiple times. Score a no-change baseline and known wrong models where the platform supports them. Then evaluate cheating resistance.

## Step 8 — Run difficulty and study trajectories

If the roster solves it, find the shared conceptual shortcut. Add a **new orthogonal truth**, not volume. If it fails, first rule out unfair conventions and infrastructure causes. Re-run reference, negative controls and quality after each substantive change.

## Step 9 — Post-evaluation reviewer simulation

Have a separate reviewer, ideally one who did not design the oracle, test:

- All final model errors against public policy.
- Full coverage of declared files, states, and maximum valid workload.
- Corrupted artifact acceptance with independent mutation scripts.
- The agent/verifier process boundary.
- Exact current-version metadata and review status.

The final 3.5 finding in this case shows why this step cannot be skipped merely because the earlier auto review and Pass@1 gates were green.

## Step 10 — Freeze or repair explicitly

If every gate is green, preserve and submit. If a gate fails, create a minimal diff with a single stated justification and rerun only the necessary stages before a final full oracle/quality confirmation. Never conceal a known bug solely to retain an impressive reward-zero result.

---

# 17. Engineering anti-patterns and replacements

| Anti-pattern | Why it fails | Preferred replacement |
|---|---|---|
| Make instruction confusing | Hidden requirements create unfair false negatives | Outcome-oriented instruction; exact normative policy |
| Multiply one failed test dozens of times | Test count grows without semantic coverage | Independent variations of underlying invariants |
| Use a hardcoded expected-output table | Fails on unseen data; risks oracle/answer leakage | General algorithm from live manifest data |
| Write oracle and verifier with same helper | Shared bug looks like agreement | Independent derivation, analytic limits, mutations |
| Use only all-green oracle tests | Does not detect false acceptance | Run deliberate corrupt/missing data against oracle and comparator |
| Preserve difficulty after reviewer shows ambiguity | Measures interpretation, not expertise | Clarify public rules and align oracle/verifier |
| Change multiple planes after one gate failure | Destroys passing guarantees and causality | Smallest justified patch + full regression |
| Trust an old 5/5 review on a new package | Version drift; newer tests may add new gaps | Pin reviews to exact ZIP hash/test count |
| Count replay as fresh model difficulty | Model never saw the new documentation | Distinguish saved-agent replay from new rollout |
| Use readout-only smoke as whole-system oracle | Misses audit/release/reconciliation | Validate all independently invoked interfaces |
| Equal submitted total and diagonal = correct | Both outputs may share the same fabricated error | Independent recomputation of each budget channel |
| Global fit weights reused across samples | Valid on easy examples, wrong with different peer neighborhoods | Verify per-sample terminal weights and influences |
| Marginal-only covariance | Ignores shared ancestry or cross modes | Propagate common sensitivities and full covariance |
| Index/label exact equality without policy definition | Reasonable interpretations can be unfairly rejected | Explicit predicates, exceptions, and examples |
| Check only file presence/ID | Corrupted numerical provenance passes | Compare complete artifact contents with independent raw reference |
| Test max 7 rows but promise 512 | Valid large inputs remain ungraded | Explicit supported-boundary tests |
| Check writes only inside one staging directory | External undeclared writes escape | OS-enforced isolation or genuinely complete scoped checks |
| Raise difficulty via timeout alone | Selects for incidental performance/runtime conditions | Real algorithmic/semantic coupling and realistic benchmarks |
| Count final reward zero as total task approval | Final quality rubric may still fail | Separate difficulty validation from final reviewer acceptance |

---

# 18. Handoff template to paste into a future new chat

The following block is intended to be reused **with the new task's actual files and pipeline outputs**. It is a process prompt, not a request to reproduce Calibration Timeline's code.

> We are building a difficult but fair engineering benchmark. Read the attached `context_2.md` and other task-authoring contexts first, then inspect the **current** task ZIP, policy documents, pipeline feedback and model trajectories. Follow current platform rules over historical examples. Preserve the scientific/engineering correctness of the oracle, independent verifier computation, and all passing security/packaging gates. Identify the successful models' shared simplifying assumption and add a genuinely new, documented semantic dependency that makes that assumption incomplete. Do not merely duplicate tests, hide a reward-deciding convention, or rely on incidental timeouts. Create transparent controls, sealed composed tests, negative controls, and a rigorous tamper/false-acceptance audit. If the latest evaluation failed, change only the relevant surface and explain the diff. Run the full local oracle, grading tests, static and security checks, then provide an exact submission-ready ZIP with SHA and a table of verified versus not-yet-platform-tested claims. Do not call the task fully approved if a later final review still failed.

A new expert should request only the missing essentials:

1. Current original ZIP (starter + policies + solution/verifier if authoring is permitted).
2. Exact platform/project instructions or schema template.
3. Latest pipeline run IDs, complete blocking reviewer comments, and screenshots/text.
4. Model trajectories, failed test details, and submitted agent output folders where available.
5. The scientific correctness target and permitted time/resources.

Keep the full workflow in one reproducible task directory, with versioned packages and a changelog. A fresh agent must inspect rather than assume these assets are identical to the historical Calibration Timeline files.

---

# 19. Final principles to remember

1. **Difficulty comes from a missing state distinction.** Make a plausible local model incomplete through an independently meaningful semantic plane.
2. **Couple the planes.** A hard task makes one truth affect fitting, covariance, history, and artifacts together, not as unrelated add-ons.
3. **Near misses are evidence, not goals in themselves.** Preserve substantive shared misses; repair format and convention traps.
4. **All scored laws must be public.** Implementation freedom is good; unspecified expected behavior is not.
5. **Verifier correctness is two-sided.** It must accept every correct implementation and reject materially incorrect ones, including tampered required evidence.
6. **Do not infer integrity from self-consistency.** An oracle and comparator can share exactly the same blind spot.
7. **The full advertised workload is a requirement.** Test it or narrow the contract truthfully.
8. **Anti-cheat must hold at the actual process/filesystem boundary.** Reward-zero on a single adversarial trial is useful but not complete proof.
9. **Stable oracle + independent science + model trajectories + minimal diffs** is a powerful iterative engineering discipline.
10. **The goal is defensible frontier difficulty, not artificial failure.** One substantive missed invariant is enough for a binary reward to be zero; 100 duplicate failures are not better.
11. **Version truth matters.** A previous quality pass and a current difficulty pass are not the same as final approval.
12. **When the entire current-version pipeline really passes, freeze.** If a final reviewer demonstrates legitimate issues, improve the next version/task instead of normalizing the defect.

## Bottom line from Calibration Timeline

The task proved that a Python scientific repair benchmark could reach a **152-case, three-run perfect oracle** while defeating **both** evaluated frontier models at Pass@1 and resisting the observed cheating attempt. The progression from common standard errors to correlated modes, traceability graphs, uncertain transfer coefficients and cross-family certificate covariance was the real hardening achievement. The specific reward-zero outcomes, however, leaned partly on a reconciliation classification the later review judged insufficiently specified, and the grader/oracle missed some required evidence corruption and workload/security coverage. **The next benchmark should preserve the deep coupled engineering and eliminate those fairness and verification gaps.**

**Historical artifact:** `calibration-timeline-V24-schema-1.4-script-validation.zip`  
**Historical fingerprint:** `baa66dc48fc07ec94ccdbe9faac13d2100d143d48c17db7ea2594ad83b865246`  
**Final status described in this document:** Difficulty gate passed; later final quality review 3.5 failed; no supplied subsequent manual-acceptance determination.

---

# Appendix A — Other related context documents and their reusable emphasis

- `Context_General.md`: unified engineering invariants across durable state, optimizer, database and linker tasks; independent verifier designs.
- `context_of_hardening.md`: make a plausible clean model incomplete; compose invariants over time; safe distractors; meaningful near misses.
- `context_hardening_and_easing_2.md`: documentation as a calibrated difficulty surface; hidden tests versus hidden laws; narrow easing without naming the exact answer.
- `context_13.md`: "keep the miss / harden the solves"; one failing quality gate → smallest change.
- `context_14.md`: repair an unintended near-miss convention without easing the task's real coupled crux.
- `context_15.md`: preserve a substantive common near miss; do not casually ease it merely because several models fail.
- `context_16.md`: scientific-computing task packaging, line endings, reward file, metadata quality, and run-audit fairness.
- `context_17.md`: multiple public state planes, realistic coherent distractors, and solution-shaped near misses.
- `context_18.md`: trajectory-guided abstraction changes rather than test volume; full-pipeline task-engineering methodology.
- `context_heads_recommendation.md`: every graded assertion must trace to documented requirements; common reviewer rejection causes.

These are *process complements* and may describe different platforms or approval bands. They do not supersede current project rules or the explicit lessons of the final Calibration Timeline review.

# Appendix B — Exact historical evidence referenced

- Script validation: `#85386` (passed, 2026-10-16).
- Earlier all-dimensions auto review: `#456448` (passed, 2026-10-15, earlier snapshot).
- Oracle validation: `#85432` (3 runs, 152/152 each).
- Cheat trial validation: `#85481` (observed reward 0).
- GPT-6-Sol Pass@1 trial: `6777413_27364426__task__mohrm2n` (2/152 failed, reward 0).
- Claude Opus 5.5 Pass@1 trial: `6777413_27364427__task__mBA69hi` (1/152 failed, reward 0).
- Pass@1 reward validation: `#85996` (passed, 2026-10-16).
- Later final post-evaluation auto review: `#463261` (failed 3.5; Task Clarity, Test Accuracy, Requirement Coverage).
- Primary artifact: `calibration-timeline-V24-schema-1.4-script-validation.zip`, 185 files, hash recorded above.

**Evidence discipline:** If later information changes this status (e.g., discretionary manual acceptance), append a dated addendum with the actual decision; do not rewrite historical observations retroactively.
