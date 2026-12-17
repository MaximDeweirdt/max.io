---
date: 2026-12-10T09:30
type: workshop
calendar-subject: "Crumbel - weekly sync met core team"
calendar_match: true
organizer: "maxim.deweirdt"
location: "Microsoft Teams Meeting"
attendee-emails: [jeroen.bosman@delaware.pro, matthias.clarysse@delaware.pro, tom.vanderstichele@delaware.pro, kim.clement@delaware.pro, louis.delmote@delaware.pro]
attendees: [maxim-deweirdt, jeroen-bosman, matthias-clarysse, tom-vander-stichele, kim-clement, louis-delmote]
projects: [hanssens-crumbel-sap-s-4-cmes]
entities: [hanssens-crumbel]
review_status: needs-review
reviewed: false
archived: false
items-at-ingest: true
confidence: low
confidence-reasons: ["calendar-match-high", "content-keyword-match", "all-attendees-known"]
recording-duration: 161
source: teams
source-recording-id: m365:e7c7378ac26fa888
processed: true
---

# Crumbel - weekly sync met core team

## Key Takeaways
- Proposed new packaging structure: one oven order with one packaging order, but underneath three linked production orders (blank jars, labelled jars, finished product) that the operator sees as one order.
- Staging of blank and labelled jars is driven by planning; the shortfall between what is needed (e.g. 4000) and what is produced (e.g. 3200) must be visualised and an ad hoc warehouse task created to bring the difference from stock.
- Confirmation and back flushing across the three orders is sequential and complex: stock on the supply areas must be consumed first and only the difference produced, so goods receipts must be triggered backwards from finished product; the open question is whether standard SAP back flushing can be used or custom logic is needed.
- Options discussed to keep this manageable: manual entry by planners, a custom development (e.g. a job or app pulling stock before MRP), or accepting extra manual work for the 20 March go-live and splitting into multiple orders later; the impact on scope, budget and timeline needs to be discussed with the customer next week.
- Other design points: MES versus SAP back flush flag needs master data, batch tank/mixer chocolate flow needs error handling for return bookings, hoppers are still unclear, and fixed-quantity lines for filling pipes at start-up will be shown separately from variable lines.

## Debrief
### Packaging order structure
The old situation had one oven order with several packaging orders, with blank jars, labels, boxes and pallets all in the bill of materials. The new proposal keeps one oven order and one packaging order from the user's point of view, but creates three linked production orders underneath (blank jars, labelled jars, finished product). Bizerba, the operator screen and booking all benefit from this looking like a single order. There is no hard link between the orders yet, so a custom field is likely needed. Bizerba only needs to know how many labelled jars it must make. It was agreed that the visualisation can stay mostly unchanged; the real impact is behind the screen.

### Staging and stock
The difference between jars needed and jars produced (for example 4000 needed, 3200 produced, 800 from stock) must be visualised, and a warehouse task must be created and confirmed to bring the difference to the line. Planning should decide quantities, not the operator. Open questions: whether blank and labelled jars use separate supply areas (including A and B side of the machine), what happens with display boxes and customer-specific products, and the buffer lane flow, which was not yet discussed.

### Confirmation and back flushing
The core difficulty is that the operator confirms only once, at the end. Quantities must then be calculated backwards: consume what stood on the supply area first, produce only the difference on the earlier orders, and trigger goods receipts and back flushes in the right sequence. Bizerba counts were questioned as a basis for quantity confirmation because jars inserted from stock are not counted. Standard SAP back flushing may not work because the orders are not individually confirmed, so extra logic and testing is needed. A blueprint session was suggested.

### Options and timeline
Options listed: handle it manually (planners enter stock-based quantities), build a custom job or app that fills stock into planned orders before MRP (estimated at around ten days of work, but with the caveat that custom development should be avoided where standard works), or start with one order for the go-live around 20 March and convert to three orders later. The impact on work and budget has to be explained to the customer next week. Louis raised concern about avoiding heavy rework later.

### MES versus SAP back flush and master data
Three consumption modes were distinguished: SAP back flush, MES back flush and manual consumption. Operators for some components (sugar, flour, olive oil) take material from the lineside without scanning, so back flushing is the natural fit. A master data flag distinguishing MES back flush from SAP back flush is still missing and needs a custom field. Over- and under-consumption by the operator (lids, cream temperature) was discussed.

### Chocolate batch, tanks and mixer
A tank is connected to a mixer; all of its content is booked over to the mixer, and the remainder must be booked back when the tank is disconnected. Concerns: the system does not know the real quantity in the tank, proportional consumption across batches versus first-in-first-out, traceability if a batch is contaminated, thresholds, and error handling when more is booked back than is available. Integration specs and events were to be defined; the scan flow (mixer, then tank) was explained.

### Hoppers and fixed quantities
Hoppers filled by bag by operators are not yet clear and will be followed up by mail with the customer. For start-up of lines with pipes to fill, extra fixed quantities are added to the bill of materials; the agreement is to show fixed and variable lines separately so that operators see the number of recipes versus the extra fill quantity, while only the real number of recipes is confirmed to SAP. Ticket 33261 was referenced for the start-up with fixed quantity.

### Planning pressure
A customer contact is pressing on the 31 January delivery date and deadlines on tickets, which the team finds tight.

## To Do's
*Each line is a to do waiting in triage with this meeting: keep or dismiss it there.*
- Send the structured overview of consumption and back flush options by email to the team
- Discuss the three-linked-orders concept and its impact on scope, budget and timeline with the customer next week
- Follow up by email with the customer on how hoppers are used and which materials go in
- **Louis Delmote** — draft the ticket example for start-up of production lines with a fixed quantity
- Define master data / custom field for MES back flush versus SAP back flush
- Plan a short session next Tuesday to explain the staging flow to the colleague who missed the earlier session
