# KNODI simulator: architecture (draft)

Draft for the Materialise sync on 8 Dec 2026. Synthetic data only. Tags, rules and values are assumptions to validate with a process expert.

Related: [[materialise-sls-uns-draft.json]] (the UNS model this architecture runs on), project `vlaio-knodi`.

## Goal

A basic, event-driven sensor simulator on an MQTT broker. It publishes random-but-plausible values per tag, reacts to tags with simple rules (for example temperature above 200 triggers a downtime and the line speed drops), and links tags through simple correlations (temperature up, line speed follows). It is the first step towards a richer plant simulation and possibly a digital twin.

## Overview

```
 config                 engine (Node-RED)            broker              consumers
 ------                 -----------------            ------              ---------
 UNS model (JSON) --->  rules + correlations  <--->  MonsterMQ   --->    Hanssens 3D planner artifact
                        tag generators        --->   (env DEV)   --->    TimescaleDB historian
                                                                  - - >  AI assistant (later)
```

| Block | What it does |
|---|---|
| UNS model (JSON) | Single source of truth: ISA-95 tree, tags (type, UCUM unit, qualifier, simulation profile), rules, correlations, recipes. Loaded at start. |
| Tag generators | One generator per tag, driven by its simulation profile, with seeded noise so runs are reproducible. Publish raw values. |
| Rules and correlations | Subscribe to tag values, evaluate event-based expressions, publish events and calculated values back to the broker. |
| MonsterMQ broker | The one hub. Everything goes through it; no direct links between blocks. |
| Hanssens 3D planner artifact | Live plant view, to be extended for KNODI. Not yet inspected. |
| TimescaleDB historian | Stores every value as flat rows; reads go through views. |
| AI assistant | Later. Reasons over history. |

## Topic convention

Follows the Edge Technology UNS convention from the solutions wiki:

```
<env>/<plant>/<area>/<line>/<equipment>/<namespace>/<sensor>
```

| Purpose | Pattern |
|---|---|
| Raw value | `DEV/.../raw/<sensor>` |
| Event | `DEV/.../raw/event/<type>` |
| Calculated value | `v1/.../calc/<name>` |
| Command | `.../_cmd/<operation>` |
| Historian feed | `.../_historian/<sensor>` |

Mapping from the ISA-95 tree in the JSON (to confirm): plant = site, area = area, line = work center, equipment = work unit, sensor = tag. Payloads are JSON.

## Engine: Node-RED best practices

From the Edge Technology guidance:

- Native Node-RED nodes first; function nodes only where needed.
- Function nodes are synchronous; all I/O happens on the wire (MQTT, DB nodes), never inside a function.
- MQTT in/out with QoS 1 and a 150 ms settle delay.
- Every function node starts with a 5-line doc header.
- Credentials via `${ENV_VAR}`, never in flows.
- One tab per concern, groups inside tabs, a catch node per tab.

## Rules and correlations (from the JSON)

| Id | Rule | Effect |
|---|---|---|
| R1 | `sindoh-01/heaters/top-heater-temp > 200` | downtime event, run-state false, scan and recoater speed ramp to 0 |
| R2 | humidity > 60 or oxygen > 5 | environment out of spec, recoat risk up |
| R3 | recoat fault | layer time x 1.4 |
| R4 | laser-health < 20 | start maintenance |

| Id | Correlation |
|---|---|
| C1 | humidity to dimensional deviation (lag) |
| C2 | scan speed to heater power |
| C3 | heater temperature to recoater speed (lag) |
| C4 | laser hours to laser health |

All of these are assumptions (`validated: false` in the JSON) until a process expert confirms them.

## History

Every value goes to `_historian` and into TimescaleDB (flat-row ingest tables, views for reads), following the solutions-wiki historian pattern.

## Platform principles (composable MES)

Async messaging between components, containerised services, API-first, logging and health endpoints on every service.

## Out of scope for now

Deliberately parked to keep the first version small. The JSON still carries the `scenarios` and `actionGraph` blocks so nothing has to be redesigned later.

- Control UI and scenario runner (start, pause, inject, pick a scenario).
- Action graph recorder (tag changes, rules fired, events, caused-by links).
- Replay (re-publish history, or re-run with the same seed for what-if).

## Open points

These are my inferences, not from the wiki (the wiki has nothing on simulation or replay):

1. Node-RED or a separate service for the engine. Node-RED fits the edge practice; a separate service may scale better for correlations.
2. Whether the Knodi requirements match what FOTF already does. Check at the Materialise sync on Tue 8 Dec.
3. The Hanssens 3D planner artifact has not been inspected; its fit as a consumer is assumed.
4. When the action graph comes back: modelled up front or derived from events?
5. Mapping of the Materialise process (3 Sindoh machines, SLS PP) onto plant, area, line and equipment needs expert input.

## Questions for the Materialise sync

- Can we simulate the SLS PP process at a high level on our side?
- Who is the process expert to co-define data tags analogous to Materialise data?
- Which data categories first: sensor, event, layer logs, environment, MES, quality?
- Confidentiality: 3D parts, snapshots and job files stay at Materialise. Synthetic data only on our side.

---

we commit. we deliver.
