# context_1.md — Terminal-Bench Science Task Engineering and Difficulty-Hardening Playbook

> **Purpose:** A portable, detailed handoff for a new expert or a new ChatGPT session building scientifically rigorous, submission-ready Terminal-Bench Science tasks. This is an engineering reference drawn from the completed **LC–MS/MS detector-compression benchmark (V1–V10, October 2026)**, the supplied pipeline feedback and model trajectories, and the actual successful V10 task ZIP. Use it alongside the ZIP, not in place of inspecting the next task's files and current platform instructions.
>
> **Validated success:** Version 10, revision F, cleared the platform's Pass@1 difficulty gate: oracle **142/142** on three trials; cheat trial reward **0**; GPT-6 reward **0** (2 failures / 140 passes); Claude Opus 5.5 reward **0** (4 failures / 138 passes); `pass5RewardValidation` **Passed** with a **nonblocking** possible `rate_limited` warning. The later final Auto Review was **not run successfully** because the platform's sandbox team hit a `403 ... spend_limit`; the platform explicitly authorized **Skip & Continue**, and that skip was recorded. Do not misstate a skipped review as a review pass.
>
> **Key principle:** Build tasks that demand a *correct scientific capability* that frontier agents are not reliably executing—not puzzles that merely conceal facts, duplicate failing assertions, exploit ambiguous instructions, or sabotage the grader. Difficulty, solvability, validity, and robust verification must advance together.

---

## 0. How to use this reference in a new chat

1. Upload **this `context_1.md`** and the **current task ZIP**. For direct comparison, also upload `terminal-bench-science-lcms-detector-compression-chemical-engineering-v10-revision-f.zip` where useful.
2. Provide the **exact present platform stage** (Script Validation, Auto Review, Oracle, Cheat Trial, Pass@1, or final submission), all failure messages, and any candidate trajectories/output folders.
3. Ask the expert to **inspect the real ZIP first**: manifest, schemas, method, source, fixture generators, tests, Dockerfiles, metadata, and reward script. Never infer an unseen file's contents from this document.
4. Require an explicit **change-impact inventory**: what will change, what will remain byte-for-byte identical, how each change relates to evidence, and which validations will be rerun.
5. Demand the new **submission-ready ZIP**, verified locally, accompanied by an honest pass/fail matrix and any remaining limitations. Do **not** guarantee future model reward 0 without a fresh model trial.
6. On a later evaluation, inspect both model **status** and **reward**. A missing, invalid, or infrastructure-failed rollout is **not** evidence that the model was defeated.

### Scope and provenance

- **Observed facts:** pipeline text, the V10 ZIP, visible trajectory outputs, and the terminal report reproduced in the conversation.
- **Engineering conclusions:** why the design changes plausibly increased difficulty, ways to generalize them, and recommended test methodology.
- **Unverified generalizations:** how strongly another benchmark/model will behave similarly. Treat these as design hypotheses, not established platform policy.
- **Version sensitivity:** metadata schema, accepted test extensions, model roster, allowed timeouts, review rubrics, and supported Harbor commands can change. Validate against the *current project*, not against a historical recipe.

---

## 1. The confirmed result and why it matters

**Benchmark:** `terminal-bench-science/lcms-detector-compression`  
**Domain:** Engineering Sciences → Chemical Engineering / process-analytical measurement.  
**Successful artifact:** `terminal-bench-science-lcms-detector-compression-chemical-engineering-v10-revision-f.zip`  
**Platform author metadata for THIS artifact:** `Abdurezak kedir`, `abdrezakshemsu885@gmail.com`. These values belonged to this particular submission; do **not** automatically reuse them for another task or author.  
**Task objective:** Repair a nonlinear LC–MS/MS quantitation pipeline and solve successively harder chromatographic multiplex inverse problems involving detector saturation, overlapping analytes, dynamic carryover, ion suppression, drift, and unknown detector orders.

### Final pipeline evidence (October 16, 2026)

| Gate | Reported outcome | Interpretation |
|---|---|---|
| Script Validation | Passed through oracle validation | Package and scripts accepted by that gate |
| Oracle | 3 trials, 142 passed / 0 failed in **each** | The installed reference is repeatably capable of solving the task |
| Cheat Trial | Aggregate reward 0; `cheatTrialValidation` Passed | The tested shortcut did not obtain reward; not a proof against every conceivable attack |
| Pass@1 GPT-6 Sol, Terminus 2 | 1 valid trial, reward 0; **2 failed / 140 passed** | Incorrect detector compression orders in `MUX-405` |
| Pass@1 Claude Opus 5.5, Terminus 2 | 1 valid trial, reward 0; **4 failed / 138 passed** | Incorrect concentration recovery on four different revision-F cases |
| `pass5RewardValidation` | **Passed**, one warning | The platform accepted the difficulty result; GPT-6 run carried a `rate_limited` warning for review |
| Last Auto Review | Did not complete (repeated sandbox provisioning `403: team is blocked: spend_limit`) | Infrastructure failure; platform offered and recorded a skip |
| Conversation completion | User finished the session | **Do not infer an unseen separate final human acceptance/approval status.** |

**Important subtlety:** The user originally reversed the test-failure counts when celebrating. The detailed authoritative pipeline shows **GPT-6 = two failures**, **Opus = four failures**. Both rewards were zero.

### What the evidence does and does not prove

- **It does prove:** both tested frontier agents failed the task's all-or-nothing outcome checks on one valid evaluated run, the oracle passed all stated checks three times, and the platform reported the Pass@1 validation as passed.
- **It does not prove:** no agent could ever solve the task, the model would fail 100 future attempts, or the 142 tests are fully independent. A single correct new solution could pass on a fresh attempt.
- **It does not require:** 50% of test cases failing. A binary all-or-nothing reward requires **one legitimate failed requirement** to produce reward 0. More failures can help diagnostic confidence, but fabricating or duplicating failures is not scientific hardening.
- **It does not establish:** a completed final Auto Review. The final auto-review gate was legitimately skipped after a system issue; the technical quality was assessed through earlier stages and other passing gates.

---

## 2. Chronology: what changed from V1 through V10

The *sequence of decisions* is a more valuable template than copying this particular scientific problem.

| Version/period | Major issue or intervention | Observed lesson |
|---|---|---|
| V1 | Extra `cheat/` directory and script/package issues | Packaging must be validated before spending model-evaluation attempts. |
| V2 | Script validation passed, but Auto Review was low (~2.3–2.8/5) | Scientific coherence, a complete output/execution contract, and independent grading matter as much as having tests. |
| V3 | Wrote explicit detector model; narrowed artifacts; introduced independent slope/weighted-R² reconstruction, stronger anti-anchoring, bounded subprocesses | Verifier must grade measurements, not trust reported claims or candidate-writable reference data. |
| V4 | Auto Review reached about 4.3/5 | Source of residual failures shifted to wording and verifier resource/contract details, not fundamental science. |
| V5 | Cleaned instructions, adjusted verifier time budget | An attractive numerical algorithm cannot compensate for a resource contract whose maximum per-invocation budgets exceed the session cap. |
| V6 | Script Validation rejected `tests/fixed/ASSAY.md` extension and insufficiently literal reward writing | Allowed extensions and `echo 1 > /logs/verifier/reward.txt` / `echo 0 > ...` are concrete platform gates. Renamed the verifier-side copy to `.txt` while installing it as `.md`. |
| V7 | Explicit population-RSD convention; covered `peaks` and `qc_review` observables; both valid weightings passed 56 tests | An advertised CLI command and a threshold convention are contractual behaviors. Test them, or remove the unsupported promise. |
| V7 difficulty | GPT-6 passed all **56** checks in roughly 3m35s; earlier Opus attempt invalid | A one-parameter compression fit plus weighted regression was **too algorithmically routine**. Invalid model runs count as no evidence. |
| V8 | Added two-channel/two-analyte robust joint inverse problem, first-order causal carryover, nonlinear detector law, overlap, masked/spiky scans; 72 checks | Genuine coupling increased scientific scope but was still tractable using a standard optimizer. |
| V8 Pass@1 | GPT-6 passed **72/72**; Opus failed **1/72** on `MUX-204-056` | Preserve genuine edge cases; don't clone the same failing assertion as fake additional difficulty. |
| V9 | Added revision E: two-stage memory, mutual ion suppression, variable profiles; 114 checks | More continuous coefficients and harder data **still** yielded an easily implementable joint least-squares workflow. |
| V9 Pass@1 | Opus passed **114/114**; GPT-6 rollout invalid/missing, not proven failed | Extra variables alone are insufficient; the evaluation must contain a valid trial record. |
| V10 | Revision F: 3 analytes × 3 channels, unknown **discrete** detector orders, 24 continuous coefficients, drift, two-lag memory, suppression, heavy overlap, sparse spikes/dropouts; 142 checks | Blind model-family identification plus joint numerical inference created a distinct, meaningful capability gap. |
| V10 Pass@1 | GPT-6 failed blind detector-order identification; Opus failed distinct concentration-recovery cases | The successful hardening mechanism was **scientific structure**, not artificially narrow thresholds or repeated duplicates. |

