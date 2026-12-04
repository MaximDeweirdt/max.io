---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR159
title: Auto increase quantity Bizerba (bufferstock, full pallet)
status: TBD
budget-days: 8
devops-features: []
created: 2026-12-04
---

# CR159 – Auto increase quantity Bizerba in case of bufferstock to enable full pallet

**List:** TBD · not approved · 4 days func + 4 tech = 8 days · € 7.711 · **DevOps:** no feature yet
**Sources:** deck *CR_27_10_26_MES* (slides 21–22), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]

## Scope
- In SAP, maintain the buffer-spider packing details.
- Based on *cases per pallet* in the SAP pack spec, determine the number of cases to update in Bizerba.

**Open question:** Montech shows when stock goes to the buffer spider. Is a button needed for the operator to confirm that everything goes to buffer stock?
**TODO:** Alexander to estimate.

## Development types
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 (master data) | Yes | Buffer-spider packing details, pack spec (cases per pallet) | deck |
| DEV INT | Yes | Pack spec data to MES | inferred |
| DEV MW | Yes (likely) | Calculate cases to add | inferred |
| Devices | Yes | Update Bizerba order quantity | deck |
| DEV FE | Possible | Only if the operator confirmation button is wanted | deck (open question) |
| Node-RED flows | Unknown | Bizerba link technology not stated | – |

## Related
Separate, **cancelled** topic: *increase quantity button for Bizerba* (operator raises planned quantity by 1, e.g. on metal detection): implemented in Bizerba itself.

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 5 MD · options: A: 5 (recommended) · decision: open · included in plan: no, priority 3. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: func / arch / integration specing | Andy | 0.5 | parked |
| Technical: build DEV FE / DEV MW | Jérôme | 1.5 | parked |
| Technical: build DEV FE / DEV MW | Kevin | 1 | parked |
| Technical: DEV INT | Anton | 1 | parked |
| Functional: validation testing | Alexander | 1 | parked |

**Aligned to the CR list** (8 days = 4 functional + 4 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 0.5 | – | 0.5 |
| Functional: validation testing | 1 | – | 1 |
| DEV INT | 1 | – | 1 |
| Build (DEV FE / DEV MW, split per person not in the file) | 2.5 | – | 2.5 |
| DEV FE (gap) | – | +1.5 | 1.5 |
| DEV MW (gap) | – | +1.5 | 1.5 |
| **Total** | 5 | +3 | **8** |

The gap is put on DEV FE and DEV MW (not on DEV INT, which stays at its planned 1 days): split evenly, rounded to half days
