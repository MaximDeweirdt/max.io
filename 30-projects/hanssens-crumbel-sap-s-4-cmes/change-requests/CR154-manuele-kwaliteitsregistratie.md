---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR154
title: Manuele kwaliteitsregistratie
status: TBD
budget-days: 51
devops-features: []
created: 2026-12-04
---

# CR154 – Manuele kwaliteitsregistratie (kwaliteitsregistraties in CMES)

**List:** TBD · not approved · 19 days func + 32 tech = 51 days · € 49.157 · **DevOps:** no feature yet
**Sources:** deck *CR154 Kwaliteitsregistraties in CMES* (15 slides, detailed design), deck *CR_27_10_26_MES* (slides 5–7, effort), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]

## Scope: four inspections
| | Gewicht en temperatuur | Filter reinigen | Metaaldetector |
|---|---|---|---|
| Type | A: order-bound | B: not order-bound | B: not order-bound |
| What | In-process inspection during production (inspection type 03), as characteristic in the routing operation | Ad hoc inspection at fixed times, independent of an order | Like filter cleaning, but during the packaging order |
| When | After order start; three times (x, y, z) | Fixed times | Periodic, plus extra check on restart after stoppage |
| Operator | Measure and enter result | Gets reminder, cleans | Performs check |
| Leading system | SAP (master data, checks) + MES (timings) | MES | MES |

In the May discussion the weight check was every 30 min and temperature every 3 h; filter and metal detection are equipment-bound at the start of the shift.

## Design (deck)
- **Order-bound (weight/temp):** standard S/4 creates inspection lot and first inspection point at order release. CMES starts a timer when the order starts and notifies the operator every x minutes; filling in a point creates the next one. A tab is added at operation level, based on the control key in the routing (QM-relevant or not), listing the inspection points.
- **Not order-bound (filter, metal detector):** triggered from CMES; CMES keeps in its database whether and when an inspection was done. A button on the relevant work centers (e.g. filter cleaning on oven work centers), independent of the production order.
- **Trigger definitions (QM trigger module in CMES):**

| ID | Inspection | Scope | Trigger event | Condition | Interval | QM object |
|---|---|---|---|---|---|---|
| T01 | Weight/temp (first point) | Order | MASTER_DATA_RECEIVED | Routing operation has the characteristic | none | QM_MAT1 |
| T02 | Weight/temp (recurring) | Order | ORDER_START | Routing operation has the characteristic | x min | QM_MAT1 |
| T03 | Weight (retest) | Order | RESULT_OUT_OF_TOLERANCE | Previous weight result rejected | y min | QM_MAT1 |
| T04 | Filter cleaning | Equipment | FIXED_TIMES | Materials that use filters | every x h | QM_EQUI1 |
| T05 | Filter cleaning | Equipment | FIXED_TIMES | Materials without filters | none | QM_EQUI2 |
| T06 | Metal detection (periodic) | Equipment | ORDER_RUNNING | Packaging order active (work center WCWO1) | 2 h (customer parameter) | QM_EQUI3 |
| T07 | Metal detection (restart) | Equipment | ORDER_RESTART | Last check older than 4 h (WCWO1) | > 4 h | QM_EQUI4 |

Note in the deck: for filter cleaning the interval only applies to orders that need a filter, so a separate trigger may be needed.

## Development types
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 (config, master data) | Yes | QM master data (inspection characteristics, control key, ad hoc inspection + inspection point setup); results visible in SAP for order tests | deck |
| DEV INT | Yes | Receive inspection points with master data; write results back to SAP; possible event on new inspection point (SAP `CE_MEASURINGPOINTEVENTS`) | deck |
| DEV MW | Yes | QM trigger module (timers, T01–T07), database of equipment inspections, push notifications | deck / inferred |
| DEV FE | Yes | Inspection tab per operation; buttons on work centers; operator notifications; result entry | deck |
| Authentication | Yes | Propagate authentication to S/4, link with SSO (phase 1 note) | deck |
| Node-RED flows | Unknown | Not mentioned | – |

## Effort (deck CR_27)
43 MD (extension of option 1: push messages to operator, only for operators registered on that line; no afterwards view in MES, reporting in SAP). List says 51 days.
Phase 1 (option 1): link through to the Quality module in another tab, no push messages, no link with order start; metal detection is an ad hoc action.

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 34 MD · options: B: 34 (recommended) · decision: open · included in plan: no, priority 2. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: func / arch / integration specing | Andy | 3.5 | parked |
| Technical: build DEV FE / DEV MW | Jérôme | 9 | parked |
| Technical: build DEV FE / DEV MW | Alexander | 1.5 | parked |
| Technical: build DEV FE / DEV MW | Kevin | 4 | parked |
| Technical: build DEV FE / DEV MW | Yann | 2.5 | parked |
| Technical: DEV INT | Louis | 5.5 | parked |
| Technical: DEV INT | Anton | 1.5 | parked |
| Functional: validation testing | Ian | 2.5 | parked |
| Functional: validation testing | Alexander | 4 | parked |

**Aligned to the CR list** (51 days = 19 functional + 32 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 3.5 | – | 3.5 |
| Functional: validation testing | 6.5 | – | 6.5 |
| DEV INT | 7 | – | 7 |
| Build (DEV FE / DEV MW, split per person not in the file) | 17 | – | 17 |
| DEV FE (gap) | – | +8.5 | 8.5 |
| DEV MW (gap) | – | +8.5 | 8.5 |
| **Total** | 34 | +17 | **51** |

The gap is put on DEV FE and DEV MW (not on DEV INT, which stays at its planned 7 days): split evenly, rounded to half days

## Open points
- Where are the results visualized? Order tests in SAP, but equipment tests: MES, reporting tool or SAP?
- Intervals x, y and the retest rule; metal-detector interval is a customer parameter (2 h) with restart threshold 4 h.
- Deck CR_27 (no afterwards view in MES) versus the CR154 deck (CMES keeps equipment inspection data in its database): clarify.
