# Coordinator records

Used by the [coordinate skill](SKILL.md). All files are in `kb/plans`, flat.

## Task table

`| id | title | entry | status | sha | serves | class | modules | blocked-by |`

- `entry`: `entries/<ID>.md` beside the plan, with `## Goal`, `## Verify`, `## Next action` and `## Why` sections. The row keeps
  only the routing cells. `coord-add-entry` writes both; the file is committed with the plan so the worker can read it.
- `modules`: the existing paths the task changes (or `kb`, `host:<env>`, `-`). Rows that overlap are not run together.
- `serves`, `class`, and the entry's why: see `docs/COORDINATOR.md`, "Rows, classes and objectives".
- `blocked-by`: ids of rows that must be `landed` first, or empty.
- Status is one of `ready`, `running`, `done-unlanded`, `landed`, `broken`, `blocked`, `needs-split`, `dropped`.
- Rewrite a row rather than appending to it. `coord-add-entry` adds one; `coord-close-row` removes it when it lands.
  `coord-check-plan` lists a table the commands cannot parse. The commands refuse a plan with uncommitted changes in `kb`:
  commit each hand edit.
- Escape a pipe inside a cell as `\|`, or the columns shift.
- A row with no commit (a check, an investigation) has `-` as its `sha` and closes on a named check that passed. Never
  invent a SHA.
- Only handed-over work is a row: its goal starts `[handed-over]`, or it is blocked by `owner: <action>`.

## Open items and closing

The plan keeps the table and a standing `## Open items` checklist, edited **in place, never rewritten wholesale**:
`- [ ] <item> (source; date)`. It holds only handed-over work and questions for the user, marked `[handed-over]` or `[owner]`;
every other follow-up goes to `coordinator-backlog.md` beside it.

- Add an item **as it arises**, not at the end: a user question or anything promised to the user with
  `coord-add-item --live --apply` (mark it `[owner]` or `[handed-over]`); a deferred follow-up, debt a worker found, an unverified
  claim or a pointer with `coord-add-item --apply` (the backlog).
- Close an item only when it is verified done and you can name the evidence, never because it is old or forgotten. Check
  for in-flight work first: running agents, dirty or unlanded trees (`tools/syn/syn worktree-sweep`, a dry run), other live
  sessions that touch the plan or main tree.
- **A finished item or row is closed in the session that finishes it.** The moment it is verified done, a short-reply agent
  ([closing prompt](prompts.md#closing-agent)) in the main tree runs `coord-close-row` or `coord-close-item`: each removes
  the entry from the plan, appends one line with its evidence (about 300 characters at most) to the done archive beside the
  plan, and commits both (`--apply --commit-kb`). The archive is append only and never read at start.
  Nothing stays in the plan ticked or annotated "done". Not finished, so not closed: anything still unproven, awaiting a user
  decision, or that another row depends on.
- The closing agent's reply lists the rows and items it removed. **Read its commit before accepting it**, and list the
  removals in your report.
- New items and updates stay at about 300 characters: worker detail belongs in the worker report or the commit message.
- Before the session ends or compacts, scan it for user questions and your own "I'll ...", "still open", "next": each must
  be an Open item or done.

When the table and Open items are empty, delete the plan.

## Decision log

Written with `tools/syn/syn coord-log-decision --id <id or topic> --chose <what> --because <evidence> --flag-if <alternative>
--touches <category>`; **append only**, so a decision outlives the row it was made for. `coord-log-decision --show-new --mark`
lists what the user has not yet been shown. It records reversible choices taken without asking (the command refuses an
outward-facing category: that is asked). An irreversible or outward-facing choice is asked, not logged.

## Plan size

The plan is re-read at every start and after every compaction, so one that grows without bound becomes the largest
recurring cost. Pick a limit (for example about 40 KB). Over it, dispatch only work that shrinks the plan: finishing and
closing rows, shortening entries, proposing merges. Never raise the limit to get past it, and never delete open work to meet
it; ask the user to close what only they can. Do not read an oversized plan yourself: dispatch a worker.
