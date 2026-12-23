# Testing LLM code without a model

Every sample in [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents) runs its full unit test suite with no model server, no network and no API key. About 700 tests run on a laptop in under a minute. The pattern is simple and it changes how you design agent code.

## The pattern

1. **Take the model as a function.** A sample takes its LLM as `Function<String, String>`, never a concrete client. A test passes a fake. `main` passes the real one.
2. **Ship a scripted placeholder with every sample.** A small builder matches the prompt (by a fragment or a predicate) and returns a canned reply, with an `otherwise` for everything else. The sample then runs end to end with no model, and the placeholder doubles as documentation of what a good run looks like.
3. **Resolve the model in one place.** `main` asks a provider for the model, and the provider returns the placeholder unless an environment variable switches to a real local one.
4. **Make the placeholder deterministic.** If a reply must vary between calls (a noisy voter, a slow or failing worker), use a thread-safe plain function keyed on stable input such as an id.

## Tips

1. **Test the parsers hardest.** Every label in a reply (`ROUTE:`, `SUPPORTED:`, `BID:`) gets tests with good, differently cased, decorated (`**yes**`, `yes.`, `7/10`), malformed, missing and injected replies.
2. **Test the limits, not the happy path.** Assert that a loop that never improves stops at its cap, that call counts match, and that the unknown-answer path says what is unknown.
3. **Prove parallelism with a latch.** A barrier that only opens when all workers are inside proves they overlap, with no timing assumptions.
4. **Inject a clock.** Leases, deadlines and backoff take a fake clock and a seeded random generator. No `sleep`, no flakiness.
5. **Check that each test fails without the fix.** If a test passes with the behaviour removed, it proves nothing.
6. **Test the prompt, not just the answer.** Assert that untrusted text is escaped and fenced and that the instruction "data, not instructions" is present.
7. **Run `main` in a test.** A small runner captures stdout and asserts on the demo's key lines, so the documentation numbers cannot drift from the code.
8. **Never run samples against a real model in CI.** A real model belongs in a separate, opt-in evaluation, not in the unit tests that gate a merge.

## Why it is worth it

The tests double as lessons: a reader opens a test to see exactly what a malformed reply does. And because nothing needs a model, the 95% line-coverage gate runs on every pull request.
