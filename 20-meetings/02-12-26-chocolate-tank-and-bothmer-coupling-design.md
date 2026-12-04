---
date: 2026-12-02T14:30
type: workshop
calendar-subject: choco bottemer
calendar_match: true
attendees:
  - maxim-deweirdt
  - yann-provoost
  - alexander-ceule
projects:
  - hanssens-crumbel-sap-s-4-cmes
entities:
  - hanssens-crumbel
review_status: confirmed
reviewed: true
archived: false
items-at-ingest: true
confidence: high
confidence-reasons:
  - calendar-match-high
  - content-keyword-match
  - all-attendees-known
recording-duration: 52
source: teams
source-recording-id: m365:a12f555ba2532930
processed: true
confirmed-at: 2026-12-03T14:52
---

# choco bottemer

## Key Takeaways
- The chocolate line works with movable tanks coupled to a bothmer (mixing vessel); the tank is kept at about a third to a quarter full so the next batch melts faster and batches blend into A, B, C, D fractions.
- SAP does not need to know the batch contents; when a tap is made it determines which batch to consume, and the chocolate tap is only triggered once chocolate is in the pump.
- The Hanssens app lists storage zones and storage units for the chocolate material; selecting a bothmer and a tank links them to the operation/order and fills their storage unit IDs, via an extension on the table.
- Coupling and uncoupling are modelled as separate flows (tank coupled, tank uncoupled, bothmer coupled, bothmer uncoupled, move content back to tank, move to another production line), meaning roughly six events towards the S/4 connector and CPI.
- Open design points: send one combined event versus individual events per coupling, whether the tank fill level threshold (1/3, 1/4, 1/5) should be configurable, and how to handle edge cases such as a broken tank.

## Debrief
### Context
Working session on how chocolate tanks and bothmers are coupled on the production line and how that should be reflected in SAP and the Hanssens app. The recording is auto-transcribed Dutch and heavily garbled, so details below are the best-effort reading and some specifics are uncertain.

### Physical process
Tanks are mobile and are coupled to a bothmer, which receives chocolate pumped from the tank. A tank is swapped when it is about a third or a quarter full, because melting new chocolate into a vessel that still holds chocolate is much easier than starting from scratch. A good operator leaves a quarter or a third in the tank, a poor one empties it. Batches blend into each other (A, B, C, D) so a residual fraction always remains.

### SAP and master data
The chocolate has a fixed material number. SAP does not need to know what is in the tanks and bothmers; when the tap is made, SAP determines which batch to consume. The storage zones and storage units for the bothmers and tanks come from master data, and the list shown in the app is built from the storage zones of the relevant units. Backflush (MS back flush) was discussed as a future option once storage units are linked to inventory-operation material.

### App behaviour and events
Selecting a bothmer and a tank in the app links them to the operation and order and fills in the storage unit IDs; a table extension adds the unique bothmer and tank columns. Six events were identified: tank coupled, tank uncoupled, bothmer coupled, bothmer uncoupled, plus move content back to tank and move to another production line. There was a debate on sending one event when both are selected versus separate events, with the argument for separate events being flexibility; the connector listens to the events and checks both fields on handling. Coupling is one transaction that does a last check and updates the tank storage unit.

### Open points
- Should the fill-level threshold (1/3, 1/4, 1/5) be configurable by the operator or in settings.
- Edge case of a broken tank that must be uncoupled while still holding content.
- Whether the list of selectable bothmers should only show those already started and active, possibly solving the work centre search.
- Whether list changes (a few times per year) should be done through app settings and redeploys or a configuration table.
- Operations with partial buckets (for example 80 l or 10 l) and their individual scan events.
