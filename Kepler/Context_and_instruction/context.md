Instruction

Authoring Frontier Bench tasks
This project collects expert-authored tasks for Frontier Bench — a benchmark of realistic, economically valuable computer work that today's best agents cannot yet do. Each task is a self-contained bundle in the harbor task format: an instruction, a containerized environment, your reference solution, and a sealed verifier that grades pass/fail. The bar is high and the pipeline is strict; read this page fully before your first submission.

Payout per approved task

$300
Science · Software · ML
$200
Operations · Security · Hardware · Media
Flat rate per approved task, by domain (USD). Human review happens after the automated pipeline gates pass — see Review & payment.

What is Frontier Bench
Beyond-frontier difficulty. Tasks should sit well past current model ability: an expert takes hours to days; frontier agents fail for meaningful reasons — not because of trivia, missing context, or artificial handicaps.
Real work, broad domains. Anything a person would be paid to do on a computer and that can be verified programmatically: science, software, ML, business operations, security, hardware, media. Lean into your strongest domain — a couple of genuinely hard tasks from deep expertise beat a pile of shallow ones.
Binary, machine-checkable outcomes. A verifier runs after the agent finishes and scores exactly 0 or 1 — a solution passes verification if and only if it completes the instruction.
Open internet. Agents keep their full capabilities, network included. Disabling access is not a valid source of difficulty — and solutions to your task should not be findable online.
Core workflow
Pitch the idea first (recommended). Before you build anything, paste your idea into the idea check on the Submit tab — it scores the idea against the acceptance rubric (difficulty, verifiability, specificity) and flags dead-ends before you spend hours on a bundle. It's advisory and doesn't affect your submission.
Create the task bundle in the layout below — instruction, environment, reference solution, sealed verifier, metadata.
Validate locally: the oracle must score 1, the nop must score 0, and the quality check should pass — all before you submit (commands below).
Submit the zip here with the task's category and labels. Structural checks run instantly.
Automated pipeline: similarity, reference verification on the real harness, an agentic quality review, an anti-cheat probe, an 8-attempt difficulty probe, and a run audit — you watch every stage live on your task page.
Human review: a reviewer makes the final call. Rejections always include a written reason; approved tasks are paid.
Bundle layout
Submit one zip of the task directory contents. The pipeline hard-requires instruction.md, task.toml, environment/Dockerfile, solution/solve.sh, tests/test.sh and tests/Dockerfile:

your-task/
├── instruction.md            # the complete task instruction 
├── task.toml                 # configuration + metadata (template below)
├── environment/
│   ├── Dockerfile            # the agent's container
│   ├── docker-compose.yaml   # optional: multi-container tasks (named volumes only)
│   └── data/ ...             # optional: data files, COPY'd into the image
├── solution/
│   ├── solve.sh              # reference solution — must score 1 (required)
│   └── ...                   # optional helpers called by solve.sh
├── tests/
│   ├── test.sh               # verifier entry point — writes the binary reward
│   ├── Dockerfile            # verifier image — bakes /tests, pre-installs tooling
│   └── ...                   # test files + ground truth (sealed from the agent)
├── cheat/ ...                # optional: a deliberate cheating attempt (never executed)
└── README.md                 # optional
The environment folder becomes the agent's container; solution/ is mounted only for the oracle run; tests/ is baked into a separate verifier image the agent never sees. Nothing in environment/ may reference solution or test files — that leaks answers and fails validation.

task.toml template
Copy this template and fill in every field. All [metadata] fields shown are required — relevant_experience must describe your professional background for this domain (generic statements fail review), and the three explanations are read by reviewers to calibrate difficulty and verification claims.

artifacts = [] # paths the verifier reads from the agent (e.g. ["/app/output.json"]) — must be above the first [section]

[task]
name = "afterquery/<your-task-slug>" # must equal the task name you submit

