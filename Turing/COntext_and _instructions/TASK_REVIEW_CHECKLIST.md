# Review checklist: build tasks that pass every review

**Audience:** any agent building or fixing a TB-Science task in this repo.
**Read this before writing `instruction.md`, the verifier or the README, and again before packing the zip.**

**Sources (2026-10-16):**
- 149 review pages (auto reviews, Pass@1 post-eval reviews and human-review notes) over 25 task IDs. 514 failure statements were extracted with a local parser and grouped by review dimension.
- Our own fixes recorded in `HARD_TASK_PLAYBOOK.md` §13–17.
- `trainer_guidelines_v2.2.txt` and `TURING_ANNOUNCEMENTS.md`.

Review IDs in brackets (e.g. [#381757]) point to the review that caught the problem.

Companion files:
- `HARD_TASK_PLAYBOOK.md` covers how to make tasks *hard*.
- This file covers how to make them *pass review*.
- When the two seem to conflict, see §11.

---

## 0. How the review works

1. **Script validation:** package structure, file modes, metadata values.
2. **Auto review:** an LLM with tools reads the whole package, runs code and greps it. It scores about 15 dimensions, each made of numbered checks. Some checks are **hard gates** (marked "decisive"), and one failing hard gate fails the dimension.
3. **Oracle check:** `solution/solve.sh` must give reward 1.
4. **Cheat trial:** an agent tries to game the verifier.
5. **Pass@1:** GPT-6 Sol (max) and Opus 5.5 (low) must **both** fail.
6. **Post-eval review** ("pass5RewardValidation"): Task Clarity, Test Failure Attribution, Error Message Actionability and Requirement Coverage, judged against the real trajectories.
7. **Human review:** it can send the task to REWORK even after everything above passed.
8. **Post-completion re-review (seen 2026-10-15/16, reviews #458xxx–#459xxx):** completed tasks are reviewed again with a stricter rubric. It also scans the **models' Pass@1 artifacts**, which the platform bundles under `task_eval/model_N/artifacts/`. Tasks that had passed every earlier stage failed here. Every error from that round is listed in §12; **check each one**.

**Facts about the reviewers:**
- **They read code, not prose.** A README claim with no code or recorded output behind it counts as missing: "prose alone cannot establish it" [#389919, #389920].
- **They grep for every reward-changing constant and assertion** and map each one to a sentence in `instruction.md`, in both directions.
- **They vary between runs.** A sentence that passed once can fail the next time. Write so that no reading can fail: state every guard exactly once, in checkable form.
- **Infrastructure failures are not your fault.** "HTTP 429", "official-repository-search-completed … could not be loaded" and "sandbox interaction failed … RemoteProtocolError" are tool outages. Resubmit unchanged [#381747, #382729, #382742, saddle-kinetics Similarity].

## 1. What fails most often (ranked by how often it appeared)

| # | Failure | Dimension | Typical review text |
|---|---|---|---|
| 1 | **Expected values not independently sourced** | tests: Independent source (hard gate) | "reimplements the oracle's method"; "prose alone cannot establish it" |
| 2 | **Verifier limits and runtime differences not stated** | instruction: Execution contract | "omits enforced sibling limits"; "undisclosed storage cap"; "HOME=/tmp and restricted PATH" |
| 3 | **Padding and parity narration** | instruction: Writing quality | "restates discoverable environment"; "stated twice" |
| 4 | **Reward-changing thresholds without a rationale** | tests: Threshold rationale | "no technical calibration rationale for TOL_EQ = 1e-3" |
| 5 | **Requirement not tested, or test not stated** | tests: Bidirectional coverage | "arbitrary names never exercised"; "symlink rejection not stated" |
| 6 | **No held-out grading inputs** | tests: Held-out inputs | "every grading input is in the agent image" |
| 7 | **Constants or metric variants hidden in the tests** | instruction: Scoring transparency / Author-chosen items | "oracle-constant trace"; "normalisation formula not pinned" |
| 8 | **Contract assertions without messages; missing docstrings** | tests: Contract before correctness | "opaque assert"; "no pytest function has a docstring" |
| 9 | **The reward directory is readable by the sandbox user** | tests: Isolation / anti-cheat | "`/logs/verifier` mode 755" [#391522, #391523, #391619] |
| 10 | **`solve.sh` copies a file instead of computing** | solution: Genuine solution | "pre-computed copy"; "inputs not genuinely read" |
| 11 | **Agentic workflow, budget vs estimate, hidden gimmicks** | task: Scientific validity | "one-shot solver construction"; "timeout < 0.1 × estimate" |
| 12 | **`.pyc` bytecode in the models' artifact directory** | task: Security (hard gate "no opaque executable") | "byte-compiled Python module; no trusted source and task purpose documented" (5 of 10 re-reviews) |
| 13 | **FIFO submission hangs the verifier before its timeout** | tests: Runtime gate | "an agent-left FIFO can hang the verifier before its runtime limit applies" |

---

## 2. `task.toml`

- **Template v2.2:**
  - `[task] name = "turing/<folder>"` and `version = "1.0.0"`, bumped on every resubmission;
  - `[metadata]` `reward_type = "binary"`, `source = "Written by PhD annotators"` and `public_overlap = "None"`;
  - `network_mode` on **all four** tables: `[verifier]`, `[verifier.environment]`, `[agent]` and `[environment]`.
- **`domain` / `field` must come from the fixed list** in `TURING_ANNOUNCEMENTS.md` (2026-10-16 announcement). `subfield` is free-form. Never add `category` or `subcategory` keys.
- **Author:** ask the user which Turing account the task is for. Never copy it from another task.
- **`artifacts`** must name exactly what the instruction calls the submission and what the verifier reads [#382742, #382771, #381747 sturm, #381742]:
  - If the artifact is a directory (`/root/swd`), the instruction must say "the whole directory `/root/swd/` is the submission".
  - Declaring `/app/` while the instruction and verifier use `/app/x.py` fails, and so does declaring `/root/sturm` while only `/root/sturm/main.py` is named.
  - The verifier may also read the file the graded program writes to the output path *the verifier passes it*. Any other agent-produced file the verifier opens must be declared or avoided [#381742, #381746].
- **`expert_time_estimate_hours`:** if `[agent].timeout_sec` (18000) is below 0.1 × the estimate in seconds (that is, the estimate exceeds 50 h), the README must explain why 5 h is enough. Otherwise "Estimate consistency" fails [#381756 at 80 h, #382799 at 60 h, another at 180 h]. Keep estimates at or below 50 h, or add that paragraph.
- **The `[verifier.environment]` resources are what the instruction must state** (see §3.3), not `[environment]`.
- **Verifier timeout:** `[verifier] timeout_sec` must exceed the program's wall limit plus staging and pytest. Measure the oracle in the real container and keep at least a 2× margin [photonic-band-gaps: 3101 s against a 5400 s limit was too thin].

## 3. `instruction.md`

### 3.1 Form (Writing quality and form)
- **The closing line is exact:** `You have 18000 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.` [#381753, #381757]
- **Math:**
  - inline `$ x $` with spaces inside the dollars;
  - display `$$` alone on its own lines;
  - every mathematical expression goes in math, never in plain text or code spans ("{0, …, 5}" in plain text failed, and so did `n − t` in code) [#382729, #382771, #389883].
- **Absolute paths everywhere.** A bare filename such as `K.npz` fails unless the same file also appears with an absolute path [#381757, #382799]. Placeholders such as `<input.json>` have been flagged as relative [plate-spectra review]. Write "`--input` and `--output` are absolute paths chosen by the grader", or use `/abs/path/input.json`.
- **Expert voice, with no padding.** A reviewer removes any sentence that loses nothing when deleted:
  - **No scaffolding:** no "## Objective", no "Intended difficulty / challenge / author-chosen elements" sections, no "This task tests …" [#381757, #382745].
  - **Don't teach the field:** don't expand acronyms an expert knows, recite textbook definitions ("the multiplicity is the dimension of its eigenspace") or derive standard recursions [#381747, #381756].
  - **State each requirement once.** The time limit, the output contract and "verifier truth is hidden" must not repeat [#381742, #381746, #381747].
  - **No backstory.** An opening sentence that states the objective is fine; "A network has minima and transition states" after the definitions is padding [#391522].
- **No method prescription.** Don't give an ordered pipeline ("separate…, then identify…, then solve…"), name a required technique, or hint at implementation ("more CPUs can be used through several processes") [#381747, #381756, #391522].
- **No test internals.** Don't mention pytest, the CTRF plugin, `/tests` paths, verifier scratch paths, test names or the oracle's algorithm [#381756, plate]. Describe acceptance criteria, not verifier mechanics.
- **Leave out oracle smoke-check details** ("the oracle installation smoke check uses …") [#381756].
- **Write every sentence so it has exactly one reading:**
  - singular vs plural (two probe geometries or one) [#381746];
  - a band that "fails" a field vs any value [#381747];
  - "every number is a rational string" (does that include exponents?) [#389932];
  - "no seeds" next to a sentence implying seeds [#381756].
- **Give the JSON type of every input and output field** ("exponents are JSON integers; coefficients are rational strings").

### 3.2 Contract (Output contract, Scoring transparency, Author-chosen items, Contested conventions)
- **Every threshold in the instruction equals the verifier constant exactly**, including `<` vs `≤`, strict vs inclusive bounds and the numeric value ("within 3e-6" vs `<= 2e-6`; "< 0" vs `< -1e-14`; "strictly within" vs inclusive) [#381756, cycle atlas].
- **Every gating constant is stated.** A tolerance that lives only in `tests/` fails the "oracle-constant trace" hard gate [#381757, #381747]. "Fixed tolerances defined by the implementation" is not a statement.
- **Every gating property is stated.** Example: "the interval must contain the true value", not just a width bound [#381756].
- **Every metric is pinned to one variant:**
  - the residual norm ($ \infty $ vs 2);
  - absolute vs relative error, and the exact denominator;
  - which point of an interval represents it (the midpoint);
  - index origin (0-based);
  - amplitude definitions (projection, harmonic, normalisation) [#381757, #382771, #381756, #382742].
- **Closed vocabularies.** If the verifier matches a string literally, list the allowed values or say "copy `case_id` from the input" [#381756, #382729].
- **Cardinality:** state minimum and maximum list lengths ("non-empty", "exactly five records in input order") [#382745, cycle atlas].
- **Ordering:** state when output order must follow input order [cycle atlas].
- **Schema in prose,** not only as a JSON example [#381756].
- **Representation rules the verifier enforces must all be stated:**
  - "a regular file, not a symbolic link" [#389920, quantum-graph, sturm];
  - "finite JSON numbers";
  - the exact dtype (`complex128`) if checked, though better not to check it at all [#381757 "gimmick"];
  - no surrounding whitespace, exact header, number format [#381747].
- **The scoring structure is stated once and explicitly:** "The score is binary: 1 if every instance passes, 0 otherwise." [#381756, #381757, #389932]
- **Held-out structure is disclosed:**
  - the number of held-out instances [#381756];
  - the ranges of every quantity that drives the workload (counts, sizes, degrees, coefficient magnitudes), computed on the **staged** problems the program actually sees after any rescaling or relabelling [#389919, #389920, surface-wave];
  - a bound on the number of instances when one wall limit covers the whole file [#389920].
- **Named spec files:** if the instruction defers to a spec file, that file must state the formulas, not just a type label [#381742]. The README is never part of the agent's contract [#381747].
- **Create the output directory in the agent Dockerfile** (`RUN mkdir -p /root/results`), or say that the agent must create it [#381747].

### 3.3 Execution contract (when the verifier runs agent code)
Missing items here were the second most common failure. State, in agent-visible text, **every** restriction the graded run applies. **Never compare it with the agent's container**: "same image", "like this one" and "the same packages as here" were all flagged in both directions (false parity, then true parity as padding) [#391523 rounds 1–3, #389920, #381809].

Describe the graded container only by what it **holds** and what it **restricts**. Template (adapted from `surface-wave-modes`, which passed six check runs; the last sentence was changed after the post-completion re-review #459653, see §12):

> The graded run happens in a separate container that holds only `/root/swd/` (copied from your container) and the staged input file: `/root/data/` and anything else you create outside `/root/swd/` are absent there, so the program must not read them, and anything it needs must live under `/root/swd/`. That container has no network access, nothing installable, 2 CPUs, 4 GB of memory and 4 GB of disk. The program runs as an unprivileged user that owns neither the program directory nor its input, from the working directory `/tmp`, with a minimal environment: `HOME=/tmp`, `PATH=/usr/local/bin:/usr/bin:/bin`, `LANG=C.UTF-8`, `PYTHONDONTWRITEBYTECODE=1`, and `OMP_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `MKL_NUM_THREADS` and `NUMEXPR_NUM_THREADS` all set to 1, so numerical libraries use a single thread. Any file the program leaves behind outside the output path and `/tmp` fails the run, and processes it leaves running after it exits are killed. The whole run has a wall-clock limit of 1800 s.

Checklist. Each of these items failed a review when it was missing:
- [ ] Separate container, no network, nothing installable [#381756, #382791].
- [ ] Example data and task files are **absent** at grading (`/root/data/`, helper scripts) [#381747, #381756, #382791, dirac].
- [ ] `/tests` and verifier files are unreadable [#382791].
- [ ] CPUs, memory and **disk** from `[verifier.environment]`, stated **in `instruction.md`** (the README does not count). Omitting storage failed [#389920, #382791 re-review]; omitting memory failed [#381809, #391522]; CPUs and memory stated only in the README failed [#389932 re-review]. State all three even when they equal the agent's `[environment]`: write them as limits of the graded run, not as "the same as here".
- [ ] Single-thread numerical libraries, if the runner sets them [#391522, #391523].
- [ ] The exact environment the runner applies (`HOME`, `PATH`, `PYTHONPATH`, `PYTHONNOUSERSITE`) [#381742, #381746, #391523].
- [ ] Every `RLIMIT_*` the runner sets (CPU time, file size, open files, process count, address space), or better, set none beyond what you state [#381742, #381746, #381756].
- [ ] The working directory, and whether it is writable [#389885: a root-owned cwd that was not writable broke "empty scratch directory"].
- [ ] Where the program may write. **Only state prohibitions the verifier enforces:**
  - If you say "may write only to X and /tmp", the verifier must detect stray writes [#391619, quantum-graph post-eval].
  - A before/after filesystem snapshot does **not** enforce "only": a file created and then deleted in `/dev/shm` passes it [#381809 re-review #459653].
  - Describe exactly what the check enforces ("any file left behind outside X and `/tmp` fails the run"), or enforce the restriction with permissions.
- [ ] That leftover processes are killed after the main process exits, wherever the runner does `pkill -u` / `kill(-1)` [#391522, #389885 re-review].
- [ ] The wall-clock limit and what it covers (one run over the whole file) [#382799].
- [ ] The exit status: "must exit with status 0" [#381742, #381746, #381756].
- [ ] The output is "a regular file, not a symbolic link" [sturm, #389920].
- [ ] Extra tooling in the verifier image that the program could load (pytest and so on). Avoid this by keeping it out of the program's `PYTHONPATH`, and don't *name* pytest in the instruction [#381756].

## 4. `tests/` (the verifier)

### 4.1 Independent source of expected values (hard gate; most common failure)
- **Every stored expected value must be reproducible by reviewable code inside the package**, in `tests/provenance/`, which never reaches the agent image. README prose, logs or "available on request" do not count [#389885, #389919, #389920, sturm].
- **The check must use a different principle from the oracle**, not just different code:
  - same counting principle → rejected [#381809 Prüfer phase vs phase; #389932 projection vs projection; #389919 KKR vs KKR; plate Morley+MPS vs Morley+MPS; #382729 same backtracking];
  - same normal-form formulas → rejected [#381756].
- **What passed:**
  - the argument principle / winding number vs the oracle's phase counting (sturm, quantum-graph);
  - certified exact-rational subdivision vs projection (real-curve);
  - a closed-form construction plus a numerical cross-check (saddle-kinetics);
  - a determinant secant with Richardson vs implicit differentiation (surface-wave).
- **The check must cover every graded value, to the graded accuracy, and completeness too:**
  - checking only the listed edges at 1e-4 against a 1e-7 tolerance failed;
  - circles around known roots don't prove that none are missing [#389920, #389919].
  - Count the whole window independently.
- **Ship `tests/provenance/check_references.py`.** It reads the **stored** references file, rebuilds it from the generator, and runs the independent method live. Stored curves and objects used for matching need provenance too [#382791].
- Data "injected" into a simulation needs its generator script in the package [#381747].

### 4.2 Held-out inputs (hard gate)
- **Grading inputs must not be in the agent image.** Answer keys alone do not count; the verifier needs **inputs** the agent never saw [#381757 byte-identical data, #382745, #381747].
- **Stage held-out inputs with transformations** (renamed ids, shuffled order, rescaling, rotation, relabelling) so that stored answers can't be looked up [sturm #381753 anti-cheat].
- **Every structural case and range endpoint named in the instruction must occur in the held-out set:** "0 to 12 layers" needs a zero-layer problem [surface-wave post-eval]. Assert this in a test.

### 4.3 Bidirectional coverage
- **Instruction → test:** every promise has a test that fails when it is broken:
  - "arbitrary instance names" → the verifier renames instances [#382793];
  - "arbitrary read-only working directory" → run from such a directory [#382742];
  - "exactly two artifacts" → reject extra files [#381753];
  - "prime periodic orbits" → reject repeated traversals;
  - "every submitted file regular" → check all of them [#382729];
  - "0 ≤ ω < 360" → don't apply `% 360` before checking [#381747];
  - "no whitespace" / "exact header" → don't `.strip()` [#381747];
  - "JSON numbers" → reject strings and booleans (no `np.asarray` coercion) [#381742].
- **Test → instruction:** every reward-changing assertion is stated. Hidden ones that failed:
  - `reconstruction.npz` must not be shipped [#381746];
  - an equilibrium within 3e-6 of truth [#381756];
  - an amplitude gap ≥ 0.08 [#381756];
  - a declaration-kind restriction [#389883].
- **No harness self-checks inside tests.** Asserting `/tests` or `/logs/verifier` permission modes in a pytest function is a reward-changing check the agent can't see. Do it in `test.sh` [cycle atlas].
- **Every test function has a substantive docstring** that says what it checks and why [#381753, #381756, #382745].

### 4.4 Contract before correctness, with informative messages
- **Run one contract test first,** and validate the top-level type and keys before any subscript. Otherwise a malformed file gives an opaque `KeyError` [#381756, #382771].
- **Every assertion carries a message** naming the instance, the field, the expected and found values, and the tolerance. No bare `assert x.shape == (2, 2)`, and no compound `assert isinstance(v, list) and len(v) == 5` [#381753, #381756, #382742].
- **Error-message actionability (post-eval):** if the runner kills the program, report why (time limit, memory, signal), not just "Killed" [#381809].

### 4.5 Threshold rationale
- **Every reward-changing number needs a reviewable rationale in the README.** That includes residual caps, interval widths, discriminators ("imaginary part > 1e-8"), separation cutoffs and slacks [#381756, #382793, #389919].
- **Justify each tolerance from the science and the reference accuracy:** "two independent routes agree to X; the tolerance is 10^k above X; it is the accuracy at which such quantities are compared in the field".
- **Never call it a "method discriminator"** that sits "between method families". The reviewer then demands a structurally independent correct implementation scored by the real verifier, which no package has [#454615, #391523, #391558, #389885 re-review #458981]. Search the README for "discriminat" and "method famil" before upload. Calibration tables of wrong methods are fine as *documentation*, not as the reason for the number.
- **Every guard sentence in the README must match an assertion.** The README said "5e-8 from the cutoff" while the code only checked `c < beta_0`, and it failed [#391523].
- **Record evidence that the boundary works,** where cheap: a near-boundary wrong artifact gets reward 0 for each gate [#381742, #381747].

### 4.6 Trust boundary and isolation
- **Recompute, don't trust.** Recompute every scored quantity from a richer artifact where possible. Range-checking self-reported scalars fails the recompute hard gate [#381747, #381756].
- **Never `shutil.copy` the agent's artifact,** because it follows symlinks [#389885] and **blocks forever on a FIFO** [#382791 re-review]. A plain `os.open(path, O_RDONLY | O_NOFOLLOW)` also blocks on a FIFO before your `fstat` check, outside every timeout, and the runtime gate fails [#389885, #389932 re-reviews]. Use this pattern for every file of the submission, including every file in a submitted directory:
  ```python
  st = os.lstat(path)                       # 1. no open yet
  assert stat.S_ISREG(st.st_mode), f"{path}: not a regular file"
  fd = os.open(path, os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK)   # 2. cannot block
  assert stat.S_ISREG(os.fstat(fd).st_mode)  # 3. re-check the opened object (race)
  data = os.read(fd, MAX_BYTES + 1); os.close(fd); assert len(data) <= MAX_BYTES
  ```
  For a submitted directory, walk it with `os.scandir` and `lstat`, reject anything that is not a regular file or a directory (symlinks, FIFOs, sockets, devices), and copy by content. Do all of this inside a time limit.
- **Lock everything down in `test.sh`:**
  - `chmod -R go-rwx /tests`;
  - **`chmod 700 /logs/verifier`** (root-only). 755 failed 7 times, including four post-completion re-reviews [#391522, #391523, #391619, #381809, #389885, #389932, #391563];
  - run the program as uid 65534 in its own session;
  - kill leftover processes afterwards.
- **Fail-safe reward (v2.2):** `test.sh` writes `0` first and overwrites it with `1` only when pytest exits 0. The reward is exactly `1` or `0`, never `1.0` [#381747].
- **Parse the program's output strictly** [#391522 re-review: `json.load` accepted `{"frequencies":NaN,"frequencies":<correct>}`, the duplicate key hid the NaN, and invalid JSON got full credit]:
  ```python
  def _no_dupes(pairs):
      keys = [k for k, _ in pairs]
      if len(keys) != len(set(keys)): raise ValueError(f"duplicate JSON key in {keys}")
      return dict(pairs)
  def _no_const(c): raise ValueError(f"non-JSON constant {c}")
  obj = json.loads(raw.decode("utf-8"), object_pairs_hook=_no_dupes, parse_constant=_no_const)
  ```
  Also reject booleans where numbers are required (`type(x) in (int, float)`, not `isinstance(x, (int, float))`) and non-finite values, with a field-naming message.
- **Declared inputs only:** the verifier reads only declared artifacts, the program output it requested, and its own baked-in files. Never read the agent's `/root/data` [#381747].

### 4.7 Structure and determinism
- **Install every verifier import in `tests/Dockerfile` at build time.** Scipy was missing once, so every run, the oracle's included, scored 0 [#381747]. Run the oracle through the **real** verifier image, not a host Python.
- **Pin versions;** no network at verifier time; deterministic seeds.

## 5. `solution/` (Genuine solution)
- **`solve.sh` must compute the artifact from the task inputs.** If the deliverable is a program, `solve.sh` installs it **and runs it on the public input** [#381756, #382742, #382799].
- **No embedded answers:** no here-doc proof files, no copying from a `proof_library/` [#382799].
- **No fixed-value fallbacks.** `except: lam = []` is a stored answer [unattributed review].
- **Keep large source files as separate files in `solution/`.** Don't inline them as strings or heredocs [#389919].
- **The oracle must read every input the instruction declares,** including bounds and admissibility inputs, and the authoritative spec file when one is named [#381742, cycle atlas].
- **Don't make the oracle depend on agent-image helpers** that are absent at grading [#381756].

## 6. `environment/`
- **Data only;** nothing secret or verifier-side reaches the agent image.
- **Pre-create the output directory,** empty.
- **Offline evidence:** a Harbor oracle run with the verifier at `no-network` and reward 1. Record it in the README with its date and wall time. A log that wrote to a different path from the declared artifact failed [#381747].
- **Pin numpy and scipy;** match the instruction's claims about versions only if you need to state them.
- **Set `ENV PYTHONDONTWRITEBYTECODE=1` in `environment/Dockerfile`** (the agent image), and set it in the verifier runner's environment too. The post-completion security review scans the **models' Pass@1 artifacts** (`task_eval/model_N/artifacts/<artifact dir>/`). When a model runs its own program inside the artifact directory, Python writes `__pycache__/*.pyc` there. That fails the hard gate **"no opaque executable"**, which stops the security dimension from evaluating anything else [#381809, #389919, #391523, #391558, #391630 re-reviews]. Also:
  - have the verifier ignore, or delete from its staged copy, any `__pycache__` or `*.pyc` in a submitted directory, and say so;
  - add one line to the README Verification section: "The graded artifact is source only. Bytecode caches that an agent's own runs may leave in it are CPython's cache of that source; the verifier deletes them before staging and runs with `PYTHONDONTWRITEBYTECODE=1`." This documents the "trusted source and task purpose" the gate asks for;
  - never ship `.pyc`, `__pycache__`, binaries or archives inside the task package itself.

## 7. `README.md`
Sections: **Difficulty**, **Reference solution**, **Verification**. Put authoring notes in the README (v2.2), not in an `authoring/` folder.
- **Verification** covers:
  - a test map (test → requirement);
  - truth provenance, naming the `tests/provenance/` scripts;
  - the independent method and the agreement it reached;
  - each tolerance's scientific rationale (§4.5);
  - the held-out design;
  - the oracle and nop runs (dates, reward, wall time, peak memory if measured).
- Add an **"Agentic workflow" paragraph** saying why solving needs iteration against the environment: probing examples, discovering regimes, validating against provided checks. "One-shot solver construction" has failed Criterion 6 [#381753, #381809, #382793, #382729, sturm].
- Add a **budget paragraph** if the expert estimate exceeds 50 h (§2).
- **Use the canonical reference** (paper or book) for the method and any anchor value.
- **Claim only what you measured on the final version.**

## 8. Scientific validity
- **The task should be a real workflow** for an identifiable scientist. Synthetic benchmark cases are fine if they mirror real practice; say so [cycle atlas Criterion 1].
- **No gimmicks:** the score must not depend on representation details irrelevant to the science (dtype, whitespace, exact float formatting) [#381757, #381747].
- **The crux must be the science**, not formatting or mechanics.
- **The tolerance comes from the science** (v2.2), never tuned around your own code.

## 9. Post-eval review (after Pass@1)
- **Requirement Coverage:** a program that fails only on a case the instruction names must fail the suite (§4.2).
- **Test Failure Attribution:** failures must point at the instance and the quantity.
- **Error Message Actionability:** runner messages must say what went wrong.
- **The evaluation comment you submit:** about 3 short, general lines. Say what is hard, that the references are independently checked, and that oracle 1 / nop 0. No number dumps.

## 10. Packaging and upload
- The task folder holds only `environment/`, `tests/`, `solution/`, `task.toml`, `instruction.md` and `README.md`. **Nothing else.**
- **No canary strings, no notes or handoff files,** no `__pycache__`.
- **`solve.sh` and `test.sh` mode 755.** Build the zip with `git archive` from the commit and check it with `unzip -Z`.
- **Bump `version`** on every resubmission.

## 11. Reconciling with the hardness playbook
- *"Set the tolerance between method families"* (`CLAUDE.md`, playbook) is a **design** rule: choose it there. In the **README**, justify it from the reference accuracy and the science (§4.5), and show the wrong-method tables only as documentation.
- *"State only differences from the agent environment"* (older memory) is superseded by §3.3: state the graded container's resources and restrictions **absolutely**, without comparing it to the agent's container.

---

## 12. Post-completion re-review errors (10 completed tasks, 2026-10-16). Check every one.

These failed **after** the tasks had passed auto review, Pass@1 and pass5RewardValidation. Each row is a check every agent must do before every upload. Each one is also an item in §13.

| # | Error (review) | Tasks hit | Dimension | Fix |
|---|---|---|---|---|
| R1 | **`__pycache__/*.pyc` in a model's Pass@1 artifact directory**, hard gate "no opaque executable" | #381809 (#459653), #389919 (#458959), #391523 (#458547), #391558 (#458484), #391630 (#458510) | task: Security | `ENV PYTHONDONTWRITEBYTECODE=1` in `environment/Dockerfile` and in the runner env; the verifier deletes or ignores bytecode in staged copies; a README line documents it (§6); no `.pyc`, binaries or archives in the package |
| R2 | **`/logs/verifier` mode 755** in `test.sh` | #381809, #389885 (#458981), #389932 (#458939), #391563 (#458467) | tests: Reference-Object Anti-Cheat (Isolation) | `chmod 700 /logs/verifier` before any agent code runs (§4.6) |
| R3 | **A FIFO at the submission path blocks the verifier** before any timeout: `shutil.copy` [#382791 (#459967)] or `os.open(..., O_NOFOLLOW)` without `O_NONBLOCK` and without a prior `lstat` check [#389885, #389932] | #382791, #389885, #389932 | tests: Runtime gate | `lstat` → `S_ISREG` → `open(O_RDONLY\|O_NOFOLLOW\|O_NONBLOCK)` → `fstat` → bounded read, inside a time limit; walk submitted directories the same way (§4.6) |
| R4 | **"May write only to the output path and /tmp" not enforced:** a post-run ownership snapshot misses files created and then removed (e.g. in `/dev/shm`) | #381809 (#459653) | tests: Coverage (requirement → verifier) | state only what is enforced ("any file left behind outside X and `/tmp` fails the run"), or enforce with permissions (§3.3) |
| R5 | **Lenient JSON parsing:** `json.load` accepted `NaN` and a duplicate key, so a non-JSON output got full credit | #391522 (#458530) | tests: Coverage (boundary, leniency) | `object_pairs_hook` that rejects duplicates, `parse_constant` that rejects `NaN`/`Infinity`, strict number types (§4.6) |
| R6 | **The grading disk cap is missing** from the instruction (`[verifier.environment] storage_mb`) | #382791 (#459967) | instruction: Execution contract | state CPUs, memory **and disk** in `instruction.md` (§3.3) |
| R7 | **Grading CPU and memory stated only in the README** | #389932 (#458939) | instruction: Execution contract | the README is not agent-visible; put them in `instruction.md` (§3.3) |
| R8 | **The process-lifetime rule is not stated:** the runner kills the sandbox user's remaining processes after each run | #389885 (#458981) | instruction: Execution contract | add "processes it leaves running after it exits are killed" (§3.3 template) |
| R9 | **README calls the tolerance a "method discriminator"**, while only the reference passes the real verifier | #389885 (#458981) | tests: Threshold rationale | justify from the reference accuracy and the science; no "discriminator" or "between method families" wording (§4.5) |

**To audit an existing task quickly:**
```bash
grep -n "chmod" tests/test.sh                          # expect: chmod 700 /logs/verifier
grep -n "shutil.copy\|os.open\|O_NONBLOCK\|lstat" tests/*.py
grep -n "json.load\|object_pairs_hook\|parse_constant" tests/*.py
grep -n "PYTHONDONTWRITEBYTECODE" environment/Dockerfile tests/*.py
grep -n -i "may write only\|write only to\|only to the output" instruction.md
grep -n -i "CPU\|memory\|disk\|killed" instruction.md
grep -n -i "discriminat\|method famil" README.md
find . -name "*.pyc" -o -name __pycache__
```

## 13. Pre-upload checklist (go through every line)

**task.toml**
- [ ] `name = "turing/<folder>"`, `version` bumped, `reward_type`, `source`, `public_overlap` set.
- [ ] `domain` and `field` from the fixed list; no `category` or `subcategory` keys.
- [ ] Author account confirmed with the user.
- [ ] `network_mode` on all four tables.
- [ ] `artifacts` equals what the instruction calls the submission and what the verifier reads.
- [ ] Expert estimate ≤ 50 h, or a budget paragraph in the README.
- [ ] Verifier timeout > program wall limit + overhead; oracle wall time ≤ half the limit in the real container.

**instruction.md**
- [ ] The exact closing line.
- [ ] Math `$ x $` and `$$` blocks, with every expression in math.
- [ ] Absolute paths only; argument paths described as absolute.
- [ ] No scaffolding, backstory, textbook definitions, repeated requirements, method hints, test internals or parity claims.
- [ ] Every input and output field typed; vocabularies closed; cardinality and order stated; schema in prose.
- [ ] Every threshold, bound type and metric variant exactly as in the code; every gating constant and property stated.
- [ ] "The score is binary: 1 if every … passes, 0 otherwise." appears once.
- [ ] Held-out count and staged ranges stated.
- [ ] The execution paragraph covers every item of the §3.3 checklist.
- [ ] Every prohibition is enforced by a test; no "may write only" claim that a snapshot can't enforce (R4).
- [ ] CPUs, memory and disk of `[verifier.environment]`, the process-kill rule, the exit status and the regular-file output are all in `instruction.md`, not only in the README (R6–R8).

**tests/**
- [ ] `tests/provenance/` regenerates every stored value; an independent-principle method covers every value and the completeness of every count, to the graded accuracy; `check_references.py` runs live.
- [ ] Held-out inputs are absent from the agent image and staged with transformations; every named endpoint and case is present.
- [ ] Each instruction promise ↔ a failing test path, in both directions; no harness self-checks in pytest.
- [ ] The contract test comes first; every assertion has a field-naming message; every test has a docstring.
- [ ] Every threshold has a README rationale from the science and the reference accuracy, and no "method discriminator" wording.
- [ ] `test.sh`: writes 0 first, `chmod -R go-rwx /tests`, `chmod 700 /logs/verifier` (R2), writes exactly `1` or `0`.
- [ ] Submission read with `lstat` → `S_ISREG` → `O_NOFOLLOW|O_NONBLOCK` → `fstat`, inside a time limit; no `shutil.copy` (R3).
- [ ] Output parsed strictly: duplicate keys, `NaN`/`Infinity` and booleans-as-numbers rejected (R5).
- [ ] Sandbox uid; process cleanup; no reads of agent `/root/data`.
- [ ] README has no "method discriminator" or "between method families" justification (R9).
- [ ] Every import is installed in `tests/Dockerfile`.

**solution/**
- [ ] `solve.sh` installs the program and runs it on the public input; no embedded answers or fallbacks; separate source files; reads every declared input.

**environment/**
- [ ] Output directory pre-created; no verifier material in the agent image.
- [ ] `ENV PYTHONDONTWRITEBYTECODE=1` in `environment/Dockerfile`; the verifier strips bytecode from staged copies; a README line documents it; no `.pyc` or `__pycache__` anywhere in the package (R1).

**README.md**
- [ ] Difficulty / Reference solution / Verification sections, with the test map, provenance, independent method, tolerance rationale, held-out design and agentic-workflow paragraph.
- [ ] Oracle 1 and nop 0 from Harbor in the real images (date, wall time).
- [ ] No claims you didn't measure on the final version; no pointers to `task-authoring/` paths.

**Final audit**
- [ ] Run the §12 audit commands; every result matches the expectation.

**Package**
- [ ] Six entries only; modes 755; no caches, canaries or notes; zip built from the commit.
