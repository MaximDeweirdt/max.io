---
type: resource
title: Prep - SAP MII to SAP DM/CMES roadmap (storyline session Thursday 2026-12-10)
created: 2026-12-07
updated: 2026-12-10
status: draft
to-do: "[[2026-12-07-prep-sap-mii-to-sap-dm-cmes-roadmap-for-the-meeting-on]]"
sources:
  - "[[nexuscompose-itot-architecture]]"
  - "[[sap-dev-ai-lifecycle]]"
---

# Prep: SAP MII to SAP DM / CMES roadmap

Storyline session with Rens Bonnez, Thursday 2026-12-10 16:00 (Teams, "SAP MII to SAP DM/CMES - story line"). Task: [[2026-12-07-prep-sap-mii-to-sap-dm-cmes-roadmap-for-the-meeting-on]].

Status: **storyline agreed with Maxim on 2026-12-10, to align with Rens.** Lines marked *(my call)* are Claude's proposals that Maxim has not confirmed yet.

## Deliverables

- Empty deck in the delaware template (37 slides): [sap-mii-to-composable-mes-storyline-skeleton.pptx](../../_heavy-assets/sap-mii-to-composable-mes-storyline-skeleton.pptx). Built 2026-12-10 straight on the delaware master with python-pptx, because the full delaware build tools are not installed on this laptop. The brand check shows 0 errors. Source slide numbers and open points are in the speaker notes.

## Intent

A deck that takes a customer from SAP MII to a composable MES landscape. The outcome can be delaware's composable MES (CMES), SAP DM, or MII code converted to the customer's own stack.

- **Flow** from the SAP Development AI Lifecycle deck: six phases (Assess, Design, Build, Validate, Deploy, Evolve) as the chapters, with the lifecycle picture repeated before each chapter. See [[sap-dev-ai-lifecycle]].
- **Content** from the NexusCompose ITOT architecture deck: the architecture picture that builds up layer by layer, the per-block deep dives, the accelerators and the principles. See [[nexuscompose-itot-architecture]].
- **The engine** is delaware's own **Composable Framework**, not the SAP Dev "Machine". Keep references to the SAP Dev Machine and wren to a minimum.
- **Product-neutral:** Assess and Design come first and favour no product. Build has no product decision of its own: it builds the composable landscape from Design and onboards what that landscape calls for (CMES, SAP DM and/or converted building blocks, often a mix). *(my call: read from "it should be agnostic")* The audience is any MII customer, and SAP DM is one possible outcome, not the starting point.

## Goals, non-goals, anti-goals

- **Goal:** a storyline Maxim and Rens can agree on, and from there an empty deck in the delaware template.
- **Non-goal:** a SAP DM pitch. A copy of the SAP Dev deck. A finished, client-ready deck for 16:00.
- **Anti-goal:** a deck that reads as CMES-first or DM-first before Assess and Design are done. A deck that leans on the SAP Dev Machine or on Colruyt.

## Approaches considered

| | Approach | Trade-off | Outcome |
|---|---|---|---|
| A | Same layout as the SAP Dev deck: six chapters, with the customer story carrying the engine section inside Build | Keeps the SAP Dev flow, Assess and Design stay product-neutral | **Chosen**, with Hanssens as the only reference for now |
| B | Hanssens as the thread through all six phases | Very concrete, but drops the SAP Dev layout and looks CMES-first | Not chosen |
| C | CMES route (Hanssens) and DM route (Colruyt) side by side in every chapter | Fair to both, but twice the slides, and the product choice comes up in chapter 1 | Not chosen |

Colruyt stays with the SAP Dev Machine story. It is not used as a reference in this deck for now.

## The Composable Framework engine (from Maxim's sketch, 2026-12-10)