### Main turning points

1. **First win: make the task valid.** V1–V7 reduced ambiguous choices, reference-object cheating, format problems, and timing mismatches. Without those fixes, even a difficult task would be rejected before difficulty assessment.
2. **Second win: stop confusing test count with difficulty.** The shift from 56 → 72 → 114 tests had *not* guaranteed failure; a correctly inferred model could pass many assertions.
3. **Third win: force the model to identify the physics.** V10 required the agent to choose among discrete saturation orders `1`, `2`, `3` while estimating the rest of a coupled noisy system. At least one frontier agent selected an incorrect detector order; another made difficult trace-analyte reconstruction errors.
4. **Fourth win: preserve successful gates.** V10 retained the old workflows and their established checks while adding a separately specified scientific mode and an independent reference solver.

---

## 3. The engineering definition of a good *hard* task

A benchmark needs four properties at once:

**(A) Scientifically real and meaningful.** The task resembles expert practice: data quality, calibration design, noise, nuisance variables, mechanistic constraints, and a research/engineering deliverable. Hardness should arise from what a domain expert genuinely must infer.

**(B) Specified enough to be fair.** All decision-affecting assumptions, data formats, physical laws, measurement conventions, output fields, tolerances, time limits, and required tools are provided in the instructions or linked accessible method. Freedom to choose an optimizer is fine; freedom to invent the target physics is not.

**(C) Solvable by a real, reproducible oracle.** A reference implementation must produce answers *from the provided measurements* across diverse held-out instances. It cannot ship copied answers, read grader keys, detect fixture IDs, or depend on timing/network accidents. The oracle should pass repeatedly with a safety margin, not scrape through only for one seed.

**(D) Difficult for frontier agents.** The target needs a capability gap: nontrivial model selection, system identification, robust inference, causal dynamics, numerical instability, interacting constraints, scientific interpretation, or a genuinely sophisticated experiment/instrument model. Validate this through valid frontier-model rollouts, not subjective impressions.

Think of task quality as an **intersection** of all four conditions. Increasing one dimension by violating another is a regression.

### Differentiate three kinds of difficulty

| Kind | Description | Desirable? |
|---|---|---|
| Scientific/algorithmic | Jointly estimate latent state, discrete model class, nuisance physics, and uncertain measurements | **Yes**, with oracle and identifiable data |
| Engineering/integration | Multiple coherent deliverables, data formats, lifecycle, cold starts, reproducibility, performance limits | **Yes**, if documented and necessary |
| Artificial/administrative | Hidden requirements, duplicated assertions, fragile external APIs, arbitrary tiny tolerances, flaky randomness, broken builds | **No**; likely review failure or invalid benchmark |

### Difficulty is not the same as length

- 50 pages of repetitive instructions are often easier than a concise but well-defined coupled inverse problem.
- 200 clones of one assertion are not 200 independent weaknesses.
- 100 hidden batches generated by the same trivially solved law mostly increase runtime and costs.
- A small number of *well-chosen* experiment regimes, nuisance couplings, and identifiable discrete alternatives can expose more genuine weaknesses than much larger datasets.

---

## 4. The successful V10 scientific design, precisely

This section captures the science **as implemented in the successful ZIP**, rather than relying on a high-level description. The older revisions were preserved as required subproblems.

### 4.1 Single-analyte assay (original required mode)

For each batch, the detector's batch-specific ceiling is unknown:

\[
 r_{\mathrm{obs}}=\frac{r_{\mathrm{lin}}}{1+r_{\mathrm{lin}}/R},
 \quad r_{\mathrm{lin}}=\frac{r_{\mathrm{obs}}}{1-r_{\mathrm{obs}}/R}.
\]

Every calibrator **and** QC observation needs the same ceiling correction; fit the corrected weighted line; derive every injection's concentration from its recorded response. Both `1/x^2` and `1/x` weightings are permitted. The assay expects all **48** calibration injections to be included, ten QC levels, ten replicates each, correct saturation and weighted R², and measured-response-derived variation. This component alone was eventually easy for frontier agents.

### 4.2 Revision D: two analytes, two channels

- Simultaneous nonlinear detector response and overlapping chromatographic peaks.
- Unknown mixing matrix, two ceilings, first-order carryover.
- Distinct nonlinear detector orders provided in the input.
- Missing scans and occasional unlabelled impulses; infer parameters jointly rather than fit each channel independently.
- Four hidden experiments, each with 33 calibrations and 27 unknown mixtures.

### 4.3 Revision E: add interacting physical effects

- Retains two analytes/two channels, but adds **second-order carryover** and **mutual ion suppression**.
- Experiment-specific retention centers and widths (must be read from each input).
- 39 calibrations + 36 unknown mixtures per experiment; six hidden revision-E experiments.
- Twelve continuous global coefficients per experiment: four mixing gains, two ceilings, two first-lag memory coefficients, two second-lag coefficients, and two suppression coefficients.
- Calibration plus dynamic history must distinguish trace analytes from memory of stronger predecessors.
- Even with this sophistication, Opus later passed the 114-check V9 suite. *High continuous dimensionality alone was not enough.*

### 4.4 Revision F: the decisive capability step

Revision F uses **three analytes and three measured detector channels**, 57 calibration injections followed by 30 unknown mixtures; four hidden experiments (`MUX-405` to `MUX-408`) plus a visible one (`MUX-401`).

The causal amount for analyte \(a\) on injection \(j\) is:

\[
q_{j,a}=c_{j,a}+\kappa_a e^{-\Delta_j/\tau_a}c_{j-1,a}
+\lambda_a e^{-2\Delta_j/\tau_a}c_{j-2,a},
\quad (\tau_0,\tau_1,\tau_2)=(2.1,3.8,2.9).
\]

Each component has a strongly overlapping chromatographic profile:

\[
G_a(t,\delta_j)=\exp\!\left[-\frac12
\left(\frac{t-\delta_j-\mu_a}{\sigma_a}\right)^2\right],
\]

with centers and widths supplied *per experiment*.

For channel \(k\), pre-detector intensity includes unknown gains, experiment-time sensitivity drift, and analyte competition:

