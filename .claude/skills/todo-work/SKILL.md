---
name: todo-work
description: Prep and work on one to do on its own git branch, then put the final content in the project folder. Use when the user types /todo-work or asks to prep, pick up, start or work on a to do and wants it on a separate branch (e.g. "work on to do 2026-12-07-... on a branch").
---

# /todo-work: one to do, one branch, final content in the project

Takes one to do from prep to a committed result. The branch keeps the work apart from the rest of the vault until the owner has read it. The result lands where the vault keeps project content: `30-projects/{slug}/`.

Input after `/todo-work`: a to do id (note stem), key words from its text, or nothing (then show open to do's with `to_do_list` and ask which one).

## Steps

1. **Find the to do.** Use `mcp__second-brain-to-dos__to_do_context` for the one chosen (load with ToolSearch `select:mcp__second-brain-to-dos__to_do_context,mcp__second-brain-to-dos__to_do_list` if deferred). It gives the text, project, deadline, assignee and source meeting. If it has no project, ask which project (or none) before going on. Never read or edit `65-to-dos/` notes by hand.

2. **Check the repo.** Run `git rev-parse --show-toplevel`; it must be the `max.io` repo, not the vault root. Run `git status --short`. If the tree is not clean, show what is dirty and ask: commit it first, stash it, or carry on. Never discard changes.

3. **Create the branch.** Name: `todo/<YYYY-MM-DD>-<topic-slug>` with today's date and a short kebab-case topic of at most four words (`todo/2026-12-07-knodi-simulator`). Existing practice is one branch per to do, started from `main`:
   - Branch exists: `git switch` to it and say so.
   - Otherwise: `git switch main` then `git switch -c <name>`.
   - Two to do's on one subject share one branch only if the owner says so.

4. **Prep.** Read before writing, in this order, and stop when you know enough:
   - the project's `30-projects/{slug}/index.md` and its `decisions/` notes;
   - the entity dossier `40-entities/{entity}/dossier.md` if the work involves the customer;
   - the source meeting or messages the to do came from, and notes already in `30-projects/{slug}/` and `70-resources/`;
   - wiki repos at the vault root if the to do names them (read-only for context).
   Then say in a few lines: what the to do asks, what exists already, what is missing. Ask a question only when the answer changes what you build and nothing in the vault answers it. State assumptions as assumptions.

5. **Work.** Drafts may live anywhere on the branch while in progress. Raw input and source data (a JSON, a list, a received file) goes in `70-resources/{topic}/`. Do not create files "just in case": one file, one purpose.

6. **Put the final content in the project.** Where the result goes:
   - Notes, specs, designs, analyses: `30-projects/{slug}/{topic}/{name}.md`, with frontmatter
     ```yaml
     type: note
     project: {slug}
     source: "{path of the source in 70-resources, if any}"
     created: {YYYY-MM-DD}
     ```
     and a body starting with `# Title`.
   - Binaries (`.pptx`, `.xlsx`, `.pdf`, `.docx`, `.zip`): `_heavy-assets/` with a `{slug}-` prefixed name, plus a stub link under `## Deliverables` in the project's `index.md`.
   - A material decision: its own note via `/log-decision`, never a paragraph in a spec.
   - Never hand-edit `index.md` body (machine-rendered); the only exception is the `## Deliverables` stub.
   - Remove drafts that the final file replaces, so one purpose has one file.

7. **Check.** Links resolve to real files, frontmatter matches the above, nothing generated is meant for an external party without the owner's review (golden rule 2). For JSON or other data, run a validation script before saying it is valid.

8. **Commit on the branch.** `git add` only the files of this to do. Message: `<Project short name>: <what changed>`, short and in the style of the log (`Knodi: Materialise SLS UNS model draft for the simulator`), ending with the attribution line the session gives. Do not push, merge, or open a PR unless the owner asks.

9. **Report** in a few lines: branch name, files changed and where they live, assumptions made, open questions, and what is next. Offer, do not do: marking the to do done (`to_do_set`: dry run, show the owner, apply only on a yes) and merging the branch.

## Rules

- Call them "to do's", never "actions".
- The owner reviews before anything leaves the vault. Nothing is sent, shared or published by this skill.
- Never delete a decision note. Never touch `95-private/` or `99-workflow-config/secrets/`.
- Never run git at the vault root: it is not a repo. Other project folders (`dlwr-fotf-*`, `personal_knowledgebase/`) are separate repos with their own rules; read their `CLAUDE.md` first and do not commit across repos.
- If the owner corrects you, log it in `99-workflow-config/reference/lessons.md` as `CLAUDE.md` asks.
