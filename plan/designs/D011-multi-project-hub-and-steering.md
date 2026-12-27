---
id: D011
title: Multi-project work - a hub repo, seeding, steering files and session rules
status: DONE
project: P008
created: 2026-12-24
updated: 2026-12-24
doc_link: "MULTI_PROJECT.md"
---

## What

How several lplan projects are run together by one person with many AI
sessions, written down from a setup that has worked for months: one
hub repo (superplan) seeding and steering a dozen project repos, the
largest with 200+ actions. The guide is `MULTI_PROJECT.md`; this
design records why it is shaped this way.

In scope: the hub, seeding a new project, steering files, the inbox
back, handover, the session rules every project carries, and messages
between sessions. Out of scope: tooling (P008's cross-repo references,
aggregated views and sync stay planned, not built) and anything
specific to one person's setup (dashboards, approval ledgers).

## Why

The user, 2026-12-24: "the current global workflow deserves to be
written into lplan as well considering it is the ground truth for any
new session/project if we exclude the seeding step (which should
obviously also be written into lplan as a important part of
multiproject work)."

Until now the workflow lived in the hub's own AXIOMS.md, concepts and
memory, and in each project only by example. A new project or session
learned it from whatever it happened to read. Two rules (update the
plan during the work; check steering at session start) were in no
project's instructions at all and had to be added to each repo's
CLAUDE.md by hand on 2026-12-24.

Rejected:
- **A shared plan tree across repos.** Each project owns its plan; the
  hub holds ideas and direction, not other repos' task lists. A shared
  tree makes every repo's state everyone's merge conflict.
- **The hub writing into project repos.** Non-interference is what lets
  a project's own sessions trust their tree. Where the user allows it,
  the hub may write to named repos; that is a per-repo consent, listed
  in the hub, never the default.
- **Automatic delivery (hooks, cron, pushes into sessions).** Steering
  is planning input, and the user signs off each piece of work. A
  session reads its notes and brings them to the user; nothing starts
  work by itself.
- **Waiting for P008's tooling.** Plain files and a few rules in each
  repo's instructions already scale; tooling can come later on top.

## How

See `MULTI_PROJECT.md`. In short:

1. **Hub:** one repo whose plan holds theses and master plans across
   projects, and whose only channel out is `steering/outbox/`.
2. **Seeding:** a hub project and design become the new repo's own
   P001/D001 (with their actions); the repo gets its own `plan/`,
   CLAUDE.md naming where it was seeded from, and a line in the hub's
   repo list. It may be built from the hub's session until the user
   hands it over; after that the hub only steers.
3. **Steering files:** `<repo>-<type>-<timestamp>.md`, one idea each,
   never edited once written (a correction is a new file with
   `supersedes:`), moved to `archive/` once consumed.
4. **Inbox back:** a project answers by writing an InboxMessage (D010)
   into the hub's `plan/inbox/`, naming the steering file's full name.
5. **Session rules in every project's CLAUDE.md:** check steering at
   session start; update the plan during the work (WORKFLOW.md,
   Bubbling Up); keep `## Parked` in FOCUS.md across rewrites.
6. **Sessions talk planning only:** a message between sessions is
   recorded and brought to the user; it never starts work.
7. **Approvals have exact scope:** "commit it" is not a tag, a tag is
   not a push; publishing stays with the user.

## Log

2026-12-24 — Written at the user's request from the superplan hub's
practice (superplan AXIOMS.md, C001, steering/README.md, REPOS.md, and
the CLAUDE.md rules rolled out 2026-12-24). MULTI_PROJECT.md added;
WORKFLOW.md points to it.
2026-12-27 — Sessions talking to each other: questions and facts go directly; decisions, interfaces between repos and scope changes also go to the hub's inbox (the user, from superplan).
