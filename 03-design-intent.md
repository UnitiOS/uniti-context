# Design intent: self-management, intelligent collaboration and regeneration

Status: background, not normative. Three directions the architecture is built to make possible, beyond what the v1 specification covers. For the vision behind them, see the [website](https://unitios.github.io/uniti-site/) and the [open source vision](https://unitios.github.io/uniti-site/open-source.html).

> **Direction, not specification.** Each section separates what **exists in v1** (specified in the Standard or the specification) from what is **intended** (not specified anywhere yet). The intended parts are meant to be written as content on top of v1, starting with CommunityOS. Their absence from the specification is deliberate scoping, not a gap.

## 1. Self-management: decentralised organisations without managers

**The idea.** Self-management is human autonomy at the scale of a team and an organisation: people choosing their work, making decisions close to where the work happens, and organising around purpose rather than reporting lines.

What has always stood in the way is coordination. Coordination comes down to managing dependencies: who needs what from whom, what affects what, and what must happen before what. In most organisations those dependencies are invisible, so managers hold them: remembering who promised what, translating so everyone works from the same picture, and guarding so no one oversteps. That is why so many attempts at self-management have faded as organisations grew, and drifted back into hierarchy.

In Uniti, dependencies are relationships in the graph, so the system can hold them instead. The manager's coordinating work moves into the foundation, AI agents carry the effort of keeping everyone aligned, and **people keep the decisions and the ownership of their work**. Without the coordination burden, self-management stops depending on heroic effort and becomes the natural way to work.

### Why the architecture suits decentralised organisations

Every decentralised organisation faces the same tension: **autonomy against coherence**. Give teams freedom and they drift apart; hold them together and power gathers at the centre. Today the choice is usually made by hierarchy, because coherence needs someone in the middle who sees the whole.

Uniti's architecture resolves that tension structurally. Coherence comes from **shared meaning and agreed rules held by the system itself**, not from a central authority. Each part of the organisation can act on its own, because the whole is held together by the foundation it stands on.

| What a decentralised organisation needs | How the architecture provides it |
|---|---|
| **One picture without a centre** | Everyone, every team and every agent works from the same graph of meaning. No one has to sit in the middle translating between them |
| **Coordination without a coordinator** | Dependencies are relationships in the graph; when something changes, the system knows who is affected and tells them |
| **Authority that can be spread safely** | Rules and permissions are enforced at the gates for everyone equally, so decisions can sit with the people closest to the work without risk |
| **Decisions with owners** | AI proposes; people decide. Every important decision is made by a named person, so autonomy comes with accountability |
| **Trust without oversight** | Memory never erases and every answer has a trace, so anyone can check what happened and why, instead of relying on someone at the top to vouch for it |
| **Composed, not imposed** | Each team composes the modules its work needs. Teams can differ in how they work while the shared graph and Standard keep the meaning of their words the same |
| **Many authors, no conflicts** | Every piece of meaning has its own owner and address; modules by different people and teams combine without overwriting one another |
| **Rules that belong to the organisation** | The rules are readable content, changed through agreed processes, not fixed by a vendor or hidden in code |
| **Networks, not just organisations** | Because everyone speaks one open Standard, independent organisations can coordinate as one network while each stays fully its own |
| **No single point of control** | The Standard and the system are open, and the foundation is held in common. There is no owner who could take the centre back |

**Already in v1:** memory that never erases (C1, C4), one shared meaning with traced answers (C3, C12), one write gate with approvals and accountable delegation (C4, C7, C10), and reactions that notice changes and tell the people affected (C5, C11).

### What is intended

- **Purpose, needs, commitments and circles** as content: work organised around purpose and expressed needs; promises recorded as commitments, each with one home; everyone belonging to circles rather than reporting lines.
- **Visibility and propagation** across people's work: anyone can see what their work touches, and a change reaches everyone it affects.
- **Coordination between organisations** that speak the same Standard.

**Honest limit.** Making dependencies visible makes self-organisation possible, not automatic. People still have to learn to work this way, and culture and trust matter as much as design.

## 2. Intelligent collaboration: working from one shared context

**The idea.** Today, work is split across dozens of applications, each with its own copy of part of the truth, and people spend their days switching between them, copying, searching and chasing. In Uniti, every document, conversation, decision and figure is a view onto **one shared graph**. So work no longer has to be organised around applications. It can be organised around what people are trying to do, with the full context always at hand, and with AI agents that understand the work because they read the same meaning as everyone else.

- **No more switching.** Documents, tables, schedules, boards and conversations are mediums onto the same graph, not islands to copy between. *Foundation in v1: one graph, views composed for each reader (C2, C13).*
- **Start from an intention, not a tool.** People say what they want to do, and the work takes shape around it. *Intended.*
- **Environments composed for a purpose.** A team launching a product composes conversation, documents, commitments and decisions into one environment; another team composes the same modules differently. *Modules: v1; composing environments and templates: intended.*
- **Context comes to you.** The system knows what your work touches, so what you need is brought to you instead of searched for. *Foundation in v1: traced answers (C3); intended: context across people's work.*
- **Agents inside the work.** Because meaning is shared, an agent can act in any medium with the same understanding, and its work comes back through the gates for a person to approve. *In v1 through MCP (C6); mediums intended.*
- **Conversations that leave a record.** At the end of a meeting, agents summarise needs, promises and decisions; people approve them before they become part of the graph. *Intended.*

## 3. Regeneration: value that flows back

**The idea.** For value to flow back to the people who create it, a system has to know who made something, what it builds on, where it is used and how much value it helps create. The graph is built to know all four. The rules for sharing value back (Re:Gen) are intended to be written as content in the same standard.

### What exists in v1

| What regeneration needs | What carries it | Where |
|---|---|---|
| **Who made it** | Every address contains its owner; every action names its actor | Standard P6, P7, FACT-19; spec C4 |
| **What it builds on** | Modules declare their dependencies as relations | Standard `form/05` |
| **Where it is used** | Every result is traced to the rules and modules that produced it | Spec C3 |
| **How much value it helps create** | An organisation's activity is facts in the same graph, so thresholds can be computed by rules | Standard `form/06` (mechanism only) |
| **A rule everyone can see** | A Re:Gen module would be open, versioned and proven by examples, like any other | Standard `form/07`, `form/08` (mechanism only) |

### What is intended

- **Re:Gen**: once an organisation creates real value, a share flows back to the builders it relies on, and from them along the dependency graph to what they build on. Forks stay traced to their origin.
- **Recognition for every kind of contribution**, not only code.
- **Stewardship** by a non-profit foundation, independent of the founders, with rotating leadership.

**Not yet designed:** thresholds, shares, consent and privacy, resistance to gaming, and the licence that would support it. Ownership in the Standard is postponed to v0.2.
