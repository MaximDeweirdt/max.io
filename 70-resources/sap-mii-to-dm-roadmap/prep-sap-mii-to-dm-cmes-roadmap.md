---
type: resource
title: Prep - SAP MII to SAP DM/CMES roadmap (meeting Thursday 2026-12-10)
created: 2026-12-07
status: draft
to-do: "[[2026-12-07-prep-sap-mii-to-sap-dm-cmes-roadmap-for-the-meeting-on]]"
sources:
  - "[[nexuscompose-itot-architecture]]"
---

# Prep: SAP MII to SAP DM / CMES roadmap

For the meeting on Thursday 2026-12-10. Task: [[2026-12-07-prep-sap-mii-to-sap-dm-cmes-roadmap-for-the-meeting-on]].

Status: **draft storyline**. Source 1 is in. Source 2 (SAP Dev AI cycle) is still to come: the owner will share the download in chat. Statements below marked *(inference)* are my reading, not taken from a source.

## Source material (stored in this vault)

| # | Source | Storyline summary | Used for |
|---|---|---|---|
| 1 | NexusCompose ITOT Architecture (55 slides) | [[nexuscompose-itot-architecture]] | Factory of the Future storyline: does MII only cover MES, or more domains? |
| 2 | SAP Development AI Lifecycle (34 slides) | [[sap-dev-ai-lifecycle]] | The AI-assisted assess-and-deliver angle of the migration |

## The question source 1 lets us ask

The Factory of the Future (FotF) deck builds the IT/OT architecture step by step on one picture: devices and PLC/SCADA, then OT data gateway, Unified Namespace (UNS), historian, real-time dashboarding and alerting, DataOps, edge analytics, apps on the edge (MES functions), then ERP, analytics, data lake and AI/ML in the cloud. See slides 3 to 13 in [[nexuscompose-itot-architecture]].

Idea for the roadmap: place **today's SAP MII usage on that picture** and see how many layers it really covers. MES (the "apps on the edge" block: production execution, WIP, downtime and OEE, labour, traceability, work instructions) is only one block. *(inference)* In many plants MII also acts as integration layer, as historian/data-collection front end, and as dashboard and alert tool. If so, the replacement is not "MII to DM" but "MII to several target blocks", and DM/CMES only answers one of them.

## Draft storyline

1. **Why now**: the starting point and driver (MII end of life, to be confirmed against SAP's maintenance statement before Thursday).
2. **Where we are**: current MII footprint mapped on the FotF layers (slides 3 to 13 show the build-up we can reuse).
3. **The broader landscape**: the IT/OT reference architecture and its principles: openness (ISA-95, MESA-11), composable, security by design, scalable, report by exception, hybrid and edge-driven (slide 34).
4. **Target per block**: what lands in SAP DM, what lands in CMES (composable MES on the edge, slide 31), what lands in the UNS/historian/alerting/analytics blocks.
5. **Roadmap**: phased, aligned with the 4-step FotF journey (slide 2: strategy, IT/OT architecture, implementation, organisation and governance).
6. **AI-assisted delivery**: use the SAP Dev AI lifecycle as the delivery engine of the roadmap (see the section below): wren to assess the MII custom code, the Machine to build the DM/CMES side.
7. **Decisions and next steps for Thursday.**

## Mapping table to complete

| FotF block (slides 14 to 22) | Today in MII? | Target | Notes |
|---|---|---|---|
| OT data gateway | to check | to decide | |
| DataOps / UNS naming (ISA-95 hierarchy) | to check | to decide | Tag Configurator accelerator, slide 30 |
| Unified Namespace | to check | to decide | |
| Historian | to check | to decide | |
| Edge analytics (OEE, stream calculations) | to check | to decide | |
| Alerting | to check | to decide | |
| Apps on the edge (production execution, WIP, downtime and OEE, labour, traceability, work instructions) | to check | SAP DM and/or CMES | slide 20 and 31 |
| Computer vision / AI models | to check | to decide | slide 21 |
| Operations (rollout, monitoring, governance) | to check | to decide | slide 22 |

## Facts worth reusing from source 1

- Accelerator catalogue (slide 23): 170 person-days without accelerators vs 15 with them for the foundation across 7 plants; a new plant live in about 3 days instead of 2 months; full suite EUR 28,000 one-off plus 7 MD implementation. These are the deck's own figures, not validated here.
- CMES is **scoped per engagement**, no fixed price (slide 31).
- DocAT (vision and document AI) is **not yet part of the IP catalogue** (slide 32).

## How the SAP Dev AI lifecycle fits (source 2)

Source 2 describes an AI platform on SAP BTP (with Joule) embedded in six delivery phases: Assess, Design, Build, Validate, Deploy, Evolve (slides 2, 4, 22). It has two parts that matter here.

**1. wren: custom code assessment, the Assess phase** (slides 5 to 13)
- Inventories and clusters custom objects, scores them red/amber/green for quality, adds usage data and simplification flags (slides 5, 6).
- Ends in a renovation plan with six decisions per object: remove, fit-to-standard, renew, rebuild, keep/migrate, exempt (slide 7). Three stages: AI-driven inventory, business-led scoping with functional streamleads, tech-lead decision (slide 9).
- **Slide 11 lists "MII to DM" explicitly as a migration path wren is applied to**, next to EWM to S/4HANA and APO to PPDS or IBP. So the MII to DM/CMES roadmap can start with a wren assessment of the MII transactions and queries. I have not checked how far wren is proven on MII specifically; the slide only lists it as an application. To confirm with the deck owners.

**2. The Machine: build and validate** (slides 14 to 30)
- Forward-deployed engineer (FDE) merges architect, developer and QA into one technical profile; functional consultants stay as they are (slide 23).
- Three components: delaware knowledge packages (brains), agentic workflow (engine), MCP connectors to S/4HANA, Fiori and Azure DevOps (tools) (slides 24 to 28). No MCP for SAP DM/MII is shown; *(inference)* that would be a gap to raise.
- Spec-driven delivery: one signed requirements document (functional, non-functional, acceptance criteria) that the build is gated against (slide 30).
- Reference: Colruyt Fine Food (FFOX), claimed 80% faster development, 10 man-days becoming 2 (slide 20). The deck's own figure, not validated here, and it concerns ABAP/S/4 development, not MII.

**How it joins the Factory of the Future story**
- FotF answers *what the target landscape looks like* (blocks from the ITOT architecture); the AI lifecycle answers *how the migration gets assessed and built* (assess with wren, build with FDE and the Machine).
- Proposed roadmap shape *(inference)*: phase 0 wren assessment of the MII estate and mapping to FotF blocks; phase 1 foundations (UNS, historian, alerting) with the accelerators; phase 2 MES functions on DM/CMES per plant, built spec-driven; phase 3 template and scale, then continuous code health in Evolve.
- Slides 31 to 34 hold the customer reference logos (no text extracted); slide notes list candidates and say to check with District09 before naming them.

## Open points

- Confirm wren is applicable to MII estates, and whether any MCP/knowledge package exists for DM/CMES.
- Fill the mapping table with the real MII footprint of the audience. Which customer or internal audience is the Thursday meeting for? Not stated in the task.
- Confirm MII maintenance timeline and the DM/CMES positioning with the current internal material.
