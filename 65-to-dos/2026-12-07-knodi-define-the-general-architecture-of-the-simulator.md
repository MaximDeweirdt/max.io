---
type: to-do
to-do: "Knodi: define the general architecture of the simulator / digital-twin platform (MQTT broker + UNS topics, rules engine, scenario/action graph, 3D planner link), aligned with Edge Technology best practices from the solutions wiki"
project: vlaio-knodi
due: 2026-12-07
assignee: maxim-deweirdt
status: todo
done: false
created: 2026-12-07
x-branch: todo/2026-12-07-knodi-architecture
---

## Context

Part of the Knodi simulator effort. Sibling to-do: [[2026-12-07-knodi-scope-a-basic-sensor-simulator-mqtt-based-event-driven]] (basic simulator by 31 Dec). Draft starting point, to be iterated; nothing here is decided yet.

Target vision: a basic MQTT-based, event-driven sensor simulator that grows into (1) richer, linked simulation of a plant, (2) replayable scenarios, (3) the start of a digital twin. Starting point is the Hanssens 3D planner artifact. A graph of all actions that happened is needed so a simulation can be iterated and replayed.

## Edge Technology best practices to follow

Source: [[arch_uns-naming-convention]], [[arch_nodered-best-practices]], [[arch_timescaledb-historian]] and [[arch_composable-mes-architectural-principles]] in `dlwr-fotf-solutions-wiki`.

**Broker and topics (UNS)**
- Single broker-based data layer; producers publish once, consumers subscribe independently. MonsterMQ is the broker named in the wiki for FOTF engagements (Litmus as alternative).
- Topic: `<env>/<plant>/<area>/<line>/<equipment>/<namespace>/<sensor>`, with `DEV` as env for the simulator so it can never be mistaken for `PRD`.
- Simulated tags go to `.../raw/<sensor>` with the full payload (`timestamp`, `value`, `datatype`, `status`, `metadata`); optional `raw/simplified/<sensor>` for dashboards.
- Occurrences such as a downtime trigger are events: `.../raw/event/<type>`, not telemetry.
- Derived values (e.g. correlated line speed, rule outputs) belong in the informative namespace: `v1/<plant>/<area>/<line>/<equipment>/calc/<name>`.
- `_`-prefixed segments are action topics: `_historian` for storage, `_cmd` for commands (e.g. a scenario trigger).
- Wildcards only in subscribe topics, never in publish topics.

**Rules / logic layer (Node-RED)**
- Native nodes first, no `functionExternalModules` for I/O; function nodes synchronous only; all I/O on the wire (`mqtt-in`/`mqtt-out`).
- Every function node has the 5-line doc header (Purpose / Inputs / State / Outputs / Errors).
- `mqtt-in` QoS 1, 150 ms settling delay after subscribe, `mqtt-out` fed by an upstream `change` node; credentials via `${ENV_VAR}`, never in flow JSON.
- Tab per responsibility; groups CONFIG / SUBSCRIBE / PROCESS / PUBLISH / STATE / ERROR; populated `info` fields; at least one `catch` per tab; no silent catch.
- Simple threshold rules (temp > 200 -> downtime event -> line speed down) fit this model: subscribe to `raw/`, evaluate in PROCESS, publish event and `calc/` values.

**History / replay**
- TimescaleDB historian pattern: producers write flat rows to an `_`-prefixed ingest table (via `_historian` topic), read only through views. This gives a time-ordered record of every simulated value and event, which is the natural base for scenario replay.

**Platform principles (Composable MES)**
- Loose coupling through asynchronous messaging; everything in containers; API-first with schema-governed interfaces; structured logging and health monitoring.

## Open points (my inferences, not from the wiki)

- The wiki covers broker, topics, flow authoring and historian; it says nothing on simulation, scenario replay or a graph of actions. That part is new design.
- Action graph: unclear whether this is a modelled graph (nodes = actions/state changes, edges = causal links) stored next to the historian, or derived from the event stream. To decide.
- Replay: replaying historian data onto a `DEV` namespace vs. re-running rules with a seeded random source; the second allows "what if" scenarios.
- Whether the simulator is a Node-RED flow (fits Edge practice) or a separate service, and how the Hanssens 3D planner artifact consumes the topics. I have not yet looked at the artifact itself.
- Where Knodi's own requirements differ from standard FOTF practice (to check with the Materialize sync on Tue 8 Dec).
