---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR156
title: Link bizerba met oven indien nog een recept moet draaien
status: TBD
budget-days: 11
devops-features: []
created: 2026-12-04
---

# CR156 – Link Bizerba met oven (indien nog een recept/batch moet draaien)

**List:** TBD · not approved · 6 days func + 5 tech = 11 days · € 10.602 · **DevOps:** no feature yet
**Sources:** deck *CR_27_10_26_MES* (slide 10), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]

## Scope (option 1, discussed in May)
The operator at the oven must see the progress of the packaging-line orders (Bizerba progress) to decide whether another batch must run. Example: the oven makes waffles used in 2 packaging orders; at the oven they want to see where both packaging orders stand.

## Development types
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 | Yes | Orders at the oven are linked to orders on the packaging line from SAP | deck |
| DEV INT | Yes | The oven ↔ packaging order link travels in extension fields | deck |
| DEV MW | Yes (likely) | Store link, aggregate packaging progress per oven order | inferred |
| DEV FE | Yes | Progress bar at the oven showing the packaging-line orders | deck |
| Devices | Yes | Progress originates from Bizerba (see also CR124, CR160) | deck |
| Node-RED flows | Unknown | Not mentioned | – |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 9 MD · options: B: 9 (recommended) · decision: open · included in plan: no, priority 3. **Where the planning file and the CR list differ, the CR list is leading.**

**Aligned to the CR list** (11 days = 6 functional + 5 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | – | 2 | 2 |
| Functional: validation testing | – | 4 | 4 |
| DEV INT | – | 1.5 | 1.5 |
| DEV FE | – | 2 | 2 |
| DEV MW | – | 1.5 | 1.5 |
| **Total** | 0 | 11 | **11** |

No distribution in the planning file: derived with the rule DEV INT = 30% of the technical days within 1–3 days, the rest split evenly over DEV FE and DEV MW; functional split 33% specing / 67% validation testing (the planning file's generator setting).

## Open points
- Overlap with CR124 (Bizerba catchweight progress) and CR160 (giveaway visualisation): same Bizerba progress data, different screen/purpose.
- "TODO effort" in the deck: no estimate given yet.
