---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR119
title: Suborders delta calc customers to support JIT changes
status: Done
budget-days: 17
devops-features: [200847, 198461]
created: 2026-12-04
---

# CR119 – Suborders delta calc (JIT changes on customers)

**List:** Done · needed for Montech: yes · expected ready 2026-09-18 · 6 func + 11 tech = 17 days · € 16.382
**DevOps:** 200847 *Montech – Suborders delta calc customers to support JIT changes on customers* (Ready for validation, sprint 8, v0.4, Maxim Deweirdt); 198461 *Extend a running order's routing as demand becomes known* (In Progress, sprint 8, v0.4, Andy Lievens)
**Sources:** [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]], DevOps. **Neither deck describes this CR.**

## Development types (inferred from the DevOps feature titles only)
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 / DEV INT | Likely | Suborder changes coming from customer JIT changes; routing extension | inferred |
| DEV MW | Likely | Delta calculation, extending a running order's routing | inferred |
| DEV FE | Unknown | – | – |
| Node-RED flows | Unknown | – | – |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 15 MD · options: A: 15 MD (one-off) (recommended); B: 0 (in SOW); C: 0 (in SOW) · decision: A · included in plan: yes, priority 2. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: validation testing | Alexander | 15 | scheduled |

**Aligned to the CR list** (17 days = 6 functional + 11 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 0 | – | 0 |
| Functional: validation testing | 15 | – | 15 |
| DEV INT | 0 | – | 0 |
| Build (DEV FE / DEV MW, split per person not in the file) | 0 | – | 0 |
| DEV FE (gap) | – | +0 | 0 |
| DEV MW (gap) | – | +2 | 2 |
| **Total** | 15 | +2 | **17** |

The gap is put on DEV FE and DEV MW (not on DEV INT, which stays at its planned 0 days): DEV MW only (no DEV FE in the design)

## Open points
- Status drift: *Done* in the CR list, but both features are still open in DevOps.
- Needed for Montech.
