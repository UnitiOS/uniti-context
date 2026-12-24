# Vocabulary

Status: background, not normative. The words used across Uniti, what they mean, and **which source has the final word**.

- For any term the Uniti Standard defines, its [glossary](https://github.com/UnitiOS/uniti-standard/blob/master/01-glossary.md) is the authority. The definitions below are short paraphrases. The Standard uses American spelling ("organization"); this repository uses British ("organisation"). They mean the same thing.
- For the system's own terms (kernel, gate, door, component), §2 of the [specification](https://github.com/UnitiOS/UnitiOS-specification) is the authority.
- Terms marked **vision** belong to Uniti's intended direction and are defined nowhere normative yet.

## The Standard's core terms

| Term | In short | Authority |
|---|---|---|
| **Form** | The fixed way to record anything, the same for every domain. The "grammar" | Standard, `00-principles` |
| **Vocabulary** | Shared content used by many organisations in many domains. The "words" | Standard, `content/README` |
| **Module** | One versioned container of content belonging to one owner. The "story" of a field or an organisation | Standard (provisional, confirmed in v0.2) |
| **Entity** | Anything that can be talked about: a person, an item, an event, a promise, a document | Standard, `form/01` |
| **Fact** | One statement about one entity, with its two times and its provenance | Standard, `form/01` |
| **Action** | One act of recording one or several facts | Standard, `form/01` |
| **Actor / Approver** | Who states the facts in an action / who is responsible for it, when not the same | Standard, `form/01` |
| **Address** | A unique, permanent name that contains its owner | Standard, `form/02` |
| **Concept** | One class of entities, such as "person" or "transaction" | Standard, `form/04` |
| **Relation / Bridge** | How content points to other content / a note linking content to an outside standard | Standard, `form/05` |
| **Constraint** | A yes/no rule checked on every action; an action that breaks it is rejected | Standard, `form/06` |
| **Example** | Facts plus a question or action and the result that must come out: the proof of a piece of logic | Standard, `form/08` |

## The system's terms (Uniti OS v1)

| Term | In short | Authority |
|---|---|---|
| **Kernel** | Where an organisation's facts live, only ever added (C1) | Specification |
| **Graph / model store** | Where meaning lives, as installed modules (C2) | Specification |
| **Gate** | The one judge of a crossing: write gate (C4), module lifecycle (C10), read gate (C12) | Specification |
| **Door** | A way in or out (web shell, API, MCP, outgoing calls); doors carry and never judge | Specification |
| **Reaction** | "When this becomes true, do that", fired from data or from time (C5). Not yet in the Standard | Specification |
| **Studio** | Where modules and views are built, by people and agents, as content | Specification |
| **Capability ladder** | Remember, Understand, Answer & Explain, Notice, Anticipate, Act & Learn; the upper levels emerge from the lower | Specification, §1 |

## Uniti's wider terms

| Term | In short | Status |
|---|---|---|
| **UnitiOS / Uniti OS** | The operating system as a whole. "Uniti OS v1" is the first version, as specified | v1 specified |
| **UnitiOS Base** | The first working foundation of Uniti OS, now being built | In progress |
| **CommunityOS (CommOS)** | The space where Uniti is built together: contributors see what is needed, coordinate and are recognised. An organisation running on v1, not part of it | Vision, MVP expected Q2 2027 |
| **Distro** | A user experience built on top of Uniti's headless system of meaning; CollabOS is one, and others can build their own | Vision |
| **Circle** | A self-organising group with a purpose; everyone belongs to at least one | Vision |
| **Purpose** | Why a circle or an organisation exists; what work is organised around | Vision |
| **Need** | Something that must happen for a purpose to be served, visible to anyone who could help | Vision |
| **Commitment** | A promise to meet a need, living in exactly one project or circle ("tasks" are called commitments) | Vision |
| **Re:Gen** | The intended way value flows back to builders, the modules they build on and the commons | Vision |
| **Commons module / enterprise module** | Essential modules, always free / open modules whose builders may set a price that applies only once real value is created | Vision, still being shaped |
| **Application** | In the spec, the one private module every organisation normally has: which modules and which versions it uses together. It assembles and changes no computed result. Not an app in the everyday sense | Spec §2, D-39 |
| **Composition** | Modules composed and configured into an environment for one purpose; level 3 in [`07-levels-of-composition.md`](07-levels-of-composition.md) | Vision |
| **Template** | A composition saved and shared for reuse, carrying a proven way of working | Vision |
| **Specialised system** | A rich composition for a complex domain, built on the same graph, with connected services where heavy computation is needed | Vision |
| **Regeneration** | Renewing what a system draws on, so it grows stronger as it grows; the opposite of extraction | Purpose |

## Watch for

**"Module"** means something precise in the Standard: a versioned container of content with one owner. On the website and in conversation, "module" is often used more loosely for a capability or an app, such as "a CRM module". In normative work, use the Standard's meaning.
