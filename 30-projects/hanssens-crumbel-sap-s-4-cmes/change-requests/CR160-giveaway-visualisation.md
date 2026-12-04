---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR160
title: Giveaway visualisation
status: TBD
budget-days: 5
devops-features: []
created: 2026-12-04
---

# CR160 – Giveaway visualisation

**List:** TBD · not approved · 2 days func + 3 tech = 5 days · € 4.819 · **DevOps:** no feature yet
**Sources:** deck *CR_27_10_26_MES* (slide 23), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]

## Scope
Show the operator, per running production order, the actual catchweight progress. The catchweight comes from the Bizerba.
**TODO:** Alexander to estimate.

## Development types
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 | No | – | – |
| DEV INT | Yes | Catchweight from Bizerba into CMES | deck |
| DEV MW | Possible | Store/aggregate catchweight per order | inferred |
| DEV FE | Yes | Per running order, show catchweight progress | deck |
| Node-RED flows | Unknown | Not mentioned | – |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 5 MD · options: A: 5 (recommended) · decision: open · included in plan: no, priority 3. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: func / arch / integration specing | Andy | 0.5 | parked |
| Technical: build DEV FE / DEV MW | Kevin | 1.5 | parked |
| Technical: DEV INT | Louis | 0.5 | parked |
| Functional: validation testing | Ian | 0.5 | parked |

**Aligned to the CR list** (5 days = 2 functional + 3 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 0.5 | – | 0.5 |
| Functional: validation testing | 0.5 | – | 0.5 |
| DEV INT | 0.5 | – | 0.5 |
| Build (DEV FE / DEV MW, split per person not in the file) | 1.5 | – | 1.5 |
| DEV FE (gap) | – | +1 | 1 |
| DEV MW (gap) | – | +1 | 1 |
| **Total** | 3 | +2 | **5** |

The gap is put on DEV FE and DEV MW (not on DEV INT, which stays at its planned 0.5 days): split evenly, rounded to half days

## Open points
- **Likely overlap with [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/CR124-bizerba-catchweight-visualisatie|CR124]]** (Bizerba actual progress catchweight visualisatie, Ready for validation / On hold). Check whether CR160 is a duplicate or an extension.
