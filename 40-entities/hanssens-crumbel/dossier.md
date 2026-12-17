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
last-updated: 2026-12-15
entity-updated: 2026-12-15T09:11
---

# Hanssens Crumbel

> [!unvalidated] Generated context — verify before relying on details.

## Context
<!-- unvalidated -->

> [!info]+ **Standing context**
> - **Chocolate line coupling:** Movable chocolate tanks are coupled to a bothmer; SAP does not track tank contents and picks the batch to consume at the tap. — Drives the design of about six coupling events towards the S/4 connector and CPI. (meeting · [[02-12-26-chocolate-tank-and-bothmer-coupling-design]])
> - **Tank selection in the Hanssens app:** The app lists storage zones and storage units from master data; picking a bothmer and tank links them to the order and fills their storage unit IDs via a table extension. — Sets the scope of the app change and the master data the design depends on. (meeting · [[02-12-26-chocolate-tank-and-bothmer-coupling-design]])
> - **Historical sensor data in AWS:** Historical sensor data sits in the customer's AWS environment as parquet files; access needs a list of named delaware people, and the advice is to download the files manually and visualise them locally. — Historian data is usable only after access is granted and files are fetched by hand. (mail · [[_messages/2026-12-08-messages|8 Dec]]) (mail · [[_messages/2026-12-15-messages|15 Dec]])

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

- **2026-12-14 — Microservice test session and open points:** The planned test session was moved a day because Alexander was ill; Tom asks for enough test examples first, and goods receipt booking and a production order error (Unit DS not created in language EN) are being worked through in the team chat. (chat · [[_messages/2026-12-14-messages|14 Dec]])
- **2026-12-11 — Trotec goods receipt bin handling:** Debate on hardcoding material 2000411 to bin TROTEC; Matisse would rather not hardcode a material, though Louis and Matisse think it is the only one for that bin. (chat · [[_messages/2026-12-11-messages|11 Dec]])
- **2026-12-10 — Choco bothmer app architecture:** Alexander prefers reusing existing logic over a separate container for the app and suggests aligning with Yann and Kevin; the tasks move to sprint 14. (chat · [[_messages/2026-12-10-messages|10 Dec]])
- **2026-12-07 — Connection from MES to reporting:** Simon wants the connection in place early to be ready for reporting questions; Maxim wants effort and customer alignment first and no actions before a go, with CPI as one of two options. (mail · [[_messages/2026-12-07-messages|7 Dec]])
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
