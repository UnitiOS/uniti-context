# The architecture in plain words

Status: background, not normative. A plain-language guide to the architecture of Uniti OS v1. The authority is the [Uniti OS specification](https://github.com/UnitiOS/UnitiOS-specification) (§2 Architecture and §3 Components) and the [Uniti Standard](https://github.com/UnitiOS/uniti-standard). Component numbers (C1–C14) and decisions (D-) refer to the specification.

## In one sentence

**An organisation's facts and meaning live together in one graph, written in one open standard; one component computes every answer from them; three gates judge everything that crosses in or out; and doors connect people, AI agents and other systems to it.**

## The picture

```text
                 People            AI agents           Other systems
                   │                   │                     │
    ┌──────────────▼───────────────────▼─────────────────────▼──────────────┐
    │  THE EDGE     Web shell (C14) · Presentation (C13)                    │
    │               Doors in: API, MCP (C6) · Identity (C7)                 │
    │               Doors out: calls, e-mail, waking agents (C11)           │
    └──────────────────────────────────┬────────────────────────────────────┘
    ┌──────────────────────────────────▼────────────────────────────────────┐
    │  THREE JUDGES  Write gate (C4): every fact in                         │
    │                Module lifecycle (C10): every change to meaning        │
    │                Read gate (C12): every answer out                      │
    └──────────────────────────────────┬────────────────────────────────────┘
    ┌──────────────────────────────────▼────────────────────────────────────┐
    │  ONE THINKER   Evaluator (C3): computes every answer, with its trace  │
    │  TIME          Reactions and clock (C5): what happens, and when       │
    └──────────────────────────────────┬────────────────────────────────────┘
    ┌──────────────────────────────────▼────────────────────────────────────┐
    │  THE GRAPH     Kernel (C1): what happened. Facts, only ever added     │
    │                Model store (C2): what it means. Versioned modules     │
    └───────────────────────────────────────────────────────────────────────┘
                     All of it written in the Uniti Standard
```

## 1. The graph: two places of content

### The kernel: what happened (C1)

Every organisation has its own kernel. It holds **facts**: statements about **entities** (a person, a customer, an item, an event, a promise, a document). Entities are connected: a fact can point to another entity, so the kernel is itself a web of connected things.

Every fact carries two times (when it became true in the world, and when the system learned it), who stated it, and where it came from. Facts are only ever added. A correction is a new fact beside the old one, so the organisation can always ask what it knew on any past day, and why.

### The model store: what it means (C2)

The model store holds **meaning**, in versioned **modules**:

- **Concepts and properties:** what kinds of things exist and how they relate (a customer is a party; an order belongs to a customer).
- **Calculation rules:** how numbers and judgements are worked out (revenue, a loyal customer, an overdue invoice).
- **Constraints and permissions:** what must always hold, and who may do what.
- **Reactions and workflows:** what should happen when something becomes true, and what an agent may do.
- **Views:** how meaning is shown to people.

Each module has an owner, built into its address, and declares what it builds on. Every piece of logic carries **examples**: small cases with a result that must come out, which a machine checks before the module is accepted.

**Together, the kernel and the model store are the graph**: connected facts, and the meaning that says what they are and how they relate.

### Modules: the building blocks

Modularity is the DNA of Uniti. Only a small foundation is fixed: the kernel, the evaluator, the gates, identity and the module lifecycle (spec §1, D-06). Every capability above it, from a calculation rule to an agent workflow and the Studio itself, is content written in modules.

| Modules hold | Written as | Where |
|---|---|---|
| **Knowledge** | Concepts, properties and relationships | Standard `form/04`, `form/05` |
| **Logic** | Calculation rules and constraints | Standard `form/06` |
| **Actions and permissions** | What may be done, and by whom | Spec C4 |
| **Workflows** | Reactions, and what an agent may do | Spec C5, C6 |
| **Presentation** | Views, and screens generated from the meaning. Views are content like everything else, so agents understand them and people refine them | Spec C13, C14 |
| **Identity and lifecycle** | An owner in its address, a version, its dependencies, examples as proof | Standard `form/02`, `form/07`, `form/08`; spec C10 |

**Capabilities, not predefined applications.** Organisations aren't forced into fixed product categories. A CRM can be one module that resembles a familiar component, or a composition of more basic modules: people, relationships, conversations, commitments. The mechanism supports both, and another organisation can compose the same modules into something with no existing software equivalent.

**Levels of composition.** People create at five levels: building blocks, modules, compositions for a purpose, templates, and specialised systems for complex domains, all on the same graph. The first three exist in v1; the rest build on them. Most people start by describing what they need, and the system composes it from modules. In depth: [`07-levels-of-composition.md`](07-levels-of-composition.md).

Because every module speaks the same Standard and lives in the same graph, modules built by different people combine without conflict and understand one another's meaning.

## 2. One thinker: the evaluator (C3)

Only one component computes meaning from facts. Given a question, a point in time, and the facts as known at a given moment, it always gives the same answer. Every answer is one of four kinds: a value, empty, *not computable* (with the reason), or *not answered*. It never guesses, and it can always show its **trace**: which facts and which rules produced the result. Because it knows what every result depends on, it also knows when a result changes.

## 3. Three judges: the gates

There are exactly three ways across the boundary of the system, and each has one judge.

| Gate | Judges | What it checks |
|---|---|---|
| **Write gate (C4)** | Every fact coming in | Permissions, constraints, who the actor is, and who approves when an agent acts for someone. Rejections are recorded with reasons |
| **Module lifecycle (C10)** | Every change to meaning | Drafted, proven by its examples, frozen by a person, then installed. It shows what will behave differently before anything changes |
| **Read gate (C12)** | Every release of meaning out | Who may see what, for every reader (person, agent or outgoing message), including which parts of a trace they may see |

Doors carry; only gates judge.

## 4. Time and action: reactions (C5) and doors out (C11)

A **reaction** says *"when this becomes true, do that"*. It can be triggered by data (an invoice becomes overdue) or by time (every Monday). It tells the responsible person, records something, or calls out. **Doors out** deliver those decisions: to other systems, by e-mail, or by waking an AI agent. They never deliver the same decision twice where the recipient could not tell.

## 5. The edge: doors in (C6), identity (C7) and presentation (C13, C14)

- **Doors in** open the system to people, agents and other systems: an **API** and **MCP** tools for AI agents, both generated from the installed meaning.
- **Identity** recognises who is coming in, keeps credentials, and asks a person to confirm acts of will with a passkey.
- **Presentation** composes what people see from the meaning, and the **web shell** shows it in the browser, with a base generated from the model, so a new module brings its own screens.

## 6. AI agents

AI and the graph work as a pair. A model is probabilistic: fluent in human language, never certain. The graph is deterministic: every fact, relationship and rule means one thing. So the model **navigates and translates**, and the **evaluator computes** the answer from the graph. The graph grounds the model in what is true and agreed; the model makes the graph usable in plain words. Each confirmed piece of meaning grounds it further.

In v1, an AI agent is an **entity of its own**, like a service account, and runs outside the system as an MCP client. It has two abilities, reading and writing, both governed by modules:

- Used by a person in a chat, it acts **on behalf of** that person, and the person approves.
- Woken by a reaction, it works on **one task**, with a one-time permission and the limits its workflow module states (what it may read and write, how much, how many times, for how long). The person responsible receives a summary.
- **An approval is never recorded through an agent's door.** Approval is always a person's act.

## How a question travels

*"Why is our margin lower this month?"*

1. The person asks in the web shell, or through an AI agent.
2. The door passes the request on, and identity confirms who is asking.
3. The **read gate** asks the **evaluator** for the answer, as this reader may see it.
4. The evaluator works it out from the **facts** in the kernel and the **rules** in the model store, and keeps the trace.
5. The read gate filters the answer and its trace to what this person may see.
6. The answer comes back with its reasons: the figures, who recorded them and when, and the rule that combines them.

## How a change travels

**A new fact** (a supplier changes an ingredient):

1. It arrives through a door, from a person, an agent or another system.
2. The **write gate** checks it against permissions and constraints, and records it in the **kernel**, or rejects it with reasons.
3. The **evaluator** knows which results depended on it. **Reactions** whose condition has become true fire.
4. **Doors out** tell the people responsible and wake the agents that prepare the follow-up. Each proposal comes back through the write gate, and a person approves it.

**A new piece of meaning** (a new definition of a loyal customer):

1. A person describes it in their own words; an agent drafts it as a module in the **Studio**.
2. The system shows it back with real cases. Confirmed cases become examples a machine checks.
3. A person **freezes** it. The **module lifecycle** checks it, shows what will behave differently, and installs it.
4. The API, the MCP tools and the screens follow from the new meaning, with no code written.

## What the Standard does, and what the specification does

| | Uniti Standard | Uniti OS specification |
|---|---|---|
| **Answers** | How facts and meaning are written down | What the first system built on them does |
| **Scope** | The form, the shared vocabulary and modules, for any system | One system, v1, seen from outside |
| **Read it for** | Writing modules, exchanging meaning, building another system that speaks Uniti | Building or reviewing Uniti OS |

## Where to read more

| Topic | Where |
|---|---|
| The whole system, its terms and its main paths | Specification §2, Architecture |
| Each component | Specification §3, Components (C1–C14) |
| Facts, entities and the two times | Standard `form/01-facts.md` |
| Concepts and relationships | Standard `form/04`, `form/05` |
| Calculation rules and constraints | Standard `form/06` |
| Change and versions | Standard `form/07` |
| Examples as proof | Standard `form/08` |
| How each principle appears in this design | [`04-principles-to-design.md`](04-principles-to-design.md) |
