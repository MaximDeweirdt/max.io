---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR162
title: Visualisatie van een foto per grondstof aan de lijn
status: TBD
budget-days: 7
devops-features: []
created: 2026-12-04
---

# CR162 – Foto per grondstof aan de lijn

**List:** TBD · not approved · 3 days func + 4 tech = 7 days · € 6.747 · **DevOps:** no feature yet
**Sources:** deck *CR_27_10_26_MES* (slide 25), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]

## Scope
- Show one picture per raw material (as in the UI mockups).
- Pictures are maintained on the materials in SAP; the picture link is transferred to MES.
- The link is stored in CMES in a **material extension field**.

## Development types
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 (master data) | Yes | Maintain picture link on the material | deck |
| DEV INT | Yes | Transfer picture link to MES | deck |
| DEV MW | Yes | Material extension field for the link | deck |
| DEV FE | Yes | Show picture per raw material | deck |
| Node-RED flows | No | Not mentioned | – |

**Estimate:** open ("Estimates?" in the deck).

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 9 MD · options: A: 9 (recommended) · decision: open · included in plan: no, priority 4. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: func / arch / integration specing | Andy | 0.5 | parked |
| Technical: build DEV FE / DEV MW | Jérôme | 2.5 | parked |
| Technical: DEV INT | Anton | 1 | parked |
| Functional: validation testing | Alexander | 1 | parked |

**Aligned to the CR list** (7 days = 3 functional + 4 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 0.5 | – | 0.5 |
| Functional: validation testing | 1 | – | 1 |
| DEV INT | 1 | – | 1 |
| Build (DEV FE / DEV MW, split per person not in the file) | 2.5 | – | 2.5 |
| DEV FE (gap) | – | +1 | 1 |
| DEV MW (gap) | – | +1 | 1 |
| **Total** | 5 | +2 | **7** |

The gap is put on DEV FE and DEV MW (not on DEV INT, which stays at its planned 1 days): split evenly, rounded to half days
