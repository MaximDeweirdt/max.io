---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR113
title: Operation text instructions (working instruction, Grijze bakken)
status: Done
budget-days: 4
devops-features: [200066]
created: 2026-12-04
---

# CR113 – Operation text instructions

**List:** Done · "Via working instruction: Naked product only staged from a receipt from the week before: Grijze bakken" · 1 func + 3 tech = 4 days · € 3.856 · list DevOps ID `3-3039` (CALM-style ticket)
**DevOps:** feature 200066 *Operation tekst instructions* (Completed, sprint 9, v0.5, Maxim Deweirdt)
**Sources:** deck *CR_27_10_26_MES* (slides 8–9, listed there as "CR4: Werkfiche met instructies"), DevOps child items, [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]

## Scope
Visualising and maintaining full work instructions in MES would take a high effort and heavily affect the timeline, so the approach is **operator instructions sent from SAP** (operation text), shown in MES. Option 1, discussed in May.

## Development types
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 | Yes | Instruction text maintained in SAP on the operation | deck |
| DEV INT | Yes | DevOps task *build integration* (Cedric Schepens) | DevOps |
| DEV MW | Yes | PBI *dev MW* (Yann Provoost) and *technical design* (Jérôme Coudron) | DevOps |
| DEV FE | Yes | PBI *dev FE* and *build/configure frontend* (Jérôme Coudron) | DevOps |
| Node-RED flows | Not mentioned | – | – |
| Testing | Yes | Validation testing (Louis Delmote); functional spec (Anton Coppens) | DevOps |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 4 MD · options: A: 4; B: ~0 (recommended); C: 0 · decision: A · included in plan: yes, priority 2. **Where the planning file and the CR list differ, the CR list is leading.**

CR list: 4 days (1 func + 3 tech). Done: no distribution over the team in the planning file and none added.

## Open points
- The Excel title ("Naked product only staged from a receipt from the week before: Grijze bakken") does not obviously match the DevOps feature and deck topic (operation text instructions). The CR list says the solution is **via working instruction**, which is probably the link: confirm the mapping.
- CR163 will reuse this mechanism ("equals operator instructions").
