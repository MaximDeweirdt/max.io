---
tags: [meta, reference, ontology]
---

# Vault Ontology — Authoritative Object Model

> **Single source of truth for the vault's object types, fields, and
> controlled vocabularies.** Edit here; never let the schema live in prose
> elsewhere.

Eight object types: **Meeting · Project · Person · Decision · Entity · Daily note · To-do · Message log**.
Relationships live in YAML frontmatter (wikilinks / slug joins), not folder
hierarchy. Curation happens in Bases, not by browsing folders.

## How to read this file

Each object type below carries a fenced `yaml` block with an `object:` key.
That block is the **normative schema** — required fields, optional fields,
enums, controlled vocabularies. Machines load these blocks directly: the
repo's conformance tests validate fixture frontmatter against them, and
skills consult them before writing any object frontmatter. The prose around
each block carries the rationale and conventions the YAML cannot. Editing a
block IS editing the ontology — there is no second copy to keep in sync.

**`type` is not a single axis across objects — decided, not an oversight
(#44).** `decision.type` is pinned to `[decision]` and `entity.type` /
`project.type` are now pinned to `[entity]` / `[project]`: on those three
objects `type` **is** the object discriminator. `meeting.type` is a different
axis entirely — the meeting *kind* (`steerco`, `workshop`, `1:1`, …), never
the discriminator — and `person` carries no `type` field at all. The
canonical way to map a note to its object type is **folder shape**, not the
`type` field: see `scripts/dqlrefs.py`'s `_PATH_TYPES` and
`folder_object_type()` for the reference implementation. Anything that needs
to resolve "what object is this note" must use path shape, not `type`.

**Reserved namespace.** Any frontmatter key beginning `x-` belongs to the vault
owner (or a bridge built for them). The core ignores it in validation on every
object type, never writes it, and never removes or rewrites it: every writer
and migration keeps it byte-for-byte. No core field will ever start with `x-`.
By convention an extension names its keys `x-<bridge>-<field>`.

**Stability promise.** The fields documented in the blocks below — their names,
types and enum values — are the public interface of the accelerator. Changing
or removing one is a versioned change: a structure-version bump with a
migration and a changelog line, never a silent edit. New optional fields can
appear in any plugin version, so an extension must ignore fields it does not
know, as the core ignores its `x-` fields.

## 1. Object catalog

### Meeting — `20-meetings/{DD-MM-YY-slug}.md` · Base: `Meetings.base`

```yaml
object: meeting
required: [date, type, calendar-subject, calendar_match, attendees, projects,
           review_status, recording-duration, source, processed]
optional: [attendee-emails, organizer, location, recurring, start-time,
           source-recording-id, source-filename, conflicts-with,
           confidence, confidence-reasons, reviewed, archived, entities,
           confirmed-at, items-at-ingest]
enums:
  type: [meeting, "1:1", steerco, workshop, brainstorm, status-update, note]
  review_status: [needs-review, confirmed]
  source: [teams, recorder, manual, email]
  confidence: [high, medium, low]
confidence_reasons:
  calendar: [calendar-match-high, calendar-match-medium, calendar-match-low,
             no-calendar-match, calendar-tool-unavailable,
             calendar-not-applicable]
  project-link: [entity-domain-match, calendar-subject-match, past-meeting-match,
                 content-keyword-match, no-project-match]
  attendees: [all-attendees-known]
```

- `date` is an ISO datetime (e.g. `2026-05-05T14:37`).
- `attendee-emails`, `organizer`, `location`, `recurring`, `start-time`
  appear on calendar-matched meetings only. `source-recording-id`,
  `source-filename` are recorder provenance.
- **Review checkboxes (booleans, edited in Meetings.base's *To review* view):** `reviewed` —
  one-click confirm; `archived` — hides the row from triage views (noise
  disposal; the file stays). Dismiss on an accepted meeting only hides it:
  a `confirmed` meeting keeps counting in metrics and project updates even
  when `archived` (owner's choice, #273 — nothing is rewritten after the
  fact). A meeting dismissed before it was accepted never counted.
- Write-once; only triage fields (`attendees`, `projects`, `review_status`,
  `reviewed`, `archived`) are edited later — plus `confirmed-at`, which
  `sync reconcile-reviews` stamps (ISO to the minute) on the note when it
  folds a tick into `review_status: confirmed`. The evening run's update
  queue compares a project's `state-updated` against the later of a
  meeting's `date` and this stamp, so a meeting ticked *after* its project's
  last state update still queues however old the meeting is. Notes confirmed
  before the stamp existed carry no field and compare on `date` alone.
- `items-at-ingest: true` is written by `meeting write` (structure 18 and
  later): the meeting's to-dos were made as notes, `reviewed: false`, when
  the meeting was filed, and its decisions were staged in
  `30-projects/_decisions-to-review/` (see Decision), so the meeting and its
  items wait in triage together, once. The evening harvest and the evening
  decision capture leave a marked meeting out. When the meeting is
  dismissed, the evening fold dismisses its items still waiting (a to-do
  `status: discarded`, a decision `archived: true`); a kept item stays. A
  meeting without the field (filed before) works as before: its `## To Do's`
  lines become to-dos once it is kept.
- **`projects[]` and `attendees[]` hold bare slugs, never wikilinks.** A
  hand-typed `[[slug]]` dangles (the project is a folder, so the link
  resolves to nothing and clicking it spawns a stray note in the vault
  root) and blocks the entity derivation below. The evening fold's
  `sync rederive-entities` unwraps a wikilink whose target resolves and
  repairs the note; one that still doesn't resolve is reported, not fixed.
  In `Meetings.base` the read-only **Projects** column (names, in *All
  Meetings*) is the click-through, not the editable `projects` cells.
- `entities[]` holds entity slugs: the organizations the meeting was
  **about** — not only the ones in the room. An internal 1:1 reviewing a
  client account carries that client, the same way the daily note's prep
  heading labels it `### {HH:MM} — 1:1 — {Name} · [[entity]]`. "About" rather
  than "with" is deliberate: the account 1:1s are part of the account's
  record, a `business-unit` entity has no external meetings at all, and every
  meeting *with* an entity is also about it, so the narrower reading only
  loses rows. Omitted entirely when no entity is in scope.
- **Ownership: machine-derived once a project is assigned, hand-set only on
  a project-less meeting.** Whenever `projects[]` is non-empty, `entities[]`
  is computed — never typed — from each project's `entity:` field (deduped
  across every project the meeting carries) at write time; passing `entities`
  yourself alongside a non-empty `projects[]` is refused. A project-less
  meeting that is still about an entity (an intro call with a prospect that
  has no project yet) is the one case you set `entities[]` by hand.
- **Why the field exists at all**, given that `projects[]` already implies it
  (each project names its `entity`): Dataview cannot follow that second hop.
  A query filtering `20-meetings` sees only what the meeting notes themselves
  say, and a note naming its projects does not name the organizations behind
  them. With `entities[]`, an entity dossier joins directly —
  `WHERE econtains(entities, this.slug)`, the same shape a project index
  already uses for `projects`. A meeting with an empty `projects[]` still
  reaches its dossier this way, provided `entities[]` was set by hand.
- **Drift and its repair.** A project reassigned by hand during triage
  *after* the meeting was written no longer updates `entities[]` on its
  own — the evening sync's fold stage re-derives `entities[]` from
  `projects[]` on every meeting each run and repairs any note left stale, so
  drift is transient rather than permanent, but it is not instantaneous.
- The `1:1` type value must stay **quoted** in frontmatter and in the block
  above — unquoted YAML parses `1:1` as the integer 61.
- `source` is the capture channel: `teams` (platform transcript), `recorder`
  (device capture), `manual` (typed notes), `email` (an emailed summary or
  transcript). `recording-duration` is `0` when nothing was recorded
  (`manual`, `email`).
- **`type: note` is a capture that is not a record of an interaction** —
  forwarded correspondence, a voice memo, pasted context. It lives here
  because `20-meetings/` is the vault's capture ledger, not because an email
  is a meeting. A `note` carries `calendar_match: false`,
  `recording-duration: 0`, and **may carry empty `attendees`** — it is the
  one type for which an empty attendee list is valid. Its `calendar-subject`
  is a descriptive subject drawn from the item itself — a forwarded email's
  own `Subject:` line, a voice memo's short title — and is never empty; a
  required field with an empty value fails schema validation, and
  `calendar_match: false` alone records that no calendar corroborated it.
  `type` and `source` are orthogonal: a forwarded email is `type: note` +
  `source: email`, while an emailed *meeting summary* is `type: meeting` +
  `source: email`.
- `calendar-not-applicable` means the calendar was never consulted **because
  the item is not a meeting**. It is a third distinct fact alongside
  `no-calendar-match` (searched, found nothing) and
  `calendar-tool-unavailable` (could not search). Never collapse the three.
  A `note` with empty `attendees` still carries `all-attendees-known`: the
  attendees vocabulary stays closed, and with nobody named there is nobody
  unknown.
- `source-recording-id` is the sync ledger: a namespaced id
  (`plaud:{id}`, `m365:{id}`, `inbox:{content-hash}`) written by
  `/sync-recordings`. A recording whose id appears in any meeting note is
  never synced twice. Notes that predate the sync, or were written by hand,
  simply omit it.
- **Confidence stamp.** `confidence` and `confidence-reasons` travel
  together and record how sure the sync pipeline was about its routing:
  exactly one reason from each `confidence_reasons` group above — the
  `attendees` group also admits the parameterized form `new-attendees:{N}`
  (N ≥ 1). `calendar-tool-unavailable` means the calendar was never
  searched; `no-calendar-match` means it was searched and held nothing.
  These are different facts — never collapse them. `past-meeting-match`
  means the project came from earlier confirmed meetings that resemble this
  one, not from anything in this meeting itself; it is never a strong link,
  so it rates `medium` at most.
- `conflicts-with` (`[[meeting]]`, quoted) appears only on a `-v{n}` sibling
  written because its target would have overwritten a `confirmed` meeting. It
  is the clobber-risk signal: while it is present, `sync reconcile-reviews`
  reports a `reviewed` tick on that note instead of confirming it, because one
  meeting now has two notes and a human has to decide which survives. Clearing
  or deleting the field says the duplicate is resolved, and the next run folds
  the tick normally.
- **The body opens with `# {calendar-subject}`** (#258): the file name is a
  dated slug, so without it the only title Obsidian shows is that slug.
  Migration 008 gave existing notes the heading.
- Example: `20-meetings/05-05-26-quarterly-portfolio-review.md`

### Project — `30-projects/{slug}/index.md` · Base: `Projects.base`

```yaml
object: project
required: [project-name, slug, status, project-type, entity, owner, created,
           last-updated]
optional: [type, parent, stakeholders, meetings-7d, meetings-30d, key-people,
           next-milestone, next-milestone-date, state-updated, stage, keywords]
enums:
  status: [active, paused, completed, cancelled]
  project-type: [initiative, area-of-responsibility]
  type: [project]
body_sections: [Coming up, To Do's, Recent decisions, Recent meetings, Background]
```

- **Body is machine-rendered** by `project state write` from a state object:
  a `> [!summary] Where it stands — {d Month}` card (Stage · up to three
  *Needs attention* items 🔴/🟠 (`hot_potatoes` in the state object) · up to two Insights · Defining decision), `## Coming up`
  (a When/What table, ≤ 10 rows), `## To Do's` (from structure 21: the
  **This project** view embedded; from structure 22 it is its own file,
  `![[99-workflow-config/views/Project to dos.base#This project]]`, so the To Do's
  table does not list it (at 21, `![[65-to-dos/To Dos.base#This project]]`)
  — the project's open to-dos, the owner's first, then somebody else's, then
  nobody's, each soonest deadline first, with Status, Assignee and Due
  editable in place; Obsidian draws it and the line holds no data, so an edit
  there lands in the to-do note and a rewrite of the card loses nothing),
  `## Recent decisions` and `## Recent meetings` (Dataview, `LIMIT 10`; decisions
  above meetings from structure 21), and
  `## Background` — folded callouts for ❓ Open questions, ⏳ Pending, Watch
  list and Context. (Structures 19 and 20 had To Do's as a folded, read-only
  Dataview callout under Background instead.) A trailing
  `## Notes` section, if the owner adds one, is the single human area and
  is preserved verbatim.
- **Edges:** `parent` (project slug) · `stakeholders[]` (person slugs).
- **`stakeholders[]` is the one list of who is on the project** (structure
  23). A person's `projects` is a copy derived from it, never a second
  source. Written by `project stakeholder add` / `remove`, by
  `project role set` (it adds the holder), by the Projects and People
  workbooks of `/update-tables`, and by the evening run, which adds the
  attendees of each confirmed meeting on the project (never the vault owner,
  never a `type: note` capture, never someone without a person note) and
  every role holder.
  New people are appended in the order added. A person the owner removes is
  **remembered** with the date: an older meeting does not put them back, a
  newer one does (and the memory is cleared). A role holder cannot be
  removed until the role is cleared. The project's `owner` is not added. The
  removals live in `99-workflow-config/sync-state/project-people.json`
  (machine state; never edit it). None of these writes moves `last-updated`.
- **Depth:** at most **four levels** (a project, its sub-projects, their
  sub-projects, and theirs). The depth is fixed; there is no stored path or level.
  Nothing refuses a shallower tree, and a responsibility can have a parent
  and sub-projects just like a project. A sub-project stays within its entity: its `entity` is the
  parent project's entity or any entity under the same top-level entity.
- **Auto-maintained:** `meetings-7d`, `meetings-30d`, `key-people`,
  `state-updated`.
  **Index extras:** `next-milestone`, `next-milestone-date`.
- `entity` is a slug string joining to an Entity's `slug` (and folder name).
- `keywords` — optional list of strings (project codes, nicknames, client terms) the message feed routes on; added by `project keywords add`, never by hand.
- **`role-<slug>` — roles on a project** (vault-defined, so not listed in the block above): for each role the owner defines in `project-roles` in `99-workflow-config/config.json` (a `slug`, a `name` and a cardinality of `one` or `many`; none ship by default), a project may carry `role-<slug>` — a person slug for a `one` role, a list of person slugs for a `many` role. Written by `project role set` / `project role clear` (directly, or through the role columns of the Projects workbook and the Project roles column of the People workbook in `/update-tables`), which check that every person has a note and that a `one` role has one holder. **Every role holder is also in `stakeholders`** (`project role set` adds them; clearing a role never removes anyone from `stakeholders`). A `role-<slug>` whose slug is not in `project-roles` is an unknown field. Roles are *on one project*; `owner` (required, one person) and a person's own `role` and `decision-role` are different things. The Projects table's **Team** column lists every role a project carries.
- **Slug convention: `{entity}-{name-slug}`**, composed by `project scaffold`
  (never re-prefixed when the name already starts with the entity; explicit
  `--slug` overrides). `project-name` stays entity-free — the Projects base
  shows `entity` as its own column — but the slug carries it, so slugs are
  unique across entities and typing one during meeting triage selects entity
  and project in a single gesture.
- Example: `30-projects/acme-industries-operating-model/index.md`
- `stage` — the card's Stage sentence, stored by `project state write`
  (machine-maintained, like `state-updated`); the entity page's Engagements
  shows it (#273).
- `state-updated` is a full ISO timestamp (`YYYY-MM-DDTHH:MM`) written by
  `project touch` alongside `last-updated`. `last-updated` stays the
  human-facing day; `state-updated` is what the evening run's update queue
  compares each meeting's activity moment against — its `date`, or its
  `confirmed-at` stamp when that is later — so a meeting confirmed after
  the state was last written still queues. Projects that predate the field
  fall back to a day-granularity comparison that errs toward queuing until
  their first touch.
- **`project-type` is one axis: timeboxed vs ongoing.** `initiative` is
  bounded work with an end; `area-of-responsibility` is a standing
  responsibility with no end date. Counterparty is deliberately *not*
  encoded here — a project's `entity` joins to an Entity whose `entity-type`
  already says whether the work faces a client, a partner, a supplier, or
  your own business unit. Areas of responsibility sit in the same hierarchy
  as projects and may carry a `parent`.
- **What the owner reads:** `initiative` shows as **Project** and
  `area-of-responsibility` as **Responsibility** — each in its own table (`Projects.base`,
  `Responsibilities.base`), in Start here and every skill that talks to the owner. The stored values do not
  change.

### Person — `50-people/{slug}.md` · Base: `People.base`

```yaml
object: person
required: [person-name, slug]
keys_present: [relationship]
optional: [email, entity, company, role, decision-role, stance, projects, created,
           last-updated, person-updated, meetings-7d, meetings-30d, last-met, messages-7d,
           messages-30d, is-owner]
enums:
  relationship: [colleague, direct-report, external, null]
  decision-role: [sponsor, champion, evaluator, influencer, blocker, null]
  stance: [champion, neutral, blocker, null]
```

- `entity` — the slug of the entity (or team) the person belongs to; that
  entity's page lists them under Stakeholders (#273). Set by `person set`,
  by `/update-tables`, and by `person ensure --entity` when routing knows it
  for certain.
- `company` — legacy free text, kept only where the structure-14 upgrade
  found no single matching entity. Nothing new writes it.
- `role` (the person's job title, the People table's **Job title** column;
  not a role on a project, which is `role-<slug>` on the project), `decision-role` and `stance` are the person's
  stakeholder fields, shown on their entity's page.
- `person-updated` — when the automatic update last read new material naming
  this person (ISO `YYYY-MM-DDTHH:MM`, written by `person touch`). The
  structure-15 upgrade stamps every page, so nothing older is read.
- **`## What I know`** (#273 piece 4) — directly after the `# Name` heading:
  facts about the person. The evening run and on-demand runs append
  `- <YYYY-MM-DD> — <fact> (<source marker>)` lines via `person write
  --automatic`; it never edits or removes a line. A line without a marker is
  the owner's: the owner adds, changes and removes lines on the person page
  (People screen) through `person know add|edit|remove`, which keep a
  changed line's date and marker. Two rules: (1) **it never leaves the vault** — no prep note,
  brief, email or feedback report uses it, and the daily note shows nothing
  from it; (2) **only what was said or mentioned about the person, by anyone** — the
  line names the speaker when it is not the person themselves; never Claude's
  own observation or interpretation. Removing a fact = deleting
  its line. The structure-15 upgrade merged the older `## Notes from
  <entity>` sections into it.
- **`## To discuss`** — the vault owner's private agenda for the next conversation with this person, one task line per point: open `- [ ] <point> [added:: YYYY-MM-DD]`, discussed `- [x] <point> [added:: YYYY-MM-DD] [discussed:: YYYY-MM-DD]`. Written by `to-discuss add|discussed|reopen|remove` (which change that one line and nothing else on the page) or by hand; read by `to-discuss list` and, for a 1:1 meeting (exactly one attendee besides the owner, with a person page), `to-discuss for-meeting`. Reading is forgiving: a plain bullet is an open point, a ticked line without a date is discussed on an unknown day, an indented line belongs to the point above it. Same rule as `## What I know`: **it never leaves the vault** — no prep note, brief, email or feedback report uses it — and it is never read for facts about the person.

- `is-owner: true` marks the vault owner's own person note (structure 18).
  Written by `config write --field owner` and by the to-do harvest, never by
  hand: `To Dos.base` reads it to tell the owner's to-dos ("Mine") from
  other people's, because a Base cannot read `config.json`. At most one note
  carries it.
- `relationship: null` (key present, value empty) = **uncurated** — that is
  what People.base's "Uncurated" view filters on. `keys_present` means the
  key itself must exist even when its value is null.
- `relationship: direct-report` is what places a person in People.base's
  "Direct reports" view. `entity` (which replaces `company`) and `role` are
  expected to be filled for a direct report — the sync creates people with
  `relationship` and `role` empty, so that view stays empty until someone
  curates.
- Optional body convention for direct-report notes: a `## Development`
  section with `### Feedback History` (a dated table) and `### Growth Areas`.
  Nothing in the plugin reads or writes it; it is a place, not a pipeline.
- Auto-created from meeting attendees; enriched manually via People Base.
  The body opens with `# {person-name}` (#258) so the page shows the name,
  not the slug.
- **Auto-maintained** by the evening run's metrics step, from confirmed
  meetings only (never a `type: note` capture): `meetings-7d`,
  `meetings-30d`, `last-met` (ISO date of the latest such meeting the person
  attended; emptied when there is none).
- `projects[]` — **derived** (structure 23): the slugs of the projects whose
  `stakeholders` hold this person, sorted by slug. Rewritten for every
  person by the evening run and by `people mirror`, and for the one person a
  write touches by `project stakeholder add|remove`, `project role set` and
  the workbooks' apply; `project roles sync` and hand edits to a project's
  `stakeholders` in Obsidian reach it at the next evening run. A project's
  `owner` is not counted. Editing it on the note (or in the People workbook)
  is read as an instruction: the evening run adds or removes the person on
  that project, then rewrites the list. An entry may be a slug, a link to the
  project's `index`, or a project name only one project carries; one that
  names no project is dropped with a warning. Below structure 23 it was add-only:
  meetings appended to it and the projects never heard of it.
- `messages-7d`, `messages-30d` are auto-maintained by `sync update-queue` from message logs, next to the meeting counters.
- `email` is stored when the M365 sync (or the message feed) creates the
  person, and filled into an existing note whose `email` is empty; a set
  email is never overwritten.
- `relationship` — the owner sets it, by hand or on the People screen
  (`person set --relationship`); no skill or run ever writes it. `role`,
  `decision-role` and `stance` are written by `person set` (as
  /update-entity uses it) and by the structure-14 upgrade; the People
  workbook of /update-tables has no stance or decision-role column (#335). `last-updated` moves only when a writer touches the page (creation,
  What I know) and is not a recency signal; sort on `last-met` for that.
- Example: `50-people/jordan-reyes.md`

### Decision — `30-projects/{slug}/decisions/YYYY-MM-DD-{title}.md` · Base: `Decisions.base`

```yaml
object: decision
required: [type, date, status, summary]
optional: [supersedes, source, archived, proposed-supersedes]
keys_present: [reviewed, project]
enums:
  type: [decision]
  status: [active, superseded, withdrawn]
```

- **Edges:** `supersedes` (`[[decision]]` / null) · `source` (`[[meeting]]` / `[[message log]]` / `[[session]]` / `[[owner note]]`).
- Never deleted — status flips only. Supersession is a wikilink edge.
- `archived: true` is the owner's **Dismiss** tick (#247): the capture was
  not a real decision. Same field and meaning as on a meeting; the file
  stays. A dismissed decision leaves `Decisions.base`'s *To review* and
  *Active* views and the project page's Recent decisions, shows as
  *Dismissed* in *All*, is never a project's defining decision and is never
  superseded. `decision list` still returns it, flagged `dismissed`, so the
  evening run's dedup does not capture it again. It is not `withdrawn`: a
  withdrawn decision was real and later reversed. A dismissed decision that
  had superseded another made no real replacement, so that prior flips back
  to `active` with a dated `**Restored** —` footer (`decision review
  --dismiss` at once; a tick in the table at the evening's
  `reconcile-reviews`).
- `date` is the date the decision was **made**, not the date it was written
  down. It is what orders the decision log.
- `summary` is one full sentence — it is the Decision column in
  `Decisions.base`. The filename carries a *short* kebab label instead, because
  a slug of the summary sentence is a truncated paragraph.
- `reviewed` is the triage marker: `true` when a human validated the note as it
  was written, `false` when it was captured unattended. It is in
  `keys_present`, so the key always exists — `Decisions.base`'s **To review**
  view filters on `reviewed != true`, and a missing key would make that view
  silently incomplete. Same one-click convention as Meeting's `reviewed`, and
  that view carries the checkbox, so the queue is worked where it is read.
- **There is no second status behind the tick.** Nothing gates on a decision's
  review state the way project metrics gate on a meeting's `review_status`, so
  ticking the box *is* the confirmation and no sync step folds it further. The
  asymmetry with Meeting is deliberate, not a missing feature.
- `source` names a note in `20-meetings/`, a message log in `_messages/`, a
  session record in `_messages/sessions/` (a conversation added with `/add`),
  or a note of your own in `80-thoughts-ideas/` (any subfolder). A note title
  may contain spaces and is matched case-insensitively. A decision drawn from an inbox
  transcript, a pasted paragraph or dictation carries no `source`; its
  provenance goes in the **Why** text.
- `project` is the project slug. It is in `keys_present` rather than
  `required` only so a staged decision (below) may carry it empty; a
  decision in `30-projects/<project>/decisions/` always has one, and
  `decision write` refuses a missing project.
- **Staged decisions — `30-projects/_decisions-to-review/`.** A decision
  taken in a meeting is written here by `meeting write` when the meeting is
  filed, `reviewed: false`, `source: "[[meeting]]"`, with the meeting's
  project (empty when the meeting has none, or several). It waits in triage
  with its meeting. `proposed-supersedes` (`"[[decision]]"` / absent) names
  the active decision of that project the meeting said it replaces; it is a
  proposal only, nothing is superseded while it waits. **Keep**
  (`reviewed: true`) and the next evening fold move the note to
  `30-projects/<project>/decisions/` and apply the proposal as the two-sided
  supersession `/log-decision` writes, only if the prior is still active, in
  that project and not later; otherwise the proposal is dropped and named in
  the recap. A kept decision without a project stays here until it gets one.
  **Dismiss** is `archived: true`, as for any decision. The leading
  underscore is not a slug: no `30-projects/*/decisions/` glob and no
  project lookup reads this folder.
- Example: `30-projects/acme-industries-operating-model/decisions/2026-05-20-single-vendor-strategy-adopted.md`

### Decision note template

An H1 carrying the `summary` sentence (#258 — the page's title, since the file
name is a dated kebab label), then three bold markers, not H2 sections — so
this object has no `body_sections`, and the conformance guard checks the
markers instead. One paragraph per marker.

```markdown
---
type: decision
project: acme-industries-operating-model
date: 2026-05-20
status: active
summary: "One sentence stating what was decided, specific enough to be useful without opening the note."
supersedes: "[[2026-03-10-prior-decision-stem]]"
source: "[[20-05-26-vendor-strategy-brainstorm]]"
reviewed: true
---

# One sentence stating what was decided, specific enough to be useful without opening the note.

**Decision** — What was decided.

**Why** — The reasoning, including what was traded away.

**Implications** — What changes as a result: scope, dates, who does what.
```

Quoting `supersedes` and `source` is required, not house style: unquoted,
`[[x]]` is a nested YAML list, and the note's edges stop resolving silently.
Leave `supersedes:` empty (no value) when there is nothing superseded.

### Supersession procedure

A decision is superseded when a later decision **replaces** it — stated in
words, not inferred because two notes look inconsistent. One operation, three
effects, applied together:

1. The **new** note carries `supersedes: "[[{prior-stem}]]"`.
2. The **prior** note's `status` flips `active` → `superseded`. Nothing else in
   its frontmatter changes.
3. The **prior** note gains a footer, appended — never replacing prose:

   `**Superseded** — {YYYY-MM-DD} · replaced by [[{new-stem}]].`

   The date is the new decision's date. The footer exists so a reader of the old
   note can see what replaced it without running a query.

Only an `active` decision can be superseded: `superseded` and `withdrawn`
decisions were not in force, so replacing one is a category error — and in
practice that is what a stale or mistyped stem looks like. A decision also
cannot supersede one dated after it — the edge always points backward in
time. A decision that was reversed rather than replaced is withdrawn instead:
`decision withdraw` flips it to `withdrawn` and adds a dated
`**Withdrawn** —` footer. **Never delete a decision note** — the trace is the
point.

### Entity — `40-entities/{slug}/dossier.md` · Base: `Entities.base`

An entity is any organization the vault owner maintains a working relationship
with: a client, a business unit, a partner, a supplier.

```yaml
object: entity
required: [type, entity-name, slug, status]
optional: [entity-type, industry, owner, parent, colour, created, last-updated,
           entity-updated]
enums:
  status: [prospect, active, dormant]
  entity-type: [client, business-unit, partner, supplier, other]
  type: [entity]
body_sections: [Context, Stakeholders, Relationship History, Meeting Log,
                Sensitivities, Engagements]
```

`entity-updated` — when the automatic update last read new material (ISO
minute, machine-maintained by `entity touch`, #273). `last-updated` is the day
the page last changed.

**`colour` — colour means client.** One of the palette names, lowercase: blue, magenta, teal, brown, violet, rose, sky, olive, indigo, orchid, ocean, sand, plum, mauve, cyan, navy, berry, steel, lavender, ice, mulberry, denim, lilac, slate. None is red, amber or green: those mean status. Only a top-level entity's colour counts. A team shows its top-level entity's colour, a top-level `business-unit` (your own organisation) always shows the neutral slate, and a project or responsibility shows its entity's colour — without an entity, its parent project's, else none. Every client stores its colour, so it never moves when another entity is added, removed or renamed: `entity ensure` stores the next free colour when it creates a top-level entity that is not a business unit, and when a write leaves one top-level without a colour (a team detached from its parent, a business unit made a client) (palette order, slate never handed out); after that it changes only when you pick another with `entity colour set` (palette names only), or with `entity colour clear`, which stores the next free one in its place. An entity with no colour stored (a dossier made by hand) is shown the next free one by the same rule, without it being written. `entity colour resolve` says what any entity, project or responsibility shows and why.

**Teams (#253).** A team or department is an entity with `parent:` — the slug
of the entity it belongs to — usually `entity-type: business-unit`. At most
**four levels** (an entity, its teams, their teams, and theirs), as for projects. The
depth is fixed; there is no stored path or level, and a parent chain that
loops cannot be saved. The team's dossier opens with
`**Part of** [[40-entities/{parent}/dossier|{Parent name}]]` under its title;
the parent's dossier gains a `## Teams` section (a live list of its direct
teams) the first time a team is attached; an ancestor's Stakeholders and
Engagements (grandparent, great-grandparent) list the people and projects of every team beneath it. `## Teams` is
not one of the six managed sections — `read()` returns it under
`extra_sections` and every write preserves it. `Entities.base` groups each
team under its top-level entity. Meeting routing is unchanged: an email domain resolves
to the top-level entity, and a meeting reaches a team through its projects.
Team slug: `{parent}-{team}` (`acme-finance`), and for a team of a team
`acme-finance-payables`; `entity ensure --parent` composes it when `--slug`
is left out. Slugs are capped at 60 characters, so a deep team's slug may
need a shorter `--slug`.

A filled dossier's frontmatter looks like this (an example, not the schema):

```yaml
type: entity
entity-name: "Acme Industries"
slug: acme-industries        # MUST equal the folder name AND the entity: value on projects (join key)
entity-type: client
status: active
industry: "Industrial manufacturing"
owner: jordan-reyes
created: 2026-02-07
last-updated: 2026-04-01
```

### Entity body structure

The body opens with `# {entity-name}` — every dossier file is named
`dossier.md`, so without it the only title Obsidian shows is the word
"dossier" — and then carries exactly the six H2 sections in `body_sections`
above, in that order. `entity ensure` creates it (from /new-project,
/update-entity, /update-tables or setup); `/update-entity` maintains it on
demand, and the evening run, `/sync-recordings` and `/add` update it
automatically — so this is the shared contract, not a per-skill template.

Automatic writes end every item in a source marker, e.g. `(meeting · …)`,
and may replace only items that carry one. An item without a marker is the
owner's and is never replaced; deleting the marker makes an item the
owner's.

| Section | Shape | Merge rule |
|---|---|---|
| `## Context` | `> [!info]+ **Standing context**` callout holding `> - **{Label}:** {fact} — {why it matters}` | Update the bullet with a matching label; otherwise append inside the callout. Maximum 8 bullets; consolidate the least important rather than exceeding it. |
| `## Stakeholders` | Live query: people whose `entity` is this entity or one of its teams (Name · Team · Title · Role in decision · Stance) | Not written. Edit the people (`person set`, People table, `/update-tables`). |
| `## Relationship History` | `- **{YYYY-MM-DD}:** {what happened} — {significance}` | Insert in date order. Never modify or remove an existing entry. |
| `## Meeting Log` | A Dataview index of the entity's meetings, then `### Dynamics` holding `- **{YYYY-MM-DD} — {Topic}:** {the read of the room}` | The table is a query — nothing writes it, and it needs no maintenance. Dynamics bullets are append-only, newest first. Never modify or remove an existing bullet. |
| `## Sensitivities` | `> [!warning]+ **Handle with care**` callout holding `> - **{topic}:** {detail} — {implications}` | Update a matching topic; otherwise append inside the callout. Never remove. |
| `## Engagements` | Live query: projects of this entity or its teams (Project · Status · Where it stands · Next milestone) | Not written. |

Empty sections carry `*No entries yet.*` — replaced on first real entry.

**Two sections are callouts, and that is part of the contract, not styling.**
`## Context` and `## Sensitivities` render as Obsidian callouts so a dossier
carries the same visual weight as a project index, which opens with
`> [!summary] Where it stands` and `> [!info]- **Context**`. The consequence for
writers: every bullet in those two sections is prefixed `> `, and the merge
matches the bullet label *after* stripping that prefix. A bullet appended
without the prefix lands outside the callout and renders as loose text below
a box — which looks like a rendering bug and is really a write-path bug.

**The Meeting Log is a hybrid, deliberately.** The table is the always-current
index; the `### Dynamics` bullets are the only part a human writes. Attendees,
outcomes and follow-ups are *not* duplicated here — they live in the meeting
note's own `## Notes` and `## To Do's`, and a copy in the dossier goes
stale the moment the note is corrected. "Dynamics" is the read of the room
("exploratory throughout; no commitment asked for or offered"), which is
synthesis no query can reproduce, so it is the one thing worth keeping.

The table selects `FROM "20-meetings"` and joins on
`WHERE econtains(entities, this.slug)`, showing Date · Subject · Projects,
newest first. The query text itself is not reproduced here — `entity.py`
emits it and every dossier carries a copy, so a second copy in prose would
be one more thing to keep in sync. A meeting note that predates `entities[]`,
or was written by hand without it, is absent from the table until the field
is added: the query has no other way to reach it. See §Meeting for why the
field exists rather than the join being computed from `projects[]`.

A person's **`decision-role`** vocabulary: sponsor · champion · evaluator ·
influencer · blocker. **`stance`** vocabulary: champion · neutral · blocker.

**Unvalidated marking.** Content that was generated rather than confirmed by
a human carries `<!-- unvalidated -->` directly under its section header, and
the file carries a top banner:

```
> [!unvalidated] Generated context — verify before relying on details.
```

When a human supplies content for a section, drop that section's marker. When
the last marker goes, drop the banner. This is the vault's "be epistemically
honest" rule made mechanical; keep it even where no skill currently generates
context, because `/setup-my-brain` will.

- `slug` MUST equal the folder name AND the `entity:` value on its projects —
  it is the join key.
- Dates written **unquoted ISO** (`2026-02-07`) — quoted dates silently break
  Bases/Dataview date handling. This convention applies to every object type.
- Per-entity project lists are the dossier's live `## Engagements` query.

### Daily note — `60-daily-notes/{YYYY-MM-DD}.md` · `Daily notes.base`

One note per working day, written the evening before by `/evening-sync`,
jotted in by hand during the day, harvested (read-only) that evening. It is
the day's canvas and its archive — deliberately the thinnest object type.

```yaml
object: daily-note
required: [date, type]
optional: []
enums:
  type: [daily-note]
body_sections: [Recap, Meetings, Notes]
```

- `date` is an unquoted ISO date and MUST equal the filename stem.
- **Machine regions are marker-fenced.** Inside the body, machine-written
  content sits between `<!-- evening-sync:{region}:begin -->` and
  `<!-- evening-sync:{region}:end -->` markers — one `recap` region under
  `## Recap`, one `prep` region per meeting under `## Meetings` (or a single
  prep region carrying `*No meetings scheduled.*` on an empty calendar).
  `daily-note write` regenerates marked regions wholesale on any re-run and
  is forbidden from touching a byte outside them. One writer class per
  region.
- **Review block**: a fresh note opens with `> [!review] Waiting for you`,
  above `## Recap` — the embedded Meetings and Decisions `To review`
  views (the Meetings one was named `Triage` before #240), written once at creation, collapsed by the CSS snippet
  when both are empty. It is not a region and holds no state.
- **Everything outside the markers is human territory**: jotting bullets
  under each meeting heading, `## Notes` (called `## End of day` on notes before structure 11; both are read), anything else. The evening
  harvest reads jottings as input and never edits them. The one thing it
  routes is a to-do: each new `- [ ]` line becomes a To-do note (below);
  the line itself stays as written.
- **Recap v2 is rendered from fields**: `[!glance]` (first line computed by
  the CLI: meeting count, window, theme and decision counts; then 1–4
  labelled headlines and the entities touched), folded `[!theme]-` callouts
  (≤ 4, headline ≤ 12 words, body ≤ 80), a Project pulse table with a
  🔴/🟠/🟢/⚪ signal per project, Decisions logged as `[[stem|summary]]`,
  `[!hot] Watch` (content risks only), folded `[!quote]- Carried forward`
  and folded `[!sync]- Sync notes` (mechanics: duplicates, fetch errors,
  refusals, SELF-CHECK lines). A `[!warning] Catch-up note` callout is the
  CLI's; one supplied in a payload is stripped. The CLI also adds one Sync
  notes line while a vault update is waiting (`migrate status` has pending
  steps), so a vault left behind the plugin is visible in its own recap.
- **The review block embeds the vault's own Meetings view**: `To review`, or
  `Triage` in a vault whose Meetings.base has not been refreshed since #240,
  so a not-yet-upgraded vault never shows a broken embed.
- **Meeting blocks v2**: `### {HH:MM} — {Subject}[ · [[40-entities/{slug}/dossier|{Entity name}]]]`,
  then `#### Prep` holding the prep region (three lines: **Attendees**,
  **Last meeting**, **Context**), then `#### Your notes` (`- `) and
  `#### To Do's` (`- [ ] `) — `#### Your actions` on notes written
  before 0.13.10, `#### Notes`/`#### Actions` before 0.12.11; the reader
  finds them by position, so every form reads. Both lists are written once at creation and never
  regenerated; the harvest returns them separately, to-dos with done state.
- **A meeting's notes may be a page** (see Your note, below): text boxes, shapes,
  tables and arrows the plugin's Daily note page places on the meeting card,
  kept as `<!-- page:` position lines under `#### Your notes`. The evening run
  reads their reading form: the text of each box and table, each arrow as
  `A → B`, never the position lines. To-dos still come only from `#### To Do's`.
- **A meeting added by hand** (the Daily note's Add meeting, `meeting add`) is a block of the
  same shape with its `#### Prep` outside the markers: `**Attendees** — [[50-people/…]]` and
  `**Meeting note** — [[20-meetings/{stem}|{Subject}]]`. A re-run never touches it, and the harvest
  reads it like any meeting. Its Meeting note is `source: manual`, `calendar_match: false`,
  `recording-duration: 0`, `needs-review`, with at least one attendee.
- **Identity links are path links.** Entities and projects are folders, and
  Obsidian resolves `[[name]]` by file name only, so writers emit
  `[[40-entities/{slug}/dossier|{Name}]]` / `[[30-projects/{slug}/index|{Name}]]`;
  the CLI normalises a bare `[[slug]]` to that form.
- A note is never deleted or rewritten by a later day's run. Times are the
  vault owner's local timezone.

A day in the life of a daily note:

```markdown
### 10:00 — 1:1 — Jordan Vance · [[nordbridge-components]]
<!-- evening-sync:prep:begin -->
**Attendees:** Jordan Vance · **Last meeting:** 2026-03-02 — intro call · **Context:** …
<!-- evening-sync:prep:end -->
- proposal on track for September submission   ← hand jotting, untouchable
```

### Your note — `80-thoughts-ideas/**.md` · Base: `Thoughts and ideas.base`

The owner's own writing. Not an object the vault creates; the run only reads
it when asked.

No schema block: every field is optional and the vault never validates these
notes, so nothing compiles from this section. The fields it reads and writes:

- `include` (checkbox) — the owner's request to read the note tonight.
- `absorbed` (ISO date) — stamped by the evening run when it read the note;
  `include` is unticked in the same write.
- `projects` (project slugs) — set by the owner, or by the run when empty;
  never overwritten.
- `people` (person slugs) — the people the note is about: set by the owner,
  or by the run when empty (people who have a page, never the owner); never
  overwritten. The run adds what the note says about them to their page's
  `## What I know`, marked `(note · <note title>)`.
- `entities` (entity slugs — the folder names under `40-entities/`) — the
  organisations or teams the note is about, next to the ones its projects
  already reach: set by the owner, or by the run when empty (entities with a
  dossier); never overwritten. The run reads the note into each linked
  prospect or active entity's dossier, marked `(note · <note title>)`.
  Responsibilities need no field of their own: they are projects.
- The body is never edited, and the note is never moved or deleted.

#### A note as a page

A note written in the plugin is a **page**: text boxes, shapes and tables
placed anywhere, joined by arrows. It stays Markdown. Text before the first
position line is the top box; every other item sits between a position line
and an end line, and arrows come last:

```markdown
What you typed first: the top box.

<!-- page:box id=b1 x=480 y=40 w=320 -->
A box placed on the right
<!-- page:end -->

<!-- page:shape id=s1 x=120 y=260 color=teal -->
A coloured shape
<!-- page:end -->

<!-- page:arrow from=b1 to=s1 route=elbow label="why" -->
```

- Kinds are `box`, `shape` and `table` (a Markdown table inside); `x`, `y`,
  `w`, `h` are page pixels, `color` one of grey, red, orange, yellow, green,
  teal, blue, purple. The file lists items top to bottom, then left to right.
- An arrow may say how it is drawn: `route` is `straight` (the default),
  `elbow` (right angles) or `curved`; `heads` is `end` (the default: one head
  at `to`), `both` or `none`. A default is never written; an unknown value
  reads as the default. Attributes are written in the order `from to route
  heads label`.
- A note without position lines is a page of one box: nothing is converted
  until it is edited on the page, and it reads exactly as written.
- The evening run reads the **reading form**: the text of each item in file
  order, each table as a table, each arrow as `A → B (label)` (`A ↔ B` with
  heads at both ends, `A — B` with none). The position
  lines never reach it, and the length limit on a note counts the reading form.
- A position line the plugin does not know is kept as it is, at the end.

### To-do — `65-to-dos/{YYYY-MM-DD}-{slug}.md` · Base: `To Dos.base`

Something the owner has to do, followed up in the To Do's table: open ones
grouped by project, soonest deadline first (#257). The owner only ever sees
"to do"; the CLI group that writes them is `to-dos` (`actions` before structure
18; the old name still works).

```yaml
object: to-do
required: [type]
optional: [to-do, project, due, source, source-line, created, assignee, assignee-as-written,
           status, note-closed, reviewed]
keys_present: [done]
enums:
  type: [to-do]
  status: [todo, waiting, done, dropped, discarded]
```

- **Three ways in, one format.** The evening run turns each new `- [ ]` line
  in a daily note into a to-do note (`to-dos harvest` → `to-dos create`);
  **New** in a to-do table opens the to-do window of the `sb-select` plugin,
  which writes the note as `to-dos create` does (the owner's, no `source`);
  a session makes one when the owner asks.
- **One open to-do per words.** Whichever way it came in, an open to-do
  blocks another with the same words (case and spacing aside; a note without
  `to-do` counts by its file name). A session's to-do matches any open one; a
  daily-note or meeting line matches an open one that has no `source`. When
  that line is in a daily note, the run writes its `source` and `source-line`
  onto the open to-do, so ticking the line closes it. A closed to-do blocks
  nothing: the same words later are a new to-do.
- `to-do` is the to-do as the owner wrote it, quoted — the To do column.
  The owner can change it in the to-do window (click the to-do in a table
  or on the Kanban), or in place on the To do's page (`to-dos set`, which
  refuses empty words and words another open to-do already says). A note made with Obsidian's own **New** (without the
  plugin) has none; the table shows its file name instead. Changing it on a
  note with `source` but no `source-line` first stores the id of the old
  words as `source-line`, so the run still knows the line.
- `project` is one active project slug, or empty. The run fills it when the
  meeting's entity has a single active project or the text names one, and
  otherwise leaves it for the owner. `To Dos.base` groups on the project's
  name, "Backlog" when empty.
- `due` is an unquoted ISO date, or empty. The run copies the deadline phrase
  from the owner's words and the CLI resolves it against the daily note's
  date (`dates.resolve_due`: ISO, `14/10[/2026]`, weekday names in English,
  Dutch and French, today, tomorrow, `in 3 days`/`in 2 weeks`, `next week`,
  `next friday`); a phrase it cannot read stays empty. A bare weekday is the
  next such day after the note's date; `next <weekday>` is that day in the
  following Monday-to-Sunday week, and `next week` is the Monday of it.
- `status` is the state, and **the only source of truth for it**: `todo`,
  `waiting` (open) and `done`, `dropped`, `discarded` (closed). The owner
  changes it in the To Do's table. (Before structure 20 there was also `doing`;
  it meant the same as `todo`, and the upgrade made those notes `todo`.) `dropped` is a real to-do the owner
  gave up; `discarded` ("Not a to-do") is something the vault wrote that was
  never one, so the two can be told apart. Either way the note stays: the run
  never records the same line twice, and deleting the note would bring the
  to-do back. A note without a status (made with **New**, or written before
  structure 16) shows an empty Status in **Open** and counts as open (`done: true`
  reads as done); from structure 18 the run no longer fills the field in.
- `done` is derived from `status` and kept for older queries and
  `keys_present`: `true` exactly when `status` is `done`, so a `dropped`
  to-do has `done: false` and never counts as finished work. Only `to-dos
  harvest` writes it. A `done` ticked by hand on a note whose `status` still
  says `todo` is put back by the next run (it lists the note under
  `reconciled`): change `status`, not the checkbox.
- `assignee` is a person slug (a note in `50-people/`). **The owner's own
  to-dos carry the owner's slug** (structure 18; before it they were left
  empty), so "Mine" is the owner's slug and an **empty `assignee` means
  nobody was named** — a triage case the owner resolves in the **Triage**
  view. The table shows the slug for now.
- `assignee-as-written` is the name as the line wrote it (`Jordan`, a speaker
  label, a first name the vault could not place), kept when it is not enough
  to assign the to-do, so it can be resolved later. Written when the run makes
  the to-do; changing `assignee` does not need it.
- `note-closed` is the ISO date the run closed this to-do because its line was
  ticked in a daily note. **The tick closes a to-do once:** the run closes a
  to-do from a tick only while it is open and has no `note-closed`; after
  that the table is the only way to change its state, so a ticked line never
  re-closes a re-opened to-do. **The vault never re-opens a to-do** — only the
  owner does, by changing `status`.
- `source` is `[[YYYY-MM-DD]]`, the daily note the line came from, or
  `[[<meeting stem>]]`, the confirmed meeting whose `## To Do's` bullet it
  was; absent on a to-do made with New or in a session. `source` plus `to-do`
  is the identity the run uses to never record the same item twice. One action
  can also arrive twice, once typed in a daily note and once extracted from the
  meeting: an item whose words match a to-do from the other kind of source
  within 7 days of the meeting is skipped, and the daily-note line wins.
- `source-line` is a short id of the line's words as first written, set with
  `source` when the run makes the to-do. The run matches on `source` plus
  `source-line`, so editing `to-do` in the table never makes the next run
  record the line again, and a tick still closes the edited to-do. A to-do
  without it (made before this field) is matched by `source` plus its current
  `to-do` words. Nothing else writes it; leave it as it is.
- **Meeting to-dos** (structure 16): a meeting note's bullets under
  `## To Do's` (`## Action Items` on notes written before structure 18; both
  are read) become to-dos with `assignee` set to the person named. From
  structure 18 every bullet is recorded: a bullet that names nobody, or
  somebody the vault cannot place (a speaker label, a first name two people
  share), is **unassigned** (empty `assignee`, the name in
  `assignee-as-written`). A name is `Name: text`, `Name — text` or `Name -
  text`, with the name a person's name, slug or a first name only one person
  has; `**Name** — text` is a name even when unknown. A line typed in a daily
  note follows the same rule, but a line with no name there is the owner's.
  A bullet ticked (`[x]`) or marked done (`DONE`, `afgewerkt`, `terminé`, ✅,
  or a lower-case marker set off as `— done` or `(done)`) is recorded with
  `status: done`, its `to-do` without the marker. In a daily note a line
  marked that way closes its to-do as a tick does.
  Only `confirmed` meetings inside the harvest window are read. A new meeting
  note puts under `## To Do's` only the lines `to-dos.from-meetings` lets in
  (`mine`: the owner's; `off`: none) and the rest under
  `## Agreed in the meeting`, which is never read as to-dos; the setting is
  still applied again at the harvest.
- `reviewed` is the triage marker for a to-do the run pulled out of a meeting,
  with the meaning it has on meetings and decisions: `true` once a person
  looked at it, `false` while it waits. `to-dos create` writes `reviewed:
  false` on every meeting-sourced to-do; `to-dos set` accepts `reviewed`
  (true or false), and the Home page's **To do's to triage** panel writes
  `true` with Keep. A meeting-sourced to-do without the key (written before
  this field) counts as unreviewed; a to-do from a daily note or a session
  has no key and is in the queue only while it has no `assignee` and an
  `assignee-as-written` (a name nobody in `50-people/` has). The queue holds
  open, unreviewed to-dos of those two kinds, a meeting one whoever it is
  for; `To Dos.base`'s **Triage** view is the same queue.
  Optional, so no migration adds it.
- `created` is the ISO date the note was written. The body is the owner's;
  nothing writes it. A to-do note is never deleted by the vault.
- Example: `65-to-dos/2026-10-07-send-the-revised-proposal-to-jordan.md`

### Message log — `_messages/{YYYY-MM-DD}-messages.md` · no Base

```yaml
object: message-log
required: [type, date, updated-at]
keys_present: [projects, people, messages-read]
optional: [projects-weak, entities, window-from, window-to, skipped,
           at-limit, gaps]
enums:
  type: [message-log]
```

- One per calendar day of mail and Teams chat, written only by
  `messages write`. Machine material: hidden from the file list and search;
  sessions and the evening run read it, the owner meets it only through a
  "from mail" link.
- `projects[]` holds every linked project; `projects-weak[]` the subset that
  never queues a project-state update. `people[]` and `entities[]` follow the
  Meeting pattern.
- `projects`, `people` and `messages-read` are `keys_present`: the keys must
  exist, but `[]` and `0` are legitimate on a quiet day.
- The body is rendered from the `%% log-data … %%` block at its end; never
  edit either by hand.
- **Update-queue exception:** a log counts as project activity without a
  review tick (strong links only), unlike meetings.

## 2. Relationship graph

- `Meeting —projects[]→ Project`
- `Meeting —attendees[]→ Person`
- `Meeting —entities[]→ Entity`
- `Project —entity→ Entity`
- `Project —stakeholders[]→ Person` (the source of who is on a project; `Person —projects[]` is its derived copy)
- `Project —role-<slug>→ Person` (every holder is also in `stakeholders[]`)
- `Decision —project→ Project`
- `Decision —source→ Meeting`
- `Decision —source→ Message log`
- `Decision —source→ Session` (a conversation added with `/add`, in `_messages/sessions/`)
- `Decision —source→ Owner note`
- `Decision —supersedes→ Decision`
- `To-do —project→ Project`
- `To-do —source→ Daily note`
- `To-do —source→ Meeting`
- `To-do —assignee→ Person`
- `Message log —projects[]→ Project`
- `Message log —people[]→ Person`
