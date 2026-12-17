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
last-updated: 2026-12-15
meetings-7d: 0
meetings-30d: 0
key-people: []
next-milestone:
next-milestone-date:
state-updated: 2026-12-15T09:12
stage: "Newly created; no meetings filed yet. A KNODI weekly sync was held 14 Dec (no notes filed). Group chat on 15 Dec: Materialize side asks for manuals or unstructured datasets for both lines."
---

# KNODI

> [!summary] Where it stands — 15 December
> - **Stage** — Newly created; no meetings filed yet. A KNODI weekly sync was held 14 Dec (no notes filed). Group chat on 15 Dec: Materialize side asks for manuals or unstructured datasets for both lines.
> - **Needs attention** — 🟠 Mark Thienpont asks whether manuals or unstructured datasets exist for both lines; no answer recorded yet. (chat · [[_messages/2026-12-15-messages|15 Dec]])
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
> - Are manuals or unstructured datasets available for both lines? (chat · [[_messages/2026-12-15-messages|15 Dec]])

> [!note]- ⏳ Pending
> - _none yet_

> [!warning]- Watch list
> - _none yet_

> [!info]- Context
> - **Contacts** — [[50-people/kim-clement|Kim Clement]], [[50-people/mark-thienpont|Mark Thienpont]] (KNODI group chat)
> - **Source** — KNODI group chat (7 and 15 Dec)