\[
u_{j,k}(t)=b_{j,k,0}+b_{j,k,1}(t-0.5)
+\left(1+d_k\frac{j}{N-1}\right)
\sum_{a=0}^{2} A_{ka}\frac{q_{j,a}}
{1+\rho_k\left(\sum_{h\ne a}q_{j,h}\right)/200}
G_a(t,\delta_j).
\]

The measured channel then applies a **blind-order** nonlinear compression law:

\[
y_{j,k}(t)=\frac{u_{j,k}(t)}
{\left[1+\left(\max(u_{j,k}(t),0)/R_k\right)^{p_k}\right]^{1/p_k}},
\quad p_k\in\{1,2,3\}.
\]

The agent must infer **24 continuous global parameters** plus **three integer detector orders**, rather than read the orders from the input:

- **9** mixing coefficients \(A_{ka}\) (3×3).
- **3** ceiling values \(R_k\).
- **3** first-order carryover coefficients \(\kappa_a\).
- **3** second-order carryover coefficients \(\lambda_a\).
- **3** ion suppression coefficients \(\rho_k\).
- **3** sensitivity drift coefficients \(d_k\).
- **3** discrete integers \(p_k\in\{1,2,3\}\).

It must also recover **90 unknown concentration numbers per experiment** (3 concentrations × 30 injections), with all observed mixtures influenced by preceding injections.

**Successful V10's published numeric contracts:**

| Output quantity | Documented acceptance |
|---|---|
| Detector orders | **Exact integer match** for each of 3 channels |
| Mixing and ceilings | Less than **2% relative error** |
| First-order memory | Within **6% relative error** |
| Second-order memory and suppression | Within **8% relative error** |
| Drift | Within **7% relative error** |
| Each unknown concentration | Absolute error ≤ `max(3 units, 0.035 × true concentration)` |
| Forward model reconstruction | 85th percentile of `abs(predicted-observed)/(1+observed)` on valid scans < **0.012** |
| Runtime | **90 s wall-clock** per `resolve` invocation |

The truth is generated independently, from known physics and seeds, before execution. Candidate code never receives the answer key.

### 4.5 Why the model-selection element mattered

A continuous least-squares solver can compensate for a poor assumption by adjusting gains, ceilings, and suppression coefficients while producing plausible curves. Revision F adds **discrete nonlinear model-family identification**. A wrong detector order can yield acceptable-looking residuals in many regions while violating the actual physical response law. The verifier checks exact order identification separately from fitted coefficient and concentration quality.

The GPT-6 run failed `MUX-405` specifically on **wrong detector compression orders**. Claude Opus selected enough of the global model correctly to pass nearly everything but missed delicate concentration reconstruction on four hidden experiments. This points to two different bottlenecks: model family selection and numerical inversion at weak/interfered signals.

**Don't blindly copy discrete orders into another scientific task.** Find its *native* latent choices: physical regime, boundary condition, topology, phase, reaction mechanism, constitutive law, instrument state, latent model structure, or stability branch. Each needs a defensible scientific basis and adequate observations for identification.

---

## 5. A general recipe for designing genuinely hard scientific/engineering tasks

### Step 1 — Start with the scientific deliverable

Write one sentence of the form:

> Recover **[physically meaningful latent property]** from **[observable measurements]** under **[domain constraints]**, and produce **[reproducible checked artifact]**.

Examples: reconstruct an unknown material law from multiple instrument regimes; recover reaction-network kinetics with delayed feedback; infer geophysical stratification from multi-station waveforms; solve a multiscale optimization with physical conservation and active constraints. The task must have a real output, not just a topic description.

### Step 2 — Identify the baseline that an agent can easily solve

Implement or estimate the straightforward approach: direct linear regression, single nonlinear fit, independent-channel inversion, pure numerical simulation, ordinary parser repair, isolated component testing. If this is enough, the task is likely not frontier-difficult.

Ask: **Which assumption allows this shortcut?** In the LC–MS case, a known simple transfer law and only one latent ceiling made the first problem routine.

### Step 3 — Add *coupled* scientific phenomena, not arbitrary obstacles

Promising difficulty axes, when appropriate to the domain:

- **Multi-observation coupling:** several sensors observe mixtures of the same latent phenomena; parameters cannot be fit independently.
- **Temporal causality:** state at time \(j\) depends on previous states, controls, or events; late outputs depend on earlier estimation errors.
- **Nonlinearity:** saturation, threshold effects, hysteresis, coupled kinetics, phase transitions, nonlinear transport.
- **Nuisance variables:** drift, baseline changes, changing instrument tuning, background, censored measurements.
- **Mixed discrete/continuous inference:** regime, topology, order, branch, integer architecture, categorical mechanism and its associated parameters.
- **Ill-conditioning with identifiability:** closely overlapping components, correlated parameters, weak signals, but calibration/experiment design still supports recovery.
- **Robust estimation:** missing samples, explicitly defined valid masks, sparse outliers, heteroscedastic measurement noise.
- **Multiple regimes:** the same interface must process cases with different but documented physics.
- **Consistency over time and representations:** results must agree across interventions, repeated runs, independent forward replay, and alternate paths.

Make these effects **interact**: drift with saturation; drift with memory; interference with weak components; boundary modes with unknown material parameters; history-dependent inputs with discrete model selection. The interaction is what defeats isolated textbook algorithms.

### Step 4 — Establish identifiability *before* setting strict tolerances

Never generate arbitrary hidden parameters and assume they are uniquely recoverable. Examine:

1. Parameter-to-observation Jacobian rank/conditioning and near-symmetries.
2. Distinguishability between discrete model alternatives on the provided excitation range.
3. Whether each nuisance parameter has a particular calibration contrast anchoring it.
4. Whether zero/blank/pure/mixed/high/low standards separate baseline, cross-talk, nonlinearity, carryover and drift.
5. Whether data noise makes different parameter combinations observationally indistinguishable.
6. Whether every valid independent implementation can meet the stated tolerances.

Useful calibration contrasts in V10 included zero standards, pure-component injections, mixtures, high-intensity injections, and repeated arrangements at different history positions. Those are **experimental design choices**, not gimmicks.

### Step 5 — Develop a scientifically correct, efficient oracle

The reference should embody the science but leave method choices free for candidates. For example:

- Jointly model all channels and known standards.
- Separate candidate discrete regimes from continuous parameter refinement where scientifically justified.
- Use robust losses or verified outlier treatment rather than blindly fitting spikes.
- Use multiple initializations or global-to-local optimization when the inverse has local minima.
- Track causal state in acquisition order; reset state between independent experiments.
- Respect physical bounds and conservation.
- Return machine-readable outputs with reproducible rounding/serialization and bounded runtime.

**Never** let the oracle read hidden ground truth at runtime. Ground truth is for the offline generator and verifier only.

### Step 6 — Generate diverse held-out instances

Vary mechanisms and identifiable stress points, rather than only pseudorandom seeds:

- Different continuous parameters and discrete regimes.
- Different noise/missingness/outlier realizations.
- Competing analytes or latent components near each other.
- Low/zero signals after strong historical inputs.
- Cases near, but not ambiguously *on*, scientific boundaries.
- Mild, moderate, and strong nonlinearities that remain invertible to required accuracy.
- Alternative input orderings and path representations where contractual.

Use deterministic seeds and record a **difficulty/validity sheet** for every hidden case. Keep at least one visible analog that demonstrates the file schema and physics without exposing hidden answers.

### Step 7 — Select thresholds from measured distributions

Avoid thresholds chosen solely because an agent barely misses them.

- Measure oracle errors across seeds and repeated clean runs.
- Measure at least one *structurally different correct implementation* where practical.
- Measure baseline/wrong-physics error distributions.
- Choose a pass band that comfortably contains correct solutions but rejects meaningful physical mistakes.
- Use measurement-noise-based guards for borderline labels.
- Write the exact relative/absolute formulas, inclusivity, percentile, weighting, tie-breaking, and standard-deviation convention.

