---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR155
title: Wegen van Trotec
status: TBD
budget-days: 7
devops-features: []
created: 2026-12-04
---

# CR155 – Wegen van Trotec

**List:** TBD · not approved · 3 days func + 4 tech = 7 days · € 6.747 · **DevOps:** no feature yet
**Sources:** deck *CR_27_10_26_MES* (slides 15–16), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]

## Scope (option 1, discussed in May)
- At finish the operator goes to a central screen showing all lines; from there he opens the *register scrap* button.
- The shift indication is procedural: scrap is weighed at the end of the shift.
- A separate screen with a selection of work centers where Trotec can be registered (mockup linked in the deck).

## Development types
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 | No | Trotec is a by-product registration; existing flow | deck |
| DEV INT | No (reuse) | Existing by-product APIs in CMES can be reused | deck |
| DEV MW | No / minimal | Reuse of existing APIs | deck |
| DEV FE | Yes | New central screen + work center selection; "mainly UI effort" | deck |
| Node-RED flows | No | Not mentioned | – |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 8 MD · options: A: 8 (recommended) · decision: open · included in plan: no, priority 3. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: func / arch / integration specing | Andy | 0.5 | parked |
| Technical: build DEV FE / DEV MW | Jérôme | 1.5 | parked |
| Technical: build DEV FE / DEV MW | Kevin | 1 | parked |
| Technical: DEV INT | Anton | 1 | parked |
| Functional: validation testing | Ian | 1 | parked |

**Aligned to the CR list** (7 days = 3 functional + 4 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 0.5 | – | 0.5 |
| Functional: validation testing | 1 | – | 1 |
| DEV INT | 1 | – | 1 |
| Build (DEV FE / DEV MW, split per person not in the file) | 2.5 | – | 2.5 |
| DEV FE (gap) | – | +2 | 2 |
| DEV MW (gap) | – | +0 | 0 |
| **Total** | 5 | +2 | **7** |

The gap is put on DEV FE and DEV MW (not on DEV INT, which stays at its planned 1 days): DEV FE only (no DEV MW work in the design)
