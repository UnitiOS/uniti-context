# From principles to design

Status: background, not normative. Each principle of Uniti, mapped to where the Uniti Standard (v0.1.0) and the Uniti OS v1 specification carry it out. Where this map and the normative text differ, the normative text is right. Rule IDs and documents are in the [Uniti Standard](https://github.com/UnitiOS/uniti-standard); components (C1–C14) and decisions (D-) are in the [specification](https://github.com/UnitiOS/UnitiOS-specification).

**Status:**
- **Specified:** stated in the Standard or the v1 specification.
- **Partly:** the foundation is specified, but the principle is not fully carried out.
- **Vision:** intended, but not yet in either.

## Meaning at the core

| Principle | Standard | Specification v1 | Status |
|---|---|---|---|
| **Facts and logic are separated, and both have one shared form** | Purpose (`00-principles.md` §1); three layers: form, vocabulary, module (§3) | The kernel holds facts (C1); the graph of modules holds meaning (C2); every capability is content, not code (§1 Scope, D-06) | Specified |
| **Meaning is the system, not a layer on top** | Concepts and properties (`form/04`); calculation rules (`form/06`) | Levels 4–6 of the capability ladder emerge from content; if a level needs code beyond the mechanisms, v1 is not done (§1, D-05, D-14) | Specified |
| **One source, read by people, AI and machines** | P10, readable by humans and machines; concept cards with definitions and labels (CONCEPT-1) | API and MCP are generated from the graph (§1, D-07); the web shell's base is generated from the model (D-246, D-249) | Specified |
| **Composable, not predefined: every capability is a module** | Three layers: form, vocabulary, modules (`00-principles.md` §3); modules are free, written by anyone | A fixed foundation of mechanisms; everything above it is content in modules (§1, D-06), installed from any source (C10, D-168). Composing environments by purpose and templates: not in v1 | Specified; composition by purpose is vision |
| **Honest answers, never a guess** | Values that cannot be computed (decision 0030) | The evaluator answers with a value, empty, not computable with a reason, or not answered, and every number has a trace (C3) | Specified |

## Trust

| Principle | Standard | Specification v1 | Status |
|---|---|---|---|
| **A memory that never erases** | P4 grow only by adding; P5 facts are never lost; facts with two times (`form/01`) | The kernel (C1); the write gate gives every action its place and recorded time (C4) | Specified |
| **Gates on every crossing** | Constraints that can reject an action, with reasons (`form/06` §2.12; decision 0035) | One judge per crossing: C4 write gate for facts in, C10 module lifecycle for the model in, C12 read gate for meaning out | Specified |
| **People decide, AI proposes** | FACT-19: every action has an actor; FACT-20: an AI acting for someone names an approver | Agents run outside v1 (D-08); a person freezes and installs every change to the model (C10); acts of will are confirmed with a passkey (C7) | Specified |
| **The confirmation loop: meaning proven with cases** | P9, every piece of content proves itself; examples as contracts (`form/08`; decision 0038) | Agents draft modules through the Studio's workflows; changes take effect only after a person freezes them (§1, C10) | Specified |
| **Determinism beneath probability** | CALC-14: the same facts, modules, parameters, *T* and *R* always give the same result | The evaluator is the one component that runs formulas, and its results are never facts (C3) | Specified |

## One shared standard

| Principle | Standard | Specification v1 | Status |
|---|---|---|---|
| **Work by strangers fits together** | Purpose §1.1; P6, no conflicts by design; unique addresses that contain their owner (`form/02`) | Modules can be installed from any source and are checked before they enter (C10, D-168) | Specified |
| **Content depends on content without changing it** | Relations (`form/05`); bridges to outside standards (RELATION-8..12) | The graph of versioned modules (C2) | Specified |
| **Change without breaking the past** | Change only by adding, in numbered versions (`form/07`); defined results never change across versions | An organisation moves to a new module version when it chooses (C10) | Specified |
| **No lock-in** | P11, independent of implementation | API and MCP open to any client (§1) | Partly: no machine exchange format yet (Standard README, known gaps) |
| **Cross-organisation meaning and learning** | One shared form and vocabulary (§3) | Not in v1 | Vision |

## Self-management and the commons

| Principle | Standard | Specification v1 | Status |
|---|---|---|---|
| **Dependencies are native** | Relations (`form/05`); computed values traced to facts (`form/06`) | The evaluator knows when results change (C3) | Specified as a foundation |
| **Changes reach those they affect** | Reactions are not yet in the Standard (planned for v0.2, D-16) | Reactions fire from data and from time; the responsible person is told; outgoing calls can wake agents (C5, C11) | Partly |
| **Purpose, needs, commitments, circles** | Expressible as content (entities, promises and targets, §1 "What content can express") | Not in v1; CommunityOS is an organisation running on v1 (D-247) | Vision |
| **Every contribution keeps its author** | P7, every piece of content has an owner; ownership details postponed to v0.2 (decision 0048) | Every action names its actor (C4); component declarations let a map of contributions be derived (D-10) | Partly |
| **Value flows back (Re:Gen)** | Preconditions: owner in every address (P6, P7); dependencies as relations (`form/05`) | Preconditions: every action names its actor (C4); every result traced to the rules that produced it (C3). The mechanism itself: discussion notes only (`ecosystem.md`) | Partly: preconditions specified, mechanism is vision |
| **Stewarded by a foundation** | Governance of the Standard (`GOVERNANCE.md`) | — | Vision |
