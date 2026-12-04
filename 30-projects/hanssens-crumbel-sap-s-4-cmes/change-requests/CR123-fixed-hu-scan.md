---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR123
title: Fixed HU scan for dough and chocolate preparation - UI
status: Blocked
budget-days: 3
devops-features: [200917, 207591]
created: 2026-12-04
---

# CR123 – Fixed HU scan for dough and chocolate preparation (UI)

**List:** Blocked · needed for Montech: no · expected ready 2026-11-13 · 1 func + 2 tech = 3 days · € 2.891
**DevOps:** 200917 *Fixed HU scan for dough and chocolate preparation for "produced"* (New, sprint 12, v0.5, Maxim Deweirdt); 207591 *maintain wiptype on production materials* (New, sprint 11, v0.5, Maxim Deweirdt)
**Sources:** [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]], DevOps. **Neither deck describes this CR.**

## Development types (inferred from the CR title and DevOps titles only)
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 (master data) | Likely | WIP type on production materials | DevOps title |
| DEV MW | Likely | Maintaining wiptype on materials | inferred |
| DEV FE | Yes | Fixed HU scan for "produced" (list title says UI) | list / DevOps |
| DEV INT | Unknown | – | – |
| Node-RED flows | Unknown | – | – |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 3 MD · options: A: 3 MD (recommended); B: 0 · decision: A · included in plan: yes, priority 4. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Technical: build DEV FE / DEV MW | Alexander | 2 | scheduled |
| Technical: DEV INT | Louis | 0.5 | scheduled |
| Functional: validation testing | Ian | 0.5 | scheduled |

**Aligned to the CR list** (3 days = 1 functional + 2 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 0 | – | 0 |
| Functional: validation testing | 0.5 | – | 0.5 |
| DEV INT | 0.5 | – | 0.5 |
| Build (DEV FE / DEV MW, split per person not in the file) | 2 | – | 2 |
| **Total** | 3 | 0 | **3** |

## Open points
- Status drift: *Blocked* in the list, both features still *New* in DevOps; related fixed-HU/label topic was designed under CR157 (cancelled).
