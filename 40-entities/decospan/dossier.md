---
type: entity
entity-name: "Decospan"
slug: decospan
entity-type: client
status: active
industry:
owner: maxim-deweirdt
colour: magenta
created: 2026-12-02
last-updated: 2026-12-02
entity-updated: 2026-12-09T09:09
---

# Decospan

> [!unvalidated] Generated context — verify before relying on details.

## Context
<!-- unvalidated -->

> [!info]+ **Standing context**
> *No entries yet.*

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

*No entries yet.*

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

*No entries yet.*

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