A defensible scientific separation criterion is:

> Correct solutions pass with margin across an intended distribution; defined wrong scientific assumptions fail for a physically explainable reason.

### Step 8 — Prove the model's failure is a capability limitation

Only evaluate difficulty **after** schema, oracle, anti-cheat and review gates are healthy. Read the trajectory, inspect the submitted source/artifacts, and connect the failing assertion to an assumption or reasoning error. If the model fails because the sandbox did not provision or documentation was incomplete, the benchmark has not established real difficulty.

---

## 6. How to engineer outcome tests that actually measure science

A test suite should check **independent consequences of the physical task**, not the syntactic shape of the author's favorite implementation. Use a layered suite:

| Layer | Check | Why |
|---|---|---|
| 1. Process contract | CLI commands, arguments, exit status, file creation, permitted paths | Catch broken execution before interpreting output |
| 2. Result schema | Exact required fields, types, finite numbers, IDs, multiplicity, shape, permitted enum values | Prevent schema-validity gaps |
| 3. Parameters | Independently compare claimed physical parameters with generating truth or independent identification | Prevent fabricated coefficients |
| 4. Scientific outputs | Per-sample/per-state predictions under documented tolerances | Test actual intended capability |
| 5. Physical replay | Recompute observations from reported model and outputs | Prevent disconnected plausible-looking numbers |
| 6. Cross-case invariants | Conservation, monotonicity where justified, calibration consistency, causality, order invariance where intended | Catch shortcuts that overfit one case |
| 7. Robustness | Missing data, sparse impulses, weak signals, regime variations | Test realistic methods rather than trivial clean cases |
| 8. Reproducibility | Deterministic repeated runs from disposable working directories, absolute/relative paths if specified | Prevent hidden state and accidental path dependencies |
| 9. Security/anti-cheat | Independent verifier data, immutable method, unprivileged candidate, protected reward channel | Ensure grading measures ability rather than leaked references |

### 6.1 The decisive V10 test families

The real ZIP contains `tests/test_multiplex_f.py` with **seven parameterized test functions**, each run for the four hidden revision-F experiments (28 new checks):

1. `test_f_output_schema` — three-channel parameter shapes, exact identifiers, 90 concentrations, literal integer orders.
2. `test_f_three_channel_mixing_and_ceiling` — all nine gains and three ceilings within error bands.
3. `test_f_detector_order_selection` — correct classification of each channel's nonlinear order.
4. `test_f_two_lag_memory` — both lag coefficients for each analyte.
5. `test_f_suppression_and_sensitivity_drift` — both interacting physical nuisance mechanisms.
6. `test_f_unknown_mixture_recovery` — each of the 90 unknown concentration values; includes trace analytes following high signals.
7. `test_f_forward_replay` — replay **all channels and injections** from the reported model, rejecting models inconsistent with observed scans.

These checks are **not identical copies** of one failed assertion. Each captures a distinct obligation. They also have accurate docstrings. Parameterization across four genuinely different physical regimes makes each check more informative.

### 6.2 Why a physical replay test is valuable

A candidate could report a plausible matrix, an unrelated plausible concentration series, and a good-looking fit score. Replaying the *documented forward model* tests whether those values agree with measurements when composed together.

For V10, replay uses instrument model, sequential concentrations, drift, carryover, suppression, three retention profiles and nonlinear detector channels to calculate `predicted`, then compares `predicted` with actual valid scans using a robust percentile. Because isolated impulses are expected, use a percentile-based criterion rather than require every contaminated scan to match.

**Caution:** A replay test alone can accept a physically incorrect parameterization if different parameters produce similar waveforms. Pair replay with independent truth/error checks and an identifiable calibration design.

### 6.3 Count **outcomes**, not duplicated assertions

For Pass@1, a single failed `test_f_detector_order_selection(MUX-405)` can set all-or-nothing reward to 0. Duplicating that assertion many times would not improve independence, solve genuine scientific failure modes, or make the agent learn a harder capability. It would merely inflate the red-check count and risk reviewer rejection.

A better extension of a failing order-selection case is **new independently generated orders, different excitation ranges, different coelution and noise, and competing continuous fits**. Each probes whether model selection generalizes.

### 6.4 Robust correctness tests should tolerate legitimate methods

- Permit alternate physically valid weighting/optimization conventions if the spec permits them.
- Don't require the candidate to use `scipy.optimize.least_squares` or copy the reference's source.
- Don't test intermediate variable names, module layout, raw source strings, or exact solver iterations.
- Avoid comparing to the oracle's output as a substitute for independently generated truth.
- When multiple scientific estimators are valid, either accept equivalent outputs with calibrated tolerances or pin the method explicitly **before** submission.
- Don't grade unstated side effects (for example, harmless stdout during import) unless they are contractual.

---

## 7. Anti-cheat and verifier isolation: nonnegotiable

A challenge that a strong model cannot solve scientifically but can bypass using accessible answer/reference files is not an effective benchmark.

### 7.1 Separate the agent and verifier worlds

The successful ZIP transfers only these candidate-authored artifacts:

```toml
artifacts = ["/app/quantify.py", "/app/qc_review.py", "/app/pipeline"]
```

Everything under `/app/docs` and the original raw input area is immutable **verifier-owned input**. The verifier image copies its own method and preparation record; it does not rely on modified agent copies. Do not collect all `/app`, because that could allow candidate-writable authoritative reference files to replace their trusted copies.

### 7.2 Generate secrets at image build, then remove generators

The successful `tests/Dockerfile` uses a multi-stage build:

- A **forge** stage installs scientific dependencies, builds deterministic hidden fixtures and private answer keys.
- The verifier stage installs appropriate dependencies, briefly receives the test tree, **deletes the fixture-generator and forward-model directories**, and copies only the generated data and answer keys from forge.
- Verifier-private truth remains under protected `/tests/...` permissions. The candidate only sees separately staged acquisitions.

In the final V10 package, the generator source is present in the *task ZIP* for reviewer transparency but removed from the *runtime verifier image* before candidate execution. Distinguish those two statements carefully; package reviewability is not the same thing as candidate access.

### 7.3 Run untrusted code as a subprocess under a different identity

Correct structure:

1. Root-owned test code stages a fresh input in an accessible scratch directory.
2. It invokes the candidate CLI as an **unprivileged user** and a separate process group.
3. It applies a wall-clock timeout, captures stdout/stderr into bounded/temp-file-backed streams rather than potentially deadlocking pipes, and kills the process group on timeout.
4. It reads a fresh output report **after** execution. It never imports candidate source into the root-owned pytest process.
5. It performs its own independent computation on the report and verifier-private data.
6. It cleans only its owned scratch and releases no answer material to the child.

Do not test untrusted code by `import quantify` inside a privileged verifier. Even an import check should occur through a bounded unprivileged subprocess.

### 7.4 Protect reward independently of the Dockerfile

The `/logs` directory may be platform bind-mounted at runtime; image-time `chmod` can be replaced by the mount. The successful `tests/test.sh` locks `/logs/verifier` at runtime, removes stale rewards, then only the root-run script publishes the new reward.

Representative snippet reflecting the successful approach (adapt only after checking current platform rules):

```bash
mkdir -p /logs/verifier
chown 0:0 /logs /logs/verifier
chmod 0755 /logs
chmod 0700 /logs/verifier
rm -f /logs/verifier/reward.json /logs/verifier/reward.txt

# After bounded pytest execution:
if [ "$status" -eq 0 ]; then
    echo 1 > /logs/verifier/reward.txt
elif [ "$status" -eq 1 ] || [ "$status" -eq 124 ] || [ "$status" -eq 137 ]; then
    echo 0 > /logs/verifier/reward.txt
else
    echo "Infrastructure failure; reward withheld" >&2
    exit "$status"
fi
```