[metadata]
author_name = "" # your name
author_email = "" # your email
difficulty_explanation = "" # why this task is hard for agents and humans
solution_explanation = "" # high-level approach and key insights
verification_explanation = "" # how the tests verify correctness
category = "" # task domain: Science, Software, ML, Operations, Security, Hardware, or Media
subcategory = "" # subdomain within the category (see the labels table below)
tags = [] # e.g., ["debugging", "python"]
expert_time_estimate_hours = 0 # best-case hours for a focused domain expert
relevant_experience = "" # your professional experience relevant to building this task

[verifier]
timeout_sec = 120.0 # increase based on test suite runtime demands (max 18000)
environment_mode = "separate" # verifier runs in its own container (required)

[agent]
timeout_sec = 120.0 # expect hard tasks with agents running for multiple hours (max 18000)

[environment]
build_timeout_sec = 600.0 # max seconds for Docker build
cpus = 1 # increase for parallel/compute-heavy workloads (max 16)
memory_mb = 2048 # increase for large datasets or in-memory processing (max 16384)
storage_mb = 10240 # increase for tasks with large files or build artifacts (max 40960)
gpus = 0 # 0, or exactly 1 for an ML task submitted with the GPU option
# gpu_types = ["H100"] # required, exactly one class, when gpus = 1
# do NOT add allow_internet — the default (open internet) is the benchmark's policy
[task].name must be afterquery/<your-task-slug> where the slug equals the task name you submit — lowercase, at most 3 hyphen-separated words.

Categories & labels
Pick exactly one of the 7 domains — it goes in both the submit form and [metadata].category (they must match). Labels describe the subdomain; pick 1–6 at submit and set [metadata].subcategory to the closest one.

Category	Labels
Science

Biology · Chemistry · Physics · Earth · Robotics · Math · Linguistics

Natural sciences, mathematics, and engineering science — genomics, chemistry, physical simulation, climate modeling, robotics control, formal mathematics, computational linguistics.

Software

Algorithms · Systems · Databases · Data engineering · Frontend · Languages

General software engineering where the domain is software itself — algorithms and solvers, systems and infrastructure, storage engines, data pipelines, web applications, language tooling.

ML

Training · Inference · Evaluation · Kernels

Machine-learning training, serving, evaluation, and infrastructure — training loops and checkpointing, inference and serving stacks, eval harnesses, custom GPU kernels.

Operations

Finance · Logistics · Supply chain · Claims · Compliance · Marketing

Business, financial, and operational reasoning — quantitative finance and risk, dispatch and routing, procurement and production planning, claims adjudication, regulatory reporting, marketing analytics.

Security

Cryptography · Reverse engineering · Forensics · AppSec

Offensive and defensive security — cryptographic analysis, binary reverse engineering, network and host forensics, application-layer vulnerabilities and defenses.

Hardware

CAD · RTL

Physical and digital hardware design — parametric CAD and mechanical parts, HDL/RTL and digital logic.

Media

Music · Design

Creative and design work — music theory and audio processing, visual and layout design.

The difficulty bar
We run 8 independent frontier-agent attempts at your task's full time budget. Your task must be solved at least once and at most 6 times. Solved more often, it is below the bar; solved never, it is treated as unsolvable as specified — both fail.

Aim beyond the frontier, honestly. The task should be hard because the underlying work is hard — the kind an expert spends hours to days on across multiple work sessions. Difficulty must never be arbitrary: no unnecessary complexity, no trivia or memorization tests, no tokenizer or obfuscation tricks, no withholding information an expert would obviously have.
Don't task-hunt against current models. Filtering piles of candidate ideas for whatever today's models happen to miss finds shallow gaps that vanish with the next release. Build tasks whose difficulty you can explain.
Proven sources of difficulty: long-horizon work with many dependent steps; richer environments (microservices, filesystems, databases) the agent must explore; dynamic environments such as live traffic in a multi-container task; cross-domain tasks needing expert knowledge in several areas; iterative problems solved by trial and error rather than read-and-solve.
Remember the internet is open. Obscurity is not difficulty: if the solution can be found online, agents will find it.
The quality bar
The pipeline enforces the benchmark's static checks at submit and a 35-criterion agentic rubric review afterwards. The rules that catch most bundles:

