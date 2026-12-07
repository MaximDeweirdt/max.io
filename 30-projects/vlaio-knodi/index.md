---
type: project
project-name: "KNODI"
slug: vlaio-knodi
status: active
project-type: initiative
entity: vlaio
owner: maxim-deweirdt
parent:
stakeholders: []
created: 2026-12-03
last-updated: 2026-12-07
meetings-7d: 0
meetings-30d: 0
key-people: []
next-milestone:
next-milestone-date:
state-updated: 2026-12-07T10:13
stage: "Newly created; no meetings filed yet. Group chat shows a sync with Materialize planned for Tuesday 8 December."
---

# KNODI

> [!summary] Where it stands — 7 December
> - **Stage** — Newly created; no meetings filed yet. Group chat shows a sync with Materialize planned for Tuesday 8 December.
> - **Defining decision** — _none yet_

## Coming up

| When | What |
|---|---|
| Tue 8 Dec | Sync with Materialize; Ruben misses the first half hour (workshop). (chat · [[_messages/2026-12-07-messages\|7 Dec]]) |

## To Do's

![[99-workflow-config/views/Project to dos.base#This project]]

## Recent decisions

```dataview
TABLE WITHOUT ID
  link(file.path, dateformat(date, "dd-MM")) AS "Date",
  summary AS "Decision",
  choice(status = "superseded", "Replaced", choice(status = "withdrawn", "Withdrawn", choice(status = "active", "Active", status))) AS "Status"
FROM "30-projects/vlaio-knodi/decisions"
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
> - **Contacts** — [[50-people/kim-clement|Kim Clement]], [[50-people/mark-thienpont|Mark Thienpont]] (KNODI group chat)
> - **Source** — KNODI group chat (7 Dec)
