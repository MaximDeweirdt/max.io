---
date: 2026-12-09T11:00
type: workshop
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
- The packaging line flow was walked through end to end: pots from the packers go via lifts and buffers to boxing, then a Spider robot palletises boxes, followed by wrapping, weighing, labelling and dispatch.
- Pallet and box information (box type, stacking pattern, pallet type, material numbers) is sent per packaging order to the line, and an event-driven pallet-complete message triggers both the booking and the print/label step.
- Because pallets are not yet linked to customers when production starts, the idea is to split the packaging order into per-pallet suborders in the MES and attach customer orders to them later.
- Open design question: how to handle changes after production has started (for example two pallets already produced when a customer order arrives for four), without redoing finished pallets.
- Production is mixed between natural and chocolate waffles, so the buffer stock and its request flow have to supply the packers and bakers, with MES-side stock checks before ordering.

## Debrief
### Line and material flow
The packaging area was explained on the floor plan: lines 1 and 2 and line 3 feed pots into boxes, each lift has an A and B side, and the same order can run on two pots with different contents (600 ml and 900 ml). Pots go up the lift, past a buffer, and either to the packers or to the buffer spider. A physical channel exists between the two systems, but it is not used for control. Mixed production (natural versus chocolate waffles) means the buffer location needs stock requests that are handled through a microservice.

### Information sent to the line
Per packaging order the line receives box-level information: box types, material numbers (needed because pot colour and sides differ), stacking patterns and pallet type (euro pallet, box pallet or blue pallet), plus packaging material. A pallet is built at the spider, buffered, put on a conveyor, wrapped, weighed and labelled. Just before the label an inline printer step triggers an event-driven message: the pallet is registered, and a print order and booking are sent. If the pallet is not labelled or something is wrong, the operator can intervene with a button and a manual flow.

### Changeover and genericity
Changing customer is not an issue as long as the pot and box content stays the same; only a change of lot, packaging or material forces a run-out of the line (about 10 to 15 minutes). Customer-specific stacking patterns, pallet types, label counts and heights can be configured per customer. The packaging order is the large umbrella over all suborders.

### Suborders approach in MES
The packaging order is split into pallet-level suborders, so that production can start before customer orders are known: the first pallets are produced generically, and the remaining ones are later linked to customers. The challenge is late changes: if planning asks for four pallets after two are already made, those finished pallets must not be re-organised, and the correction should be a delta calculation on the remaining operation. Start and stop of the operations are automatic, quantity confirmation comes from the line, and a change to an already started operation must not be allowed. The assembly part can be split in more detail than the packaging part, which only needs a single big operation.

### Open points
The group discussed whether customer information is available in S/4 at that moment and how stock is requested from the buffer when stock runs low (two to three hours of delay versus continuous production). The transcript quality is poor, so several details above are uncertain, and the owner should verify them before relying on them. The recording ends mid-discussion.
