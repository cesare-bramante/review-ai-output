# review-ai-output

A skill and a prompt to review AI-generated work before it reaches users: prototypes, screens and flows, code, copy, plans.

**Framework by [Anna Nikitina](https://manjuna.com/how-to-review-ai-prototypes-before-they-reach-users/). AI skill adaptation by Cesare Bramante.**

The method comes from Anna's article [How to review AI prototypes before they reach users](https://manjuna.com/how-to-review-ai-prototypes-before-they-reach-users/). Read it first: the skill is a rewrite of her framework for an AI agent, and the method belongs to her.

## What the review does

1. Asks for the brief, or at least the problem, before reviewing anything.
2. Sets the risk level.
3. Walks four layers in order (problem, experience, system, assumptions) and shows each one, even with no findings.
4. Recommends a decision for each finding and marks what blocks the next step.
5. Writes a short decision record with a recommended verdict. A person makes the final call.

## Files

| File | Use it with |
|---|---|
| `review-ai-output/SKILL.md` | Claude (Claude Code, the Claude apps, the API) as an Agent Skill |
| `PROMPT.md` | Any AI chat (ChatGPT, Gemini, Copilot and others) as a first message or custom instructions |

## Install

**Claude Code.** Copy the `review-ai-output` folder into `~/.claude/skills/`.

**Claude apps and API.** Zip the `review-ai-output` folder and add it as a skill. Anthropic's [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) explains where skills go on each surface.

**Other AI tools.** Paste `PROMPT.md` as the first message of a chat, then share the output to review and its brief.

## Version

v4 (December 2026): the skill now starts when someone asks whether something is ready to ship, release, test or hand off, and it asks before applying fixes. v3 added the changes from Anna's tests on two real projects.

## License

[CC BY 4.0](LICENSE). You can use and adapt it, also commercially, as long as you credit "Framework by Anna Nikitina. AI skill adaptation by Cesare Bramante." and link to the license.
