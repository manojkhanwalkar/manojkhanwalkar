# Tips for making a coding-agent pipeline faster

These tips come from the same build as [Running a pipeline of coding agents](agent-pipeline-tips.md): a Java agent course, [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents), written by Claude Code coder agents and checked by independent reviewer agents. After about 45 examples the work had slowed down, so I looked at where the time went and changed the process. The numbers below are from my own agent runs on one 8-core, 30 GB machine. They are single runs, not benchmarks, and each tip says what it did not prove.

## What was slow

| Stage | Early (examples 41 to 45) | Later (examples 46 to 49) |
|---|---|---|
| Coder agent, one example | about 21 minutes | 45 to 49 minutes |
| Independent review of one PR | 20 to 35 minutes | 20 to 35 minutes |
| Full CI run | about 2 minutes | about 2 minutes |

CI was never the problem. The coders were, and the main reason was mutation checks: each coder was told to prove its tests with 14 to 28 mutants, and every mutant was one Maven run (compile with Error Prone, then the tests), one after another. I estimate a minute or more each from the run times; I did not time them one by one. The briefs had also grown, with a long list of bug classes, a docs commit and glossary entries for every example.

## Tips

1. **Measure where the time goes before tuning.** I assumed CI. It was about 2 of roughly 50 minutes. Read the agent durations and the build logs first.
2. **Cap mutation checks per coder, and leave the rest to the reviewers.** I cut a coder to 8 mutants on the riskiest rules (caps, permission checks, ordering, escaping of untrusted text, interrupt handling). Reviewers still run their own, so coverage of the risk is not lost, only done once instead of twice.
3. **Count a mutant as killed only when a named test failed.** "The build failed" is not a kill. Some mutants do not compile under Error Prone, and some loop forever; they prove nothing. Make the script print the failing test name for every mutant.
4. **Iterate without Maven.** A small script compiles only the files that differ from `HEAD` with plain `javac`, against a cached baseline, and runs the named test classes with the JUnit launcher. The first call took 19 seconds. A cached call with a deliberately broken cap took 2.7 seconds, and the right test failed by name. A Maven run for the same check takes about a minute or more (estimated, as above). Use Maven only for the gates: formatter, Checkstyle and Error Prone, the touched tests, and one full `verify`. The scripts are in [claude-skills `templates/fast-loop`](https://github.com/manojkhanwalkar/claude-skills/tree/master/templates/fast-loop).
5. **Commit before you mutate, and never copy another worktree's `target/`.** The cached baseline is built from `HEAD`. Copying a build directory from a branch with other classes in it will run those stale test classes in your build.
6. **Run independent examples in parallel, each in its own git worktree.** Examples that do not depend on each other can be coded at the same time; dependent ones stay stacked. In the first parallel run, one example finished in about 12 minutes of agent time while two others were still going. That compares different examples, so it shows the direction, not a speedup factor.
7. **Cap Maven at two builds with a lock.** On 8 cores and 30 GB a third simultaneous build killed a test JVM with exit 137. A tiny wrapper that takes one of two `flock` files before running Maven fixes it, and also gives every agent a fair turn.
8. **Never start a coder while a reviewer needs Maven.** One reviewer waited for a free build for its whole 40 minutes because a coder started back-to-back builds, so it could only hand back fixes it had not compiled. The orchestrator had to finish them. Review gates need the build more than coding does.
9. **Put five examples in one PR when the work is independent.** It means one rebase, one CI run and one merge instead of five. The cost is that one Medium finding holds all five, so review each example separately and in parallel, then have one agent apply the fixes, run the build once and post one comment.
10. **Resolve docs conflicts by rule.** Parallel branches conflict in the same few files: the chapter list, the glossary and the single "Check yourself" heading. Decide the rule once (keep both sides, chapter order, one heading) and apply it while cherry-picking each branch's code commit before its docs commit.
11. **Check the reviewer's last fix before pushing it.** A reviewer's new test expected two hook calls where the code correctly makes one, and it had not been run. The orchestrator ran the touched tests after the last edit and caught it. Require a test run after the final edit, not before.
12. **Time-box in active time, and expect your machine to sleep.** One overnight suspend cost about nine hours of wall clock and made every agent's "50 minute" box meaningless. Tell agents to count active time, resume a stuck one with a fresh limit, and turn off suspend while agents run. I do not know exactly what caused that suspend; the battery setting sleeps the laptop after 15 minutes.
13. **Do not narrow CI to save minutes.** I tried running only the tests a PR needs. Coverage is measured over the whole suite, so the 95% gate would move to the merge, a regression two imports away would be found late, and a whole CI run took only about two minutes, so there was little to save. I reverted it. Keep the full suite on every PR.
14. **Judge a stuck agent by evidence, not by its output file.** Look at the processes by working directory, recent file changes in its worktree and the machine load. A long gap with Maven running is normal during mutation checks. Then use one timer every 15 to 20 minutes and nudge an agent only after it has been idle for ten.
15. **Keep the shared rules in one brief file.** Write the hard rules, style rules, tools and report format once, and have each coder's prompt say "read this file, then do example N". Prompts get shorter, every coder gets the same rules, and a rule change is one edit.
16. **Make the rules outlive the session.** Put them where the next session reads them: a project memory note for the state, your global instructions file for the rule, the repo's agent guide for other agents, and the scripts in a shared repo.

## What it bought so far

With the new rules, one coder finished its example in about 12 minutes of agent time, against 45 to 49 minutes for the previous four examples. That example was smaller than the others, so treat it as encouraging, not as proof. I will update this page after the next batch.

None of this trades safety for speed. Every PR still has an independent review, the security checks and the full CI run with the coverage gate. What changed is how often the slow build tool runs inside the loop.

See also: [Running a pipeline of coding agents](agent-pipeline-tips.md), [Using fewer tokens in Claude Code](token-efficiency-tips.md) and [CI as the gate for agent-written code](ci-gates-for-agent-output.md).
