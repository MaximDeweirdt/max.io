---
type: project
project-name: "Hanssens Crumbel SAP S/4 - CMES"
slug: hanssens-crumbel-sap-s-4-cmes
status: active
project-type: area-of-responsibility
entity: hanssens-crumbel
owner: maxim-deweirdt
parent:
stakeholders: [evelien-vanhooren, maxim-deweirdt, kim-clement, louis-hanssens-crumbel, yann-provoost, alexander-ceule]
created: 2026-12-02
last-updated: 2026-12-03
meetings-7d: 1
meetings-30d: 1
key-people: [alexander-ceule, yann-provoost]
next-milestone:
next-milestone-date:
role-sponsor: evelien-vanhooren
role-delivery-lead: maxim-deweirdt
role-project-manager: kim-clement
role-key-stakeholders: [louis-hanssens-crumbel]
state-updated: 2026-12-03T14:55
stage: "Design phase: first workshop (2 Dec) on coupling chocolate tanks and bothmers in the Hanssens app and S/4 connector. Six coupling events identified; several design points still open."
---

# Hanssens Crumbel SAP S/4 - CMES

> [!summary] Where it stands — 3 December
> - **Stage** — Design phase: first workshop (2 Dec) on coupling chocolate tanks and bothmers in the Hanssens app and S/4 connector. Six coupling events identified; several design points still open.
> - **Needs attention** — 🟠 Event design undecided: one combined event or separate events per coupling, towards the S/4 connector and CPI.
> - **Insight** — SAP need not know tank contents; it picks the batch to consume at tap time.
> - **Insight** — Tanks are swapped at about 1/3 to 1/4 full so batches blend (A, B, C, D).
> - **Defining decision** — _none yet_

## Coming up

_none scheduled_

## To Do's

![[99-workflow-config/views/Project to dos.base#This project]]

## Recent decisions

```dataview
TABLE WITHOUT ID
  link(file.path, dateformat(date, "dd-MM")) AS "Date",
  summary AS "Decision",
  choice(status = "superseded", "Replaced", choice(status = "withdrawn", "Withdrawn", choice(status = "active", "Active", status))) AS "Status"
FROM "30-projects/hanssens-crumbel-sap-s-4-cmes/decisions"
WHERE archived != true
SORT date DESC
LIMIT 10
```

## Recent meetings

```dataview
TABLE WITHOUT ID
  link(file.path, dateformat(date, "ccc dd-MM")) AS "Date",
  calendar-subject AS "Subject",
  map(slice(attendees, 0, 3), (a) => default(link("50-people/" + a).person-name, a)) AS "With"
FROM "20-meetings"
WHERE econtains(projects, this.slug)
SORT date DESC
LIMIT 10
```

## Background

Reference material for the evening run and for when you need the detail. Folded by default.

> [!question]- ❓ Open questions
> - Should the tank fill-level threshold (1/3, 1/4, 1/5) be configurable?
> - How to uncouple a broken tank that still holds content?
> - Should the bothmer list show only started, active ones?
> - Change selectable lists via app settings and redeploy, or a configuration table?
> - How to handle partial buckets (e.g. 80 l, 10 l) and their scan events?

> [!note]- ⏳ Pending
> - _none yet_

> [!warning]- Watch list
> - _none yet_

> [!abstract]- Change requests (MES)
> - [[30-projects/hanssens-crumbel-sap-s-4-cmes/change-requests/change-requests-mes|MES change requests]] — 21 CRs from [[70-resources/hanssens-crumbel/hanssens-crumbel-change-request-list-after-blueprint-v2.xlsm|the full CR list]] (snapshot 4 Dec 2026)

> [!info]- Context
> - **Contacts** — [[50-people/yann-provoost|Yann Provoost]], [[50-people/alexander-ceule|Alexander Ceule]] (key people); sponsor [[50-people/evelien-vanhooren|Evelien Vanhooren]]; PM [[50-people/kim-clement|Kim Clement]]
> - **Source** — Workshop 2 Dec (auto-transcribed Dutch, partly garbled); entity [[40-entities/hanssens-crumbel/dossier|Hanssens Crumbel]]