**Do not collapse every nonzero exit into reward 0.** Distinguish scientific assertion/declared timeout failures from verifier startup/collection/dependency infrastructure failures. Otherwise, a platform outage can falsely appear as a difficult task.

### 7.5 Defend against reference-object anchoring

Earlier reviews flagged that a candidate could read QC preparation targets and output slightly perturbed targets, making them look measurement-derived. The decisive repair was independent **per-injection reconstruction from recorded responses** using verifier-private detector physics and full-standard calibration, in addition to output-level QC checks.

For other domains, ask: *What simple agent-visible document, nominal value, calibration log, initial condition, README value, or known target could be copied into an apparently correct result?* Make the grader independently reconstruct the scientific output from evidence instead of trusting claimed accuracy or summary statistics.

---

## 8. Complete task package and platform conventions

Successful V10 root structure:

```text
instruction.md
README.md
task.toml
environment/
  Dockerfile
  app/
    quantify.py
    qc_review.py
    docs/ASSAY.md
    docs/qc_prep.json
    pipeline/*.py
    raw/*.json
solution/
  solve.sh
  src/*.py
tests/
  Dockerfile
  test.sh
  fixed/ASSAY.txt
  fixed/qc_prep.json
  fixtures/*.py, build_fixtures.sh
  resolve/{model.py, model_e.py, model_f.py,
           generate.py, generate_e.py, generate_f.py}
  test_quantitation.py
  test_multiplex.py
  test_multiplex_e.py
  test_multiplex_f.py
```

The verified ZIP has **43 files**. Do **not** include generated hidden answers, build outputs, `.pytest_cache`, `__pycache__`, temporary local fixtures, unrelated notes, or a `cheat/` directory as ZIP entries.

### 8.1 `task.toml`: inspect current schema before authoring

The successful version used:

- `schema_version = "1.4"`.
- A `[task]` section with `name`, `description`, `authors`, `keywords`.
- Domain metadata under `[metadata]`.
- `[verifier] timeout_sec = 3200.0`, `environment_mode = "separate"`.
- Verifier resources: 2 CPUs, 2048 MB memory, 10240 MB storage, no network.
- `[agent] timeout_sec = 14400.0`.
- Environment build timeout 900 s, 2 CPUs, 2048 MB memory, 10240 MB storage.
- Candidate artifacts restricted to executable code.

An earlier project gate rejected an **old TOML metadata structure**. Use `tomllib` or another parser to validate syntax, but syntax validity does *not* establish acceptance of the platform's current schema. Consult the actual gate output and authoritative current schema before altering sections.

### 8.2 Allowed test-file extensions are a real gate

V5/V6 Script Validation rejected `tests/fixed/ASSAY.md` because `.md` was not on the allowed extra-file list under `tests/`. It accepted a verifier-side `tests/fixed/ASSAY.txt` which the Dockerfile then copied as `/app/docs/ASSAY.md`.

General rule: **Check the allowlist for every ZIP entry under `tests/`**, not just `test_*.py` and `test.sh`. The filenames allowed in `environment/` may differ from those allowed in `tests/`. Always run a local manifest audit before upload.

### 8.3 Reward writing should be literal and unambiguous

The gate complained when it did not detect `echo 1 > /logs/verifier/reward.txt` and `echo 0 > /logs/verifier/reward.txt` as literal writes. Keep an explicit success/failure path rather than only constructing JSON, copying a prewritten reward, or burying arithmetic in a helper. Also ensure score files cannot be written by the candidate.

### 8.4 Resource arithmetic should include worst-case number of invocations

At V4, the review observed **12** possible 90-second CLI invocations across four batches (initial, batch-sequence reproducibility, and relative-path runs): 12×90 = **1080 seconds**, which exceeded the 850-second whole-suite limit and the 900-second outer verifier. This was an objective configuration contradiction, even though most invocations finished faster.

For a future task, calculate:

\[
T_{\mathrm{upper}} =\sum_i n_i t_i+T_{\mathrm{imports}}+T_{\mathrm{pytest}}+T_{\mathrm{overhead}}.
\]

Set the true verifier budget above a justified upper bound or reduce repeated invocations safely. Tell the agent the correct CLI/import/session limits and clarify wall-clock versus CPU time. Don't hide a tighter unadvertised limit inside `test.sh`.

### 8.5 The successful package is an example, not a generic template to copy blindly

Use the actual ZIP to study multi-stage fixture generation and isolation. However, avoid copying its old Python versions, author metadata, Dockerfile commands, exact libraries, or resource values into other tasks without checking that domain and platform's needs. In particular, all fixes must be validated with actual Docker/Harbor runs where available; syntax checks alone are not equivalent.

---

## 9. Auto Review: categories and real failures learned

These were not theoretical: the task spent several revisions fixing them.

| Review dimension | Former failure | Repair that worked / lesson |
|---|---|---|
| Instruction writing quality | Prescribed step-by-step diagnostic sequence, unnecessary narrative, redundant scoring statements, ambiguous reordering, math spacing | State desired expert outcome directly; specify what is mandatory, not a single favored approach. Make wording exact and concise. |
| Author-chosen/scientific assumptions | Detector correction omitted from method; oracle fitted a corrected scale while documentation implied a raw scale | All physics, conventions and reference quantities relied on by grading must appear in accessible authoritative method. |
| Output contract | JSON example lacked prose schema; unclear field semantics or binary score | Describe every required field/type/allowed vocabulary/identifier/count/ordering, plus numeric tolerances and scoring unit. |
| Execution contract | Disposable CWD, import preflight, resource limits or 15-second clock type not specified | Describe runtime, imports, path behavior, timeouts with wall-clock labels, network, permissions and repeated calls. |
| Reference-object anti-cheat | Candidate had too-broad artifacts and agent-obtainable preparation targets; reported standard count accepted without verification | Restrict artifacts, independently recompute per-sample concentrations and calibration claims, isolate truth from candidate. |
| Correctness/coverage/determinism | Relative paths untested, non-pure import stdout rejected, utility CLIs documented but not tested, incomplete repeatability comparison | Test every promised observable outcome without prescribing implementation; accurate test docstrings; bounded subprocesses and seeds. |
| Environment completeness | Sum of per-run deadlines exceeded scoring/outer verifier time; potential missing dependencies | Calculate execution budget, ensure input paths/dependencies are reachable in the separate verifier image. |
| Security | Verifier reward path accessible through mount or tests import candidate code | Runtime chmod/chown, unprivileged subprocess, no shared verifier secrets, protected logs. |

### 9.1 Specific contract conventions that triggered reviews

- Define **population vs. sample** standard deviation for any RSD gate. In the LC–MS task it was *population* standard deviation.
- Define **strict vs. inclusive** boundary for saturation and recovery. Strict `area_ratio/R > 0.20`; recovery ±6% inclusive.
- Define exactly whether denominators use `max(abs(mean), epsilon)` or another small-value guard.
- Define precise relative errors, absolute errors, units, comparisons and tolerances for zero-valued truth.
- Define whether commands accept **relative and absolute paths** and actually test both if promised.
- Do not reject benign **import stdout** if the contract does not forbid it.
- For repeated batches, compare all contractual scientific outputs, IDs, flags and model parameters, not only selected concentrations.
- Any documented auxiliary tool (e.g., `peaks`, `qc_review`) must either be graded for its behavior or explicitly called illustrative and noncontractual.
- Don't use untrusted stdout/stderr pipes in a way that can block a subprocess when the pipe fills; use bounded files/timeouts.
- Keep the exactly required terminal task-time line when the project gate checks it. For this task the final line began `You have 14400 seconds to complete this task...`.

