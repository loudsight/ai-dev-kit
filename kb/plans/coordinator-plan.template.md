# Coordinator plan

This file is the coordinator's task table, used by the [coordinate skill](../skills/coordinate/SKILL.md); intro in
`docs/COORDINATOR.md`. Delete the file when the table and Open items are empty.

Session budget: none (optional; your own units, for example a token, dispatch or money cap per session).

Open items: add items as they arise, one checklist line each, edited in place: `coord-add-item`, `coord-close-item` (see
[task-table.md](../skills/coordinate/task-table.md)).

A handover is not kept here: the [handover skill](../skills/handover/SKILL.md) writes `coordinator-handover.md` beside this
file, and the next session reads it first and deletes it.

## Open items

- [ ] EXAMPLE: sample item, delete it (template; 2026-01-01)

## Tasks

Status: `ready` | `running` | `done-unlanded` | `landed` | `broken` | `blocked` | `needs-split` | `dropped`.
Escape a pipe inside a cell as `\|`.

| id | goal | tree | status | sha | verify | next action | serves | class | why | modules | blocked-by |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXAMPLE | Sample row, delete it: add a glossary | - | ready | - | `test -s docs/glossary.md` | delete this row | none | tooling | - | - | - |
