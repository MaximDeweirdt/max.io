---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR153
title: Manuele registratie operator
status: TBD
budget-days: 18
devops-features: []
created: 2026-12-04
---

# CR153 – Manuele registratie operator

**List:** TBD · not approved · 5 days func + 13 tech = 18 days · € 17.350 · **DevOps:** no feature yet
**Sources:** deck *CR_27_10_26_MES* (slides 1–4), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]

## Scope (extension of option 1, discussed in May)
- Head operator logs in/out and performs actions on the screen; every operator action is logged (who did what).
- Upload tool to upload the list of all operators with their personnel number.
- Badge in/out as operator on the work center.
- See in MES who is working at the line.
- App to see who has worked on which order operation run.

**Limitations:** no SAP integration for now; multiple operators in a confirmation not possible; operator time not yet in time registrations (later phase, multiplier for now).

## Development types
| Area     | Needed?      | Detail                                                                   | Source   |
| -------- | ------------ | ------------------------------------------------------------------------ | -------- |
| SAP S4   | No           | Explicitly no integration to SAP                                         | deck     |
| DEV INT  | No           | –                                                                        | deck     |
| DEV MW   | Yes (likely) | Operator master data, badge in/out, action log storage                   | inferred |
| DEV FE   | Yes          | Badge in/out on work center, "who is working at the line" view           | deck     |
| DEV FE   | Yes          | Upload tool for personnel numbers; tracing app (who worked on which run) | deck     |
| Node-RED | Unknown      | Not mentioned                                                            | –        |
| Devices  | No           | Badge reader at work center (hardware not specified)                     | inferred |

## Effort (deck)
Upload tool 6 MD · MES badge in/out 5 MD · tracing app 3 MD → **14 MD** (list says 18 days).

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 13 MD · options: B: 13 (recommended) · decision: open · included in plan: no, priority 2. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: func / arch / integration specing | Andy | 1.5 | parked |
| Technical: build DEV FE / DEV MW | Jérôme | 3 | parked |
| Technical: build DEV FE / DEV MW | Kevin | 2 | parked |
| Technical: build DEV FE / DEV MW | Yann | 1.5 | parked |
| Technical: DEV INT | Louis | 1 | parked |
| Technical: DEV INT | Anton | 1.5 | parked |
| Functional: validation testing | Alexander | 2.5 | parked |

**Aligned to the CR list** (18 days = 5 functional + 13 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 1.5 | – | 1.5 |
| Functional: validation testing | 2.5 | – | 2.5 |
| DEV INT | 2.5 | – | 2.5 |
| Build (DEV FE / DEV MW, split per person not in the file) | 6.5 | – | 6.5 |
| DEV FE (gap) | – | +2.5 | 2.5 |
| DEV MW (gap) | – | +2.5 | 2.5 |
| **Total** | 13 | +5 | **18** |

The gap is put on DEV FE and DEV MW (not on DEV INT, which stays at its planned 2.5 days): split evenly, rounded to half days

## Open points
- Hardware for badging not specified.
- 14 MD in the deck vs 18 days in the CR list: reconcile.
