---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR163
title: Instructies van de planner visualiseren
status: TBD
budget-days: 
devops-features: []
created: 2026-12-04
---

# CR163 – Instructies van de planner visualiseren (order op tijd stoppen of op hoeveelheid?)

**List:** TBD · not approved · no estimate · **DevOps:** no feature yet
**Sources:** deck *CR_27_10_26_MES* (slide 26, incl. mail chain 3 Nov 2026), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]

## Business need (customer, 3 Nov)
Two planning modes: **X recipes** (produce what was ordered plus a fixed extra stock; operators run x recipes and no more; need to flag that an order must be finished, or may be finished next week) and **until Y hours** (e.g. speculoos, sablé: operators must have work until Y).

## Direction (delaware, mail chain)
- Prefer **visualisation** over blocking: blocking can harm the shop floor.
- Planner sets an indicator on the order header, which travels to MES; not a work instruction in MES. Extra **custom fields on the order header**, sent via the **ZAPI**; purely informational (they do not steer SAP).
- Impact on the MES UI (show it); whether anything must be enforced is open.
- Staging: more or less staging than planned should be OK for the planned feature (checked with Alexander).
- Hide the many planning/pegging custom fields in the SAP GUI front-end.
- Deck: the outcome "will equal operator instructions" (same mechanism as CR113); SAP PP is still looking at where this lands.

## Development types
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 | Yes | Custom fields on order header (planner indicator); possibly default values and consistency checks | mail |
| DEV INT | Yes | Fields carried through the ZAPI | mail |
| DEV MW | Possible | Pass-through of new fields | inferred |
| DEV FE | Yes | Visualise the indicator on the order | mail |
| Node-RED flows | No | Not mentioned | – |

## Scoping questions (open)
- Only oven orders or always? Default values? Extra consistency checks on production orders?
- "Until Y hours": does it mean a start time A? Can Y change while the order is running?
- Who plans it: the SAP planner (Elien) or the head of production at the line?

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort TBD MD · options: none · decision: open · included in plan: no, priority 4. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: func / arch / integration specing | Ian | 0.5 | parked |
| Technical: build DEV FE / DEV MW | Jérôme | 1.5 | parked |
| Technical: build DEV FE / DEV MW | Kevin | 1 | parked |
| Technical: DEV INT | Louis | 1 | parked |
| Functional: validation testing | Alexander | 1 | parked |

No estimate in the CR list: the planning file figures stand (placeholder).
