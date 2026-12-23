# CI as the gate for agent-written code

Agents write code quickly and some of it is wrong. In [LearningAboutAgents](https://github.com/manojkhanwalkar/LearningAboutAgents), the gate that matters is not the agent's confidence but CI that fails when the code is not good enough. These are the pieces.

## What the build enforces

- **One command:** `./mvnw verify` runs the tests, the format check, the style check and the coverage gate. Locally and in CI it is the same command.
- **Coverage:** JaCoCo fails the build below 95% line coverage. Reviewers add tests for every fix.
- **Format:** Spotless with google-java-format. Agents run `spotless:apply` before every commit.
- **Style:** Checkstyle with `google_checks.xml`, failing on any violation, warnings included.
- **Static analysis:** Error Prone runs in the compiler with warnings as errors. It caught unused builders, string splitting and operator precedence mistakes that would have shipped.
- **Security analysis:** CodeQL on every pull request.
- **No model needed:** the tests run with scripted fakes, so CI needs no secrets.

## Hygiene around it

- **Pin actions to commit SHAs** and give the workflow `contents: read` only.
- **Upload the coverage report** as an artifact with a short retention, and clean old artifacts on a schedule.
- **Run the same checks locally** before pushing. Fewer red builds, fewer reruns.

## Tips for agent-heavy repos

1. **Make "green" mean something.** If the gate can be argued with, an agent will argue with it. Never loosen a check to pass it. A suppression needs a reason in a comment.
2. **Wait for CI on the PR's current head commit.** A reviewer's fix commit starts a new run. Merge only when the latest one is green.
3. **Use one background wait, not polling.** A short-sleep loop that reports once costs far fewer tokens than repeated status checks.
4. **Run only touched tests locally, and everything once at the end.** CI runs the full suite.
5. **Keep the merge to one writer.** A merger agent checks the findings table and CI, and refuses an admin merge or a force-push.
6. **Let reviewers extend the gate.** Each new bug class a reviewer finds is a candidate for a test or a lint rule.

See also: [running a pipeline of coding agents](agent-pipeline-tips.md) and [Using fewer tokens in Claude Code](token-efficiency-tips.md).
