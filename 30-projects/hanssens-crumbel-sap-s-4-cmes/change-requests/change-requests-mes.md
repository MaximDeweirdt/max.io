---
type: note
project: hanssens-crumbel-sap-s-4-cmes
source: "[[70-resources/hanssens-crumbel/hanssens-crumbel-change-request-list-after-blueprint-v2.xlsm]]"
created: 2026-12-04
---

# Hanssens Crumbel – MES change requests

CRs of the **MES workstream** (Workstream = `MES`, plus CR126 `Warehousing/MES`), taken from the *Change Log* sheet of the original list: [[70-resources/hanssens-crumbel/hanssens-crumbel-change-request-list-after-blueprint-v2.xlsm|Change request list after blueprint V2]]. Snapshot of 4 December 2026; the spreadsheet remains the master. Amounts are the source's estimates. The **DevOps features** column comes from a DevOps query of 4 December 2026 (Features tagged `CR` in project *DLWR.Factory of the Future*, matched on the `CRxxx` tag).

**21 CRs** · 93 days functional + 150 tech = **243 days** · € 226.481 (cancelled ones count 0 or their stated amount, see table)
Status: TBD 10, Done 3, Cancelled 3, Blocked 2, Ongoing 1, Ready for validation 1, In progress 25% 1

**DevOps mapping:** 9 of 21 CRs have a feature (CR113, 119, 120, 122, 123, 124, 125, 128, 161). The 3 cancelled CRs (121, 126, 157) need none; the other 9 unmapped ones (CR153–156, 158–160, 162, 163) are all `TBD`.

