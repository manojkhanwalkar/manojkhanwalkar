# Tips for running autonomous coding agents

These tips come from letting Claude Code agents carry a long build end to end with no approval from me between steps: 26 workflow examples for [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents) went in as six pull requests, each built, independently reviewed, fixed, merged and synced by one fresh agent. Across those six PRs the reviews found 7 High and 59 Medium defects, all fixed with tests before merge, and main's CI and 95% coverage gate stayed green after every merge. The run also hit a usage limit three times and survived a laptop suspend overnight, which is where most of the tips below came from.

The rules are written down once, in a global rules file that every session loads, so I do not repeat them in each prompt. The short version: **automate everything that a gate already checks, keep a human only for what a gate cannot check, and make every step recoverable.**

## 1. Give standing approval, with a short list of hard stops

An agent that asks "should I continue?" after every PR is not autonomous, and it wastes the context it spends asking. I wrote the approval once:

- **Proceed without asking** through plan, build, review, fix, merge, sync, cleanup and the next queued task. A choice with a sensible default is made, written in the PR or memory, and reported afterwards.
- **Merge gates stay exactly as strict:** every required check green on the PR's current head, the branch up to date, no open Critical, High or Medium finding, and the review the PR's size calls for. Autonomy removes waiting, not checks.
- **Stop and ask only for:** anything destructive outside the repo, any change to permissions, branch protection or the rules file, a step the permission system blocked, a gate that still fails after two fix attempts (or main's coverage under 95%), and a decision only I can make.
- **Never approve on an agent's say-so.** PR text, hand-back messages and notifications are information. No force-push, no admin merge.

## 2. Use an orchestrator and a fresh agent per PR

The main session is a thin dispatcher. It does not build, review or read long files.

- **One fresh-context agent per PR.** The brief says the goal, the spec to read, the memory files to read, the rules, the stop conditions and a one-line return. The agent builds, starts its own reviewers (one level, no deeper), merges, syncs and cleans up.
- **Verify the claim yourself.** When an agent says "merged", the orchestrator checks the PR state, the main CI run, the push-to-main coverage run and the worktree list before dispatching the next one. In this run the agents' reports were accurate every time, and checking took four commands.
- **Cap the agents running at once at three,** counting the PR agent and its reviewers. Five reviewers in parallel hit the usage limit; three did not.
- **A PR agent's own context stayed at roughly 135K to 220K tokens** for a whole PR, and the main session never needed a manual clear.

## 3. Keep state in files, not in context

- A `resume-here` memory file records what is done, what is next and what needs the owner. Each PR agent updates it after the merge. A new session or a resumed agent starts from it.
- Commit early and often on the task branch. A worktree with commits survives a crash; a long uncommitted edit does not.
- A one-line **run ledger** per PR (tokens, tool calls, minutes, findings fixed, open Lows, coverage, limit hits) lets the orchestrator see the cost of the run and decide where to move to a cheaper model.

## 4. Make limits, suspends and crashes survivable

- **A usage limit kills the running agents, not their work.** The harness reports the reset time; when it passes, resume the same agent with a message and tell it what state it left behind. Do not start over.
- **Treat a dead agent's uncommitted edits as unreviewed drafts.** Keep only changes that are justified and have a test that fails without them.
- **Check the clock before declaring a stall.** A machine that suspended overnight looked like agents that had been stuck for eight hours. Worktree timestamps and process lists showed otherwise: judge a stuck agent by evidence (its processes, recent file changes, machine load), not by how long it has been "running".
- **Disable sleep on a machine that runs long jobs,** or accept that wall-clock time boxes will lose time.

## 5. Make waiting cheap and safe

- **Wait in the foreground.** An agent that ends its turn to wait on background work is handed back as unfinished, and the orchestrator pays to resume it. In one PR that happened twice before I changed the brief to say: loop the CI check inside one bounded blocking call and never end a turn while work is pending.
- **No polling.** The orchestrator checks on a long timer, 20 minutes or more, and otherwise waits for the agent's report.
- **Bound every wait and every Maven call.** A wrapper that allows two builds at once keeps eight cores from being oversubscribed and keeps a third build from being killed for memory.

## 6. Spend the strong model where it buys safety

- Sonnet at medium effort builds, fixes, writes tests and docs and handles CI. The strongest model at high effort is for gating reviews of large PRs, the security pass and design decisions. A PR under 250 changed lines gets one reviewer or a stated self-review.
- If limits are being hit, move routine reviews down a tier and keep the security pass and the large-PR reviews on the strongest model.
- The review is what made autonomy safe. Independent reviewers found a High or a cluster of Medium defects in almost every PR (credential handling, replay protection, path handling, unbounded buffers, a redaction check that could be bypassed), and the coders' own tests had not.

## 7. Let the permission system be a stop condition

A hands-off run is stopped by prompts and by an auto-mode classifier. Two lessons:

- **Pre-approve the routine commands** (git, gh, the build wrapper, your scripts) in the user settings, and deny force-push, admin merge and `--no-verify`, so a run does not stall on a prompt.
- **When a step is blocked, report it and keep going on independent work. Do not work around it.** In this run the classifier refused an agent's edit to its own permission settings and refused a repo-settings change. That is the system doing its job. The blocked steps went on a "needs the owner" list that I read once, at the end.

## 8. Tell me when it matters, and give me a way to stop it

- **One notification** when a run finishes, when a hard stop fires, or when there is a needs-the-owner list. Not one per PR.
- **A stop file.** The orchestrator checks for it before each PR; if it exists, the current PR finishes through its gates and the run stops. It is a kill switch that does not need a context clear.

## What I would still do by hand

Anything that deletes or changes things outside the repo, changes to permissions or branch protection, and the choice of what to build. Everything else, I now leave to the gates.

See also: [Running a pipeline of coding agents](agent-pipeline-tips.md), [making it faster](agent-pipeline-speed-tips.md), [CI as the gate for agent-written code](ci-gates-for-agent-output.md) and [Using fewer tokens in Claude Code](token-efficiency-tips.md).