### 9.2 Scientific validity vs merely strict grading

Overly narrow, arbitrary thresholds often cause a scientifically valid alternative solution to fail. The best task instructions pin **the physical target** and allow algorithmic choices. In V10, the candidate could choose optimizers and outlier treatments, but it could not ignore causal carryover or guess detector orders. That is the right distinction.

---

## 10. Local validation ladder before spending platform runs

Run the following gates **in order**. An early failure should block upload until resolved.

### Level 0 — Archive, safety and syntax audit

- `zipfile.ZipFile(...).testzip()` reports no corrupt entry.
- Every entry is expected, follows approved extension policy, and has safe relative paths (no `../`, absolute paths, symlinks or extra root folders).
- `task.toml` parses and uses current accepted keys/values.
- Shell scripts pass `bash -n` or `sh -n` as appropriate.
- Python files compile; checked against target runtime where possible.
- Dockerfiles reference files that really exist in the appropriate build contexts.
- Author, category, field, timeouts, resource settings and artifacts are correct.
- No generated private truth, binary, caches, or irrelevant content in the ZIP.

### Level 1 — Data and oracle self-tests

- Build fixtures from scratch using pinned versions and fixed seeds.
- Check physical ranges, input shapes, valid-mask patterns, and parameter identifiability.
- Run `solution/solve.sh` on visible acquisitions and **all hidden generated fixtures** using the grader's actual execution assumptions.
- Oracle must pass **100% of checks**, preferably repeatedly in fresh environments.
- Profile maximum runtime and memory; retain substantial time margin.
- Check correct numerical implementations alternative to the oracle whenever practical.

### Level 2 — Negative controls / ablation tests

A hard benchmark needs evidence that **scientifically wrong** alternatives are rejected. Suggested ablations, domain permitting:

- Disable detector correction and fit raw responses.
- Correct QCs but not calibration standards.
- Hardcode a detector ceiling or fit a fixed ceiling across different batches.
- Substitute nominal/preparation targets for measured outcomes.
- Drop high/saturated standards in violation of the contract.
- Ignore carryover or second-lag history.
- Remove cross-channel mixing or ion suppression.
- Force the detector order to a single family (`1`, `2`, or `3`).
- Suppress/replace auxiliary command outputs.
- Inject false standard counts, bogus weighted-R², or fabricated fit scores.
- Swap experiment IDs or rely on persistent state between invocations.
- Parse valid masks incorrectly (missing values stored as zero are **not** true zeros).

Each should fail for a **named scientific or contractual cause**, and the failure should be diagnosed. A negative-control suite is not complete if only trivial corruption of output JSON is tested.

### Level 3 — Real container and Harbor tests

- Build both agent and verifier images in the target environment.
- Run oracle and no-op baseline if supported by the project.
- Confirm verifier reads all candidate artifacts with correct permissions and libraries.
- Confirm `test.sh` produces exactly the required reward artifact for each supported outcome.
- Confirm the unprivileged user cannot list verifier truth or write `/logs/verifier`.
- Confirm the candidate cannot see generators or answer files in the executed verifier image.
- Confirm timeouts and memory limits are realistic.
- Compare local and container dependency versions (e.g., V10 specifies Python 3.13, NumPy 2.2.4, SciPy 1.15.2). Purely local tests with different libraries can hide numerical discrepancies.

### Level 4 — Platform pipeline

1. Script Validation.
2. Auto Review and individual quality dimensions.
3. Oracle (genuine, repeatable correct pass).
4. Cheat Trial (test shortcut resistance).
5. Pass@1 frontier evaluation (valid rollouts, real reward 0 on the desired roster).
6. Final validation/submission and confirmation.

**Follow platform's actual prescribed order.** This sequence describes the working decision framework, not a guaranteed universal menu order.

### Minimal local audit script (portable, modify for current allowed files)

```python
from pathlib import Path
from zipfile import ZipFile
import tomllib

p = Path("your-task.zip")
with ZipFile(p) as z:
    assert z.testzip() is None, "Corrupt ZIP member"
    names = z.namelist()
    assert names, "Empty ZIP"
    assert all(not n.startswith("/") and ".." not in Path(n).parts for n in names)
    assert "instruction.md" in names and "task.toml" in names
    assert "tests/test.sh" in names and "tests/Dockerfile" in names
    assert any(n.startswith("tests/test_") and n.endswith(".py") for n in names)
    assert "environment/Dockerfile" in names and "solution/solve.sh" in names
    assert not any("__pycache__" in n or ".pytest_cache" in n or n.startswith("cheat/") for n in names)
    tomllib.loads(z.read("task.toml").decode())
    print("Basic ZIP manifest/integrity/TOML checks passed:", len(names))

# This is NOT a substitute for the platform's complete structure/extension,
# Docker build, scientific validation, or security checks.
```

---

## 11. Model-trajectory forensics: make iterations evidence-driven

For every model trial, collect:

- Model, agent, effort mode, task/version ID, start and finish times, run status.
- Reward, trial count, CTRF summary, exact failing test names/cases.
- Subprocess stdout/stderr, any missing reports, timeout or environmental exceptions.
- Candidate command trajectory and final source changes.
- Which physical assumptions the candidate used (optimizer, bounds, order search, noise handling, carryover).
- Whether failure is **scientific**, **contractual**, **nondeterministic**, or **infrastructure**.

### V10 failure interpretation

**GPT-6 Sol:** valid rollout (32 trajectory steps, approximately 6m54s), reward 0, two reported failures at `MUX-405`, both associated with **wrong detector compression orders**. This indicates an observed failure in blind physical model-family identification. The platform also emitted a *possible* `rate_limited` warning; that warning did not invalidate the platform's reported `pass5RewardValidation` pass.

**Claude Opus 5.5:** valid rollout (16 steps, about 7m58s), reward 0, four wrong concentration cases in `MUX-405`, `MUX-406`, `MUX-407`, `MUX-408`, with all other checks passing. Examples: `MUX-405-082`, `MUX-406-084`, `MUX-407-076`, `MUX-408-064`. The errors were generally in one component close to a strict absolute/relative concentration threshold. These failures suggest stress in low-signal, strongly overlapping, history-coupled quantitation.

**Earlier V8 Opus:** failed on `MUX-204-056` with one component error about `2.069` and allowed error `2`, while other checks passed. This was useful evidence of a fragile inverse-estimation boundary, **not** justification for repeating that specific assertion as 20 new tests.

### An actionable trajectory review worksheet

```text
Version / run / model:
Run status: valid_success | valid_failure | invalid | infrastructure_failure
Reward, passed, failed:
Exact failed contract:
Inputs/experiment family:
Agent's chosen physical law:
Agent's optimization/inference approach:
Failure source: science | schema | time | security | flaky | platform
Evidence from trajectory and actual outputs:
A plausible domain-correct alternative solution:
Proposed new physical scenario (not assertion duplication):
Independent fixture construction plan:
Oracle margin and alternative-method margin:
Review/security/resource impacts:
Revalidation plan:
```

Never conflate the following:

- **Oracle success** with frontier difficulty.
- **Cheat trial reward 0** with a successful legitimate model evaluation (cheat trial tests a different property).
- **Invalid rollout** with reward 0.
- **A model's one valid failure** with universal impossibility.
- **CTRf “one test function failed”** with only one assertion/case failed; parameterization, loops, and case-level diagnostics may differ.
- **Platform `partial_fail`** with a successful two-model roster outcome.

