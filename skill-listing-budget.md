# Keeping Claude Code skill listings within budget

Claude Code lists every skill's name in every session and, within a budget, its description. If your descriptions are too long, some skills show up with blank descriptions and Claude cannot tell when to use them. I hit this building [claude-skills](https://github.com/manojkhanwalkar/claude-skills), a plugin of 46 skills, and fixed it with measurement.

## What I measured

- The listing budget is about 1% of the context window, around 8,000 characters at a 200K window.
- 27 descriptions of about 1,000 characters each overflowed it, and seven skills showed with blank descriptions.
- Even a 300-character cap was too much at 34 skills (about 10,000 characters). The cap is now 200.
- At 46 skills the descriptions total about 8,600 characters, so the budget still needs care.

## Tips

1. **Keep each description to 200 characters.** Trigger words, the main "Not for", and the main arguments. Put the detail in the skill body, which loads only when the skill runs.
2. **Write "Not for".** It stops the wrong skill firing and is the cheapest routing signal.
3. **Count the total, not just each one.** Add up the characters across all skills. The sum is what overflows.
4. **Group skills into category plugins** (core, security, quality, agents, build, maintenance). Install only the categories a project needs.
5. **Use per-project profiles.** Keep the always-on and chosen categories in full and list the rest by name only. They cost a few words each and can still be invoked.
6. **Validate in CI.** A check that warns above 200 characters, rejects above 1,024, and fails a name that does not match its folder or a skill that is in no category keeps the budget from drifting.
7. **Test routing.** A routing check sends synthetic prompts to see whether the right skill is picked.
8. **Re-measure.** Add skills, then recount the characters.

## What not to cut

Do not shorten a description so far that the trigger words are gone. A skill that never triggers saves nothing.

See also: [Using fewer tokens in Claude Code](token-efficiency-tips.md).
