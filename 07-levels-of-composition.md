# Levels of composition

Status: background, not normative. How people create with Uniti, from a single building block to a complete specialised system. Each level builds on the one before, with more complexity, customisation and independence. Where a level exists today, the authority is the [Uniti Standard](https://github.com/UnitiOS/uniti-standard) and the [Uniti OS specification](https://github.com/UnitiOS/UnitiOS-specification).

Here *module* has the Standard's meaning: a versioned container of content with one owner (see [`05-vocabulary.md`](05-vocabulary.md)). A capability such as *people* or *decisions* is written in one module or several.

## The five levels

| Level | What it is | Examples | Where it stands |
|---|---|---|---|
| **1. Building blocks** | The elements every module is made of, defined by the Standard | Entities, facts, concepts, properties, relations, calculation rules, constraints | **v1.** Standard `form/01`–`form/08` |
| **2. Modules** | Self-contained capabilities that combine building blocks: their own concepts, logic, workflows, actions and views, with an owner, a version and their dependencies | People, relationships, conversations, commitments, decisions, resources | **v1.** Spec C2, C10; installed from any source (D-168) |
| **3. Compositions** | Modules composed and configured into an environment for one purpose. Much of a composition is views that draw on several modules at once, combined or in part | A custom CRM, a donor register, a project environment, an internal operations system | **v1:** each organisation's *application* records which modules and versions it uses together (spec §2, D-39). Agents draft modules from a description through the Studio (stage 5). Composing by description, and environments for teams within an organisation: intended |
| **4. Templates** | Compositions saved and shared for reuse: complete systems that carry a proven way of working, not just a set of screens | A CRM, a nonprofit management system, a restaurant operations system | **Intended.** Shared through CommunityOS |
| **5. Specialised systems** | Complete systems for complex or specialised needs, built on the same graph: many modules with specialised views, workflows and agents, and connected services where heavy computation is needed | A live digital twin of a taxi service, a logistics platform, a specialised legal system | **Intended.** Built as content; connected services through the doors (spec C6, C11) |

## How people start

Most people start by **describing what they need**. The system composes it from modules, and may **suggest a template** when a proven way of working fits ("teams like yours often decide by consent: start from that?"). Others pick a template directly. Either way, people then **refine the result in the interface**: changing modules, relationships, workflows and layouts directly, without a prompt for every adjustment. Changes to meaning pass the module lifecycle like any other (spec C10): drafted, proven by examples, approved by a person, installed.

## Everything on one graph

All five levels are **content**: written in the Standard and living in one graph, with no code. This is the core principle of v1 (spec §1, D-06). A specialised system does not run apart from Uniti; it is a rich composition, with views, workflows and agents built for one domain, on the same meaning as everything else.

Where an application needs computation beyond what rules can express (route optimisation, simulation, a forecasting model), that computation runs as a **connected service**. It connects through the doors (API and MCP in, calls out), reads the same concepts, and records its results as facts through the write gate, the same way AI agents connect today. The application itself stays in the graph.

## Why this matters

**Not just modular software, but a modular organisation.** Uniti makes the organisation itself modular: its knowledge, rules, workflows, governance and AI all take part in the same compositional system.

- **Capabilities, not predefined applications.** A CRM can be one module or a composition of smaller ones, not a product category you have to fit into. The same modules can become donor management, partner relations or something with no existing name.
- **One meaning at every level.** A template, a custom composition and a specialised system all speak the same Standard, so what one team builds fits with what another uses.
- **Creation at every scale.** From a small team composing its workspace to a company building a specialised system, everyone builds on the same graph and foundation and contributes to the same ecosystem.

## Open questions

- Which shapes of module work best is left open on purpose: the mechanism supports both familiar components and more fluid ones, and conventions will come from what people build.
- Where exactly is the line between shared building blocks and modules? Some organisational primitives (people, commitments, decisions) may become foundational modules in the shared vocabulary.
- How a template packages workflows and layouts, and how it is shared and versioned, is not designed yet.
- How connected services for heavy computation are described, trusted and kept accountable (for example, how their results are traced) is not defined yet.
