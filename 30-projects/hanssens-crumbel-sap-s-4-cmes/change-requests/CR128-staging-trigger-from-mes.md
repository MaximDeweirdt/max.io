---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR128
title: Staging trigger from MES
status: In progress 25%
budget-days: 8
devops-features: [201125]
created: 2026-12-04
---

# CR128 – Staging trigger from MES

**List:** In progress 25% · needed for Montech: no · expected ready 2026-11-06 · 4 func + 4 tech = 8 days · € 7.709
**Scope (list title):** overview components, quantity choice with proposal, task generation
**DevOps:** 201125 *On-demand line staging triggered from MES (not a background job)* (In Progress, sprint 11, v0.5, Maxim Deweirdt)
**Sources:** [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]], DevOps. **Neither deck describes this CR.**

## Development types (inferred from the title and DevOps title only)
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 / DEV INT | Likely | Task generation for staging | list title |
| DEV MW | Likely | On-demand staging instead of a background job; quantity proposal | DevOps title |
| DEV FE | Yes | Component overview, quantity choice with proposal | list title |
| Node-RED flows | Unknown | – | – |

## Related
CR158 (reverse staging) follows the same *request stock* event flow.

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 8 MD · options: A: TBD; B: 0 · decision: open · included in plan: yes, priority 2. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Technical: build DEV FE / DEV MW | Yann | 4.5 | scheduled |
| Technical: DEV INT | Louis | 2.5 | scheduled |
| Functional: validation testing | Alexander | 1 | scheduled |

**Aligned to the CR list** (8 days = 4 functional + 4 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 0 | – | 0 |
| Functional: validation testing | 1 | – | 1 |
| DEV INT | 2.5 | – | 2.5 |
| Build (DEV FE / DEV MW, split per person not in the file) | 4.5 | – | 4.5 |
| **Total** | 8 | 0 | **8** |
