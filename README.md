# Hi, I'm Manoj

Software engineering executive working on how to build AI agents that are dependable, testable and understood, and on teaching the techniques behind them. I build with [Claude Code](https://claude.com/claude-code).

## Claude Code skills: an engineering team's discipline, as a plugin

[claude-skills](https://github.com/manojkhanwalkar/claude-skills) is the toolkit I wished existed: **46 Claude Code skills, about 5,400 lines of carefully tuned instructions, built and refined over more than 100 reviewed pull requests**. Together they take a change from first commit to merge the way a strong engineering team would, with an independent review, a security pass, green CI and nothing skipped when it is inconvenient.

**What the skills cover**

- **Pull request lifecycle:** `pr-review` runs an independent review and security pass, fixes what it finds with tests, posts a findings table and merges only on green CI. Around it sit `fix-ci`, `resolve-conflicts`, `pr-walkthrough`, `pr-triage`, `post-merge-sync` and `deep-review` for whole codebases.
- **Security, compliance and accessibility:** OWASP Top 10 and a separate OWASP LLM and agentic Top 10 audit, `logic-flaw-audit` for the authorization and business-logic bugs scanners miss, `threat-model`, `crypto-review` (including post-quantum migration), `secret-history-scan`, `service-auth`, SOX, PCI and PII checks, GDPR, AI Act and other digital-regulation checks, and WCAG 2.2 AA accessibility.
- **Code quality:** performance, concurrency and API audits, resilience, observability, SLOs and runbooks, Google Java Style, Java modernization, design patterns, test generation to a 95% target and in-source documentation.
- **Agents and MCP:** skills that build A2A agents and MCP servers, evaluate agents (golden conversations, tool calls, cost and latency budgets), cut LLM spend, and turn a research paper into a prototype with a measured finding.
- **Building and porting:** spec authoring, language ports, AWS emulator fidelity testing, end-to-end harnesses.

**Why it is more than a prompt collection**

- **Shared contract:** the 24 review, audit and builder skills follow one audit contract (`--diff`, `--report-only`, `--fix`, `--out`) and one set of conventions, so they behave the same way and compose.
- **Built for token budgets:** each skill's description is held under a size limit, and category plugins plus per-project profiles load only the skills a project needs, so the always-on cost stays small.
- **Engineered like production software:** every change to the skills goes through a reviewed PR and six CI checks (skill validation, an index check, script tests held to 98% coverage, CodeQL, dependency review and secret scanning), with actions pinned and tokens least-privilege.
- **Honest about privacy:** the plugin has no hooks, telemetry or bundled credentials, and its README lists exactly what it reads, runs and sends.
- **A standard structure for agent work:** a thin lead session dispatches named subagents that are files (a builder, a report-only reviewer and a fixer, each with its own prompt, tools and model), they return summaries of 12 lines or fewer, and shared lessons live in one file, so the lead's context stays small. The templates are in [`templates/agents/`](https://github.com/manojkhanwalkar/claude-skills/tree/master/templates/agents), and a rule in my global instructions applies them to every new project. The design comes from the configured-subagents chapter of LearningAboutAgents.
- **Easy to adopt:** a ten-minute getting-started guide, a guided tour of the skills and the working rules behind them, and a plugin prepared for Anthropic's plugin directory.

```bash
claude plugin marketplace add manojkhanwalkar/claude-skills
claude plugin install manoj-skills@manoj-claude-skills
```

New to it? Start with the [ten-minute getting-started guide](https://github.com/manojkhanwalkar/claude-skills/blob/master/docs/GETTING-STARTED.md), then take the [guided tour of the skills and working rules](https://github.com/manojkhanwalkar/claude-skills/blob/master/docs/SKILLS-AND-RULES.md).

## AWS Emulator testing

I test [AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/what-is-service.html), AWS's local emulator of the AWS APIs, and report where it behaves differently from AWS. Between 20 November and 24 December 2026 I filed 99 issues on [aws/aws-emulator](https://github.com/aws/aws-emulator/issues?q=is%3Aissue+author%3Amanojkhanwalkar); 22 are closed so far and 77 are open.

- **What I found:** requests the emulator accepts and AWS refuses (invalid names, ranges, policy documents and limits), and operations it answers differently. Services covered include IAM policy evaluation, S3, DynamoDB, SQS, SNS, IAM, KMS, Lambda, EC2, ECS, ECR, ELBv2, RDS, API Gateway, Cognito, EventBridge, Step Functions, CloudWatch, Route 53, SES, Firehose and Kinesis.
- **How I test:** hand-written probes with boto3 and the AWS CLI for the services most people use, and a generator that reads the constraints in each API's own service model (length, range, pattern, enum, list size) and sends valid requests with one member made invalid. Across about 290 services, it flagged the cases in the three newest issues. For a second pass I ran three AI agents in parallel, one per area (data and messaging, compute and networking, identity and management), each hunting in rounds from new angles and reporting only candidates it had reproduced twice and tied to AWS documentation; each round's findings became issues, and an agent stopped when a round found nothing more.
- **How I report:** each issue names the operation, shows the exact AWS CLI or boto3 commands against a freshly started emulator, gives the AWS documentation for the expected behavior, and says which emulator version it was checked on. Before filing I search for duplicates and check the issue still reproduces on the newest release. I retest fixes and close the issues that are fixed.
- **Samples:** [aws-emulator-samples](https://github.com/manojkhanwalkar/aws-emulator-samples) has commented Java programs for the emulator, with CI that runs every sample against the newest release.

The expected AWS behavior in my reports comes from AWS documentation and API models, not from comparing against a live AWS account.

## Agents, explained by building them

Most material on AI agents stops at a demo. I think the useful part starts after it: how an agent decides what to do, how it fails, how you test it without paying for a model call, and how you keep it safe when it can act. I am building [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents), a free, open-source course in code, to teach exactly that: about 100 runnable Java samples and a 57-chapter guide that explain each technique and show it working. It uses [LangChain4j](https://github.com/langchain4j/langchain4j), [LangGraph4j](https://github.com/langgraph4j/langgraph4j) and [Ollama](https://ollama.com), runs fully on your own machine, and needs no API key.

**Built for learning.** Every sample runs without a model, because it takes its LLM as a plain function and ships a scripted placeholder. You can read the code, run it, break it and watch the unit tests explain it, then switch to a real local model when you are ready. Each chapter says what the technique is, how the sample does it, what to look for in the output, what to try, and what changes in production.

**Advanced techniques, not just the basics.** The guide goes well past tool calling:

- **Retrieval in depth:** chunking trade-offs, query rewriting, contextual retrieval, access-controlled search, GraphRAG and how to measure a RAG system.
- **Agentic RAG:** retrieval as a tool, adaptive routing that escalates to stronger strategies, Self-RAG that critiques its own answer, and a research agent that plans, searches in parallel and has its citations checked in code.
- **Orchestration and memory:** graph workflows, durable resume, time travel, long-term memory and context compaction.
- **Multi-agent systems:** handoffs, debate, sub-agents, the A2A protocol and decentralized swarms (blackboards and contract nets, with the budgets that stop them).
- **Reliability and safety:** evaluation of answers and trajectories, guardrails, tool permissions, treating MCP servers as untrusted, prompt-injection defenses, retries and cost controls.

**Engineered the way I say agents should be.** The repository is itself a worked example of agent-assisted engineering. Claude Code agents write each sample, a second independent agent reviews it and fixes what it finds with tests, and a third merges only on green CI. Every sample is one pull request, with a 95% line-coverage gate, Google Java Style, Error Prone and CodeQL. The reviews have caught real bugs: a parser that read a label anywhere in a reply instead of at the start of a line, a worker that kept calling the model after its deadline, and documentation that promised a guarantee the code did not give. I write about those failure modes in the chapters, because they are what teach the most.

If you want to learn how agents really work, start at [the concepts guide](https://github.com/manojkhanwalkar/LearningAboutAgents/blob/main/docs/README.md) and run the first sample. Issues and ideas are welcome.

## Token efficiency: measured, not guessed

Agent-heavy work gets expensive fast, and most advice on cutting cost is a guess. I measured mine. Over several weeks of pull requests, reviews, security checks and background agents, I read the numbers out of my own Claude Code transcripts, found where the tokens actually went, and tuned the workflow against them, without ever relaxing a safety gate.

- **What the data showed:** cache re-reads are about 96% of all tokens, so the bill is context size times turns. In the latest measurement, one long build of 99 agent examples, about 1.5 billion tokens went through this project's sessions, 72% of them in 228 background agents, and under 1% was output.
- **What it bought:** earlier rounds cut main-session tokens about 30%, the largest agent about 80% and polling about 40%. In the long build, giving each pull request its own coordinating agent cut tokens per changed line by about a third and the main session's share from 41% to 4% (not a controlled comparison: later examples were larger).
- **What surprised me:** the coordinating agents used more tokens (31% of agent tokens) than the independent reviewers (27%), and one line in a brief, "poll the log", helped produce hundreds of polling commands. Both are now rules.
- **The system behind it:** [22 rules](https://github.com/manojkhanwalkar/claude-skills/blob/master/efficiency.md), each with the number that justified it, enforced inside my skills. A [`token-efficiency-review`](https://github.com/manojkhanwalkar/claude-skills/tree/master/token-efficiency-review) skill re-measures every 10 days from local transcripts, reading only counts and sizes, never your content, and proposes changes backed by data.
- **The rule that matters most:** none of it trades safety for tokens. Every change still goes through a reviewed PR, CI still runs the full suite and coverage gate, and security checks still run. The savings come from doing the same checks with less waste.

Read the practical version: [Using fewer tokens in Claude Code](token-efficiency-tips.md), 21 tips on sessions, reading, builds, agents, reviews and skill listings, each one measured.

More tips from the same work:

- [Running autonomous coding agents](autonomous-agent-tips.md): standing approval with hard stops, an orchestrator with a fresh agent per PR, state in files, and surviving usage limits and suspends.
- [Running a pipeline of coding agents](agent-pipeline-tips.md) and [making it faster](agent-pipeline-speed-tips.md): coder, reviewer and merger agents, batches of five, parallel reviews, and a no-Maven loop that cut a mutation check from over a minute to about 3 seconds.
- [Bugs that independent reviewers keep finding](review-bug-classes.md): ten classes of defect in agent and LLM code, with fixes.
- [Testing LLM code without a model](testing-llm-code-without-a-model.md) and [hardening prompts and replies](hardening-llm-prompts.md): scripted placeholders, tests that fail without the fix, fencing untrusted text and strict parsing.
- [CI as the gate for agent-written code](ci-gates-for-agent-output.md): coverage, style, Error Prone and pinned actions.
- [Black-box testing a service from its API model](black-box-testing-from-api-models.md): the method behind 99 AWS Emulator reports.

Also: [writing specs agents can build from](specs-agents-can-build-from.md) and [keeping skill listings within budget](skill-listing-budget.md).

## Running agents autonomously

I let Claude Code agents carry a long build from spec to merged pull requests with no approval from me between steps, and wrote the rules down once so every session follows them. The run behind this section built 26 workflow examples for LearningAboutAgents as six pull requests. Independent reviews found 7 High and 59 Medium defects across them, all fixed with tests before merge, and CI and the 95% coverage gate stayed green after every merge.

- **Standing approval, short list of hard stops:** agents plan, build, review, fix, merge, sync and start the next task without asking. They stop only for anything destructive outside the repo, changes to permissions or branch protection, a step the permission system blocked, a gate that fails twice, or a decision only I can make. Merge gates are as strict as before.
- **An orchestrator and a fresh agent per PR:** the main session only dispatches and verifies. Each PR runs in one fresh-context agent that stays around 135K to 220K tokens, and the orchestrator checks the merge, the CI run and the coverage gate itself before the next one starts, so I never clear a context by hand.
- **State in files, recoverable runs:** a resume file, early commits and a per-PR run ledger. The run survived three usage limits and an overnight suspend by resuming the same agents instead of starting over.
- **Waiting is cheap, and a block is a stop condition:** agents wait in the foreground, nobody polls, and a step the permission system blocks is reported and left, not worked around.

Read the practical version: [Tips for running autonomous coding agents](autonomous-agent-tips.md), eight tips on approval, orchestration, state, limits, waiting, model choice, permissions and notification.

## Lock-free programming, explained by building it

Lock-free and wait-free code is where "it passed the test" is least believable: a race can hide for millions of runs, and a progress guarantee is a claim about what happens when a thread stops at the worst moment. I am building [lockfree-handbook](https://github.com/manojkhanwalkar/lockfree-handbook), 25 independently runnable Java examples that teach the techniques and check the claims, from a single compare-and-set through the Treiber stack and Michael–Scott queue to hazard pointers, software transactional memory and multi-word CAS. The topics follow *The Art of Multiprocessor Programming*; the code is original, has no runtime dependencies and needs Java 21 or later.

- **Claims that are tested, not asserted:** a shared harness gives every example a linearizability checker, conservation checks (nothing lost, nothing duplicated), seeded and replayable stress runs, and stall tests that freeze a thread at a chosen point and require the others to finish. Every public method documents its progress guarantee and its linearization point.
- **Reviews that check the tests too:** an independent reviewer agent attacks each pull request with mutants. It replaced a dequeue with a blocking one and showed the stall test still passed, so the test was fixed before merge; it caught a publication test that could never fail because of final-field semantics, and false sharing that made a striped counter 5 to 10 times slower.
- **How it is built:** a spec written as a Claude Doc is split into one file per example, and Claude Code agents build each example in its own worktree, defined as subagent files (builder, report-only reviewer, fixer) so the lead session stays small. Each is one pull request with a guide, an independent review and security pass, mutation checks, Google Java Style, Error Prone and a 95% coverage gate. CI runs only the examples a change affects.
- **Where it stands:** all 25 examples are merged, from the harness and the progress-guarantee comparison through the wait-free queue, work-stealing deque, hazard pointers, epoch reclamation, software transactional memory and multi-word CAS to the capstone event pipeline, in 30 merged pull requests. Every one had a separate reviewing agent, and the reviews found real defects in every pull request, such as tests that claimed more than they could detect, an interrupt flag that made idle workers spin, and a validation bug that could leave descriptors in cells.

## Public repositories

- [claude-skills](https://github.com/manojkhanwalkar/claude-skills): 46 Claude Code skills that take code from pull request to merge with independent review, security and CI discipline, installable as a plugin.
- [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents): a free course in code on building LLM agents in Java, from first principles to advanced techniques.
- [aws-emulator-samples](https://github.com/manojkhanwalkar/aws-emulator-samples): commented Java samples for using AWS Emulator with the AWS SDK for Java 2.x.
- [lockfree-handbook](https://github.com/manojkhanwalkar/lockfree-handbook): 25 runnable Java examples of lock-free and wait-free programming, each with tests that check the progress guarantee and the linearization point.