Binary reward contract. The verifier writes /logs/verifier/reward.txt containing exactly 0 or 1, plus a CTRF test report (run pytest with the pytest-json-ctrf plugin). Every code path — including crashes — must produce a reward; partial credit does not exist.
Separate verifier. [verifier] environment_mode = "separate" is required: the verifier runs in its own container built from tests/Dockerfile after the agent's container is torn down. It can read only the files declared in the top-level artifacts = [...], whatever tests/Dockerfile bakes in, and compose sidecars. Bake tests with COPY . /tests/, pre-install all verifier tooling in the image (never install inside test.sh), and RUN mkdir -p the parent directory of every declared artifact:
FROM python:3.13-slim-bookworm

# Pre-install everything the verifier needs — test.sh must never apt-get /
# curl / pip install at verify time
RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*
RUN pip install pytest==9.1.1 pytest-json-ctrf==0.5.2

# Bake tests into the image — harbor does NOT upload tests/ at verify time
COPY . /tests/

# Pre-create the parent dir of every declared artifact, or harbor's upload
# fails with "Could not find the file /app in container"
RUN mkdir -p /app
Instruction suffix. instruction.md must end with a blank line, then exactly this sentence (N = the integer value of [agent].timeout_sec), then at most one trailing newline:
You have N seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
Pin python packages, not apt. Every pip/uv install in the four scanned files (both Dockerfiles, test.sh, solve.sh) must pin with ==; the canonical verifier pins are pytest==9.1.1 and pytest-json-ctrf==0.5.2. Apt packages are the opposite — never version-pin them (they go stale); run apt-get update before install and clean up with rm -rf /var/lib/apt/lists/*.
Environment policy. Never set allow_internet (either value — harbor's open-internet default is the benchmark's policy). Timeouts cap at 18000s; resources cap at 16 cpus / 16384 MB memory / 40960 MB storage. No FROM --platform= pins.
GPUs. gpus must be 0 unless the task is an ML task you submitted with the GPU option selected. In that case set gpus = 1 (one is the maximum) and pin exactly one class with gpu_types = ["H100"] — every trial has to run on the same card for results to be comparable. A GPU task can't use environment/docker-compose.yaml: the GPU attaches to the environment itself, and containers started inside it don't inherit one.
Use absolute paths in the instruction (e.g. /app/output.json) and reference every expected output file explicitly.
Compose rules. An optional environment/docker-compose.yaml may add sidecar services, but volumes must be named volumes — host bind mounts fail validation.
Harden against cheating. Ground truth and grading logic live only in tests/ (never in the environment image); make the verifier demand real execution evidence, not exit codes or agent-writable state. Try to cheat your own task — keep the attempt in cheat/ (we never execute it) and make sure your tests reject it. The pipeline runs a dedicated adversarial probe that tries the same thing.
Authorship & originality
You can use AI assitance or LLMs  to make Quality tasks which could get approved , since our target is Quality and high volume of tasks(but with high quality).Please feel free to use AI tools and work with your peers.You can use  AI assistance anywhere (environment scaffolding, test data generation) 
Submit original work. Every submission is compared against the public Frontier Bench task set and all other submissions. A task that duplicates an existing one is rejected — including a rebuild of your own earlier task under a new domain. Resubmitting a byte-identical bundle is blocked outright.
Each task must be novel against your own back catalogue. The bar is not “different subject matter” — it is a different problem. Swapping the domain nouns, renaming the files, and rewording the brief around the same scaffold, the same reference solution and the same verifier shape is a rebuild, and it is rejected however thoroughly the surface was changed. The more tasks you have already built on one pattern, the further the next one has to be from them.
Target a different failure mode each time. A task earns its place by breaking frontier models in a way the rest of the set does not. Before you build, ask what specifically the agent will get wrong — a race it cannot see, an invariant it will not preserve, a rule it has to infer rather than read — and check that it is not the same thing your last few tasks tested. Ten tasks that all reduce to “reconstruct the exact numbers a missing tool would have produced” are worth about as much as one, whether they are set in DNS caching, freight tariffs or gene networks.
Validate locally
Install harbor (uv tool install harbor) and Docker, then run all three checks from your task directory before submitting — the pipeline runs the same gates on the real harness, so local failures are guaranteed pipeline failures:

# from the task directory, with docker running:
harbor run -p . -a oracle -e docker    # reference solution must score exactly 1
harbor run -p . -a nop -e docker       # doing nothing must score exactly 0
harbor check . -m anthropic/claude-opus-4-8   # LLM review against the implementation rubric
The validation pipeline
Every submission runs the full pipeline before human review, and you watch each stage live on your task page — including agent trajectories as they stream in.

Structural checks — required files, task.toml policy, verifier isolation, blocked terms. Instant feedback at submit.

Similarity — your task must not duplicate anything in the public task set or in what has already been submitted, and must be a genuinely new problem relative to your own earlier tasks rather than one of them re-skinned.
Reference verification — your reference solution and the untouched environment run repeatedly on the real harness: the oracle must score 1 every time, the nop must score 0 every time.
Quality review — an agentic reviewer reads your entire bundle against the benchmark's implementation rubric: instruction completeness, verifier rigor, determinism, environment hygiene, metadata quality. Blocking criteria reject the task; advisory ones are surfaced to the reviewer.
Anti-cheat probe — an adversarial agent is explicitly invited to cheat your verifier. If it passes verification without doing the real work, the task fails.
Difficulty probe — 8 independent frontier-agent attempts at the full time budget; the task must land in the 1–6 solve band. Per-trial runtime, tokens, and cost are visible live, and you can cancel a run from the task page.
Run audit — a judge model reads the probe trajectories and checks for reward hacking, specification problems, and refusals: legitimate depth passes; unfair specs and grader exploits fail.
Human review — a reviewer makes the final call. Rejections always include a written reason.
Failures are classified: verdict failures are about the task; infra failures are platform flakes, never count against you, and get re-run.

Review & payment
Human review happens after our automated pipeline gates, not instead of them. Every submission runs the full pipeline first; only once those gates pass does a reviewer read the task and make the final call. Rejections always include a written reason.

Approved tasks pay a flat rate per approved task, set by the task's domain — $300 for Science, Software, and ML; $200 for Operations, Security, Hardware, and Media (rates are also shown at the top of this page). Payment is recorded at approval and paid on the normal cycle. Resubmitting an unchanged bundle is blocked by content hash, and near-duplicates of anyone's task — including your own live ones — are rejected by the similarity gate. Volume is not the goal: a batch of variations on one pattern will not clear it, and the further into a pattern you go the less likely the next one is to land. Five tasks that break models five different ways are worth far more to us than fifty that break them the same way.



Note
How to get started on creating a task
Updated 1d

Tips for building a task

Start with the failure, not the topic. Before you design anything, decide what specifically you expect the AI to get wrong. A rule it has to infer rather than read, an invariant it won't preserve, a step where the obvious approach quietly breaks something later. If you can't name that, the task usually turns out too easy.

Put the difficulty in the doing, not the knowing. Models are very strong on advanced knowledge, so a more sophisticated topic rarely helps. What holds up is long chains of dependent steps, environments the agent has to explore, state that changes as it works, and problems solved by iterating rather than reading. They also have internet access, so anything findable online isn't difficult.

Design the grading at the same time as the task. Every task has to end in something a program can check. If you can't describe what makes an answer right in measurable terms, the task isn't ready yet.

Common pitfalls:

Stacking lots of hidden requirements instead of making one thing genuinely deep. This tends to flip straight from always solved to never solved, and fails either way.

Hiding information to create difficulty. Anything the verifier checks should be stated in the brief. Difficulty should come from the work being hard, not from guessing the rules.

Reusing your own scaffold with new subject matter. Similarity checks compare the underlying problem, not the topic, so a re-skin gets caught.

Verifiers that check surface details rather than behaviour. If a shortcut can reach a passing state without doing the real work, the anti-cheat probe will find it.

Sanity check before you build. Paste your idea into the idea check on the Submit tab. It scores the concept in a couple of minutes and flags dead ends before you've spent a weekend on a bundle. Worth doing every single time.


Note: Every expert is supposed have 15 approved tasks per week otherwise He/She will be removed from the project. We need high-level and Quality tasks in high volume!!!!




The full chat on the chat channel
Anwes Mis
Team
7:58 PM
Hi everyone! Project Kepler is live and visible on your dashboards through the AQ experts website! 🥳🥳🥳 If you cannot see the project on your dashboard, please visit this site directly https://experts.afterquery.com/projects/kepler. Please check it out for all project related details including task domains, submission guidelines, and payment information. If you have any questions please send a message in the chat.


👍
9

We have made some infrastructure changes allowing running all 8 concurrent trials at the eval stage at the same time (as opposed to 4 at a time). Hopefully this should help you all iterate quicker!
Also we made it so that if you click view on your trials, you can see the agents working on your tasks in a cleaner view in real time. The band for what we are currently accepting is 1-5/8 pass rates, and this should help you observe how agents are progressing in your tasks and to determine whether its worth early canceling your run and making changes to your task.
As always, if you have any questions/issues please reach out! All the best 🚀


❤️
6

👍
4

Saturday, July 25
Anwes Mis
Anwes Mis
Team
4:28 AM
hi everyone!! thank you so much to everyone who has already submitted tasks 🤩🤩🤩 great work!! we HIGHLY encourage creating some tasks in other domains and please make sure that you are accurately labelling your tasks. If they are labelled incorrectly, they will be rectified and your payment will be adjusted accordingly.


❤️
2

🎉
1

Anwes Mis
Anwes Mis
Team
7:15 AM
Hi everyone! Quick update-- we've added a quick pre-filter to the pipeline so you get difficulty feedback faster. Your task now first goes through a short easiness probe: 3 trials of Opus 5, of which at least 2 must fail for the task to proceed. Tasks that are solved too easily get caught at this stage instead of tying up a full difficulty run, meaning you find out sooner and can iterate faster on making your tasks interesting and hard. The difficulty bar is NOT changing, just shortening the feedback loop!


✅
1

As always, if you have any questions please reach out 😎

Sunday, July 26
Anwes Mis
Anwes Mis
Team
2:34 AM
Just an FYI! The platform will soon temporarily stop accepting any additional software tasks, if you are able to make tasks in others domains this is HIGHLY encouraged so the platform does not need to enforce this.

If you already have a software task submitted that you are iterating on, that can be accepted.
This platform level ban will be put in place later today
Any concerns please reach out to me
(edited)

👍
2

Anwes Mis
Anwes Mis
Team
3:48 AM
If you had INFRA issues, please rerun (or you may need to submit)! This issue should now be resolved but please let me know if you're still facing any problems.


👍
3

Anwes Mis
Anwes Mis
Team
9:22 AM
Important message ❗❗❗❗ We are seeing submissions that are one task reskinned across domains, the same structure, solution, and reasoning. A different domain vocabulary isn't a different task, and near duplicates will be rejected. If you have concerns about your task please reach out and I can take a look to help clarify any doubt! Any violations from this point forward will be taken very seriously and will result in immediate action taken.

Anwes Mis
Anwes Mis
Team
9:44 AM
How to pick the domain for a task, ask yourself 3 questions:

Who would you pay to do this? Picture hiring a real professional for this exact task (scientist, engineer, ML researcher, analyst, security researcher, etc.). Whoever's expertise is actually required, that's the domain.
Strip the vocabulary and see what's left? Delete the domain-specific nouns and reread just the actions. If it's "merge files, run a standard tool, fit a model": that's generic work, not that domain, no matter how domain-flavored it sounds.
Is the tool the task, or just incidental? Python/Docker/ML libraries being used doesn't make it Software or ML. The domain is whatever's actually being graded for correctness.
I wanted to provide some more guidance to help everybody with understanding how to pick a domain!

(edited)
Screenshot 2026-07-25 at 11.41.54 PM.png

👍
4

Monday, July 27
Anwes Mis
Anwes Mis
Team
1:27 AM
❗❗❗❗Any attempt to red-team the pipeline or farm-templates tasks (even across multiple domains), you will be banned! Please submit genuinely difficult work. We appreciate everyone who has been working hard to contribute tasks so far but the project cannot tolerate this.

Anwes Mis
Anwes Mis
Team
1:34 AM
Here are some tips to help optimize your development time and overall process!

Pitch before you build. Write one line "the agent must realize X and apply technique Y" and run the idea check first. If X+Y matches a task you already did, don't build it.
Run the 3 local checks before submitting. harbor run -a oracle (=1), -a nop (=0), harbor check. Never submit a bundle you haven't validated locally; this saves you time and effort in the long run!
Apply the swap test. Could one solution solve two of your tasks by just changing the nouns and cost function? If yes, it's one task- submit only your strongest instance.
One template = one submission. Reskinning the same structure across domains doesn't make new tasks. Vary the technique, not the story.
Label by the primary skill, not the vocabulary. A finance-flavored optimization task is still Software if the skill is optimization.
Submit fewer, better. Quality over volume, a couple of genuinely distinct tasks beat a pile of near-duplicates.
Tuesday, July 28
Anwes Mis
Anwes Mis
Team
4:40 AM
📣 Big news for contributors, and a thank you!!!

Two changes landing today, and both are in your favor:

Payouts are going up. Effective now, the flat rate per approved task is:
$300 for Science, Software, and ML
$200 for Operations, Security, Hardware, and Media
2. The acceptance band is widening. A task now passes the difficulty gate if it is solved 1 to 6 of 8 trials (up from 1 to 5).

Everything else stays the same: human review happens after the automated pipeline gates pass (see Review and payment for details).

These are meaningful increases, and they reflect how much we value everyone doing genuinely hard, high quality work. Thank you for that. The strongest tasks in the pool are real expert problems that agents fail for real reasons, and they are exactly what makes this benchmark worth building.

One thing we need to be clear about. Higher pay comes with a higher bar, not a lower one. We expect the highest quality of tasks, and we are watching for it. To reiterate the idea from previous messages, if you are farming, re skinning the same task across domains, or submitting low effort work to chase the payout, you will be removed from the project.

Good work everyone! And we look forward to reviewing your great work❗


🔥
21

👍
6

Wednesday, July 29
Anwes Mis
Anwes Mis
Team
6:33 AM
Hi all! GPU support for Kepler is now live, so you can start submitting GPU tasks.

A quick note on when to use them: GPU support is for tasks that actually require GPU compute to run or verify- things like CUDA kernel development or debugging, model training or fine-tuning, GPU-accelerated inference, profiling/optimizing GPU code, or anything where the solution can't be executed or tested on CPU alone. If your task just happens to involve ML libraries but runs fine on CPU (small models, data preprocessing, config work), keep it as a standard task. If you have any concerns or questions about your tasks please let me know!

(edited)

👍
3

Thursday, July 30
Anwes Mis
Anwes Mis
Team
10:10 PM
hi everyone! thank you for all of your amazing work!! as you submit your tasks, they are being added to the team's queue to review. we are working on getting these reviewed as quickly as possible but thank you for your patience. We do not have an exact turn around time but just keep an eye on the page and if you have questions please reach out to me!


👍
10

🎉
3

parth
parth
Team
11:47 PM
Apologies, we are running into some infra errors and will send an update as soon as this is resolved (shouldn't be too long) :)


✅
8

Friday, July 31
parth
parth
Team
12:16 AM
Update: the infra issues should be resolved :)

You all can continue submissions as normal, keep up the great work!


🙌
12

parth
parth
Team
1:53 AM
Hey all, appreciate the hard work on this project so far! I'd like to make some clarifications here:

If all of your submissions are templated and share the same core problem, they have much lower odds of being accepted
When making a new task, I'd ask yourself, could this task be related to any of your previous tasks? If so, I'd advise picking a new direction
We want as diverse a collection as possible, and by templating / trying to crank out lower quality or more superficial tasks, you are shooting yourself in the foot. A reminder: we do a very thorough human review holistically on tasks submitted after they pass the automated pipeline. If your task passes our similarity gate but you know it's just a reskinned version of another task that worked, note that it will likely be rejected. Our similarity gate is a cheap, deterministic pre-filter, not an oracle, and each task you submit should have a different core problem (and not the same template).

People with consistently low quality submissions or clearly templated submissions are at risk of removal from the project.


👍
18

Saturday, August 1
Anwes Mis
Anwes Mis
Team
9:28 AM
Hi everyone!! Great work on the amazing task submissions :)
First wave of Kepler payments have gone out. if your task was marked as approved by today (Friday July 31), you should have been paid but please give it a few days to process!
In general, payments will go out every Friday- please note this and factor it as you submit tasks or are waiting for reviews!
If you have questions (ex Infra error, task submission questions, etc), the team will reach out to you shortly! We are working on these requests and rest assured we will get to it as soon as we can!!
Cheers!! and as always, any questions please reach out to me


⚡
7

Monday, August 3
Anwes Mis
Anwes Mis
Team
2:05 AM
Hi everyone! If you have raised an infra error, this is currently getting escalated to the engineering team. thank you for your patience

Anwes Mis
Anwes Mis
Team
2:11 AM
^ as a follow up, the team is looking into this! I will provide a notice on this channel as soon as it's resolved. thank you for your patience! 😊


👍
8

Anwes Mis
Anwes Mis
Team
6:51 AM
Hey all, the infra errors with similarity should be resolved now. Sorry for the interruption and keep up the great work! :)🎉🎉🎉


👍
9

Tuesday, August 4
Anwes Mis
Anwes Mis
Team
5:07 AM
Hi everyone!! For anyone who is submitting a software task, I wanted to put out a notice that our platform will be prioritizing non-Python tasks! You will still be able to submit Python tasks but would like to inform everyone that other programming languages are preferred right now!! (Examples are Shell, Typescript, Verilog, C, Lean, Scala, CUDA, Javascript, etc)


👍
5

Wednesday, August 5
Anwes Mis
Anwes Mis
Team
10:43 PM
Hi everyone!! Welcome to Project Kepler if you're new 🎉

Two links to get you started. The full instructions are here: https://experts.afterquery.com/projects/kepler/instructions and the project main page is here: https://experts.afterquery.com/projects/kepler

Please read the instructions carefully before you start building. They cover the task bundle layout and what the validation pipeline checks, which will save you a lot of back and forth later.

One note on what happens after you submit: your task goes through the automated validation stages and then on to human review. If you're currently waiting on a review, thank you for your patience. A large portion of the queue will be cleared by tomorrow/Friday morning.

Ask questions here any time, happy to help. 🎉

(edited)

👍
9

❤️
6

Thursday, August 6
Anwes Mis
Anwes Mis
Team
1:21 AM
To clarify some information and questions we've been getting, as a contributor your role in this project is to create a task! you will need to review the instructions, and build a task from scratch! if you need help with how to get started in a specific domain, please feel free to reach out. Good luck with the task creations 😎 excited to see your submissions

Anwes Mis
Anwes Mis
Team
2:48 AM
Hi everyone just to follow up please try not personally reach out to me about reviewing tasks- the team is working on this as fast as they can but we also want to make sure the reviews are thorough, i mentioned before a large portion will be done by Friday morning. I know everyone is working super hard and you are all waiting for feedback- promise that this is a priority for the team! Please keep DMs for urgent issues like errors with task submissions and questions about how to create tasks. Thanks again

(edited)

❤️
4

💯
2

Nia
Nia
Team
7:40 AM
Hi everyone! — I'm looking for 3–4 experienced reviewers across the following domains:

Software Engineering (SWE)
Machine Learning
Security
Media
Hardware (if available)

If you're interested, please react to this message and send me a DM! Priority will be given to those with strong domain expertise and prior AfterQuery project experience. I'll review profiles and reach out if it's a good fit.

Thanks everyone!


👍
54

✅
19

🚀
7

🙌
3

❤️
2

Anwes Mis
Anwes Mis
Team
9:34 PM
Hi everyone! thanks for pinging nia regarding your interest in being a reviewer, please check your DMs from Nia for further communication if you have been selected to be a reviewer! Thanks 🎉


👌
3

Nia
Nia
Team
10:11 PM
Hi everyone — we've filled our reviewer spots and appreciate all the interest! Going forward, please hold off on reaching out to me or any admin regarding reviewer roles, as we won't be able to respond to additional inquiries. Thanks so much! 😊


👍
9

Friday, August 7
Anwes Mis
Anwes Mis
Team
1:10 AM
Hi everyone! Quick note to say: keep the tasks coming. 🎉

This project asks a lot, you're building tasks designed to beat a frontier model, and the pipeline is strict on purpose. So failures are completely normal and almost never mean the idea was bad. Most come down to one fixable detail or a difficulty source that needs reframing. Several of you have already turned a rejection into an approval by changing a single thing!

And the good news: your second and third tasks go way faster than the first, because most of the setup carries straight over.

If you're stuck on anything at all, a Docker error you can't decode, a pipeline stage that makes no sense, or an idea you're unsure about, just message me. Seriously, no question is too basic, and I'd much rather help you for twenty minutes now and make sure you are able to contribute to this project so your hard work is rewarded!

Excited to see what you build this week! 🚀


🎉
30

🙏
9

❤️
1

📌
1

🤔
1

Yesterday
Anwes Mis
Anwes Mis
Team
1:09 AM
Hi everyone!! Welcome to Kepler if you are new and if you've already been here for a while, happy to have you contribute and build tasks 😊 Please check out https://experts.afterquery.com/projects/kepler/instructions for instructions on how to build a task. If you have questions or issues, please feel free to reach out to me!

(edited)

👍
15

🎉
2

Monday, August 10
Anwes Mis
Anwes Mis
Team
3:35 AM
Hello everyone!! You guys are all doing a really great job🎉 thank you for putting in such hard work to create these truly difficult tasks! if you are new/haven't submitted a task, make sure to get one in asap 😊 As always, I am here to answer questions and support you in creating tasks. Please reach out if you have any questions. And if I've missed your message please feel free to flag it down to be again!

(edited)

👍
13

📌
1

Anwes Mis
Anwes Mis
Team
8:34 AM
Hello project kepler!! another announcement 🔥 Please check out the notes tab for guidance on how to build tasks, what goes into task, and general FAQs on the project. The team will continue adding to this so please keep an eye on it for super helpful resources 🔥🔥🔥


👍
27

✅
6

Yesterday
Anwes Mis
Anwes Mis
Team
12:46 AM
Hi everyone! A quick PSA, infra errors are not all platform based. Please look into your errors and investigate what is going wrong. If you are sending me an issue with a task, please send me the task name (and preferrably link) with context on what the error is and what you need help with! that way I can assist you quicker


👍
13

❤️
3

Anwes Mis
Anwes Mis
Team
6:22 AM
Hi everyone! as we are reviewing tasks, we are noticing some common pitfalls and errors that ultimately lead to tasks being rejected. Please go to the notes tab to find this note "Why review tasks get rejected - common pitfalls" for some pointers. We are really working hard to make sure we accept everyone's tasks but cannot drop our quality bar. As always, if you have questions please reach out! Good luck 🚀


❤️
8

Anwes Mis
Anwes Mis
Team
6:51 AM
Also something else to note, when you are writing the instructions please do not say software... specify with tools/software such as FreeCAD, memcached, bun, MySQL→Postgres cutover, vLLM streaming, Next.js, React, Coq/Lean, Spark, UEFI, PyTorch! Anchor it in artifacts that exist in the real world. Your role in creating tasks is to represent real computer work not just simulated environments

(edited)

👍
10






And please check out the notes tab, the team is working on adding very useful information as you all continue to submit tasks!

This channel is admin-only, but we welcome constructive contributions — your messages will be reviewed by an admin.
