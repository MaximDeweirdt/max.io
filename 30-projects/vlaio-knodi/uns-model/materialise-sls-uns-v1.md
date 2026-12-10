---
type: note
project: vlaio-knodi
source: "70-resources/knodi/materialise-sls-uns-draft.json"
created: 2026-12-07
---

# Materialise SLS UNS model - v1

> **One-liner:** The simulator's data model for Materialise's PP-in-SLS use case: 3 Sindoh machines, each split into the 8 sub-divisions of an SLS machine, each sub-division carrying its own parameters, published as a UNS tree.

Status: **draft for implementation** (v1, describes artifact version 2.2-draft of [[materialise-sls-uns-draft.json|the UNS JSON]]). Every range, rule and correlation is an assumption taken from the KNODI Materialise use-case slides (workshop 30/09/2026) until a Materialise process expert validates it. A technical design is still to be written before building (see [What the technical design must settle](#what-the-technical-design-must-settle)).

## 1. Purpose and scope

The Knodi simulator ([[arch_line-simulator]]) needs a Materialise-shaped data set so the T3.3 flow (time series, windowing, fingerprints, TS MCP) can be built and tested before real plant data exists. This document fixes **what the model contains**. It does not fix how the simulator runs it.

In scope for v1:

- The UNS tree: enterprise down to workUnit and tag, following the Bekaert UNS JSON (v2.0) structure.
- The 8 sub-divisions of an SLS machine as workUnits under each Sindoh, with their tags and value ranges.
- The simulator blocks around the tree that exist in the artifact: `mqtt`, `rules`, `correlations`, `recipes`, `scenarios`, `actionGraph`.

Out of scope for v1:

- Customer-confidential data: 3D parts, snapshots, job files. Only the *fact* that a snapshot was taken is modelled (`recoat-snapshot`).
- Real Materialise values and real PP process limits.
- Differences between the three machines. All three Sindohs share one definition.
- The simulator runtime, broker setup and storage (technical design).

Failure even if it works: adding a sub-division, tag or rule requires a code change. The model is data; the runtime reads it.

## 2. Machine structure

The source is the SLS machine diagram (heaters, build chamber, powder delivery system, printed part, recoater, laser beam, X-Y scanning mirror, laser). Each numbered part becomes one UNS `workUnit` under the Sindoh `workCenter`.

| # | Diagram part | workUnit | Role |
|---|---|---|---|
| 1 | Heaters | `heaters` | Heat powder surface and chamber |
| 2 | Build chamber | `build-chamber` | Lowering build piston, bed surface, inert atmosphere |
| 3 | Powder delivery system | `powder-delivery` | Feed containers and feed pistons |
| 4 | Printed part | `printed-part` | State of the part cake being built |
| 5 | Recoater | `recoater` | Spreads each powder layer |
| 6 | Laser beam | `laser-beam` | The sintering beam at the powder bed |
| 7 | X-Y scanning mirror | `scanning-mirror` | Steers the beam over the bed |
| 8 | Laser | `laser` | The laser source |
| – | (not in diagram) | `build` | Build job state: run state, layers, progress |
| – | (not in diagram) | `environment` | Room temperature and humidity |

Each sub-division workUnit description starts with `[Diagram n]`, so the link to the picture survives in the data.

### Tree

```
materialise                      enterprise
└── additive-manufacturing       businessUnit
    └── sls-site-01              site
        └── area-sls-pp          area
            ├── sindoh-01        workCenter   ┐
            ├── sindoh-02        workCenter   ├ identical structure
            ├── sindoh-03        workCenter   ┘
            │   ├── build
            │   ├── heaters          (1)
            │   ├── build-chamber    (2)
            │   ├── powder-delivery  (3)
            │   ├── printed-part     (4)
            │   ├── recoater         (5)
            │   ├── laser-beam       (6)
            │   ├── scanning-mirror  (7)
            │   ├── laser            (8)
            │   └── environment
            ├── _mes             workCenter   build-job, material, quality (unchanged)
            └── _kpi             workCenter   performance: scrap-rate, availability, oee (unchanged)
```

ISA-95 mapping: site, area, workCenter and workUnit are used as in the Bekaert tree. A tag path inside the artifact is `<workCenter>/<workUnit>/<tag>`, for example `sindoh-01/heaters/top-heater-temp`.

### Tags per sub-division

Per Sindoh. Values in the artifact are `simulation.params`; `–` means the profile supplies its own behaviour. Profiles are the ones already used in the Bekaert-based file.

**build** - job state (kept from the previous draft)

| Tag | Type | Unit | Kind | Profile | Nominal | Min | Max | Noise |
|---|---|---|---|---|---|---|---|---|
| `run-state` | Bool | – | event | `boolean_running` | – | – | – | – |
| `fault` | Bool | – | event | `boolean_fault` | – | – | – | – |
| `layer-count` | Float | – | data | `accumulator_energy` | – | – | – | – |
| `layer-time` | Float | s | data | `performance` | 24.0 | 18.0 | 40.0 | 0.05 |
| `build-progress` | Float | % | data | `level` | – | – | – | – |

**1 heaters**

| Tag | Type | Unit | Kind | Profile | Nominal | Min | Max | Noise |
|---|---|---|---|---|---|---|---|---|
| `top-heater-temp` | Float | Cel | data | `temperature_process` | 150.0 | 120.0 | 210.0 | 0.01 |
| `bed-heater-temp` | Float | Cel | data | `temperature_process` | 130.0 | 100.0 | 190.0 | 0.01 |
| `heater-power` | Float | kW | data | `power_kw` | – | – | – | – |
| `overtemp-alarm` ★ | Bool | – | event | `boolean_alarm` | – | – | – | – |

**2 build-chamber**

| Tag | Type | Unit | Kind | Profile | Nominal | Min | Max | Noise |
|---|---|---|---|---|---|---|---|---|
| `piston-position` ★ | Float | mm | data | `level` | – | – | – | – |
| `bed-surface-temp` ★ | Float | Cel | data | `temperature_process` | 140.0 | 110.0 | 190.0 | 0.01 |
| `oxygen-level` ↪ | Float | % | data | `performance` | 2.0 | 0.0 | 21.0 | 0.05 |

**3 powder-delivery**

| Tag | Type | Unit | Kind | Profile | Nominal | Min | Max | Noise |
|---|---|---|---|---|---|---|---|---|
| `dosing-rate` | Float | % | data | `performance` | 100.0 | 70.0 | 130.0 | 0.03 |
| `powder-level` | Float | % | data | `level` | – | – | – | – |
| `feed-piston-position` ★ | Float | mm | data | `level` | – | – | – | – |
| `powder-temp` ★ | Float | Cel | data | `temperature_process` | 60.0 | 20.0 | 100.0 | 0.01 |

**4 printed-part**

| Tag | Type | Unit | Kind | Profile | Nominal | Min | Max | Noise |
|---|---|---|---|---|---|---|---|---|
| `part-height` ★ | Float | mm | data | `accumulator_energy` | – | – | – | – |
| `cake-core-temp` ★ | Float | Cel | data | `temperature_process` | 120.0 | 80.0 | 180.0 | 0.01 |
| `layer-thickness` ★ | Float | mm | data | `performance` | 0.1 | 0.08 | 0.15 | 0.01 |

**5 recoater**

| Tag | Type | Unit | Kind | Profile | Nominal | Min | Max | Noise |
|---|---|---|---|---|---|---|---|---|
| `recoater-speed` | Float | mm/s | data | `flow_rate` | 120.0 | 0.0 | 200.0 | 0.02 |
| `recoater-motor-current` | Float | A | data | `motor_current` | – | – | – | – |
| `recoat-fault` | Bool | – | event | `boolean_fault` | – | – | – | – |
| `recoat-snapshot` | Bool | – | event | `boolean_alarm` | – | – | – | – |
| `recoater-position` ★ | Float | mm | data | `level` | – | – | – | – |

**6 laser-beam**

| Tag | Type | Unit | Kind | Profile | Nominal | Min | Max | Noise |
|---|---|---|---|---|---|---|---|---|
| `beam-on` ★ | Bool | – | event | `boolean_running` | – | – | – | – |
| `energy-density` ★ | Float | J/mm2 | data | `performance` | 0.3 | 0.1 | 0.6 | 0.03 |
| `spot-diameter` ★ | Float | mm | data | `performance` | 0.4 | 0.3 | 0.6 | 0.02 |

**7 scanning-mirror**

| Tag | Type | Unit | Kind | Profile | Nominal | Min | Max | Noise |
|---|---|---|---|---|---|---|---|---|
| `scan-speed` ↪ | Float | mm/s | data | `flow_rate` | 5000.0 | 0.0 | 8000.0 | 0.02 |
| `mirror-x-angle` ★ | Float | deg | data | `performance` | 0.0 | -15.0 | 15.0 | 0.02 |
| `mirror-y-angle` ★ | Float | deg | data | `performance` | 0.0 | -15.0 | 15.0 | 0.02 |
| `mirror-temp` ★ | Float | Cel | data | `temperature_process` | 35.0 | 20.0 | 60.0 | 0.01 |
| `scanner-fault` ↪ | Bool | – | event | `boolean_fault` | – | – | – | – |

**8 laser**

| Tag | Type | Unit | Kind | Profile | Nominal | Min | Max | Noise |
|---|---|---|---|---|---|---|---|---|
| `laser-power` ↪ | Float | W | data | `performance` | 30.0 | 0.0 | 60.0 | 0.02 |
| `laser-temp` ★ | Float | Cel | data | `temperature_process` | 30.0 | 15.0 | 55.0 | 0.01 |
| `laser-hours` ↪ | Float | h | data | `accumulator_energy` | – | – | – | – |
| `laser-health` ↪ | Float | % | data | `remaining_useful_life` | – | – | – | – |
| `laser-fault` ★ | Bool | – | event | `boolean_fault` | – | – | – | – |

**environment**

| Tag | Type | Unit | Kind | Profile | Nominal | Min | Max | Noise |
|---|---|---|---|---|---|---|---|---|
| `room-temp` | Float | Cel | data | `temperature_process` | 22.0 | 17.0 | 30.0 | 0.01 |
| `humidity` | Float | % | data | `performance` | 40.0 | 20.0 | 80.0 | 0.03 |

★ new in this version. ↪ moved from the former `laser-scanner` or `environment` workUnit, same tag id.

Counts: 39 tags per Sindoh (17 new, 6 moved), 117 for the three, plus 14 in `_mes` and `_kpi`. Tags are all read-only (`access: R`), `payloadSchema: standard`.

### Where the model changed from the earlier draft

| Before | Now | Why |
|---|---|---|
| `laser-scanner` (one workUnit) | `scanning-mirror` + `laser` + new `laser-beam` | The diagram has three separate parts (6, 7, 8) |
| `oxygen-level` in `environment` | `build-chamber/oxygen-level` | Oxygen is the chamber atmosphere, not room air |
| no workUnit for build chamber, printed part | `build-chamber`, `printed-part` added | Diagram parts 2 and 4 |

`powder-delivery` and `heaters` appear twice in the picture (left/right, top/bottom). They are modelled once each, since the tags are aggregate. Per-side tags are a later refinement.

## 3. Behaviour around the tree

### MQTT

Pattern from the artifact: `<env>/<plant>/<area>/<line>/<equipment>/<namespace>/<sensor>`, with plant = `site`, area = `area`, line = `workCenter`, equipment = `workUnit`, sensor = `tag`. Environment is `DEV`, broker `monstermq`. The pattern follows `arch_uns-naming-convention` in the solutions wiki. The mapping is a proposal still to confirm.

Example: `DEV/sls-site-01/area-sls-pp/sindoh-01/heaters/raw/top-heater-temp`

Namespaces: `raw/<sensor>` data, `raw/event/<sensor>` events, `v1/.../calc/<sensor>` KPIs, `raw/simplified/<sensor>` simplified values.

### Rules (all `validated: false`)

| Id | When | Then |
|---|---|---|
| R1 overtemp downtime | `heaters/top-heater-temp > 200` | emit downtime(overtemp), `run-state` false, ramp `scanning-mirror/scan-speed` and `recoater/recoater-speed` to 0 over 10 s. Cooldown 300 s |
| R2 environment out of spec | `environment/humidity > 60` or `build-chamber/oxygen-level > 5` | emit event, recoat-fault probability 0.15. Cooldown 60 s |
| R3 recoat defect | `recoater/recoat-fault == true` | emit event, scale `build/layer-time` x1.4 for 120 s. Cooldown 30 s |
| R4 laser degradation | `laser/laser-health < 20` | emit maintenance_required(laser), start recipe MAINTENANCE. Cooldown 3600 s |

Rules are written for `sindoh-01`. The runtime must apply them per machine (open point, section 5).

### Correlations (all `validated: false`)

| Id | Source | Target | Gain | Lag |
|---|---|---|---|---|
| C1 | `environment/humidity` | `_mes/quality/dimensional-deviation` | 0.012 | 600 s |
| C2 | `scanning-mirror/scan-speed` | `heaters/heater-power` | 0.0004 | 0 |
| C3 | `heaters/top-heater-temp` | `recoater/recoater-speed` | -0.3 | 30 s |
| C4 | `laser/laser-hours` | `laser/laser-health` | -0.01 | 0 |
| C5 ★ | `laser/laser-power` | `laser/laser-temp` | 0.5 | 60 s |
| C6 ★ | `build/layer-count` | `printed-part/part-height` | 0.1 | 0 |
| C7 ★ | `heaters/bed-heater-temp` | `build-chamber/bed-surface-temp` | 1.0 | 120 s |

### Recipes and scenarios

Recipes: `STARTUP`, `PRINTING`, `COOLDOWN`, `POWDER_BATCH_CHANGE`, `MAINTENANCE` (no parameters yet).

Scenarios: S1 normal build (1 h), S2 humidity drift leads to scrap (1 h), S3 heater overtemperature (30 min), S4 laser degradation (2 h).

### Action graph

Records everything a run does so it can be inspected and replayed. Node types `tagChange`, `ruleFired`, `eventEmitted`, `scenarioStep`, `recipeChange`; edges `triggered`, `causedBy`, `followedBy`. Replay modes: `historian` (re-publish recorded values) and `reseed` (re-run rules with the same seed, optionally with changed rules). Seed: 42.

## 4. Constraints and rules for the artifact

- Tag ids are stable GUID-like strings. A tag keeps its id when it moves to another workUnit.
- Within one workUnit, tag names are unique. All rule, correlation and scenario paths must resolve to an existing tag (checked: 18 of 18 resolve).
- New behaviour is added as new optional fields. A file that is valid today stays valid.
- No customer-confidential data in the model.

## 5. Open points

1. **Process validation.** Ranges, thresholds, gains and the sub-division tag choice need review by a Materialise process expert. Nothing here is validated.
2. **Machine-specific tags.** Does a real Sindoh expose these tags, with these names? Which would Materialise actually give us?
3. **Per-machine rules.** Rules and correlations exist for `sindoh-01` only. Generate per machine at load time, or write out three copies? (Runtime choice, technical design.)
4. **Profile catalogue.** The `simulation.profile` names (`level`, `performance`, ...) come from the Bekaert file. Where is their behaviour defined? `level` is used here for positions that move with layers.
5. **Heaters and powder delivery per side.** One aggregate unit each for now.
6. **Topic mapping.** Is `workCenter` as line and `workUnit` as equipment the right ISA-95 mapping for MQTT?
7. **Machine differences.** Do the three Sindohs need different parameters (age, laser hours)?

## What the technical design must settle

Not decided here, and needed before implementation:

- Which runtime loads this file: the line simulator from `arch_line-simulator` (which today uses a flatter plant/line/machine/sensor format) or a new one, and how the two formats relate.
- How each `profile` generates values, how correlations, rules and scenarios execute, and the tick rate.
- How `workUnit` maps to the OPC UA address space and to MonsterMQ topics.
- Per-machine expansion of rules, correlations and scenarios.
- Validation at load (unique ids, resolvable paths, ranges) and the failure behaviour.
- Storage of events and the action graph, and replay.
- Where the code and the JSON live (repository, versioning, `schema_version` policy).
