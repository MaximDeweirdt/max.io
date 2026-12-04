---
type: note
project: hanssens-crumbel-sap-s-4-cmes
created: 2026-12-04
---

# Hanssens Crumbel – MES change requests: one note per CR

Overview of [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|the CR table]]; each CR below has its own note with scope, development types and open points. Sources: CR list (Excel), DevOps (4 Dec 2026), decks *CR_27_10_26_MES* and *CR154 Kwaliteitsregistraties in CMES*.

Development type legend: **SAP S4** = S/4 config, master data, custom fields · **DEV INT** = integration SAP ↔ CMES (ZAPI, events, CPI) · **DEV MW** = MW team / CMES backend · **DEV FE** = CMES front-end, incl. new tools/apps · **Node-RED** = Node-RED flow · **Devices** = device or external system (Bizerba, Codipack, scanner). `Y` stated in a source, `y` inferred, `–` none, `?` unknown.

| CR | Topic | Status | DevOps | SAP S4 | DEV INT | DEV MW | DEV FE | Node-RED | Devices | Basis |
|---|---|---|---|---|---|---|---|---|---|---|
| [[CR113-operation-text-instructions\|CR113]] | Operation text instructions | Done | 200066 | Y | Y | Y | Y | ? | – | deck + DevOps |
| [[CR119-suborders-delta-calc-jit\|CR119]] | Suborders delta calc (JIT) | Done | 200847, 198461 | y | y | y | ? | ? | – | DevOps titles |
| [[CR120-choco-bottomer\|CR120]] | Choco bottomer | Ongoing | 199841 | y | Y | y | Y | ? | – | deck |
| [[CR122-mes-driven-scanning\|CR122]] | MES driven scanning + stock sync | Blocked | 5 features | y | y | y | y | ? | – | DevOps titles |
| [[CR123-fixed-hu-scan\|CR123]] | Fixed HU scan | Blocked | 200917, 207591 | y | ? | y | Y | ? | – | DevOps titles |
| [[CR124-bizerba-catchweight-visualisatie\|CR124]] | Bizerba catchweight progress | Ready for validation | 200055 | – | Y | y | y | ? | Y | deck (CR160) |
| [[CR125-pallet-sequences-lidl\|CR125]] | Pallet sequences to Lidl | Done | 200953 | ? | ? | ? | ? | ? | ? | none |
| [[CR128-staging-trigger-from-mes\|CR128]] | Staging trigger from MES | In progress 25% | 201125 | y | y | y | y | ? | – | DevOps titles |
| [[CR153-manuele-registratie-operator\|CR153]] | Operator registration | TBD | none | – | – | y | Y | ? | y | deck |
| [[CR154-manuele-kwaliteitsregistratie\|CR154]] | Quality registrations | TBD | none | Y | Y | Y | Y | ? | – | deck (detailed) |
| [[CR155-wegen-van-trotec\|CR155]] | Weighing Trotec | TBD | none | – | – | – | Y | – | – | deck |
| [[CR156-link-bizerba-met-oven\|CR156]] | Link Bizerba with oven | TBD | none | Y | Y | y | Y | ? | Y | deck |
| [[CR157-fixed-labels-pallet-printing\|CR157]] | Fixed pallet labels | Cancelled | none | – | Y | Y | Y | Y | Y | deck |
| [[CR158-reverse-staging\|CR158]] | Reverse staging | TBD | none | Y | Y | y | Y | ? | – | deck |
| [[CR159-auto-increase-quantity-bizerba\|CR159]] | Auto increase qty Bizerba | TBD | none | Y | y | y | ? | ? | Y | deck |
| [[CR160-giveaway-visualisation\|CR160]] | Giveaway visualisation | TBD | none | – | Y | y | Y | ? | Y | deck |
| [[CR161-weeg-installatie\|CR161]] | Weeg installatie | TBD | 215218 | ? | ? | ? | ? | ? | ? | none |
| [[CR162-foto-per-grondstof\|CR162]] | Photo per raw material | TBD | none | Y | Y | Y | Y | – | – | deck |
| [[CR163-instructies-planner-visualiseren\|CR163]] | Planner instructions | TBD | none | Y | Y | y | Y | – | – | mail + deck |

CR121 (title missing, cancelled) and CR126 (cancelled) have no content in the sources and no note.

## Topics in the decks without a CR number in the list
- **"CR7" recipe mapping for the BOM** (deck slide 12): per component show quantity per recipe instead of total planned consumption (ovens are planned in recipes; e.g. 500 kg flour for 5 recipes = 100 kg per recipe). Pure UI, only if the order has REC as base UoM; separate API call or one integrated custom API. Not in the CR list: needs a number.
- **"CR6" raw material temperature** (slide 11): expected temperature from SAP shown on the MES screen. **Cancelled.**
- **Increase-quantity button for Bizerba** (slide 22): **cancelled**, implemented in Bizerba itself.
- **Production date / production lot** (slides 27–28): labeling to Codipack plus a GR API addition; SAP can hold only one production date (the day of initial start); an empty lot must default to today (important for Bizerba). **Blocked on CALM ticket 3-3048.** No CR number.
- **WM confirm request stock completed** (slide 29): title only.

## Gaps
- No deck content for CR119, 122, 123, 124, 125, 128: their development types are inferred from DevOps titles or unknown.
- Deck effort versus list: CR153 14 MD vs 18 days, CR154 43 MD vs 51 days.
