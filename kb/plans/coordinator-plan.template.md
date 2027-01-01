# Coordinator plan

This file is the coordinator's task table, used by the [coordinate skill](../skills/coordinate/SKILL.md); intro in
`docs/COORDINATOR.md`. Delete the file when the table and Open items are empty.

Session budget: none (optional; your own units, for example a token, dispatch or money cap per session).

Open items: one checklist line each, added and closed with `coord-add-item` and `coord-close-item` (see
[task-table.md](../skills/coordinate/task-table.md)).

A handover is not kept here: the [handover skill](../skills/handover/SKILL.md) writes `coordinator-handover.md` beside this
file, and the next session reads it first and deletes it.

## Open items

## Tasks

Add rows with `coord-add-entry`; each names its entry file under `entries/`, which holds the goal, verify command and next
action. Status: `ready` | `running` | `done-unlanded` | `landed` | `broken` | `blocked` | `needs-split` | `dropped`.
Escape a pipe inside a cell as `\|`.

| id | title | entry | status | sha | serves | class | modules | blocked-by |
|---|---|---|---|---|---|---|---|---|
