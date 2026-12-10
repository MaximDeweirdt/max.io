---
type: entity
entity-name: "Hanssens Crumbel"
slug: hanssens-crumbel
entity-type: client
status: active
industry:
owner: maxim-deweirdt
colour: blue
created: 2026-12-02
last-updated: 2026-12-10
entity-updated: 2026-12-10T09:34
---

# Hanssens Crumbel

> [!unvalidated] Generated context — verify before relying on details.

## Context
<!-- unvalidated -->

> [!info]+ **Standing context**
> - **Chocolate line coupling:** Movable chocolate tanks are coupled to a bothmer; SAP does not track tank contents and picks the batch to consume at the tap. — Drives the design of about six coupling events towards the S/4 connector and CPI. (meeting · [[02-12-26-chocolate-tank-and-bothmer-coupling-design]])
> - **Tank selection in the Hanssens app:** The app lists storage zones and storage units from master data; picking a bothmer and tank links them to the order and fills their storage unit IDs via a table extension. — Sets the scope of the app change and the master data the design depends on. (meeting · [[02-12-26-chocolate-tank-and-bothmer-coupling-design]])
> - **SAP order types:** The SAP order types are ZP01 preparation, ZP02 oven and ZP03 packing; the microservice initially blocked ZP03 and the missing order types were added. — Order types must be known to the microservice for MES testing to pass for all flows. (chat · [[_messages/2026-12-09-messages|9 Dec]])

## Stakeholders

```dataview
TABLE WITHOUT ID
  link(file.path, person-name) AS "Name",
  choice(entity = this.slug, "", link("40-entities/" + entity + "/dossier").entity-name) AS "Team",
  role AS "Title",
  decision-role AS "Role in decision",
  stance AS "Stance"
FROM "50-people"
WHERE entity = this.slug OR link("40-entities/" + entity + "/dossier").parent = this.slug OR link("40-entities/" + link("40-entities/" + entity + "/dossier").parent + "/dossier").parent = this.slug OR link("40-entities/" + link("40-entities/" + link("40-entities/" + entity + "/dossier").parent + "/dossier").parent + "/dossier").parent = this.slug
SORT person-name ASC
```

## Relationship History

- **2026-12-01:** Hanssens Steerco held; minutes circulated internally the next day. — Formal steering checkpoint for the engagement; the minutes are the reference for current direction. (chat · [[_messages/2026-12-02-messages|2 Dec]])

## Meeting Log

```dataview
TABLE WITHOUT ID
  link(file.path, dateformat(date, "dd-MM-yy")) AS "Date",
  calendar-subject AS "Subject",
  map(projects, (p) => link("30-projects/" + p + "/index", default(link("30-projects/" + p + "/index").project-name, p))) AS "Projects"
FROM "20-meetings"
WHERE econtains(entities, this.slug)
SORT date DESC
LIMIT 20
```

### Dynamics

- **2026-12-09 — Microservice goods receipt testing:** Alexander reported the goods receipt payload is now correct so Matisse can start testing, tried on order 1000511; the team is moving from build to testing, with a blocked order type fixed quickly. (chat · [[_messages/2026-12-09-messages|9 Dec]])
- **2026-12-09 — SIT Bizerba connection:** Alexander flagged connection issues from the Bizerba connector to op.Brain; Bizerba restarted a stopped service and Alexander confirmed it was available again, so responsiveness is good. (mail · [[_messages/2026-12-09-messages|9 Dec]])
- **2026-12-07 — MES connection options:** Simon and Alexander want the MES connection in order soon to be ready for reporting questions and see two options, CPI being one; you asked for the effort and whether it was discussed with the customer, with no actions before a go. (mail · [[_messages/2026-12-07-messages|7 Dec]])
- **2026-12-04 — Microservice readiness for MES testing:** The microservice now handles the happy flows and the team is asking when testing from MES can start; Alexander plans to sit with Anton and Louis the following Tuesday to make it testable. (chat · [[_messages/2026-12-04-messages|4 Dec]])
- **2026-12-02 — Chocolate tank and bothmer coupling design:** Open debate on one combined coupling event versus separate events, with flexibility as the argument for separate ones; several design points left open. (meeting · [[02-12-26-chocolate-tank-and-bothmer-coupling-design]])

## Sensitivities

> [!warning]+ **Handle with care**
> *No entries yet.*

## Engagements

```dataview
TABLE WITHOUT ID
  link(file.path, project-name) AS "Project",
  upper(substring(status, 0, 1)) + substring(status, 1) AS "Status",
  stage AS "Where it stands",
  next-milestone AS "Next milestone"
FROM "30-projects"
WHERE type = "project" AND (entity = this.slug OR link("40-entities/" + entity + "/dossier").parent = this.slug OR link("40-entities/" + link("40-entities/" + entity + "/dossier").parent + "/dossier").parent = this.slug OR link("40-entities/" + link("40-entities/" + link("40-entities/" + entity + "/dossier").parent + "/dossier").parent + "/dossier").parent = this.slug)
SORT status ASC, project-name ASC
```
