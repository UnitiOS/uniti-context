# For AI agents

Status: not normative. Guidance for AI agents and other automated readers of Uniti's repositories.

## Read in this order

1. [`README.md`](README.md): what Uniti is made of, and its design commitments.
2. [`01-architecture.md`](01-architecture.md): the architecture in plain words, before the specification.
3. [`04-principles-to-design.md`](04-principles-to-design.md): where each commitment is carried out in the design, and what is still intent.
4. [`05-vocabulary.md`](05-vocabulary.md): what words mean, and which source decides.
5. [`02-capabilities.md`](02-capabilities.md) and [`03-design-intent.md`](03-design-intent.md), when your work touches what Uniti is meant to enable.
6. Then the repository you were sent to. Follow its own `README.md` and its own agent file (`AGENTS.md` in the Uniti Standard, `CLAUDE.md` in the specification and in Uniti OS). **Those files govern work inside their repositories.** This file does not override them.

**Building capabilities.** Read [`07-levels-of-composition.md`](07-levels-of-composition.md), when your work involves building or composing capabilities. Capabilities in Uniti are modules: think in terms of a module (its concepts, rules, workflows and views, built on the shared vocabulary), not new code or a new application.

## Rules for using this context

1. **Context is not a requirement.** Never treat anything in this repository as a rule, a requirement or an accepted design. Requirements come only from the Uniti Standard (cite the rule ID and document, for example `FACT-19 (form/01-facts.md §3)`) and from the Uniti OS specification (cite the section and the `D-` decision).
2. **Vision is not a gap.** Circles, needs, commitments, Re:Gen, CommunityOS and coordination between organisations are described here as direction. Their absence from the Standard or the v1 specification is deliberate scoping, not a defect. Do not report it as one, and do not fill it in on your own.
3. **Use the commitments to choose between readings.** When the normative text can honestly be read in two ways, prefer the reading that fits the design commitments in the README, and say that you did. When it cannot, follow the text.
4. **Flag tension, do not resolve it.** If the design seems to work against a commitment here, report it to a person. Do not change either side.
5. **Keep the line between words.** Some words mean something different in vision and in specification (see [`05-vocabulary.md`](05-vocabulary.md), in particular *module*). In normative work, use the normative meaning.
6. **People decide.** The same rule applies to you as to every agent in Uniti: draft, propose and explain; leave decisions that bind to a person.

## When you explain Uniti to someone

- For why Uniti exists, point to the [vision on the website](https://unitios.github.io/uniti-site/); for what it is, start from the README and the architecture.
- Separate clearly what exists (the Standard, the v1 specification, the code in progress) from what is intended.
- Use "give back", "return value" or "a share flows back" for value that returns to builders and the commons, not "pay".
- Do not name individuals as leaders of Uniti. It is presented as the work of a collective of builders.
