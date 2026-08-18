---
name: tb-science-discover
description: Find, compare, and document evidence-backed Terminal-Bench-Science problem candidates, primarily in life sciences. Use for research, candidate screening, and shortlists; use tb-science-harden for selected-task formulation and development. Do not expand routine repairs or reviews into discovery.
---

# Discover TB-Science problem candidates

Use the objectives, 5–10-hour agent-work target, and requirements in
[AGENTS.md](../../../AGENTS.md). Investigate the science yourself; the author is a
programmer, not a domain scientist. Identify promising, solvable foundations for
demanding tasks, not merely interesting papers or difficult-sounding topics.

Input: the requested scientific scope, any starting resources or candidate
records, and known constraints. Output: documented candidates and a justified
shortlist with provisional hardening directions. Discovery does not produce a
fully formulated task or a submission-readiness claim.

## 1. Load the scope and use hardening to guide the search

Read existing relevant records under `research/candidates/` before creating
near-duplicates. Follow the active brief's domain and output requirements. This
skill primarily supports life sciences; do not narrow unrelated repository work
to biology or substitute pure mathematical difficulty for a biological task.

Read [the seven discovery methods](references/discovery-methods.md). They are
complementary search and adaptation options, not an acceptance ranking or a
mandatory sequence. Use several where they strengthen a candidate.

Consult [tb-science-harden](../tb-science-harden/SKILL.md) and its relevant
references while screening:

- [Life sciences](../tb-science-harden/references/life-sciences.md) for biological
  decisions, interacting constraints, and data-supported difficulty.
- [Numerical mathematics](../tb-science-harden/references/numerical-mathematics.md)
  when numerical demands materially strengthen the requested scientific result.

Apply their design reasoning to assess potential. Reading the hardening skill
here does not authorize task implementation. Do not wait until task development
to ask whether a candidate can plausibly meet the difficulty target.

## 2. Investigate the scientific and resource foundation

Search primary research, benchmarking studies, supplements, official datasets,
and maintained method repositories. Inspect the relevant methods and results,
not only abstracts, search snippets, or resource homepages. Verify current tool
capabilities and access conditions when they affect the proposal.

For each serious candidate, establish:

- The biological question, available observations, and proposed scientific output.
- The original study's demonstrated solution route and what it actually validates.
- Exact data, code or sufficiently complete method specifications, and evaluation
  resources. Record access restrictions, versions, and resource needs when known.
- How the observations support the proposed inference, and separately how the
  requested output could be checked independently of the new oracle.

Prefer working reference implementations whose necessary dependencies are
accessible and reproducible in the target Linux container. Assess what the
proposed task actually requires, not merely which software the source study used.

A replacement implementation may be substantial, but its scientific scope must
be clear: identify the exact component to implement, sufficiently complete
specifications, and independent numerical or scientific checks. An unspecified
software rebuild is not an established solution route. Do not invent missing
algorithms or count installation problems as scientific difficulty.

Do not recommend pursue when essential credentials or licenses are unavailable
and no supported alternative exists. Record access and redistribution restrictions
that affect packaging. For large source archives, identify a feasible preparation
or subsetting route that preserves the required evidence and scientific challenge.
Assess source-data preparation separately from the packaged task's requirements;
use actual project limits rather than arbitrary size or file-type prohibitions.
Full implementation and container verification belong to task development.

Use traceable source URLs or identifiers and precise locators for consequential
claims: methods sections, supplementary tables, dataset files, or code paths.
Distinguish **reported by the source**, **inspected locally**, **reproduced**, and
**proposed by the authoring agent**. Record the scope of any local check; opening a
repository or running a toy example is not reproduction of the scientific result.

Before recommending pursue, verify access to the actual required resources and
inspect representative contents or structure of the intended inputs and relevant
evaluation data. Check that essential metadata contain usable values and that
necessary identifiers connect the measurements, metadata, and evaluation records.
A paper's availability statement, a responding landing page, or column names alone
are insufficient. Record the files inspected, findings, and limitations.

Use targeted inspection where practical; downloading every source archive or
reproducing the complete analysis is not required during discovery. When essential
access or data usability remains unchecked, recommend investigate further and
name the specific missing check.

Prefer established integrations and supported harder settings. Explain the
relationship between the exact measurements and target; a shared study name,
recorded covariate, or known generating answer is not sufficient by itself.

## 3. Assess concrete hardening potential

Describe the candidate problem, not a prescribed sequence of packages. Identify
substantial biological decisions and how their results would constrain each
other. Use the hardening references to propose relevant additional demands.

Separate each opportunity into:

- **Existing:** present in the source problem or available inputs; cite evidence.
- **Proposed, supported:** an adaptation with an identified scientific basis that
  still needs implementation and checking on the proposed task.
