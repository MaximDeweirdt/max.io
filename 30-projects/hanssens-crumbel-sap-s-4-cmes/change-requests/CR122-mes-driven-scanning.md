---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR122
title: MES driven scanning with intelligent remaining calculations + stock synchronization
status: Blocked
budget-days: 46
devops-features: [193217, 201032, 201095, 201230, 201234]
created: 2026-12-04
---

# CR122 – MES driven scanning with intelligent remaining calculations + stock sync to the line

**List:** Blocked · needed for Montech: no · expected ready 2026-11-13 · 14 func + 32 tech = 46 days · € 44.327
**Sources:** [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]], DevOps. **Neither deck describes this CR.**

## DevOps features
| ID | Name | State | Sprint | Assignee |
|---|---|---|---|---|
| 193217 | consumption declarations on the shopfloor for non-backflush components. | Ready for validation | 10 | Andy Lievens |
| 201032 | maintain 'floor stock' from ERP/WMS for shopfloor-relevant storage zones | Completed | 10 | Andy Lievens |
| 201095 | 'next recipe' button: propose consumption (MES-driven backflush) and start next resource run | In Progress | 13 | Maxim Deweirdt |
| 201230 | add support for consumption declarations on the shopfloor for non-backflush components (goods issue) | Completed | 9 | Maxim Deweirdt |
| 201234 | add support to maintain wip stock of raw materials at the line | In Progress | 9 | Maxim Deweirdt |

## Development types (inferred from the DevOps feature titles only)
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 / DEV INT | Yes | Floor stock from ERP/WMS; goods issue for non-backflush components | DevOps titles |
| DEV MW | Yes | WIP stock at the line, consumption proposal (MES-driven backflush), remaining calculations | DevOps titles |
| DEV FE | Yes | "Next recipe" button, scan-driven consumption | DevOps titles |
| Node-RED flows | Unknown | – | – |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 37 MD · options: A: 37 MD (recommended); B: ~8 MD (WM config); C: 0 · decision: open · included in plan: yes, priority 1. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Technical: build DEV FE / DEV MW | Jérôme | 16.5 | scheduled |
| Technical: DEV INT | Anton | 8 | scheduled |
| Functional: validation testing | Ian | 8 | scheduled |
| Functional: validation testing | Alexander | 9.5 | scheduled |

**Aligned to the CR list** (46 days = 14 functional + 32 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 0 | – | 0 |
| Functional: validation testing | 17.5 | – | 17.5 |
| DEV INT | 8 | – | 8 |
| Build (DEV FE / DEV MW, split per person not in the file) | 16.5 | – | 16.5 |
| DEV FE (gap) | – | +2 | 2 |
| DEV MW (gap) | – | +2 | 2 |
| **Total** | 42 | +4 | **46** |

The gap is put on DEV FE and DEV MW (not on DEV INT, which stays at its planned 8 days): split evenly, rounded to half days

## Open points
- Status drift: *Blocked* in the list, while DevOps shows two features completed, two in progress and one ready for validation. Clarify what is blocked.
