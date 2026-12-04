---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR158
title: Reverse staging
status: TBD
budget-days: 7
devops-features: []
created: 2026-12-04
---

# CR158 – Reverse staging

**List:** TBD · not approved · 3 days func + 4 tech = 7 days · € 6.747 · **DevOps:** no feature yet
**Sources:** deck *CR_27_10_26_MES* (slides 19–20), mail 26/10/2026 (slide 18, content not extracted), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]

## Scope
1. **Send stock back:** the operator can trigger, on a BOM component, to send stock back to the warehouse. No cancel flow in CMES once clicked. The raw material is removed from the work center once the "vlinder" picks it away.
2. **Block order start:** on order start, block if stock is still on the line that does not belong to this order.

## Development types
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 | Yes (likely) | Event to SAP to take stock away from the line, similar to *request stock* | deck |
| DEV INT | Yes | New event, same pattern as the request-stock flow | deck |
| DEV MW | Possible | Event handling for the new flow | inferred |
| DEV FE | Yes | New "send back stock" button; start button greyed out while "show inventory not on this BOM" still returns stock (should be empty at order start) | deck |
| Node-RED flows | Unknown | Not mentioned | – |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 17 MD · options: A: 17 (recommended) · decision: open · included in plan: no, priority 3. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: func / arch / integration specing | Andy | 0.5 | parked |
| Technical: build DEV FE / DEV MW | Jérôme | 1.5 | parked |
| Technical: build DEV FE / DEV MW | Kevin | 1 | parked |
| Technical: DEV INT | Louis | 1 | parked |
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

## Open points
- "TODO effort": no estimate in the deck yet.
- Related slide 29 of the deck: *WM confirm request stock completed* (no content).