- **Exploratory:** an unresolved possibility; state the missing evidence.

For every substantial opportunity, connect the scientific decision to supporting
observations, dependencies, plausible mistakes or shortcuts, and affected outputs.
Explain the biological value of proposed mathematical demands. Do not present an
exploratory addition as established, or use generic layer names as proof of work.

Assess the strongest plausible correct end-to-end approach, including appropriate
package settings, published workflows, and joint models. Explain what remains
from the agent-visible inputs after allowing that approach. Count shared work
once; do not infer effort from output count, script length, default failures, or
finished-program runtime. Give assumptions and uncertainty, not invented timings
or claims of measured frontier-agent failure.

## 4. Screen risks without requiring a finished benchmark

Check known TBS requirements through the existing instructions. Identify resource
constraints, unsupported targets, incompatible observations, evaluation gaps, and
likely answer exposure. Distinguish concrete defects from unresolved checks. Do
not invent an execution budget or assert acceptance from a paper's reputation.

Assess method reuse separately from direct answer exposure. Inspect relevant
supplements, annotations, repositories, metadata, and data releases for obvious
answer access or trivial transformations. Record what was inspected and what
remains for task-development checks; a recent dataset or unsuccessful search does
not establish protection. Preserve information needed to solve the problem.

Use focused reproduction or feasibility checks when they resolve an important
selection uncertainty. Do not require a completed oracle, grader, Docker image,
or long frontier-agent trial before documenting a promising candidate. Do not
silently turn discovery into full task development. Substantial authoring effort
is acceptable; unsupported science is not repaired by confident prose.

## 5. Document, compare, and stop at the requested boundary

Use [the candidate template](assets/candidate-template.md) to create or update
`research/candidates/<problem-slug>.md`, relative to the repository root. Keep
these records author-only, outside task upload roots and agent-visible assets.
Write a record for each shortlisted candidate and any serious candidate whose
unresolved or negative findings are useful to retain. Do not fabricate records to
fill a quota. Preserve existing evidence when updating the same candidate.

Choose a recommendation using the evidence collected during discovery:

- **Pursue:** Essential resources and necessary data/metadata have been inspected;
  the target has a supported solution route and a specific independent evaluation
  source; implementation and packaging have a credible feasibility basis; and
  concrete, data-supported hardening directions plausibly support the 5–10-hour
  frontier-agent target after accounting for the strongest legitimate complete
  approaches. No known blocking scientific, access, evaluation, or resource defect
  remains unresolved. This is a recommendation to develop the candidate, not a
  claim of measured difficulty or TBS validation.

- **Investigate further:** A consequential discovery question remains unresolved,
  such as access to essential files, usable metadata, necessary method
  specifications, or whether the proposed evaluation source supports the target.
  Identify the specific check that would resolve the recommendation.

- **Not recommended in its current form:** Evidence establishes a blocking defect,
  or investigation has not identified a credible route to a valid, sufficiently
  demanding task. State the concrete reason and any supported repair opportunity;
  do not substitute an unsupported prediction of platform rejection.

Unfinished implementation-stage checks belong in **Next development checks**.
A completed oracle, grader, container build, or lengthy frontier-agent trial is
not required for pursue when the discovery evidence above is sufficient.

Compare candidates by scientific support, usable resources, independent evaluation
potential, remaining difficulty, and consequential risks. Do not use method counts,
script length, or default-package failures as quality scores. Preserve substantial
scientific work rather than favoring routine tasks for authoring convenience.

Keep candidate records concise and specific. Record evidence and consequential
uncertainties, omit inapplicable detail, and refer to existing evidence instead of
repeating general warnings throughout the record.

Return the record paths, a concise comparison, and the most important next checks.
For discovery-only requests, stop at those documented proposals. When the user
has requested end-to-end work, carry the selected record into
[tb-science-harden](../tb-science-harden/SKILL.md) and the existing development
skills without an invented approval gate. A supplied selected problem may enter
hardening directly; discovery is not a compulsory prerequisite.

## Web research

Discovery requires live web research. Use available web-search
tools to investigate scientific literature, benchmark repositories,
datasets, reference implementations, and evaluation resources.

Conduct multi-step research:

- Search broadly across relevant scientific fields and benchmarks.
- Prefer primary papers, supplementary materials, and official repositories.
- Follow sources to verify important scientific claims.
- Investigate current software capabilities and available alternatives.
- Inspect actual data and code when evaluating serious candidates.
- Cross-check consequential claims against independent evidence.

Do not rely solely on search snippets, cached knowledge, or an
AI-generated research summary.

If live search or required resource access is unavailable, report
the limitation and do not claim those resources were verified.