| CR | DevOps ID (list) | Date | Title (Excel list) | Status (list) | DevOps features (ID · name · state) | Needed for Montech | Expected ready | Type | Approved | Days func | Days tech | Days total | Amount | Comments |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| CR113 | 3-3039 | 2026-08-10 | Via working instruction: Naked product only staged from a receipt  from the week before: Grijze bakken | Done | 200066 · Operation tekst instructions · Completed | No | 2026-09-25 | Integration | YesSeptember | 1 | 3 | 4 | € 3.856 | DevOps name does not clearly match the Excel title: check the mapping |
| CR119 |  | 2026-08-20 | Suborders delta calc customers to support JIT changes on customers | Done | 200847 · Montech - Suborders delta calc customers to support JIT changes on customers · Ready for validation<br>198461 · Extend a running order's routing as demand becomes known · In Progress | Yes | 2026-09-18 | Integration | YesSeptember | 6 | 11 | 17 | € 16.382 | Done in list, still open in DevOps |
| CR120 |  | 2026-08-20 | Chocolade bottemer option 1 - Full scope | Ongoing | 199841 · Choco bottomer: selectie bottomer + overboeken tank naar bottomer · New (sprint 13) | No | 2026-10-23 | Integration | YesSeptember | 14 | 9 | 23 | € 22.164 | DevOps feature is narrower than "Full scope" |
| CR121 |  | 2026-08-20 | (title missing in source – shows “23”) | Cancelled | none |  |  | Integration | No |  |  |  |  |  |
| CR122 |  | 2026-08-20 | MES driven scanning with intelligent remaining calculations + with stock synchronization to the line | Blocked | 193217 · consumption declarations on the shopfloor for non-backflush components. · Ready for validation<br>201032 · maintain 'floor stock' from ERP/WMS for shopfloor-relevant storage zones · Completed<br>201095 · 'next recipe' button: propose consumption (MES-driven backflush) and start next resource run · In Progress<br>201230 · add support for consumption declarations on the shopfloor for non-backflush components (goods issue) · Completed<br>201234 · add support to maintain wip stock of raw materials at the line · In Progress | No | 2026-11-13 | Integration | YesSeptember | 14 | 32 | 46 | € 44.327 | Blocked in list, but work in progress in DevOps |
| CR123 |  | 2026-08-20 | Fixed HU scan for dough and chocolate preparation - UI | Blocked | 200917 · Fixed HU scan for dough and chocolate preparation for "produced" · New<br>207591 · maintain wiptype on production materials · New | No | 2026-11-13 | Integration | YesSeptember | 1 | 2 | 3 | € 2.891 |  |
| CR124 |  | 2026-08-20 | Bizerba actual progress catchweight visualisatie | Ready for validation | 200055 · Bizerba actual progress catchweight visualisatie · On hold (backlog, v0.6) |  |  | Integration | No | 3 | 10 | 13 | € 12.527 | Ready for validation in list, On hold in DevOps |
| CR125 |  | 2026-08-21 | Pallet sequences to Lidl | Done | 200953 · Pallet sequences to Lidl · Completed | Yes | 2026-09-18 | Integration | YesSeptember | 1 | 2 | 3 | € 2.891 |  |
| CR126 |  | 2026-08-21 | Stock controle in Magazijn op basis van HU: Scanner MES | Cancelled | none |  |  | Development | No |  |  |  |  | Workstream Warehousing/MES |
| CR128 |  | 2026-08-24 | Staging trigger from MES (overview components, Qty choice with proposal, task generation) | In progress 25% | 201125 · On-demand line staging triggered from MES (not a background job) · In Progress | No | 2026-11-06 | Integration | YesSeptember | 4 | 4 | 8 | € 7.709 |  |
| CR153 |  | 2026-10-30 | Manuele registratie operator | TBD | none |  |  | Development | No | 5 | 13 | 18 | € 17.350 |  |
| CR154 |  | 2026-10-30 | Manuele kwaliteits registratie | TBD | none |  |  | Development | No | 19 | 32 | 51 | € 49.157 |  |
| CR155 |  | 2026-10-30 | Wegen van Trotec | TBD | none |  |  | Development | No | 3 | 4 | 7 | € 6.747 |  |
| CR156 |  | 2026-10-30 | Link bizerba met oven indien nog een recept moet draaien | TBD | none |  |  | Development | No | 6 | 5 | 11 | € 10.602 |  |
| CR157 |  | 2026-10-30 | Fixed labels for pallet printing | Cancelled | none |  |  | Development | No | 4 | 8 | 12 | € 3.855 | Solution design validated that this will  be processed in WM |
| CR158 |  | 2026-10-30 | On order start check if old stock is not still on the line (reverse staging) | TBD | none |  |  | Development | No | 3 | 4 | 7 | € 6.747 |  |
| CR159 |  | 2026-10-30 | Auto increase quantity Bizerba in case of Bufferstock to enable full pallet | TBD | none |  |  | Development | No | 4 | 4 | 8 | € 7.711 |  |
| CR160 |  | 2026-10-30 | Giveaway visualisation | TBD | none |  |  | Development | No | 2 | 3 | 5 | € 4.819 |  |
| CR161 |  | 2026-10-30 | Weeg installatie | TBD | 215218 · Weeg installatie · New (sprint 13, v0.6) |  |  | Development | No |  |  |  |  | Planned in sprint 13 although TBD, not approved, no estimate |
| CR162 |  | 2026-10-30 | Visualisatie van een foto per grondstof aan de lijn | TBD | none |  |  | Development | No | 3 | 4 | 7 | € 6.747 |  |
| CR163 |  | 2026-10-30 | instructies van de planner visualiseren: order op tijd stoppen of op hoeveelheid? | TBD | none |  |  | Development | No |  |  |  |  |  |

> [!note] Data gaps in the source
> - Most CRs have no DevOps ID (the column is empty from CR119 on); CR113's `3-3039` matches no DevOps feature found. The `CRxxx` tag on the DevOps feature is the only link.
> - CR121 has a number (23) where the title should be.
> - CR153–CR163 (30/10/2026) are all `TBD`, not yet approved; CR161 and CR163 have no estimate.
> - The DevOps query covered Features/Epics only; Product Backlog Items or Tasks with a CR tag but no parent feature were not checked.
