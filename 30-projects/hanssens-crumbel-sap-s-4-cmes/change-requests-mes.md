---
type: note
project: hanssens-crumbel-sap-s-4-cmes
source: "[[70-resources/hanssens-crumbel/hanssens-crumbel-change-request-list-after-blueprint-v2.xlsm]]"
created: 2026-12-04
---

# Hanssens Crumbel – MES change requests

CRs of the **MES workstream** (Workstream = `MES`, plus CR126 `Warehousing/MES`), taken from the *Change Log* sheet of the original list: [[70-resources/hanssens-crumbel/hanssens-crumbel-change-request-list-after-blueprint-v2.xlsm|Change request list after blueprint V2]]. Snapshot of 4 December 2026; the spreadsheet remains the master. Amounts are the source's estimates.

**21 CRs** · 93 days functional + 150 tech = **243 days** · € 226.481 (cancelled ones count 0 or their stated amount, see table)
Status: TBD 10, Done 3, Cancelled 2, Blocked 2, Ongoing 1, Ready for validation 1, To be estimated 1, In progress 25% 1

| CR | DevOps ID | Date | Title | Status | Needed for Montech | Expected ready | Type | Approved | Days func | Days tech | Days total | Amount | Comments |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| CR113 | 3-3039 | 2026-08-10 | Via working instruction: Naked product only staged from a receipt  from the week before: Grijze bakken | Done | No | 2026-09-25 | Integration | YesSeptember | 1 | 3 | 4 | € 3.856 |  |
| CR119 |  | 2026-08-20 | Suborders delta calc customers to support JIT changes on customers | Done | Yes | 2026-09-18 | Integration | YesSeptember | 6 | 11 | 17 | € 16.382 |  |
| CR120 |  | 2026-08-20 | Chocolade bottemer option 1 - Full scope | Ongoing | No | 2026-10-23 | Integration | YesSeptember | 14 | 9 | 23 | € 22.164 |  |
| CR121 |  | 2026-08-20 | (title missing in source – shows “23”) | Cancelled |  |  | Integration | No |  |  |  |  |  |
| CR122 |  | 2026-08-20 | MES driven scanning with intelligent remaining calculations + with stock synchronization to the line | Blocked | No | 2026-11-13 | Integration | YesSeptember | 14 | 32 | 46 | € 44.327 |  |
| CR123 |  | 2026-08-20 | Fixed HU scan for dough and chocolate preparation - UI | Blocked | No | 2026-11-13 | Integration | YesSeptember | 1 | 2 | 3 | € 2.891 |  |
| CR124 |  | 2026-08-20 | Bizerba actual progress catchweight visualisatie | Ready for validation |  |  | Integration | No | 3 | 10 | 13 | € 12.527 |  |
| CR125 |  | 2026-08-21 | Pallet sequences to Lidl | Done | Yes | 2026-09-18 | Integration | YesSeptember | 1 | 2 | 3 | € 2.891 |  |
| CR126 |  | 2026-08-21 | Stock controle in Magazijn op basis van HU: Scanner MES | To be estimated |  |  | Development | No |  |  |  |  |  |
| CR128 |  | 2026-08-24 | Staging trigger from MES (overview components, Qty choice with proposal, task generation) | In progress 25% | No | 2026-11-06 | Integration | YesSeptember | 4 | 4 | 8 | € 7.709 |  |
| CR153 |  | 2026-10-30 | Manuele registratie operator | TBD |  |  | Development | No | 5 | 13 | 18 | € 17.350 |  |
| CR154 |  | 2026-10-30 | Manuele kwaliteits registratie | TBD |  |  | Development | No | 19 | 32 | 51 | € 49.157 |  |
| CR155 |  | 2026-10-30 | Wegen van Trotec | TBD |  |  | Development | No | 3 | 4 | 7 | € 6.747 |  |
| CR156 |  | 2026-10-30 | Link bizerba met oven indien nog een recept moet draaien | TBD |  |  | Development | No | 6 | 5 | 11 | € 10.602 |  |
| CR157 |  | 2026-10-30 | Fixed labels for pallet printing | Cancelled |  |  | Development | No | 4 | 8 | 12 | € 3.855 | Solution design validated that this will  be processed in WM |
| CR158 |  | 2026-10-30 | On order start check if old stock is not still on the line (reverse staging) | TBD |  |  | Development | No | 3 | 4 | 7 | € 6.747 |  |
| CR159 |  | 2026-10-30 | Auto increase quantity Bizerba in case of Bufferstock to enable full pallet | TBD |  |  | Development | No | 4 | 4 | 8 | € 7.711 |  |
| CR160 |  | 2026-10-30 | Giveaway visualisation | TBD |  |  | Development | No | 2 | 3 | 5 | € 4.819 |  |
| CR161 |  | 2026-10-30 | Weeg installatie | TBD |  |  | Development | No |  |  |  |  |  |
| CR162 |  | 2026-10-30 | Visualisatie van een foto per grondstof aan de lijn | TBD |  |  | Development | No | 3 | 4 | 7 | € 6.747 |  |
| CR163 |  | 2026-10-30 | instructies van de planner visualiseren: order op tijd stoppen of op hoeveelheid? | TBD |  |  | Development | No |  |  |  |  |  |

> [!note] Data gaps in the source
> - Most CRs have no DevOps ID (the column is empty from CR119 on): relevant for the DevOps mapping to-do.
> - CR121 has a number (23) where the title should be.
> - CR153–CR163 (30/10/2026) are all `TBD`, not yet approved; CR161 and CR163 have no estimate.
