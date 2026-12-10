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
last-updated: 2026-12-09
meetings-7d: 0
meetings-30d: 0
key-people: []
next-milestone:
next-milestone-date:
state-updated: 2026-12-09T09:10
stage: "Newly created; no meetings filed yet. Environment handover is being arranged: the DEV landing zone in AZ6 is ready, while agent, pipeline and Foundry/APIM hosting remain open."
---

# KNODI

> [!summary] Where it stands — 9 December
> - **Stage** — Newly created; no meetings filed yet. Environment handover is being arranged: the DEV landing zone in AZ6 is ready, while agent, pipeline and Foundry/APIM hosting remain open.
> - **Needs attention** — 🟠 Environment still empty: agent start, Azure DevOps pipeline and who hosts Foundry and APIM are undecided; handover from Milan requested. (chat · [[_messages/2026-12-08-messages|8 Dec]])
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
> - Who hosts Foundry and APIM? (chat · [[_messages/2026-12-08-messages|8 Dec]])
> - Planning and milestones: to be discussed in the technical session. (chat · [[_messages/2026-12-08-messages|8 Dec]])

> [!note]- ⏳ Pending
> - Handover of environments from Milan De Schinckel (on another project); DEV landing zone in AZ6 ready. (chat · [[_messages/2026-12-08-messages|8 Dec]])
> - Start agent and set up Azure DevOps pipeline. (chat · [[_messages/2026-12-08-messages|8 Dec]])

> [!warning]- Watch list
> - _none yet_

> [!info]- Context
> - **Contacts** — [[50-people/kim-clement|Kim Clement]], [[50-people/mark-thienpont|Mark Thienpont]], [[50-people/ruben-delaet|Ruben Delaet]], [[50-people/steven-heijse|Steven Heijse]] (KNODI group chat)
> - **Source** — KNODI group chat (7-8 Dec)
