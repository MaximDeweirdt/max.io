---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR157
title: Fixed labels for pallet printing
status: Cancelled
budget-days: 12
devops-features: []
created: 2026-12-04
---

# CR157 – Fixed labels for pallet printing (CANCELLED)

**List:** Cancelled · 4 days func + 8 tech = 12 days · € 3.855 · comment: *solution design validated that this will be processed in WM* · **DevOps:** none
**Sources:** deck *CR_27_10_26_MES* (slides 13–14), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]. Kept for history of the design.

## Scope (as designed before cancellation)
- Operator scans a temporary label for the produced pallet; a new print screen triggers a print to the Codipack pallet printer.
- At pallet declaration an extra field where a code is scanned via USB scanner; the code tells the printing app which pallet to print.
- Separate printing app; the PRINT button's back-end is implemented in **Node-RED** (Alexander).
- Fetching all pallets for the app is a **new C# API**.
- Slide 13 asked whether this is a new CR or T&M (it was a new CR because a screen is needed for label printing based on a scan).

## Development types (as designed)
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 | No | – | – |
| DEV INT | Yes | Print trigger to Codipack pallet printer | deck |
| DEV MW | Yes | New C# API to list pallets | deck |
| DEV FE | Yes | Scan field at pallet declaration, new print screen | deck |
| Node-RED flows | Yes | Back-end of the PRINT button | deck |
| Devices | Yes | USB scanner, Codipack pallet printer | deck |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 14 MD · options: A: 14 (recommended) · decision: open · included in plan: no, priority 2. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: func / arch / integration specing | Ian | 0.5 | parked |
| Technical: build DEV FE / DEV MW | Jérôme | 1.5 | parked |
| Technical: build DEV FE / DEV MW | Kevin | 1 | parked |
| Technical: DEV INT | Anton | 1 | parked |
| Functional: validation testing | Alexander | 1 | parked |

**Aligned to the CR list** (12 days = 4 functional + 8 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 0.5 | – | 0.5 |
| Functional: validation testing | 1 | – | 1 |
| DEV INT | 1 | – | 1 |
| Build (DEV FE / DEV MW, split per person not in the file) | 2.5 | – | 2.5 |
| DEV FE (gap) | – | +3.5 | 3.5 |
| DEV MW (gap) | – | +3.5 | 3.5 |
| **Total** | 5 | +7 | **12** |

The gap is put on DEV FE and DEV MW (not on DEV INT, which stays at its planned 1 days): split evenly, rounded to half days
