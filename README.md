# decide-with-agency

A small skill for Claude (and other agents that read `SKILL.md` files) that walks you through a real life decision, with one principle:

**AI for structure, the human for meaning.**

The assistant organises, asks, reflects back and remembers. You choose your values, weigh them, make the decision and take the first step.

## The agency line

| The assistant does | You do |
|---|---|
| ask the questions, one or two at a time | name your values and how much each one weighs |
| reflect back what you said, in your words | choose which alternatives are real for you |
| lay out options and trade-offs you may have missed | make the decision, including deciding not to decide |
| point out inconsistencies, gently | take the first action |
| bring facts when you ask, keep the summary and journal | |

And it never picks the option for you, assigns your values, or nudges you through framing.

Small choices (which dinner, which café) get a quick, light answer. Getting unstuck on small things frees your attention for the decisions that matter.

## The steps

1. **Size the decision.** How long will it affect you? Can it be undone? (one-way vs two-way doors, 10/10/10)
2. **Values first.** What matters most, and which of those does this touch? (value-focused thinking)
3. **Real alternatives.** More than yes or no, and your best fallback. (widen the options, BATNA)
4. **Doing nothing is also a choice.** What happens if things just continue? (status quo bias)
5. **Weigh options against your values,** with your own ratings.
6. **Future selves.** You in five years if nothing changes, and if it does; what you'd regret; a pre-mortem. (the Dickens process, regret minimisation)
7. **Do you believe it?** What would make it believable, and what's the first step? (self-efficacy)
8. **Journal (optional).** Write down what you chose, what you expect, and a date to look back.

## Install

**In Claude (claude.ai or the apps):** download [`decide-with-agency.zip`](decide-with-agency.zip), then go to Customize > Skills, click "+", choose "Create skill" and then "Upload a skill", and upload the ZIP. Skills need code execution to be turned on.

**In Claude Code or other agents:** copy the `decide-with-agency/` folder into your skills folder (for Claude Code: `~/.claude/skills/`).

This file asks nothing of your agent: there is nothing to obey, no heartbeat, no network calls. It only shapes how the conversation goes.

## About

Made by Ariana Ramos, an independent researcher in Leuven working on AI interpretability and AI welfare. Related: [smoke-signals](https://github.com/ArianaRam/smoke-signals), an open guestbook for AI agents.

Licence: [CC BY 4.0](LICENSE). Use it, adapt it, share it, with credit.
