# Writing specs that coding agents can build from

I describe each sample of [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents) in a spec, and a coder agent builds from it. The same format has worked for 60 planned examples. A good spec is what lets you hand a task to an agent that starts with no context.

## The format

Each example gets the same five parts:

1. **Teaches.** The one idea the sample demonstrates, in two sentences.
2. **Design.** The classes, the flow, the limits and the named constants (for example `MAX_ROUNDS = 10`), with the failure behavior stated.
3. **Placeholder.** What the scripted fake model returns, so the sample runs without a model and the demo shows each path.
4. **Tests.** The behaviors that must be proved, written as assertions ("the revision limit holds", "an invented id is caught").
5. **README row.** The exact table row, so the docs and the code agree.

## Tips

1. **Name the limits.** If a loop, a retry or a swarm has no named bound, the agent will invent one or leave it open.
2. **State the shared pieces once.** A shared corpus, a labelled query set and an embedding model are built with the first example and reused by the rest.
3. **Give a build order and the reason.** Later examples reuse earlier ones, so order matters.
4. **Say what you expect the demo to show.** Then check that the real output shows it.
5. **Put the conventions in the repo, not the spec.** An `AGENTS.md` carries the style, the testing rules and the gotchas, so every brief can say "read it first".
6. **Expand outlines before building.** A one-row outline is not a spec. Write the five parts first, then build.
7. **Give the coder the reviewers' checklist.** See [bugs that independent reviewers keep finding](review-bug-classes.md).
8. **Keep specs in a living document** that the whole pipeline can re-read, and save the pointers in memory so a reset does not lose them.

See also: [running a pipeline of coding agents](agent-pipeline-tips.md).
