# Vault Instructions

## What This Vault Is

An Obsidian-based second brain for one vault owner. Claude runs capture and
processing (transcripts, voice memos, dossiers, briefs) and is the working
interface to everything in here; the vault owner consumes briefs, asks
questions, and browses.

## Golden Rules

1. **Understand before acting** — when context is missing, ask; don't fill
   gaps with guesses. Exception: trivial fixes.
2. **Human in the loop** — nothing generated here goes to external parties
   without the vault owner's explicit review.
3. **Be epistemically honest** — state what you know, what you infer, and
   what you guess. Never present a guess as a fact.
4. **Build on what exists** — check for existing notes, dossiers, and prior
   work before creating anything new.
5. **One file, one purpose** — never create files "just in case."

## Vault Structure

| Folder | Holds |
|---|---|
| `10-inbox/` | Input: unprocessed capture — transcripts, voice memos, forwarded emails. See its README |
| `20-meetings/` | Meeting notes (one file per meeting) |
| `30-projects/{slug}/` | Projects and initiatives — `index.md` hub + `decisions/` log |
| `40-entities/{slug}/` | Dossiers on organizations you work with — `dossier.md` per entity |
| `50-people/` | People you work with — one note per person |
| `60-daily-notes/` | Daily canvas; each day's note is written the evening before |
| `65-to-dos/` | To do's — one note per to do, worked in the To Do's table |
| `70-resources/` | Guides, source material, attachments |
| `80-thoughts-ideas/` | The owner's own notes; read by the evening run when ticked `include` |
| `90-archive/` | Completed and historical items |
| `95-private/` | Vault owner's private notes — never read by any skill |
| `99-workflow-config/` | Context portfolio, object model reference, lessons log; `views/My views/` is the owner's own |
| `claude/` | Vault-local Claude Code home — `.claude` symlinks here; hidden from Obsidian's file list |
| `_heavy-assets/` | Generated binaries (.pptx/.xlsx/.pdf/…) |
| `_messages/` | Mail and Teams message logs — machine material for Claude, hidden; you never need to open them |

## Object Model

Eight object types: **Meeting · Project · Person · Decision · Entity · Daily note · To-do · Message log**.
Relationships live in YAML frontmatter (wikilinks and slug joins), not folder
hierarchy; curation happens in the `.base` views, not by browsing folders.
The authoritative schemas, enums, and join keys are in
`99-workflow-config/reference/ontology.md` — consult it before writing any
object frontmatter.

## Key Patterns

### Slugs

Lowercase, hyphenated: `acme-industries`, `jordan-reyes`. An entity's slug
MUST equal its folder name AND the `entity:` value on its projects — it is
the join key.

### Decision Notes

Each material decision on a project is an atomic note at
`30-projects/{slug}/decisions/YYYY-MM-DD-{kebab-title}.md`. Body:
`**Decision** — / **Why** — / **Implications**`. **Never delete a decision** —
status flips only (`active` → `superseded` / `withdrawn`). The trace is
permanent.

Superseding is one operation with two sides: `supersedes: "[[prior]]"` on the
new note **and** `status: superseded` on the prior one, which also gains a
`**Superseded** —` footer pointing forward. `/log-decision` does both; doing one
by hand leaves a half-edge.

`reviewed` says whether a human validated the note (`true`) or it was captured
unattended overnight (`false`). Decisions.base's **To review** view is the
queue; tick **Keep** there once you have read one, or **Dismiss** when the
capture was not a real decision (`archived: true`; the file stays, and it is
never captured again).

### To Do's

Every to do the owner writes as `- [ ]` in a daily note becomes a note in
`65-to-dos/` at the evening run, with the project and deadline filled in
where the run can tell, and empty where it cannot. The **To Do's** table
shows the open ones per project, soonest deadline first; ticking **Done**
there closes one. Call them "to do's" to the owner, never "actions". A to do
the run made that is not one is not deleted (the run would make it again):
set its **Status** to **Not a to-do** in the table; **Dropped**
is for a real to do the owner gave up. A to do nobody was named for is
**unassigned**. The **Triage** view and the Home page's **To do's to triage**
are one queue: a to do pulled out of a meeting, whoever it is for,
waits there until the owner keeps it (`reviewed: true`); so does a daily-note
line led by a name that is not in `50-people/`. One with no project is under
**Backlog**.