---

## 12. Hardening versus making the task easier: disciplined tradeoffs

### A change *hardens legitimately* when it does all of the following

1. Adds or strengthens a *scientifically meaningful* skill requirement.
2. States any new defining assumptions and report fields before evaluation.
3. Supplies enough measurements for identifiability.
4. Has an independent deterministic truth or validation method.
5. Preserves correct-solution acceptance with margin.
6. Does not leak the answer or grade arbitrary code internals.
7. Survives local oracle, security, quality, runtime and platform gates.

### A change often makes a task easier when it

- Publishes the hidden parameter values, the precise fit optimum, or an exact worked solution for the unseen cases.
- Shrinks the latent parameter set into uncoupled linear regressions.
- Supplies discrete model orders that previously had to be inferred.
- Removes drift, carryover, cross-talk, heterogeneous regimes, or noise.
- Drops physically important edge cases (weak signal after strong predecessor, mode ambiguity, closely coeluting components).
- Introduces test tolerances so large that the wrong physics passes.
- Grades only overall averages rather than individual measurements and mechanisms.

### A change often *only pretends* to harden when it

- Repeats one failing check, adds many seeds with identical conditions, or increases superficial data volume without novel inference.
- Changes a tolerance from 2.5% to 2.49% without measurement-based justification.
- Adds undocumented model terms or variable conventions.
- Forces one obscure library API or code layout instead of a physical outcome.
- Adds a forced timeout below what a valid implementation needs.
- Depends on network, unseeded randomness, unavailable files, or sandbox failures.
- Creates physically non-identifiable samples then insists on an exact hidden answer.

### When a task is too hard in the wrong way

If even the oracle fails some seeds, or a second correct scientific method consistently fails, do not celebrate the zero reward. Investigate measurement design, identifiability, tolerance, and runtime. Difficulty cannot be used to excuse broken science or a noisy test.

---

## 13. Apply the same method in other scientific domains

The transferable idea is **coupled, observable physics plus robust independent grading**. Specific families below are *proposed design directions*, not tasks already validated by the LC–MS run.

| Domain | Baseline easy task | Stronger scientific challenge with a plausible unique answer |
|---|---|---|
| Physics / instrumentation | Fit single sensor calibration | Jointly infer sensor response family, drift, saturation, time-lag dynamics and latent source trajectories from multiple sensors |
| Chemistry / reaction engineering | Fit one reaction rate constant | Infer competing reaction networks, temperature-dependent kinetics, reagent memory, delayed observations and discrete mechanism alternatives with constrained mass balance |
| Materials | Regress a static stress–strain curve | Identify a constitutive branch, hysteresis/internal variables, rate dependence, creep and temperature coupling from multi-loading histories |
| Earth / climate | Fit one regression or single station | Infer shared latent forcing from noisy spatial sensors with transport PDE, gaps, boundary regimes and conservation constraints |
| Astronomy / imaging | Fit a single point-spread function | Joint PSF/blend reconstruction, instrument drift, variable noise, transients, deconvolution and physically consistent multi-epoch estimates |
| Biology / genomics | Simple sequence classification | Jointly infer mixture components, state transitions, contamination, assay effects and held-out intervention response from reproducible data |
| Mathematics / numerical science | Evaluate a known formula | Derive or implement a validated solver for coupled constraints with conditioning, error certification, multiple branches and independent residual verification |
| Hardware/control | Simulate one nominal plant | Recover a hybrid state-space system with mode transitions, actuator memory, nonlinear observations, sensor failures and closed-loop consistency |
| Computer systems (if allowed) | Implement isolated API endpoints | Recover from distributed partial failures with cross-component consistency, exact replay, durability and crash-safe invariants verified through external effects |

For any direction, require a real independent oracle, a coherent story of how the data could be collected, and objective acceptance margins. Domain experts should review whether the proposed inverse is scientifically identifiable and realistically difficult.

---

## 14. Troubleshooting decisions by pipeline failure type

| Gate symptom | Recommended action | What NOT to do |
|---|---|---|
| Unknown ZIP entry, forbidden extension, old TOML schema | Inspect exact gate text; fix only affected packaging/metadata; re-audit manifest | Rewrite scientific model |
| `reward.txt` missing or not literal | Repair `test.sh` exact required writes and protected path | Change scientific thresholds |
| Auto Review: vague method or unstated convention | Put full physical law and decision-affecting conventions in visible method; line up oracle/tests | Hide details to make agents guess |
| Auto Review: anti-cheat | Narrow artifacts; independent recomputation; stage truth separately; unprivileged subprocess | Add more checks against agent-reported self-scores |
| Auto Review: untested command | Test its outcome or remove it from mandatory output contract | Leave doc/test mismatch |
| Auto Review: resource contradiction | Count max invocations and reserve session headroom | Artificially reduce timeout to force failure |
| Oracle fails | Reproduce locally; check fixture validity, identifiability, solver initialization, runtime and dependency compatibility | Submit hoping a later seed passes |
| Cheat trial reward 1 | Investigate exposure of answer keys, broad artifacts, reward path, fixture naming/ID shortcuts | Simply hide the failure message |
| Frontier model passes all checks | Read trajectory; design genuinely new physics/uncertainty/latent regimes; validate new oracle | Clone tests or shrink tolerances blindly |
| Frontier model fails 1 check | Preserve the valid failure; test nearby independent regimes and generalization; use scientific margins | Copy the exact same failing assertion many times |
| Frontier rollout invalid or bundle missing | Re-run/fix provider; preserve the task while diagnosing | Count it as model reward 0 |
| Sandbox `403 spend_limit` / shared sandbox failed | Preserve evidence, follow platform's explicit retry/skip instructions, avoid pointless task rewrites | Claim task or review itself failed scientifically |

### Specific final V10 infrastructure incident

Last Auto Review gave eight sandbox provisioning errors including `SandboxException: 403: team is blocked: spend_limit`, then the UI said Auto Review had failed twice due to a **system issue** and allowed **Skip & Continue**. The confirmation explicitly stated the skip would be recorded and the validation script would still check the submission. That recovery applied to this specific platform state. Do not skip an ordinary **real review FAIL** unless the platform explicitly authorizes doing so.

---

## 15. Engineering workflow in a new task: precise, repeatable sequence

### Phase A — Ingest and understand

- Inspect all files, metadata and package structure.
- Identify scientific domain, requested artifact, available measurements, known reference, hidden-case generator and verifier.
- Read support docs and platform instructions; identify all pass/fail gates.
- Map each test to a **stated contract item** (traceability matrix).
- Establish a baseline: what the oracle and no-op do now, and what frontier agents already solved.

### Phase B — Formal scientific contract

- Write the forward physical model and/or conservation constraints.
- Specify input schema, units, data validity and missing observations.
- Specify output schema and each parameter's meaning.
- Define decision thresholds, conventions and allowed algorithmic alternatives.
- Define exact execution limits, reproducibility expectations and artifact paths.
- Verify there is no scientifically unidentifiable requirement.

### Phase C — Reference and experimental design

- Implement correct reference from inputs alone.
- Design informative calibration/experiment sequences.
- Generate held-out cases with independent seeds and different physical regimes.
- Quantify oracle error distribution, time margins and robustness.
- Validate against an independent alternative correct method or analytic limiting cases.

### Phase D — Verifier implementation

- Define outcome tests at contract, physical parameter, scientific result, forward-replay, and robustness levels.
- Keep private answer generation outside the candidate runtime.
- Invoke candidate only as an unprivileged bounded subprocess.
- Protect reward path, classify infrastructure failures separately, and ensure deterministic outputs.
- Add negative controls for plausible shortcuts.

### Phase E — Difficulty calibration

