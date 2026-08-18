# context_5.md: Building a second hard biology task from scratch (network-branch-spectra)

Read after `context_4.md`. It records what was done differently when the second task was designed to fail both models from the first upload, and the mistakes that cost time. Status at the time of writing is in section 9; do not assume a platform result that is not recorded there.

## 1. Choosing the task

Rules that came out of context_4 and held up:

1. The quantity must be one that frontier models can compute only by building an engine, not by recalling a formula. Here: the expected length of the genealogy branch that carries a given allele set under the network multispecies coalescent (the expected count of segregating sites with a given derived-allele pattern, the quantity behind ABBA-BABA counts and joint site-frequency spectra).
2. It must reuse a model of the world the expert knows and can verify (species networks, lineage counts, Tavare's law), but ask a different question from any earlier task, so that it is a new task and not a reskin. Same network model, new object (a length, not a probability), new query kinds, new traps.
3. Put the hardness in several independent places, not one: reticulation-correlated tables, a time integral instead of a probability, exchangeability, tiny expectations that need relative precision, and scale against a disclosed limit.
4. Keep an exact reference that is fast, and an independent truth that is slower but built on different principles.

## 2. What the models cannot shortcut

- A `branch` expectation is the integral of the probability that the branch exists. That needs the expected time at each lineage count, not only the law of the count, plus a closed rule for the unbounded root population.
- A `profile` query (allele counts per species) covers millions of allele sets. Exchangeability of alleles within a species turns it into a binomial product times one branch length.
- An `edge` query is the unrooted edge, so the two root branches are merged: branch(S) plus branch(complement).
- Sets that are rarely clades (scattered across species) have expectations from 1e-9 down to 6e-19. The logarithm is graded to 1e-9 absolute, so the length is needed to relative accuracy. This turned out NOT to be a strong lever: a correctly written double-precision matrix exponential (Van Loan block for the time integral) passes all 15 hidden instances; only the alternating closed form in double precision failed one instance (recent radiation). My first version of that calibration variant was wrong (it used the wrong Van Loan block) and made the lever look decisive; always sanity-check a variant against the closed form before trusting its row.
- `total` and `internal` must not count the lineage that is left after every allele has coalesced. It only matters when one whole side of the root is unsampled, which is exactly the instance that exposes it.

## 3. Method that worked, in order

1. Write the reference engine as a reward-accumulating version of the typed-count engine (tables of type counts; the reward is added per population as the sum over jumps of existence probability times expected sojourn).
2. Validate on closed forms before building anything else: a single population gives sfs entries 2/i, total length 2 H(n-1), internal 2 H(n-1) - 2.
3. Write the first-principles brute force (explicit clusters, continuous-time chain, 40-digit matrix exponential) on tiny networks, then the independent 50-digit truth (uniformization instead of Tavare, exact rationals for the jump chain, a different traversal).
4. Write a Monte Carlo of the generative process with explicit lineage ages and compare to the reference in standard errors.
5. Write identity checks that tie different query kinds together: total = sum of branch lengths over all proper allele sets; internal = total - single-allele branches; profile = explicit sum over sets; sum of edge lengths over splits = total.
6. Only then generate the instances, time them, and calibrate wrong methods.

## 4. The identity checks found a bug that three implementations shared

The reference, the truth and the brute force all counted the time of the final lineage above the root of the genealogy, because they all defined total length as "lineage count times time". Per-set branch lengths were right in all three, so only an identity across query kinds could show it. It matters only when a whole side of the network root is unsampled, so none of the stored values changed, but a model that follows the natural reading would get one instance wrong. The fix is to leave out the lineage that holds every allele; the brute force now uses the definitional rule (a cluster equal to the whole sample is the root and has no branch). Lesson: when three engines agree, ask which assumption they share, and add an identity that does not depend on it.

Another trap in the brute force: its cache was keyed by the configuration, not by the reward function, so two runs with different samples polluted each other. Clear caches per run.

## 5. Making the instances heavy for the right reason

- Cost is set by how many pending edges a joint table holds and by how many lineages persist, not by branch length alone. Stacked and nested reticulations (a reticulation child directly above another, two reticulations on the same recipient) are the expensive structures; plain trees stay under 2 s however large.
- Node order matters. Processing nodes in the order they become ready does not finish two hidden instances in 60 s and takes 55 s on a third; closing loops first, then joining the smallest tables, then splitting at reticulations last is the reference rule. It is not uniformly better (the overlapping-cycles instance is about 2 times slower with it), so report real numbers, not a claim of dominance.
- Scattered query sets (a quarter to half of the sample, across species) cost several times more than clades of the same size and also give the tiny expectations.
- Tune sample sizes until the reference takes 8 to 20 s on most hidden instances, never above about 21 s, against the 60 s limit. Measure on an idle machine, one job at a time. Cost is very steep in the sample size on stacked networks (33 alleles: 10 s, 35: 28 s, 40: 45 s), and queries are re-drawn when the sample changes, so re-time after every edit. Splitting an edge for a new reticulation can push an edge length below the stated minimum (0.003 < 0.004): the contract test catches it, and so should you before regenerating.

## 6. Pipeline and package notes

- Metadata keys `domain`, `category`, `subcategory` are accepted by the validator (the previous task passed with `domain = "life-sciences"`, `category = "biology"`).
- Hidden tests split by obligation: one run-and-contract test per instance and five correctness tests (totals, single-allele branches, multi-allele branches, profiles, edges). A timed-out instance then fails six tests. Total 98 tests for 16 instances.
- A shell hook blocks Bash commands whose text contains a path outside the corpus (for example a heredoc that writes `mkdir -p /root/...`). Write such files with the file-writing tool.
- Never `pkill -f` a pattern that also appears in your own command line; it kills the shell. Use `pgrep -f "name.p[y]"` style patterns.

## 7. What was measured locally

See the README of the task for the numbers. Summary: reference vs 50-digit truth within 6.4e-14 (ln); identities within 1.9e-15; Monte Carlo of the process, 65 informative queries, largest deviation 2.3 standard errors; reference 0.06 to 20 s per hidden instance; the real verifier run unprivileged gave the reference 98 of 98 in 152 s and a constant-zero program 18 pass and 80 fail; wrong-method variants fail 0 to 2 of 15 hidden instances (ready-order 13 of 15, constant-precision variants 14 or 15 of 15).

## 8. What was not done

- The models were not run on this task (no red-teaming). Whether they fail is only known from the platform.
- Harbor oracle, nop and cheat runs are done on the platform.

## 9. Status

Package `tasks/network-branch-spectra-v1.zip` built (21 files, 98 tests). Platform results (script validation, auto review, oracle, cheat trial, difficulty runs) are not known yet; add them here when they exist.
