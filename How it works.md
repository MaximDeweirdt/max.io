---
type: note
---

The detail behind [[Start here]]. Nothing here is needed day to day.

## Reviewing

A meeting arrives **To review** because something about it was inferred rather than known — a name matched by guess, a calendar entry matched loosely, an email routed to a project by its sender's domain. Per row, tick **Keep** once it looks right, or **Dismiss** if it is noise (a bad recording, something that was not really a meeting). A dismissed row leaves the other views and shows under **Dismissed**, where unticking Dismiss brings it back; the file stays. Keep is the signal that a row can be trusted; nothing else sets it.

To fix a wrong project or person on a meeting, type the right one in its **Projects** or **Attendees** cell in *To review*. Those cells take the short code — `acme-industries-operating-model`, `jordan-reyes` — that you see in the note's properties; every other table shows names.

A row of type **Note** is a capture rather than a meeting: a forwarded email or a voice memo worth keeping. Its **Calendar match** box is never ticked, because no calendar was consulted.

A decision is **To review** when it was captured during the evening run rather than logged by you. Tick **Keep** once you have read it, or **Dismiss** if it was not really a decision. A decision is never deleted; one that a later decision replaces shows as **Replaced** — and if you dismiss the one that replaced it, it is back in force that evening.

## To Do's

Write what you have to do under **To Do's** on the day's note, or as a `- [ ]` line anywhere on it. That evening each new one becomes a row in **To Do's**, grouped by project, soonest deadline first. The project is filled in when the meeting or your words make it clear, and the deadline when you wrote one ("Friday", "14/10", "tomorrow"); otherwise they stay empty for you to fill in on the row. **New** in the To Do's table opens a window where you type the to do and pick its deadline, project and owner; or just ask. Click a to do in the table to change its words, Status, deadline, project or Assignee in the same window (Ctrl-click opens the note).

Every to do has a **Status** — *todo*, *waiting*, *done*, *dropped* or *Not a to-do* — and an **Assignee**: your own carry your name, and you pick someone from your people when it is theirs. There are five views (each project page shows its own to do's in the same way, in its **To Do's** section). **Triage** holds what waits for a look, the same list as **To do's to triage** on Home: the to do's pulled out of your meetings, whoever they are for, and the ones you wrote with a name your people do not have (Keep on Home takes one out, and so does *Not a to-do*), **Mine** yours, **Open** everything that is still open, whoever owns it, grouped by project (one with no Status simply shows an empty Status), **Done** everything that is closed, and **Kanban** puts them on a board (below). Change the Status in the table as things move; *done*, *dropped* and *Not a to-do* all move the row to **Done**. *Dropped* is a real to do you gave up, and *Not a to-do* is for a line the run turned into one by mistake. Never delete the note: the run would make it again.

**Kanban** shows everybody's to do's as cards in five columns: **Backlog** (no deadline, or one further out), **This week** (due in the next five working days), **Today** (due today, or late), **Waiting** (Status *waiting*, whatever the deadline) and **Done** (done in the last 7 days). *Dropped* and *Not a to-do* are not on it. Drag a card to move it: to **Today** sets today as its deadline, to **This week** asks which day, to **Backlog** clears the deadline, to **Waiting** or **Done** sets the Status, and out of Waiting or Done sets it back to *todo*. Click a card to change its words, Status, deadline, project or Assignee in one window, or to open the note. Every card says whose it is (**Me** for yours).

The Status is the one you change: the evening run makes the tick box follow it, so a box you tick by hand while the Status still says *todo* is undone that evening. Ticking the line on the day's note still works, once, from the next evening; after that the table decides, and you re-open a to do by changing its Status.

Each project page lists that project's open to do's under **To Do's**, right below **Coming up**: yours first, then other people's, then nobody's, each soonest deadline first. It is the same table, so change a Status, an Assignee or a deadline right there; a closed one leaves the list at once.

