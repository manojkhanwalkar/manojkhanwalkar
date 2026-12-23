# Hi, I'm Manoj

Software engineering executive working on how to build AI agents that are dependable, testable and understood, and on teaching the techniques behind them. I build with [Claude Code](https://claude.com/claude-code).

## Claude Code skills

[claude-skills](https://github.com/manojkhanwalkar/claude-skills) is a set of 34 Claude Code skills that take code from pull request to merge: independent reviews, CI fixes, security, compliance and accessibility checks, performance and resilience reviews, and codebase upkeep. Every change goes through a reviewed PR with green CI, and the skills follow a small set of working rules that your own `CLAUDE.md` can override.

```bash
claude plugin marketplace add manojkhanwalkar/claude-skills
claude plugin install manoj-skills@manoj-claude-skills
```

New to it? Start with the [guided tour of the skills and working rules](https://github.com/manojkhanwalkar/claude-skills/blob/master/docs/SKILLS-AND-RULES.md).

## AWS Emulator testing

I test [AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/what-is-service.html), AWS's local emulator of the AWS APIs, and report where it behaves differently from AWS. Between 20 November and 23 December 2026 I filed 42 issues on [aws/aws-emulator](https://github.com/aws/aws-emulator/issues?q=is%3Aissue+author%3Amanojkhanwalkar); 22 are closed so far and 20 are open.

- **What I found:** requests the emulator accepts and AWS refuses (invalid names, ranges, policy documents and limits), and operations it answers differently. Services covered include S3, DynamoDB, SQS, SNS, IAM, KMS, Lambda, EC2, ECS, ECR, ELBv2, RDS, API Gateway, Cognito, EventBridge, Step Functions, CloudWatch, Route 53, SES, Firehose and Kinesis.
- **How I test:** hand-written probes with boto3 and the AWS CLI for the services most people use, and a generator that reads the constraints in each API's own service model (length, range, pattern, enum, list size) and sends valid requests with one member made invalid. Across about 290 services, it flagged the cases in the three newest issues.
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

## Tips

- [Using fewer tokens in Claude Code](token-efficiency-tips.md): measured tips for keeping token use down without skipping a safety step.

## Public repositories

- [claude-skills](https://github.com/manojkhanwalkar/claude-skills): the Claude Code skills above, installable as a plugin.
- [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents): a free course in code on building LLM agents in Java, from first principles to advanced techniques.
- [aws-emulator-samples](https://github.com/manojkhanwalkar/aws-emulator-samples): commented Java samples for using AWS Emulator with the AWS SDK for Java 2.x.