A meeting's `## To Do's` lines become to do's too, when the sync files the
meeting, as far as `to-dos.from-meetings` in `config.json` lets them: `all` (every line), `mine`
(only the owner's own) or `off` (none). The sync writes only those lines under
`## To Do's`; the others go under `## Agreed in the meeting`, which is there to
read and never becomes to do's, so the owner need not correct or delete them
(a note written before this keeps every line under `## To Do's`). When the owner asks to change that ("only my to do's from meetings",
"stop making to do's from meetings"), run `config write --vault <vault> --field
to-dos.from-meetings --value <all|mine|off>` and say what it now does. Those
to do's, and the decisions taken in the meeting, wait in triage with the
meeting, so it passes triage once: keeping or dismissing them there settles
them, and dismissing the meeting dismisses the ones still waiting. The evening
run never makes them again. (A meeting filed before this has its lines made
into to do's by the evening run once it is kept, and lines the owner deletes
from it before then never become to do's.)

When the owner asks you to add a to do in a session, never write the file
yourself. First look for it: run `to-dos list --vault <vault> --open --text
<a key word or two>`. When an open one says the same thing in other words, ask
"same as <that to do>?" and make nothing unless they say it is a different
one. Then put `[{"text": "<the to do>", "project": "<slug or null>", "due":
"<their deadline words or null>"}]` in a scratch JSON file and run
`to-dos create --vault <vault> --items <file>` with the plugin's
`lib/vaultlib/cli.py` (the `$VAULTLIB` every skill uses) — it works out the
date, quotes the fields and skips any open to do with the same words, wherever
it came from. One it skipped comes back under `skipped`: tell the owner it was
already there. Say the deadline back as the date it returns, so they can
correct it.

**Fix a to do from a session.** To see to do's, run `to-dos list --vault <vault>`
(filters `--mine`, `--others`, `--unassigned`, `--no-status`, `--no-project`, `--open`,
`--closed`, `--overdue`, `--project`, `--text`); never open the notes to read them. To change
one, never edit the note: put `[{"to_do": "<stem>", "status": "...", "assignee": "<name or
me>", "project": "<name>", "due": "<date or words>", "to-do": "<new words>"}]` in a scratch
file (only those five can be set; an empty string clears one, but never the words) and run `to-dos set --vault <vault> --rows <file>` for a
dry run. Show the owner what it would change and what it refused, and only then run it again
with `--apply --plan-id <the id it returned>`. A note that changed in between is refused and
a row that no longer matches its `expect` is skipped, so run the dry run again. `to-dos set
--undo` puts the last batch back.

A project page shows its open to do's in a **To Do's** section right after **Coming up**: the
**This project** view (`99-workflow-config/views/Project to dos.base`, not one of the To Do's table's
views), embedded, with the owner's first, then other people's, then nobody's.
Obsidian draws it and the owner edits Status, Assignee and deadline in it, so a change shows there at
once and nothing refreshes it. You cannot see what it shows when you read the page (you only see the
embed line), so to know a project's to do's run `to-dos list --vault <vault> --project <slug> --open`;
the to do notes are the truth.

### Facts about people

A person page's `## What I know` holds what was said or mentioned about
that person, by them or by someone else (the line names who). It never goes into anything meant for someone else — prep
notes, briefs, emails, feedback reports — and the daily note shows nothing
from it. Add a fact by telling Claude (`/add`) or by writing the line
yourself; delete a line to remove it.

A person page's `## To discuss` holds the points you want to raise with that person next time, one task line each (`- [ ] point [added:: date]`, ticked `- [x] … [discussed:: date]` once discussed). It is private, like `## What I know`: it never goes into anything meant for someone else — prep notes, briefs, emails, feedback reports — and Claude never reads it for facts. Points are added, ticked, reopened and removed with `to-discuss` in the vault CLI, or by editing the lines yourself.

### Heavy Assets

Generated binaries (`.pptx`, `.xlsx`, `.pdf`, `.docx`, `.zip`) go to
`_heavy-assets/` with a descriptive, project-prefixed filename — never into
content folders. Add a stub link under `## Deliverables` in the source
project's `index.md`.

## Input Discipline

Unprocessed capture lands in `10-inbox/` and only there. Processing skills
consume from the inbox and write results to the proper object folders. Skill
outputs never land in the inbox.

Processing also empties it: every file the sync handles moves to
`90-archive/inbox/{YYYY-MM}/`, so what remains in `10-inbox/` is exactly
what is still outstanding. A capture that is not a meeting — a forwarded
email, a voice memo — becomes a note with `type: note` in `20-meetings/`,
sharing the one triage queue rather than starting a second one. Anything
that is not a capture at all is parked to the archive rather than filed,
because deciding where reference material belongs is yours, not the
sync's.

The owner's own notes are not capture: they are never moved. Ticking `include` asks the evening run to read one; the run stamps `absorbed: <date>` and unticks it, and never changes the text.

## Extending this vault

The vault is built to be extended without touching what ships. What belongs
to the owner, and is never removed or rewritten by an upgrade or a skill:

- **Fields starting `x-`** on any note (and top-level `x-` keys in
  `config.json`). Never delete, rename, normalise or "clean up" an `x-` field,
  and never write one unless the owner asks. Keep every one exactly as found
  when you edit a note around it.
- **`99-workflow-config/views/My views/`** — the owner's own views and Bases.
  Nothing reads it as a vault object; a Base there filters by folder.
- **`claude/skills/`** — the owner's own skills; it ships empty.
- **Community plugins and sidebar bookmarks** the owner adds in Obsidian. An
  upgrade merges its own changes into `.obsidian/bookmarks.json` and
  `.obsidian/community-plugins.json`: it adds what is new, keeps everything the
  owner added, and does not bring back an entry the owner removed.

The documented fields in `99-workflow-config/reference/ontology.md` are the
vault's public surface: changing or removing one is a versioned change with a
migration, never a silent edit. New optional fields can appear in any version,
so ignore fields you do not know, as the vault ignores yours.

## Feedback to delaware

When a skill breaks, a flow is confusing, or the same friction keeps coming
back, offer: "want me to report this to delaware?" On yes, run
`/report-feedback` with a prefilled draft. Never send anything without the
user's explicit approval of the exact draft.

Every report is scrubbed by a deterministic check before sending: it carries
only the plugin version, structure version, the skill involved, expected vs.
actual behavior, and counts — zero personal or business content, no names,
no note text. The only identifying fact is which deployment it came from.
delaware uses these reports solely to improve the product.

Never read or display files under `99-workflow-config/secrets/` — they are
machine credentials, owned by the CLI.

## Self-Improvement Loop

After any correction or pushback from the vault owner:

1. **Log it** — append the pattern to
   `99-workflow-config/reference/lessons.md` with date, what went wrong, and
   the rule that prevents it.
2. **Apply immediately** — follow the new rule for the rest of the session.
3. **Promote when recurring** — a pattern appearing 2–3 times graduates into
   this file or the relevant context-portfolio file; mark it `[graduated]`.

At session start, scan `lessons.md` for ungraduated patterns relevant to the
task at hand.
