# Hi, I'm Manoj

Software engineer building with [Claude Code](https://claude.com/claude-code).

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

## Learning about agents in Java

[LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents) is my sandbox for building LLM agents in Java with [LangChain4j](https://github.com/langchain4j/langchain4j), [LangGraph4j](https://github.com/langgraph4j/langgraph4j) and [Ollama](https://ollama.com). Everything runs locally, with no cloud API keys, and every sample also runs without a model: it takes its LLM as a plain function and ships a scripted placeholder, so the unit tests never need Ollama.

- **What is in it:** about 100 sample classes with a concepts guide of 57 chapters in 13 parts. They cover tool calling and MCP, graph workflows, memory and context management, planning and reflection, multi-agent patterns and agent-to-agent protocols, evaluation, guardrails, and retrieval-augmented generation in depth: chunking, query rewriting, contextual retrieval, access-controlled search, GraphRAG, evaluating RAG, and agentic RAG (retrieval as a tool, adaptive routing, Self-RAG, a research agent). The first swarm samples are being added.
- **How it is built:** a pipeline of Claude Code agents. One writes a sample, a second reviews it independently and fixes what it finds with tests, and a third waits for green CI and merges. Each sample is one pull request with a guide chapter, a README row and unit tests, and the build holds a 95% line-coverage gate, Google Java Style and Error Prone checks, and CodeQL.
- **What the reviews catch:** the reviews have found real bugs, such as a parser that matched a label anywhere in a reply instead of at the start of a line, a worker that kept calling the model after its deadline, and documentation that promised a guarantee the code did not give. The fixes land in the same pull request with tests.

## Tips

- [Using fewer tokens in Claude Code](token-efficiency-tips.md): measured tips for keeping token use down without skipping a safety step.

## Public repositories

- [claude-skills](https://github.com/manojkhanwalkar/claude-skills): the Claude Code skills above, installable as a plugin.
- [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents): Java samples and a concepts guide for building LLM agents, as described above.
- [aws-emulator-samples](https://github.com/manojkhanwalkar/aws-emulator-samples): commented Java samples for using AWS Emulator with the AWS SDK for Java 2.x.
