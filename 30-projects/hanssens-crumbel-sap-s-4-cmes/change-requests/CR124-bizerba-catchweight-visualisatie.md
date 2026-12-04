---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR124
title: Bizerba actual progress catchweight visualisatie
status: Ready for validation
budget-days: 13
devops-features: [200055]
created: 2026-12-04
---

# CR124 – Bizerba actual progress catchweight visualisatie

**List:** Ready for validation · not approved · 3 func + 10 tech = 13 days · € 12.527
**DevOps:** 200055 *Bizerba actual progress catchweight visualisatie* (On hold, backlog, v0.6, Maxim Deweirdt)
**Sources:** [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]], DevOps. No deck slide under this number; slide 23 of *CR_27_10_26_MES* (CR160) describes the same topic.

## Development types (inferred from CR160 deck slide and the title)
| Area | Needed? | Detail | Source |
|---|---|---|---|
| DEV INT | Yes | Catchweight progress comes from the Bizerba | deck (CR160) |
| DEV MW | Likely | Receive/aggregate Bizerba progress | inferred |
| DEV FE | Yes | Visualisation of actual progress | title |
| SAP S4 | No / unknown | – | – |
| Node-RED flows | Unknown | – | – |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 13 MD · options: A: 13 MD; B*: 0 MD (recommended) · decision: B* · included in plan: no, priority 4. **Where the planning file and the CR list differ, the CR list is leading.**

**Aligned to the CR list** (13 days = 3 functional + 10 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | – | 1 | 1 |
| Functional: validation testing | – | 2 | 2 |
| DEV INT | – | 3 | 3 |
| DEV FE | – | 3.5 | 3.5 |
| DEV MW | – | 3.5 | 3.5 |
| **Total** | 0 | 13 | **13** |

No distribution in the planning file: derived with the rule DEV INT = 30% of the technical days within 1–3 days, the rest split evenly over DEV FE and DEV MW; functional split 33% specing / 67% validation testing (the planning file's generator setting).

## Open points
- **Overlap with [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/CR160-giveaway-visualisation|CR160]]** (and CR156, which also shows Bizerba progress): decide whether they are one piece of work.
- Status drift: *Ready for validation* in the list, *On hold* in DevOps.
