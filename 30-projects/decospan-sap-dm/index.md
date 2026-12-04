---
type: project
project-name: "Decospan SAP DM"
slug: decospan-sap-dm
status: active
project-type: initiative
entity: decospan
owner: maxim-deweirdt
parent:
stakeholders: [matthias-clarysse, stijn-robbrechts]
created: 2026-12-02
last-updated: 2026-12-02
meetings-7d: 0
meetings-30d: 0
key-people: []
next-milestone:
next-milestone-date:
role-delivery-lead: matthias-clarysse
role-project-manager: stijn-robbrechts
---

# Decospan SAP DM

> [!summary] Where it stands — 2 December
> - **Stage** — _newly created; awaiting first meeting or intake_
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
FROM "30-projects/decospan-sap-dm/decisions"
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
> - _none yet_

> [!note]- ⏳ Pending
> - _none yet_

> [!warning]- Watch list
> - _none yet_

> [!info]- Context
> - **Contacts** — _none yet_
> - **Source** — _none yet_
