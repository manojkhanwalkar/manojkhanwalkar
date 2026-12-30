# Tips for using fewer tokens in Claude Code

These tips are not folklore. They come from measuring my own Claude Code use over several weeks of agent-heavy work (pull requests, reviews, security checks and background agents), reading token counts and tool-result sizes out of local session transcripts, and then tuning the workflow against what the numbers showed. After the first round, main-session tokens fell about 30%, the largest agent fell about 80% and polling fell about 40%. The latest measurement covers a long build of 99 agent examples (about 1.5 billion tokens, under 1% of them output). None of the tips skips a safety step: they only cut the work spent getting through each step.

The full rule set, with the numbers behind each rule, is in [claude-skills/efficiency.md](https://github.com/manojkhanwalkar/claude-skills/blob/master/efficiency.md).

## What the numbers showed

- **Re-reading the conversation is most of the bill.** About 96% of all tokens were cache reads. Every turn re-reads everything before it, so a long session costs more with every step.
- **Background agents add up.** Early on they used 30–40% of all tokens; in the long build, 72%. One agent that worked through a batch of PRs used about 110M tokens by itself.
- **Coordination can cost more than review.** With one coordinating agent per PR, those coordinators used 31% of agent tokens and the independent reviewers 27%.
- **One agent per PR paid off.** Tokens per changed line fell about a third and the main session's share fell from 41% to 4%. Later examples were larger, so treat it as indicative.
- **The same large result gets loaded again and again.** A 40K-character connector guide was loaded about 40 times in two weeks, and web pages returned about 2.5M characters.
- **Following the rules helps.** Two weeks after adopting them, main-session tokens fell about 30%, the largest agent fell about 80%, and polling fell about 40%.

## Sessions

1. **Start a fresh session for each major task** (`/clear`). Keep the state in PRs, docs and memory files, not in the conversation.
2. **Don't let a session reach compaction.** If you are near the limit, write down where you are and start over.

## Reading

3. **Read big files by range.** Run grep or an outline first, then read the lines you need. A whole-file read of a 2,000-line file can return 50–100K characters.
4. **Load a long reference once per session**, such as a connector's guide or a skill's references, and load only the topics you need. Don't reload it. Put the parts an agent needs in its brief.
5. **Fetch a web page once, with a focused question.** Keep the URL and the sentence you need, and don't fetch the page again.
6. **Trim command output.** Use `| tail -50`, `-q` flags, or `> log 2>&1` and then grep the log. A full build log in context costs more than the build.

## Builds and CI

7. **Run only the tests for what changed** (`mvn -pl <module> -am`, `-Dtest=…`, `pytest path/`). Let CI run the full suite and the coverage gate.
8. **Wait for CI with one background command that reports once** (`gh pr checks <n> --watch`). Don't poll with `sleep` and repeated status checks. Run a long local build the same way: one foreground call with a long timeout (600,000 ms), and never tell an agent to "poll the log".

## Agents

9. **Give each background agent one PR or task, with a scoped brief.** Never give one agent a batch: its context grows with every item.
10. **Run at most about 3 agents at a time**, and queue the rest. Too many at once hit rate limits, and agents lose work when they are cut off.
11. **Use the strongest model only for code and security reviews.** Dependabot reviews, CI fixes, cleanup, watchers, docs and packaging run fine on a smaller model (`model: sonnet` or `haiku`).
12. **Use one progress signal per job:** either the agent's final report or a watcher, not both.
13. **Ask reviewers for a findings table**, one line per finding plus one "checked and fine" line, not a long report.
14. **Keep the coordinator small and cheap.** An agent that only dispatches, checks and merges runs on a mid-tier model and reads summaries, not diffs.
15. **Measure per unit of work** (per PR, per changed line), split at the date you changed the workflow. Totals per day mostly track how busy you were.

## Pull requests

16. **Scale the review to the change.** Small PRs (under about 250 changed lines) get a self-review, and larger ones get an independent agent. Skip walkthroughs on small, docs-only and Dependabot PRs.
17. **Group Dependabot minor and patch bumps weekly**, one PR per ecosystem.
18. **Batch small docs and wording fixes** into one PR per repository. Every PR has a fixed cost.
19. **Run all security checks in one pass over the diff**, not one pass per check.

## Skills

20. **Keep skill descriptions short**: about 200 characters, with trigger words, a "Not for" and the main arguments. Put the details in the skill body. Claude Code's skill listing has a budget of 1% of the context window by default, at about 4 characters per token. That is about 8,000 characters at a 200K context, shared with built-in and plugin skills. The `skillListingBudgetFraction` setting in `~/.claude/settings.json` raises it; at `0.02`, the budget is about 16,000 characters. Beyond the budget, some skills appear without descriptions and trigger less reliably. Check the setting before you count yourself over budget: my own review first reported an overflow against 1% while my setting was 2%. Short descriptions still save context in every session.

## Measure, don't guess

21. **Measure again about every 10 days.** Claude Code keeps session transcripts locally. My [`token-efficiency-review`](https://github.com/manojkhanwalkar/claude-skills/tree/master/token-efficiency-review) skill reads only their numbers (tokens, tool result sizes, agents, polling and the skill listing), never their content. It writes a local report and proposes rule changes through a reviewed PR. Run `/usage` for a quick check.

## What not to cut

Never trade safety for tokens. Every change still goes through a PR, CI still runs the full suite and the coverage gate, security checks still run whenever the diff can trigger them, and nothing merges with failing CI or an open serious finding.
