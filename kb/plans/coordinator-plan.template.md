# Coordinator plan

This file is the coordinator's task table, used by the [coordinate skill](../skills/coordinate/SKILL.md); intro in
[`docs/COORDINATOR.md`](../../docs/COORDINATOR.md). Delete the file when the table and Open items are empty.

Session budget: none (optional; your own units, for example a token, dispatch or money cap per session).

A handover is not kept here: the [handover skill](../skills/handover/SKILL.md) writes `coordinator-handover.md` beside this
file, and the next session reads it first and deletes it.

## Open items

Edit in place, never rewrite wholesale. Format: `- [ ] <item> (source; date)`. Add items as they arise; close one
only when verified done, naming the evidence. Closing, the decision log and the size limit:
[task-table.md](../skills/coordinate/task-table.md).

- [ ] EXAMPLE: sample item, delete it (template; date)

## Tasks

Status: `ready` | `running` | `done-unlanded` | `landed` | `broken` | `blocked` | `needs-split` | `dropped`.
Escape a pipe inside a cell as `\|`.

| id | goal | touches | blocked-by | tree | status | sha | verify | next action |
|---|---|---|---|---|---|---|---|---|
| EXAMPLE | Sample row, delete it: add a glossary | `docs/glossary.md` | | `../wt/t1` | running | | `test -s docs/glossary.md` | delete this row |
