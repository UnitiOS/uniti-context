# Uniti — Context

**Uniti** is an open, AI-native operating system for organisations. **Project Uniti** is the collective effort to build it together, as a commons owned by no one.

This repository is the **starting point for builders and AI agents**. It explains what Uniti is made of, the design commitments behind it, and how the other repositories fit together, so that the [Uniti Standard](https://github.com/UnitiOS/uniti-standard) and the [Uniti OS specification](https://github.com/UnitiOS/UnitiOS-specification) make sense before you open them.

Looking for *why* Uniti exists and the future it serves? That is on the website: **[read the vision →](https://unitios.github.io/uniti-site/)**

> **Not normative.** This repository explains and orients. What Uniti *requires* is stated only in the Uniti Standard and the Uniti OS specification. If anything here disagrees with them, they are right, and this repository should be corrected. **AI agents:** read [`AGENTS.md`](AGENTS.md) first.

## Uniti in one picture

```text
    ┌─────────────────────────────────────────────────────────────────────┐
    │  DOORS     Web shell for people · MCP for AI agents · API           │
    ├─────────────────────────────────────────────────────────────────────┤
    │  GATES     Every fact in, every change to meaning, every answer out │
    ├─────────────────────────────────────────────────────────────────────┤
    │  GRAPH     Meaning: concepts, relationships, rules, permissions,    │
    │            reactions and workflows, in versioned modules            │
    │            Memory: facts about connected entities, only ever added  │
    ├─────────────────────────────────────────────────────────────────────┤
    │  STANDARD  One open language for all of it                          │
    └─────────────────────────────────────────────────────────────────────┘
```

Everything an organisation knows lives in **one graph**: connected entities (people, roles, customers, products, promises), the facts recorded about them, and the meaning that says what they are, how they relate and how numbers are worked out. **One component** computes every answer from facts and meaning, always the same way and with its trace. **Three gates** judge everything that crosses in or out. **AI agents** reach the graph through MCP: the graph grounds them in what is true and agreed, and they make it usable in plain words. All of it is written in **one open standard**.

The full picture, component by component: [`01-architecture.md`](01-architecture.md).

## Design commitments

These are the commitments the architecture is built to keep. Each is mapped to the Standard and the specification in [`04-principles-to-design.md`](04-principles-to-design.md).

| # | Commitment | In short |
|---|---|---|
| 1 | **Meaning at the core** | Meaning is the system itself, not a layer added afterwards. Capabilities are written as content, not code |
| 2 | **Composable, not predefined** | Above a small fixed foundation, every capability is a module. People compose what they need instead of adopting predefined applications |
| 3 | **Everything connected** | Entities and their relationships are first-class, so the system always knows what relates to what and what depends on what |
| 4 | **AI grounded in the graph** | Models are probabilistic; the graph is deterministic. Models navigate and translate; answers are computed from the graph |
| 5 | **People decide; AI augments** | AI proposes and helps people see further. Changes that bind pass a gate and are approved by a person, so every important decision has an owner |
| 6 | **Authors, not operators** | People shape their own work, meaning and tools in plain words, instead of living with a vendor's definitions |
| 7 | **Memory never erases** | Facts are only ever added, with who, when and why. Any past day can be read back |
| 8 | **Nothing crosses unchecked** | One judge for facts in, one for changes to meaning, one for answers out |
| 9 | **Honest answers** | Every answer has a trace. What is not defined is reported as not defined, never guessed |
| 10 | **One shared standard** | Every organisation and module speaks the same open language, so work by strangers fits together and nothing is locked in |
| 11 | **Authorship travels with content** | Every piece of meaning carries its owner and declares what it builds on, so value can be traced back to who made it |
| 12 | **Held in common** | Open to read, build on, fork and leave. To be stewarded by a non-profit foundation |

## Where the architecture is heading

The v1 specification builds the foundation. Three directions follow from it and shape design decisions, but are **not yet specified**:

- **Self-management: decentralised organisations without managers.** Decentralised organisations struggle to stay coherent without a centre. In Uniti, coherence comes from shared meaning and agreed rules held by the system, so teams can act autonomously while the whole holds together, and people remain the authors and owners of their work and decisions.
- **Intelligent collaboration.** Because every document, conversation and decision is a view onto one shared graph, work can be organised around what people are trying to do rather than around applications, with agents that understand the work.
- **Regeneration.** Because authorship, dependencies and use are traced, value can flow back to the people who create it.

In depth: [`03-design-intent.md`](03-design-intent.md). Every capability described on the website, and when each is planned: [`02-capabilities.md`](02-capabilities.md).

## How the repositories fit together

| Layer | Repository | Answers | Nature |
|---|---|---|---|
| **Orientation** | **This one** | What Uniti is made of, and the commitments behind it | Background. Not normative |
| **The language** | [uniti-standard](https://github.com/UnitiOS/uniti-standard) | How an organisation's facts and logic are written down, in one shared form | Normative. v0.1.0, locked |
| **The first system** | [UnitiOS-specification](https://github.com/UnitiOS/UnitiOS-specification) | What Uniti OS v1 does, as seen from outside | Normative for v1. Closed 11 Dec 2026 |
| **The build** | [uniti-os](https://github.com/UnitiOS/uniti-os) | The implementation in Rust, its guide and its progress | Code and build decisions |

## Reading order

| # | Document | What it gives you |
|---|---|---|
| 1 | [`01-architecture.md`](01-architecture.md) | The architecture in plain words: the graph, the gates, the doors, and how a question and a change travel through them |
| 2 | [`07-levels-of-composition.md`](07-levels-of-composition.md) | How people create with Uniti: building blocks, modules, compositions, templates and specialised systems |
| 3 | [`02-capabilities.md`](02-capabilities.md) | What Uniti is designed to enable, what makes each capability possible, and when each is planned |
| 4 | [`03-design-intent.md`](03-design-intent.md) | The three directions in depth: self-management, intelligent collaboration and regeneration |
| 5 | [`04-principles-to-design.md`](04-principles-to-design.md) | Each commitment mapped to the rules and components that carry it out |
| 6 | [`05-vocabulary.md`](05-vocabulary.md) | The terms used across Uniti, and which source has the final word on each |
| 7 | [`06-status-and-open-questions.md`](06-status-and-open-questions.md) | Where the work stands, and what is not yet known |

Then the Standard, then the specification.

## Contact

Questions and critique: hello@projectuniti.org · [Sign up for updates](https://unitios.github.io/uniti-site/build-with-us.html)