The **To Do's** at the end of your meeting notes become to do's as soon as the recording is synced, and wait in triage with the meeting, next to the decisions taken in it: Keep or Dismiss there settles the meeting and all of it at once, so a meeting passes triage only once. They are made for the person named at the start of the line (`Jordan: send the deck`). A line without a name, or with a name your people do not have, becomes a to do nobody owns yet. Every one of them waits in **Triage**, and on Home, until you Keep it, someone else's too. A line you write yourself on a day's note is yours unless it starts with a person's name; one that starts with a name your people do not have waits in **Triage** too.

## Projects and responsibilities

A **project** is work with an end. A **responsibility** is something that stays yours, with no end date. Projects are in the **Projects** table, responsibilities in the **Responsibilities** table.

## Pages that keep themselves up to date

Every evening, and right after `/sync-recordings` or `/add`, the assistant updates the pages the new material touches:

- **Project pages** (active projects only) — where it stands, what is coming up, its to do's, then recent decisions and meetings. The project's **To Do's** list is live: it is never rewritten, and what you change in it stays. Your **Notes** at the end of the page are never changed.
- **Entity pages** (active and prospect entities; big events of a team also reach its parent entities) — the relationship history, the dynamics, the context and the sensitivities. The people and projects on an entity page are live lists: change a person's entity or a project's status on that person or project, and the entity page follows.
- **People pages** — under **What I know**, facts said or mentioned about a person, by them or by someone else, in a meeting, in mail and Teams, or in a note of yours ticked **Include**. Each line is dated and says where it came from. These facts never leave the vault and never appear in the daily note.

Only meetings you ticked **Keep** are read. Telling `/add` something about a person or an entity writes it straight onto that page after your OK; the project, entity and people updates above run for a meeting, note or conversation. A person's job title and stance (their entity and email are filled in from a meeting only when empty, and never overwritten), a project's owner and status, and an entity's status, type, owner and parent are never filled in for you: set them in the table, with `/update-tables` (a person's stance not), or by asking.

Who is on a project is kept on the project, in its **Stakeholders**. The people at a meeting you kept are added to its projects (never you), and everyone who holds a role on a project is on it. A person's **Projects** is a copy of that, rewritten every evening: add or remove a project there, or a person in a project's Stakeholders, and the other side follows. Someone you take off a project stays off; only a newer meeting with them on it puts them back.

A line the assistant wrote ends with where it came from, in brackets. A line without that is yours and is never replaced; delete the bracket to make a line yours, or delete the line to remove it.

## Asking for things

You never need a command, but each request has one, in case you'd rather type it.

| When you want to… | Command |
|---|---|
| pull in new recordings or transcripts | `/sync-recordings` |
| add one thing now — pasted text, a file, or this conversation | `/add` |
| fill in the People, Projects or Entities table in Excel | `/update-tables` |
| start or stop reading your mail and Teams, or skip someone | `/sync-messages` |
| write down a decision that was just made | `/log-decision` |
| start a project or a responsibility | `/new-project` |
| record what you know about a company or team | `/update-entity` |
| write tomorrow's note now | `/evening-sync` |
| tell delaware something is broken | `/report-feedback` |
| a numbers-only health check of the vault | `/health-check` |

## Privacy

Only two commands talk to delaware: `/report-feedback` and `/health-check`. Between them they carry version numbers, which command was involved, what went wrong, and counts — never a name, never a line of your notes — and never without your yes on the exact text. `/health-check` is worth running weekly in the first month; it offers to send its numbers and takes no for an answer. `95-private` is read by nothing at all.

## Where things live

- `10-inbox` — **Input**: drop files here; the evening run picks them up.
- `20-meetings` · `30-projects` · `40-entities` · `50-people` — the notes behind the tables.
- `60-daily-notes` — one note per day. Write anything under **Notes** on today's note; it is read that evening.
- `65-to-dos` — one note per to do, behind the **To Do's** table.
- `70-resources` · `80-thoughts-ideas` — reference material and your own notes. Tick **Include** on a note and the evening run reads it into your projects and the pages of the people and entities it names; the note stays where it is.
- `90-archive` — finished, kept.
- `95-private` — never read by any command. Yours alone.
- `99-workflow-config` and `claude` — how the assistant works: who you are, how you like things written, and its own machinery. Hidden from the file list to keep it tidy; search finds them. Worth editing when something reads wrong.

If something reads wrong, say so.