![Composable Framework: Maxim's sketch, 2026-12-10](composable-framework-sketch.jpg)

This sketch is the source for the Composable Framework slide (section 3 of the storyline). It gets redrawn cleanly in the delaware template, and the same picture comes back in Assess, Design and Build.

Layers, top to bottom:

| Layer | What it holds |
|---|---|
| FDE + AI agents | Add-ons built per customer by forward-deployed engineers, supported by an agentic workflow. One workflow converts code to any tooling (the MII converter). |
| Basic ("clean!") | MES as a platform: standard modules. SAP DM can sit here as one of them. |
| Core | delaware IP building blocks, closed source. |
| Foundation | *(my reading, to confirm)* The IT/OT foundation: UNS, historian, DataOps, edge analytics. |

Not read from the sketch, to confirm with Maxim: the line bottom left running from "10" to "50K", the "10/10" in the first box of the Basic row, the shaded box at the right end of the Basic row (SAP DM?), the word cut off at the top ("…NITY"), and the ovals under the Foundation layer.

**The picture ties the chapters together** *(my call)*: it is introduced once after the lifecycle picture and then comes back in each of the first three chapters.

- In Assess, every building block found is placed in a layer.
- In Design, the same layers are filled in for the customer.
- In Build, the FDEs and agents fill in the top layer.

## Storyline

| # | Section | Content | Main source |
|---|---|---|---|
| 0 | Title | "From SAP MII to a composable MES landscape" *(my call, working title)* | |
| 1 | The question | *(my call)* MII usually covers more than MES: integration, data collection, dashboards, alerts. So the question is "where does each MII function go?", not "MII to DM". The trigger is MII end of maintenance (date to confirm). | ITOT slides 3–13 |
| 2 | The lifecycle | The Composable Framework across six phases. This picture comes back before each chapter. | SAP Dev slide 2 (layout only) |
| 3 | **The Composable Framework** | The layers from Maxim's sketch, redrawn: Foundation, Core (closed source), Basic (MES as a platform), and FDE add-ons with AI agents on top. One line on each layer. This picture comes back in sections 4 to 6. *(my call: introduced here, before Assess)* | [Maxim's sketch](composable-framework-sketch.jpg) |
| 4 | **Assess** | Inventory of the MII estate: transactions, queries, interfaces. Checked against three lenses: (1) IT/OT framework (UNS, DataOps, edge analytics, historian), (2) MESA-11 (which requirements are really MES), (3) building blocks that are neither MES nor IT/OT. **Outcome:** how well the estate maps on MES and IT/OT requirements, plus the list of composable building blocks, **each placed in a layer of the Composable Framework picture**. *(my call)* Also shown as a heatmap on the ITOT capability map. | ITOT capability map (end of the build-up), Maxim's frameworks, sketch |
| 5 | **Design** | A composable target landscape for the customer, independent of any product, **drawn as the Composable Framework picture filled in for that customer**. When the customer asks about SAP DM, DM is placed in the Basic layer. Principles: openness (ISA-95, MESA-11), composable, secure by design, scalable, report by exception, hybrid and edge-driven. | ITOT build-up slides 3–13, principles slide 34, sketch |
| 6 | **Build** | **No product decision here.** Build starts building the composable landscape from Design and onboards what it calls for: CMES, SAP DM and/or the customer's own building blocks converted from MII (Python, Node.js or .NET, whichever the customer uses). That is how their landscape gets transformed. FDEs come in and do this with the agentic workflow, shown on the Composable Framework picture (they fill in the top layer). The engine is explained in three parts: **brains, engine, tools** (see "Build in detail" below). Told through **Hanssens**: scope → roadmap → the problem → our answer → how it was built. Ends with the accelerators as proof that delivery is fast. | Sketch, SAP Dev slides 24–27 (layout only), Hanssens project, ITOT accelerators slides 23–32 |
| 7 | **Validate** | Same as the SAP Dev deck for now: agents check the system (syntax checks, auto-fix and retry loops). *(my call)* Spec-driven: one signed requirements document (functional, non-functional, acceptance criteria) that Validate checks against. | SAP Dev slides 2, 30 (worded as Composable Framework) |
| 8 | **Deploy** | Fully containerised: Azure, SAP BTP, or the customer's own infrastructure. | Maxim |
| 9 | **Evolve** | Same as the SAP Dev deck for now: continuous learning and code health monitoring. *(my call)* Plus ITOT operations (rollout, monitoring, governance) and "value grows with every use case". | SAP Dev slide 2, ITOT slides 22, 35 |
| 10 | Reference | Hanssens. | Hanssens project |
| 11 | Next steps | What the customer decides after this deck *(not yet defined)*. | |
| A | Appendix | ITOT deep dives per block (slides 14–22), naming convention and ISA-95 (slides 39–52). | ITOT |

## Build in detail: brains, engine, tools

The layout comes from the SAP Dev deck (slide 24 "brains, engine, tools", with one slide each on 25–27), filled with Composable Framework content. Maxim liked the brains and tools parts. *(my call)* The content of each part is a proposal, to confirm with Maxim and Rens.

| Part | What it is | Proposed content |
|---|---|---|
| **Brains**: what the FDE builds from | delaware know-how, packaged | The delaware IP template building blocks (Foundation, Core, Basic). The IT/OT and MESA-11 frameworks. The ISA-95 naming convention (ITOT slides 39–52). Composable MES design decisions. |
| **Engine**: how the work gets done | The agentic workflow the FDE works with | Agents, skills and one governed workflow (plan, build in small loops, verify). Includes the conversion workflow that turns MII code into Python, Node.js or .NET. |
| **Tools**: what it connects to | Connections into the customer's systems | To confirm which exist: SAP MII (to read the current transactions and queries), SAP DM and S/4HANA (onboarding and integration), the UNS / message broker (Foundation), Azure DevOps (backlog). The SAP Dev deck shows no MII or DM connector, so this may be a gap. |

The FDE carries all three into the customer's landscape. Keep the layout, but avoid naming the SAP Dev "Machine".

## Hanssens: material for the Build story

From [[30-projects/hanssens-crumbel-sap-s-4-cmes/index|the Hanssens project]]: SAP S/4 with CMES. A Hanssens app couples chocolate tanks and bothmers, with an S/4 connector over CPI. Currently in the design phase, with 21 MES change requests after blueprint. As far as the vault shows, Hanssens did not move off MII, so it proves the engine and the CMES route, not the MII conversion. The scope, roadmap, problem and answer for the story still have to be written with Maxim.

## Facts worth reusing (from the source decks, not checked here)

- ITOT accelerators (slide 23): foundation across 7 plants takes 170 person-days without accelerators vs 15 with them. A new plant goes live in about 3 days instead of 2 months.
- CMES is scoped per engagement, with no fixed price (ITOT slide 31).
- Vision and document AI (DocAT) are not yet in the IP catalogue (ITOT slide 32).

## Open points

1. Is Assess run by the agentic workflow in the engine, or by consultants using the frameworks? *(my call: by the engine, as in the SAP Dev deck)*
2. Can Hanssens be named as a reference outside delaware? Check before the deck goes to a customer.
3. The sketch items above: the "10 → 50K" line, the first Basic box, and what the Foundation layer holds.
4. Confirm the MII end-of-maintenance date against SAP's current statement.
5. Is "Composable Framework" the final name?
6. What should the customer decide at the end of the deck (section 11)?
