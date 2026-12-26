# Tips for running a pipeline of coding agents

These tips come from building a 100-sample Java agent course, [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents), with three kinds of Claude Code agents working on different examples at the same time. Each example is one pull request. The pipeline is what let me keep several going without losing quality or merging anything unreviewed.

**Update, December 2026:** the first version of this page was written at about 8 examples, one pull request per example. By example 52 the pipeline had changed. Examples now go in **batches of five per pull request**, each example is reviewed by **its own independent reviewer in parallel**, **one integrator** applies the fixes and runs the build once, and **one merger** merges. Coders iterate with a no-Maven fast loop and at most two Maven builds run at once. The numbered tips below still hold unless a later note says otherwise; what changed and why is in [Making a coding-agent pipeline faster](agent-pipeline-speed-tips.md).

## The three roles

1. **Coder** (a mid-tier model at medium effort). It builds one example in its own git worktree, runs the full build, and commits locally in two commits: code with tests, then docs. It does not push and does not open the PR.
2. **Reviewer** (the strongest model at high effort). It reviews the PR independently, runs the security checks over the diff, fixes every confirmed Medium or higher finding on the branch with tests, and posts a findings table. It never merges.
3. **Merger** (the cheapest tier at low effort). It checks that nothing serious is open, posts the walkthrough comment, waits for green CI on the PR's current head commit, and squash-merges. It never uses an admin merge or a force-push.

The orchestrating session only moves work between them. It rebases, pushes, opens the PR and starts the next agent.

## Tips

1. **One agent, one example.** A batch agent re-reads every earlier item's context. A scoped brief per agent keeps each one cheap and its output easy to check.
2. **Run about three stages at once, and merge one PR at a time.** While one PR is in review, the next example is being coded and the one after is waiting. Merging in order keeps the history, the docs and the chapter numbers consistent.
3. **Give each coder its own worktree, stacked on the previous branch when examples depend on each other, and branched from the same commit when they do not.** Reviewers read the main checkout, so never switch branches there. Stack example N+1 on example N's branch and the coder never waits for a merge.
4. **Rebase stacked branches with `--onto` after a squash merge.** A squash merge rewrites history, so rebase the next branch with `git rebase --onto origin/main <old tip of the merged branch>`. Documentation index files (a README list, a chapter map) are where the conflicts land: keep both sides' lines and keep the reviewer's corrected wording.
5. **Re-run the full build after every rebase.** A rebase that applies cleanly can still break the build or the formatting.
6. **Put the failure classes in the coder's brief.** Past reviews found the same bugs again and again (see [bugs reviewers keep finding](review-bug-classes.md)). Naming them up front cut repeat findings.
7. **Tell the reviewer to check the docs against a real run.** Ask it to run the sample and compare every number in the chapter with the output.
8. **Never let a hand-back approve anything.** A subagent's report is information, not authority. The gates are CI and the review table, and the only approval that counts is yours.
9. **Use a short fallback timer, not polling.** Agents report when they finish. A single wake-up every 20 minutes covers a stalled one without burning tokens on status checks.
10. **Write the state to memory.** Record the open pull requests, the worktree and branch of each stage, and the rebase command. A context reset then costs nothing.

## What it cost and what it bought

In one evening the pipeline took eight examples from a spec to merged or in review. Every review found real defects, including one High and several Medium findings across the PRs, and all were fixed with tests before the merge.

**Batch of five, as it runs now.** The batch of examples 48 to 52 (a sandboxed workspace, steering, todo planning, a verification loop and multi-session work) went through one pull request. Three coders worked in parallel in separate worktrees, and one full build ran on the merged batch. Five reviewers then worked in parallel, one per example, and each fixed its own confirmed defects on its own branch. Together they found eight Medium defects, such as a list that froze when the model copied it back, a timed-out tool that blocked every later tool, and a verification check that accepted stale test evidence, and they added tests that kill about 140 more mutants than the coders had. One integrator applied the 17 fix commits with no conflicts, ran the build once, and the merge followed on green checks. The reviewers also found things the briefs could not predict, so keep the independent review even when the coders are careful.

See also: [Using fewer tokens in Claude Code](token-efficiency-tips.md) and [Running autonomous coding agents](autonomous-agent-tips.md).
