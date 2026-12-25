# Multi Agent Fleet Coordinator Skill for Grok

A multi-agent fleet coordinator skill for Grok that splits work across agents without duplicate entries or overwritten results.

This multi agent fleet coordinator is for creators and builders who use Grok and need a repeatable workflow instead of a one-off prompt. It solves this problem: Several agents work in parallel and overwrite each other, duplicate tasks, or report conflicting numbers.

**Platform:** for Grok  
**Tier:** Overpower (Overpower)

> Independent project for Grok. Not official and not endorsed by Grok.

## What it produces

A fleet plan: role split, anti-duplicate registry, handoff format, merge rules, and a single status report.

## Install

To install this multi agent fleet coordinator: paste `SYSTEM-PROMPT.md` as a system / custom instruction for Grok, then give your request in the chat. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (tasks to parallelize; number of agents and their strengths; shared files or accounts), then ask it to run the multi agent fleet coordinator workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> 10 bounty agents, one entry each.

Output (shortened):

> Role split by entry type, registry, merge report.

See `examples.md` for three worked examples.

## Guardrails

- Respect platform rate limits; parallel does not mean spam.
- Never let two agents submit to the same one-entry slot.

## FAQ

**Is this multi agent fleet coordinator official?** No. It is an independent, MIT-licensed skill for Grok, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Prompt Library Organizer Skill for Grok](https://github.com/Alkhasyyatulloh/grok-skill-prompt-library-organizer)
- [Codebase Knowledge Graph Mapper Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-codebase-knowledge-graph-mapper)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
