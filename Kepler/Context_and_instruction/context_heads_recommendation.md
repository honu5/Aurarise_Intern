To harden a tasks use these three tips
- The model have to cover or reach multiple files and folder to solve the bug. You are training a model not giving a task to directly solve. SO think out of the box, do your best to make the model know new approaches and novel ideas by giving a multi-step, multi-file complex tests and task.It should not have to be unsolvable as well. The core idea is the model should have to look for multiple ways and use multiple steps to solve your task

- Dont make the instruction.md too clear or direct forward. Dont mention about the fixes or how to fix , you instruction should have to be bug-focused . You dont have to be biased on the approach the model solves the task , let the model uses its own way.So dont mention How to fixes, where the bug found(file or block of code).Let the model to find out it.

- the fix should have to be Multiple required modules and canonical audit artifacts verified across separate processes and multiple cutoffs.

- the instruction should have to be  an outcome-oriented instruction: it will describe the audit failure and required deliverables, but not prescribe how to implement the service. All policy rules that affect verification will remain documented.


regarding the instruction ambiguity , it should not have to  violate the project law or instruction, you are not hiding the important info , we could not do that and it is checked under the piplelines what you would do is 

-Dont be direct forward and tell the model how to solve the bug or what fiels and what part to fix to pass the tests

-Only mention about the bug not the solution, that is what the model do not instruction.md

-Dont explicitly or exactly mention everything we are training a model not asking a model to do a specific task so the model should have to learn and trained complex  things by its own


You need to do a significant hardening action to make tests more hard and need multi step actions from the model to be solved and the model should have to access multiple files to solve the tests.The test should not have to be solved with a direct change or fix on a siingle file. Plus the instruction should not have to be tooo clear and direct forward. While keeping the fairness of instruction make the instruction bug oriented and talk about the bug instead of describing how to fix and listing the exact file and block of code  with in  the file


Harden the task based on the context.md files for from approved tasks , the pipleinresult and trajectory chat


Plus never forget these two non compromisable run audit criteria, task specification and difficulty crux, make sure they are met and the zip passes these two reviews in run audit

Plus since many people are writing the instruction with AI it is failing at similarity  check, so humanize our instruction so that it would be different from others and common AI patterns


And please remember that you may resubmit a rejected task (if it fell in needs review and then went to rejected)

3:29 AM
Common rejection reasons

Undisclosed convention decides pass/fail. A rule, threshold, or tie-break the instruction never states — but the verifier enforces exactly — with correct-otherwise solutions failing on it alone.
The environment actively misleads, not just stays silent. A doc or shipped tool asserts something false about the mechanism being graded (wrong explanation, wrong simulator, wrong default). Worse than silence — an agent following the one authoritative source gets penalized for it.
Failures cluster on one assertion. Most failing trials die on the same non-central check while everything hard passes. The single highest-signal test: group failures by which assertion tripped — if one dominates, it's a spec bug, not eight competence failures.
The graded reading contradicts professional practice. The "correct" answer is something a real domain expert would flag as wrong (e.g., leaving broken invariants in place, rejecting a valid input on an undocumented rule). Diligence gets punished instead of rewarded.
Reference is byte-identical to the grading oracle. Nothing ever tested whether the prose actually pins the oracle's behavior, so ambiguities survive undetected.
Verifier accepts what it shouldn't, or rejects what it shouldn't. Tooling the agent needs isn't in its image; a format check (diff prefix, tar layout, index base) fails correct output; a static gate is internally inconsistent (bans one safe pattern, allows a riskier one).
Metadata doesn't match the shipped bundle. Stale counts, budgets, or rule descriptions in task.toml/README that no longer reflect the actual environment.
Cheat probe reveals the real defense is incidental. A wrong-but-clever submission is caught by a side effect (timeout, coincidental scoring) rather than by the check that's supposed to catch it.
Margin between correct and best-wrong is too thin, or unmeasured. No stated headroom, or the gap is small enough that seed/host variance could flip it.


Hi everyone, as the tasks are getting reviewed there is a common pattern of the instruction file being below contract quality.

The one rule that matters most: every graded assertion must trace to a sentence in the instruction. Walk your test file line by line; for each assertion, find the sentence that tells the agent about it. If there isn't one, write it or stop grading it.

The gaps cluster in four places:

📌 Boundaries and conventions. 0- vs 1-based indexing, < vs <= at a timestamp, ties, units, signs, empty cases. Whole tasks died on a rank base and on a +δ vs −δ sign.

📌 Definitions of graded quantities. If you grade residual_m, attempts, real_tokens, or cost, define it, including what's excluded.

📌 Docs that contradict your reference. A spec asserting an invariant the oracle violates, or stale counts ("forty scrapes" when 26 ship).

📌 Verifier requirements absent from the instruction. Internal field names, file-layout rules, forbidden source strings, required exports.

Then run two checks before submitting:

📌 Identifiability. Enumerate readings a competent solver might try, not just your own candidate list, keep those reproducing all published evidence, and score them against the graded set. If two survive and disagree, add discriminating evidence rather than more prose.

📌 Shortcuts. Score the dumbest positional or constant strategy you can think of. If it passes, regenerate the data.

Also validate tolerances with a second, independently written implementation rather than against your own reference.

📌 The mental model: you know the answer, so your instruction reads as complete. Hand it to someone who has never seen your reference and ask what decisions the text doesn't settle. Each one is a sentence or a worked example you owe them. The task should be hard because the problem is hard, not because the contract is incomplete.