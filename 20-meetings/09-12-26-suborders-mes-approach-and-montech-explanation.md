---
date: 2026-12-09T11:00
type: meeting
calendar-subject: "Suborders MES aanpak + Montech uitleg"
calendar_match: true
attendees: [maxim-deweirdt, louis-delmote, alexander-ceule]
projects: []
review_status: needs-review
reviewed: false
archived: false
items-at-ingest: true
confidence: low
confidence-reasons: ["calendar-match-high", "no-project-match", "all-attendees-known"]
recording-duration: 38
source: teams
source-recording-id: m365:ce7f13d47b402b8a
processed: true
---

# Suborders MES aanpak + Montech uitleg

## Key Takeaways
- Walkthrough of the packing flow on the plant floor: jars come off the filling lines, go up a lift to a buffer and a packing area, are boxed, palletised, wrapped, weighed and labelled.
- Shopfloor cockpits and a middle layer are meant to keep lines running offline and to steer the packing lines, with event-driven messages between the MES layer and the packing automation.
- Pallets can be produced before they are linked to a customer order; the idea discussed is to split the planned quantity into separate sub-populations (suborders) that can later be assigned to customer orders.
- Open concern: when a customer order arrives after production has started (for example 4 pallets for one customer and 5 for another), already produced pallets must not be re-planned, and the packing information sent to the machines has to be corrected without changing operations already started.
- The transcript is of poor machine-transcription quality, so details are uncertain and should be checked against the recording.

## Debrief
### Context
A working session on the suborders approach in the MES and an explanation of the Montech packing lines. The transcript is heavily garbled (Dutch speech recognition), so this note only captures what is reasonably clear.

### Packing flow explained
Products come out of the filling lines, are lifted to a buffer, then packed into boxes and stacked on pallets according to a stacking pattern. Box types, pallet types (euro pallet, box pallet, and others), material numbers and stacking programs are passed to the packing machines. A finished pallet is wrapped, weighed and labelled; an inline printer labels it, and if something is wrong an operator can intervene with a button. A physical channel exists between the two areas, but it is not used for control.

### Buffers and request flow
Mixed production (for example natural and chocolate waffles) means raw material has to be requested from a buffer location rather than fed directly. A request flow lets the packer ask for stock from the buffer, handled through a microservice, with manual fallback when automation is not used on other lines.

### Suborders and customer assignment
Production orders are not always linked to a customer up front. The proposal is to split a packing order into suborders per pallet so customer orders can be attached later, with the last operation carrying the full detail. Changes in customer demand after the start (extra or fewer pallets per customer) must not force already produced pallets to be redone. Operations that start and stop automatically were also discussed, along with whether the packing order should be the main hook for all suborders.

### Changeovers
Switching customers is limited by cleaning and changeover time (about 10 to 15 minutes); the packing material and lot are generic across customers, so a change of customer does not always require a changeover.

### Open points
The exact integration with the S/4 side, how filtering and customer information are passed on, and the final handling of corrections after production starts were not settled in what could be understood.