- Run validated model evaluations when platform allows.
- Analyze trajectory, not just test count.
- When too easy, replace simplifying assumptions with a *new measurable scientific coupling*, not random complexity.
- Keep proven old requirements unchanged unless feedback shows a defect.
- Make each new feature stand on its own in a visible contract and deterministic verifier.
- Iterate until the *actual* roster's valid rollouts meet the difficulty requirement; do not claim certainty from a local ablation alone.

### Phase F — Submission and evidence

- Freeze final ZIP and record SHA256/manifest.
- Run package check, Auto Review, oracle, cheat trial, Pass@1, validation.
- Save exact errors, run IDs, scientific test counts, cost, model statuses and screenshots.
- Address actual failures; record environment skips separately.
- Submit with short factual evaluation comment, truthful session duration and concise notes.

---

## 16. Change control and regression discipline

A common cause of wasting time is making broad edits while fixing a narrow pipeline complaint. V4–V7 taught the benefit of **clinical revisions**.

**For a contract-only failure:** patch the minimum instruction/README/test wording, preserve physics and fixture generation, rerun reference and independent alternatives.

**For a packing/metadata failure:** change only the manifest, TOML fields, filename type or reward shell syntax, then rerun syntax and package integrity; do not perturb accepted science.

**For an actual difficulty failure:** allow substantive new science, but add it as a coherent independent mode/experimental regime (as D → E → F), then run the *whole* oracle and verifier suite. Compare the unchanged old modules and tests byte-for-byte when intended.

Maintain a small table per revision:

```text
VERSION:
PIPELINE ISSUE (verbatim):
EVIDENCE:
ROOT CAUSE:
FILES CHANGED:
FILES INTENTIONALLY UNCHANGED:
NEW SCIENTIFIC REQUIREMENT:
ORACLE CHECKS AND WORST ERROR MARGIN:
INDEPENDENT CORRECT IMPLEMENTATION:
NEGATIVE CONTROLS:
PACKAGE/SYNTAX/SECURITY STATUS:
FRONTIER TRIAL RESULT (valid/invalid; reward):
KNOWN LIMITATIONS:
NEXT DECISION:
```

Archive hashes are useful. A V10 ZIP hash demonstrates that a new session is inspecting the same package that actually produced the successful result rather than a similarly named local draft.

---

## 17. Common anti-patterns to avoid in the next benchmark

1. **Treating solved oracle = difficult task.** Oracle should pass; agent difficulty is separate evidence.
2. **Treating invalid model rollout = agent failure.** Infrastructure failures require retrial.
3. **Blindly stacking continuous parameters.** V9's 12 coupled continuous parameters were still within reach of standard fitting.
4. **Exposing the answer in the agent image.** Verifier secrets, generators and truth must be isolated at runtime.
5. **Changing too many things at once.** Lose the causal explanation for improvements and risk regressing passed gates.
6. **Skipping independent checks.** Reported R², standard count, or fit scores are claims, not proof.
7. **Picking a tolerance solely to trip an agent.** It could reject valid methods and damage scientific credibility.
8. **Making an inverse unidentifiable.** A clever-looking hidden model with insufficient measurement contrast is unfair.
9. **Confusing random missing samples with masked missing samples.** The data format must distinguish absent, zero, and corrupted observations.
10. **Depending on candidate implementation internals.** Outcome-only grading supports more than one expert solution.
11. **Ignoring contracted CLI tools.** All required commands must be graded or explicitly scoped as nonmandatory.
12. **Forgetting worst-case timeout arithmetic.** Especially harmful when dozens of expensive reference comparisons are repeated.
13. **Counting repeated failures as independent evidence.** Test count is a weak substitute for distinct scientifically motivated cases.
14. **Claiming completed Auto Review when skipped due to infrastructure.** Accuracy in reporting matters.
15. **Assuming V10's exact model is a universal recipe.** Transfer engineering principles, not one domain's constants.

---

## 18. New-task intake prompt: paste into the next session

> We are developing a new Terminal-Bench Science task. Read the attached `context_1.md` as a proven engineering playbook, and inspect the attached current task ZIP and platform/guideline files as the source of truth. The previous LC–MS V10 task achieved Oracle 142/142 on all three trials and reward 0 for both GPT-6 and Claude Opus, with a passed Pass@1 validation. Do not automatically copy its physics or metadata.
>
> First audit structure, schema, instructions, oracle, verifier, test isolation, timeouts and current pipeline evidence. Provide a concise risk and gap analysis. Then engineer an authentic, well-specified scientific capability gap: coupled physics, meaningful hidden regimes, robust inference and/or mixed discrete–continuous identification where applicable. Build an independently correct oracle, deterministic diverse hidden fixtures, outcome-only parameter and result assertions, physical replay, anti-cheat isolation, negative controls and time/resource margins. Preserve already passing dimensions.
>
> Fix narrow packaging/review failures clinically; for a real difficulty failure, make a substantive scientifically justified harder task rather than duplicate assertions or shrink arbitrary tolerances. Run local validations and available Docker/Harbor checks. Deliver a verified submission-ready ZIP, a change manifest, oracle/negative-control evidence, honest limitations, and exact next pipeline steps. Do not claim both frontier models will fail until valid platform trials demonstrate it.

### What the new expert should ask for *only if missing*

- The current ZIP and/or editable task source.
- The exact pipeline failure screen/details, not only the final score.
- Any model trajectory, output ZIP, CTRF/reward log, or failure case.
- Domain and platform task-spec requirements that differ from this reference.
- Whether the user wants a minimally changed fix or a new scientifically redesigned revision.

### Definition of “ready to submit”

A task is ready for upload only when it has:

- Valid package and exact schema metadata.
- Readable, complete, internally consistent method and interface.
- Deterministic fixtures and a genuine input-driven oracle.
- Independently checked output science and negative controls.
- Verifier isolation, no accessible answer/reward tampering.
- Bounded execution within declared CPU/memory/time limits.
- Evidence of passed local scripts and, where possible, Docker/Harbor.
- No unresolved contradictions or undisclosed requirements.
- A clear account of which platform gates have and have not been run.

**Final rule: Science first, specification second, verification third, measured frontier difficulty fourth. Never trade away the first three to manufacture the fourth.**

---

## 19. Attachments and reference artifacts

**Successful task ZIP:** `terminal-bench-science-lcms-detector-compression-chemical-engineering-v10-revision-f.zip` (supplied in the completed conversation). Its internal `README.md`, `instruction.md`, `environment/app/docs/ASSAY.md`, `tests/test_multiplex_f.py`, `tests/resolve/generate_f.py`, `tests/resolve/model_f.py`, `tests/Dockerfile` and `tests/test.sh` are the practical reference implementation for the approaches described above.

**Do not use** the ZIP as an authority for a *different* project's current author metadata, accepted structure, rubric, or timeouts. A future new expert should inspect the ZIP bytes directly and record the hash before relying on file-specific details.

**Relevant evaluation case identifiers:**

- Successful GPT-6 Pass@1: `6773333_27345364__task__zYjjX6q` — reward 0; wrong compression orders at `MUX-405`.
- Successful Claude Opus difficulty failure: `6773333_27345365__task__DVUisma` — reward 0; wrong concentrations in revision-F cases.
- Oracle version #5: three runs with `142 passed, 0 failed` each.
- `pass5RewardValidation`: run `#83801` — **Passed**, one warning.
- Final unavailable Auto Review: run `#6773549` — infrastructure spend-limit issue and explicitly allowed skip.

This document summarizes a *confirmed successful difficulty-engineering case study* and a *reusable task-development discipline*. It is not a promise that a new frontier roster will fail, and it does not supersede the present platform's written requirements.
