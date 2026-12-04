---
type: note
---

## Your day

1. **Today's note** is written the evening before: a recap, then each meeting today with who's coming and what happened last time. Open it from **Home** or **Daily notes** in the menu; it opens as a page, one card per meeting, where you type your notes and to do's (**Open the note** shows the note itself).
2. **Waiting for you**, at the top, lists meetings and decisions filed without certainty. Tick **Keep** when a row looks right, **Dismiss** when it is noise. Keeping a meeting turns the lines under its **To Do's** into to do's, so open it and delete the ones you don't want first. Want only your own lines from meetings, or none? Tell Claude ("only my to do's from meetings").
3. **During the day**, write under **Your notes**, and what you have to do under **To Do's**: `- [ ] Sam: send the deck Friday`. A name first makes it theirs, no name makes it yours (a name that is not in **People** waits in **Triage**); "Friday" or "14/10" becomes its deadline. A to do with no project waits under **Backlog** in **To Do's**.
4. **Need a meeting in now?** Ask for **`/sync-recordings`**: it fetches new meetings, asks you per meeting — accept, dismiss or change — then updates your project, entity and people pages, with your notes ticked **Include**, and asks about the decisions it found. Mail and Teams, and tomorrow's note, still come in the evening.
5. **Something else to keep?** Say **`/add`** — notes or a transcript you paste, or the conversation you just had with Claude. It asks what it can't tell, shows one line for your OK, and updates your pages straight away.
6. **Lots to fill in?** Say **`/update-tables`**: you get your People, Projects or Entities table as an Excel with only what you can change; fill it in, add rows, and it is written back for you after a preview.
7. **In the evening** your notes are read, new to do's go to **To Do's**, and tomorrow's note is written, on its own — or now, with **`/evening-sync`**. With mail and Teams switched on, a **Mail and Teams** box adds what needs you.

## What updates when

Three things write to your pages for you: **the evening run**, **`/sync-recordings`** and **`/add`** (about a meeting, a note or a conversation). Each reads only what is new since the last time and updates the pages it touches:

- **Project pages** — where it stands, what is coming up, decisions to review. Only for **active** projects.
- **Entity pages** — relationship history, dynamics, context and sensitivities. Only for **active** and **prospect** entities; a team's big events also reach its parent entities. **Stakeholders** and **Engagements** on an entity page are live lists of your people and projects: nothing writes them.
- **People pages** — under **What I know**, what was said or mentioned about a person, by them or by someone else. It stays on their page.

What they read: meetings you ticked **Keep** (a meeting still **To review** is not read until you do), notes ticked **Include**, and conversations you added with `/add`. **Mail and Teams** are read in the evening only, then feed the same updates; `/sync-recordings` does not fetch them. To do's and tomorrow's note are the evening run's alone (`/evening-sync` runs it now).

**Never automatic — yours to set:** a person's role and stance (their entity and email are filled in from a meeting only when empty, and never overwritten); a project's owner, status and stakeholders; an entity's status, type, owner and parent. Change them in the table, in Excel with **`/update-tables`** (a person's stance not), or tell Claude with **`/add`** (about a person or an entity, written straight onto the page after your OK) or **`/update-entity`**.

A line Claude wrote ends with where it came from, in brackets; a line without that is yours and is never replaced.

## The sidebar

One menu. **Home** is the page the vault opens on: what waits for you (meetings, decisions and to do's to triage, with Keep and Dismiss), today's meetings, your to do's as a board you drag between Today, This week, Later, Waiting on and Done, and the project pulse. After **Start here** — this page — each entry opens a table. **Daily notes** — earlier days · **Thoughts & ideas** — your own notes; tick **Include** to have one read tonight · **To Do's** — what you have to do and who has it, soonest deadline first; set **Status** to *done* once it's done · **Meetings** — every meeting, and notes from email or voice memos · **Projects** — work with an end · **Responsibilities** — what stays yours, with no end date · **People** — who you work with · **Entities** — the companies, teams and other groups you work with · **Decisions** — what was decided · **Input** — what the evening run picks up tonight. **Library** opens the rest: what changed recently, resources, heavy assets, your private notes and the archive. Want your own view in the menu? Build it in `99-workflow-config/views/My views/` — that folder is yours, and so are any fields you start with `x-` — and bookmark it; upgrades keep your bookmarks.

To ask for anything, say it in your own words: "log that decision", "start a project for…", "write tomorrow's note now", "report this to delaware". The details are in [[How it works]].

> [!info] Nothing leaves this vault unless you say so
> Only `/report-feedback` and `/health-check` talk to delaware — counts and versions, never your notes — and only after your yes on the exact text.
