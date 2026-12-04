---
type: note
project: hanssens-crumbel-sap-s-4-cmes
cr: CR120
title: Chocolade bottemer option 1 - Full scope
status: Ongoing
budget-days: 23
devops-features: [199841]
created: 2026-12-04
---

# CR120 – Chocolade bottemer (choco bottomer), option 1 full scope

**List:** Ongoing · needed for Montech: no · expected ready 2026-10-23 · 14 func + 9 tech = 23 days · € 22.164
**DevOps:** 199841 *Choco bottomer: selectie bottomer + overboeken tank naar bottomer* (New, sprint 13, v0.5, Maxim Deweirdt)
**Sources:** deck *CR_27_10_26_MES* (slide 17), [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|CR list]]; design workshop of 2 Dec: see [[30-projects/hanssens-crumbel-sap-s-4-cmes/index|project page]]

## Scope (deck)
- **Select:** the operator selects the bottomer and the tank into the line.
- **Decouple:** the operator can decouple tank and bottomer; on decoupling a tank, he selects its remaining quantity.
- **Bottomer decoupling, 3 ways:** empty the bottomer into the tank; empty it into buckets; move the bottomer to another location.

## Development types
| Area | Needed? | Detail | Source |
|---|---|---|---|
| SAP S4 | Likely | Transfer postings tank → bottomer ("overboeken"); six coupling events identified in the 2 Dec workshop | DevOps title / project page |
| DEV INT | Yes (likely) | Events towards the S/4 connector and CPI; open decision: one combined event or separate events per coupling | project page |
| DEV MW | Likely | Coupling state of tanks/bottomers, remaining quantities | inferred |
| DEV FE | Yes | Select bottomer + tank, decouple flows, remaining quantity entry | deck |
| Node-RED flows | Unknown | Not mentioned | – |

## Effort distribution (CR planning 2026-12-04, aligned to the CR list)
Source: `CR-planning 2026-12-04.json` · planning effort 23 MD · options: none · decision: open · included in plan: yes, priority 1. **Where the planning file and the CR list differ, the CR list is leading.**

**Per person (planning file)**

| Phase | Person | Days | Plan state |
|---|---|---|---|
| Functional: func / arch / integration specing | Ian | 1.5 | scheduled |
| Technical: build DEV FE / DEV MW | Alexander | 2.5 | scheduled |
| Technical: build DEV FE / DEV MW | Jérôme | 6.5 | scheduled |
| Technical: build DEV FE / DEV MW | Kevin | 3.5 | scheduled |
| Technical: DEV INT | Louis | 2 | scheduled |
| Technical: DEV INT | Anton | 1 | scheduled |
| Functional: validation testing | Ian | 2.5 | scheduled |
| Functional: validation testing | Alexander | 3.5 | scheduled |

**Aligned to the CR list** (23 days = 14 functional + 9 technical)

| Area | Planning file | Added from CR list | Final |
|---|---|---|---|
| Functional: func / arch / integration specing | 1.5 | – | 1.5 |
| Functional: validation testing | 6 | – | 6 |
| DEV INT | 3 | – | 3 |
| Build (DEV FE / DEV MW, split per person not in the file) | 12.5 | – | 12.5 |
| **Total** | 23 | 0 | **23** |

## Open points (from the project page)
- Tank fill-level threshold (1/3, 1/4, 1/5): configurable?
- How to uncouple a broken tank that still holds content?
- Bothmer list: only started, active ones?
- Selectable lists: app settings and redeploy, or a configuration table?
- Partial buckets (e.g. 80 l, 10 l) and their scan events.
- Status drift: *Ongoing* in the list, feature still *New* in DevOps.
