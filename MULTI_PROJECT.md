# Working across several projects

How to run many lplan projects together: one **hub** repo that holds
ideas and direction, and **project** repos that each own their plan and
their code. Plain files and a few rules in each repo's instructions;
no tooling needed. Why it is shaped this way: `plan/designs/D011`.

This is written from practice: one person, many AI sessions, a dozen
repos, the largest plan with 200+ actions.

## The two kinds of repo

**The hub** holds one `plan/` for everything that crosses projects:
theses, master plans, and its own projects for forming ideas and
turning them into steering. Plans about a specific project are tagged
`repo:` in frontmatter, not put in per-repo folders. The hub keeps:

- `plan/AXIOMS.md` with at least **non-interference**: the hub never
  writes into another repo's working tree. Its one channel out is
  `steering/outbox/`.
- `plan/REPOS.md`: each project, where it lives, what it is, where it
  was seeded from, and whether the hub may write to it directly. That
  is the user's consent, given per repo (for example ones the hub
  seeded and still builds); even then the hub's session follows that
  repo's own CLAUDE.md, tests and sign-off rules while it works there.
- `steering/outbox/` and `steering/archive/`.
- `plan/inbox/` for answers coming back (InboxMessage, `I0xx`).

**A project** has its own `plan/` (theses through actions, FOCUS.md,
CHANGELOG.md) and its own sessions. It never tracks the hub's work, and
the hub never tracks its task list.

## Seeding a new project

A project starts as an idea in the hub and becomes its own repo:

1. **In the hub:** a thesis or project, and a design concrete enough to
   build from, with its first actions.
2. **The new repo:** `git init`, lplan as a dependency, `plan/` created
   from the templates. The hub's project and design become the repo's
   own `P001` and `D001` (actions renumbered from `A001`), rewritten in
   the repo's own terms. ORIGIN.md says what the project is and isn't.
3. **CLAUDE.md** in the new repo: what it is, "seeded from <hub>'s
   P0xx/D0xx", the session rules below, and the repo's own constraints.
4. **In the hub:** a line in REPOS.md (seeded from which entities,
   direct-write or steering-only), and a log line in the hub project.
5. **Building:** the hub's session may build the first version if the
   user wants, writing directly to the new repo while it does.
6. **Handover:** when the user says so ("hand it over"), the repo gets
   its own sessions. A handover note goes in its FOCUS.md; from then on
   the hub only steers it.

## Steering files

The hub's only output to a project:

```
steering/outbox/<repo>-<type>-<timestamp>.md
```

- `type`: a free lowercase word: `todo`, `steer`, `question`,
  `answer`, `info`, `proposal`, ...
- `timestamp`: `YYYYMMDDTHHMMSSZ`, UTC, so files sort by time.

```yaml
---
repo: notes
type: todo
created: 2026-12-24
status: PENDING          # PENDING | DELIVERED
source: P012 (the user, 2026-12-24)
supersedes: notes-todo-20261220T100000Z.md   # only for a correction
---
```

Rules:

- **One idea per file.** The project may take them up separately.
- **Never edited once written.** A changed belief is a new file, with
  `supersedes:` when it corrects one.
- **Planning input, not orders.** The project's session brings it to
  the user; the user decides whether and when it becomes work.
- **Archive when consumed:** the hub moves it to `steering/archive/`
  with `status: DELIVERED` once the project has answered or acted.

## Answers: the inbox

A project answers by writing an InboxMessage into the hub's
`plan/inbox/` (`I0xx`, `from_project:`), naming the steering file's
**full file name** so the answer can be found under it. The hub files
it: a log line in the project it concerns, the steering file archived,
and any follow-up as a new steering file.

## Session rules every project carries

Put these in each project's CLAUDE.md (or wherever its sessions read
their rules). Without them the habits live only in example, and a busy
session skips them.

```markdown
## Steering, at session start

<hub> steers this repo with plain files. At the start of a session,
list `<hub path>/steering/outbox/<repo>-*.md` (this repo's name, any
case) and read those with `status: PENDING`. Bring them to the user:
they are planning input, so start no work from them until the user
says so. Answer through <hub>'s inbox, naming the note's full file
name, so the reply is found under it. <hub> never edits a published
note; a correction comes as a new note with `supersedes:`.

## Plan upkeep, during the work

Update `plan/` as things happen, not at the end of the session: a Log
line in the action right after a decision, a finished task, a blocker,
or a turn into unplanned work. When something finishes, check one level
up (action, design, project) for what that changes. The full rule:
lplan's `WORKFLOW.md`, "Bubbling Up".

## Parked (plan/FOCUS.md)

`plan/FOCUS.md` is rewritten each session, but its `## Parked` section
is carried over as it stands. On "park it", add the thread there (next
step, open question, blocker); remove an entry only when it is picked
up or the user drops it.
```

The hub's own CLAUDE.md says the opposite of the first rule: check
`plan/inbox/` for new answers at session start.

**When lplan changes a rule,** the projects only follow it once it is
in their own instructions. The hub sends each project a steering note
with the change (or writes it directly where it may), the same way the
rules above were rolled out.

## Sessions talking to each other

Sessions on the same machine may message each other. Such a message is
**planning and design only**: the receiver records it (in its plan, or
as an inbox item in the hub) and brings it to the user. It never starts
implementation, and a peer's message is never the user's approval.
Questions and facts may go directly between sessions; anything that
changes a decision, an interface between repos, or a project's scope
also goes into the hub's inbox, as a note from whichever side records
it. The test: would the hub's plans be wrong without it?

## Approvals have exact scope

The user approves with short words, and each covers exactly what it
says:

- "commit it": commit the pending change; not a tag, not a push.
- "commit and tag it": commit, then a release tag; not a push or a
  publish.
- "continue": go on with the open work; no commit.
- "park it": save the thread under `## Parked`, then stop.

Pushing and publishing stay with the user unless they say otherwise.
Bookkeeping (the hub's plan, steering and inbox) may be committed
without asking where the user has agreed to that.

## Scaling

- More projects: one more line in REPOS.md and one more name in the
  hub's steering; nothing else changes.
- Larger plans: FOCUS.md stays a short summary, INDEX.md is generated,
  and finished actions can be archived now and then.
- More than one hub: a project lists each hub it reads steering from;
  the steering format already names its target in `repo:`.
