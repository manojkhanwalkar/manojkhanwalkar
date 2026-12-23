# Bugs that independent reviewers keep finding in agent code

I run an independent review agent on every sizeable pull request in [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents). Across a dozen reviews of LLM and agent samples the same bug classes came back. Pasting this list into the coder's and the reviewer's brief catches them earlier.

## The classes

1. **Fail-open parsing.** A check that matches a marker loosely lets bad output through. A "needs documents" marker matched exactly passed `NEED_DOCS.`, `**NEED_DOCS**` and a sentence around it as a verified answer. Matching a refusal with `startsWith` let a real answer that began that way skip the judge. *Fix:* match a label only at the start of a line, and make anything unreadable take the cautious path (retrieve, not relevant, not supported, bid 0).
2. **Substring on the whole reply.** Deciding the next step with `indexOf("FINAL:")` anywhere in a reply is wrong when the text says "before my FINAL: answer" or when a bolded `**Notes:**` is used. *Fix:* the first line that starts with a label decides.
3. **A join that merges items.** Joining kept sentences with a space ran bullet-list items into one 935-character sentence, which then passed the 500-character judging cap and sneaked past the 10-sentence cap. *Fix:* join so that splitting gives back the same items, and treat anything past a cap as unsupported instead of dropping it.
4. **A cap on one path only.** The answer cap was applied to three routes but not the fourth. *Fix:* put caps in one place that every path goes through.
5. **A lookup that trusts the data.** A search result's id and trust label came from the hit, so one source could flip another's label or forge `trust="trusted"` through a quote in an id. *Fix:* take the label and trust from the source, validate ids against a pattern, and let the first source to return an id own it.
6. **Docs that promise more than the code.** "No sentence that is not shown to be supported is shipped" was false for a path that skips the check. "Every claim is cited" was checked per line, not per sentence. "Without the limit the routes would be walked forever" was wrong because escalation only moves forward. *Fix:* write what the code does, name the exceptions, and have the reviewer read each claim against the code.
7. **Doc numbers that do not match the run.** Chapters quote numbers from a sample's output. *Fix:* run the sample, copy the numbers, and ask the reviewer to re-run it after their fixes.
8. **Work that continues after a deadline.** A timed-out worker kept calling the model, and closing the executor waited for it. *Fix:* check interruption and the deadline before every call, and shut executors down on every path.
9. **Division and bounds.** A zero confidence would divide by zero in a score of price over confidence. *Fix:* hold confidence as an integer and compare by cross-multiplication.
10. **A test that passes without the behaviour.** A hostile-page test passed because the route was chosen before any page was read. *Fix:* ask of each test, what breaks if I remove the fix?

## How to use the list

- Put it in the coder's brief as "avoid these".
- Put it in the reviewer's brief as "hunt for these", and ask for a findings table with one line per finding.
- Keep a reviewer from only restating the list: it should reproduce each finding with a failing test before fixing it.
