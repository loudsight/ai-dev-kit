# Coordinator

A coordinator is one agent session that does no coding. It keeps a table of tasks, gives each ready task to a background
worker in its own git worktree, lands the finished ones onto your main branch one at a time, and has a verifier agent check
the result. You get parallel work without parallel agents editing one checkout.

**Why a table and short sessions.** Early coordinators ran for days, relayed status by message and polled for results. The
context grew with every call, and long-lived sessions became expensive. This design keeps state in a file, lets workers report
in 15 lines, never polls, and ends the session when context gets large.

```
task table (file)  ->  coordinator  ->  worker A (worktree under ../wt)  ->  report
                                    ->  worker B (worktree under ../wt)  ->  report
                       coordinator lands A, then B (worktree-land)  ->  verifier  ->  table updated
```

**Terms.** A *worktree* is a second checkout of the same repository in its own directory, so a worker can
edit without touching your files. *Rebase* replays a worker's commits on top of the latest main. *Fast-forward* moves main
forward to that branch with no merge commit. Row statuses: `ready` (can be dispatched), `running` (a worker has it), `landed`
(merged into main and verified), `broken` (merged but the verifier failed); the full list is in the plan template.

Needs: git 2.17 or later, an agent that can start background subagents (Claude Code does), a test or check command per
task, and the kit's [layout](LAYOUT.md), created by [QUICKSTART.md](QUICKSTART.md) step 1 (copy `docs/` too: the skill and
template name it). Link the skills as in step 6 (`coordinate` and `handover`). Java 25 and Maven run `syn` and the build.
The main branch is `worktree.branch` in `.syn/config.properties` (`master` in this kit; if yours differs, change it in setup step 0, or creating a tree fails with `invalid reference`).

The kit also ships [`.claude/agents/worker-lean.md`](../.claude/agents/worker-lean.md), the default agent for workers and
verifiers: a short tool list, with no browser, skill, connector or subagent. Use a general agent only when a task needs one of
those. When a step needs a tool it lacks, it replies `blocked` instead of substituting a weaker check.

**Models.** A mid-size model does everything, design, diagnosis and review included; lookups go to a small one. The strongest
is used only after the default has failed for lack of capability, or for an irreversible decision, with the reason written in
the row.

Trees live in one place, `<workspace>/code/wt/` (`../wt` from the superproject root, the `worktree.root` setting). A tree is a
detached checkout of the superproject with its submodules checked out, created by the `WorktreeCreate` hook in
`.claude/settings.json` when the coordinator starts a worker with `isolation: "worktree"`, and landed and removed by
`tools/syn/syn worktree-land` and `worktree-sweep`. One tree always covers the whole superproject, so a task that changes a
module and the superproject is one task. Work in `kb` needs no tree: it is its own repository, edited in place. `../wt` and `../kb` are
outside the project, so give Claude Code access once per session: `/add-dir ../wt` and `/add-dir ../kb` (or start it with
`claude --add-dir ../wt ../kb`). Without it, expect a permission prompt naming the subagent when a worker touches its tree; if
it is declined or cannot be asked, the call fails with a permission error and the worker replies `blocked`.

**An agent without these hooks** (not Claude Code): create a tree yourself with
`git worktree add --detach ../wt/t1 <main branch>`. The first time, also run `ln -s ../kb ../wt/kb`: a tree's `kb`
link points at `../kb` beside it, and dangles without this. Then start the worker inside the tree, and land it by hand: `git -C ../wt/t1 rebase
<main branch>`, then `git merge --ff-only <that commit>` in the main tree, `git worktree remove` afterwards. Without an agent
that can run background subagents at all, run each worker yourself: one agent session per worktree, the same worker prompt,
and bring the reply back to the coordinator session.

## Set up

0. **Commit the kit files first** (QUICKSTART steps 1 to 5; step 1 makes the layout) so that worktrees cut from the main branch
   contain `AGENTS.md`, the `kb` link and the rest. Set `worktree.branch` in `.syn/config.properties` to what
   `git branch --show-current` prints, then commit anything `git status` still shows:
   `git add AGENTS.md CLAUDE.md .gitignore .gitattributes kb docs tools scripts .claude .syn && git commit -m "Add ai-dev-kit"`
   Never commit `tools/syn/.syn-cache/` (a downloaded cache; `.gitignore` excludes it, so do not copy it over).
1. **Link the skills** (skip if QUICKSTART step 6 already linked all of `kb/skills/`):
   `mkdir -p .claude/skills && ln -s ../../kb/skills/coordinate .claude/skills/coordinate`
   `ln -s ../../kb/skills/handover .claude/skills/handover`
2. **Create the plan from the template:** `cd kb/plans && cp coordinator-plan.template.md coordinator-plan.md && cd ../..`, then run `tools/syn/syn coord-check-plan`, which reports any defect in the plan (a fresh copy passes, with two warnings about objective files you do not have). The `## Open items` checklist holds handed-over work and questions for you; the coordinator asks you about the ones that need a decision, in one question, at the start of each session. Other follow-ups go to `coordinator-backlog.md` (`coord-add-item`).
3. **Commit both** so the main tree is clean: `git -C kb add plans/coordinator-plan.md && git -C kb commit -m "Add coordinator plan" && git add .claude/skills/coordinate .claude/skills/handover && git commit -m "Link coordinator skills"` (skip the second commit if the links are already committed)
4. **Start your agent in the main tree,** give it access (`/add-dir ../wt`, `/add-dir ../kb`), and run `/coordinate` followed by one quoted line per task. Say which files each task touches in the line (as below); if you leave it out, the coordinator infers it from the goal and asks when unsure.

## Rows, classes and objectives

The table's columns are the ones the commands need; add rows with `coord-add-entry`, not by hand. Each row points at an entry file,
`entries/<ID>.md` beside the plan, which the command writes: the goal, verify command, next action and why.

**Only handed-over work goes in the plan.** Start `--goal` with `[handed-over]` for work you gave the coordinator (or give
`--blocked-by "owner: <action>"` for a row that waits on you); otherwise the command refuses the row. Every new row names:

- `--modules`: comma-separated existing paths the task touches (for a new file, create it first or name its directory), `kb`,
  `host:<env>`, or `-`. Rows whose paths overlap are not dispatched together.
- `--class`: `tooling`, `ops`, `enabler`, `expedite`, `fixed-date` or `owner-utility` (`enabler` and `expedite` also need
  `--why`). Without a class the entry is parked as an Open item, not added. **Use `tooling` for ordinary independent work**: the
  class sets how many rows `coord-next` puts side by side, by the `coord.*` settings in `.syn/config.properties`.

  | class | use for | at once, as shipped |
  |---|---|---|
  | `tooling` | the ordinary choice, when none below fits | 4 (`coord.lane.tooling.cap`) |
  | `owner-utility` | something for your own use that should not crowd out other work | 1, so these rows run one after another |
  | `ops` | keeping something running | 2 (`coord.lane.ops.share` of `coord.dispatch.max`) |
  | `enabler` | advancing a declared objective (`--why`) | the dispatch width |
  | `expedite` | something urgent that jumps the queue (`--why`) | 1 (`coord.expedite.cap`, unset) |
  | `fixed-date` | a deadline (`--due`, `--estimate`); ranked once it has to start | the dispatch width |

  All rows together are limited to `coord.dispatch.max` (4).
- `--serves`: `none`, or objective ids. A new project needs no objectives. To declare one, put a line such as
  `<!-- objective: obj-users kind=product status=active -->` under a heading in a `PROJECT_OBJECTIVES.md` file that you add to `kb/`.

Closing a row whose `serves` is `none` also needs `--serves none --reason "<text>"`, and a landed row needs `--sha` (the commit
`worktree-land` printed). The commands refuse a plan with uncommitted changes in `kb`: commit any hand edit first
(`git -C kb commit -m "Update plan" plans/coordinator-plan.md`).

**Changing a row.** No command sets a cell (there is no `coord-set`). To record a worker's progress, edit the row's `status` and
`sha` cells in `coordinator-plan.md` and the `## Next action` section of its entry file by hand, commit them
(`git -C kb commit -m "Update plan" plans/coordinator-plan.md plans/entries/<ID>.md`) and run `tools/syn/syn coord-check-plan`.
Rows are still added with `coord-add-entry` and removed, with their entry files, by `coord-close-row`.

**A plan from an earlier copy of the kit** has `tree`, `verify` and `next action` columns, which `syn` 0.0.9 and later refuse. Take
the template's table header, and move each row's goal, verify command, next action and why into `entries/<ID>.md` under
`## Goal`, `## Verify`, `## Next action` and `## Why`.

## Worked example: two independent toy tasks

In a scratch repository set up as above, create the two files the tasks will fill (`--modules` names existing paths):

```
touch docs/glossary.md docs/faq.md
git add docs/glossary.md docs/faq.md
git commit -m "Add empty example files"
```

Then start a session and type:

```
/coordinate "Add five terms, one per line. Touches: docs/glossary.md. Verify: test -s docs/glossary.md" "Add three questions. Touches: docs/faq.md. Verify: test -s docs/faq.md"
```

The coordinator adds two rows. The files differ, so the tasks are independent:

```
tools/syn/syn coord-add-entry T1 --goal "[handed-over] Glossary, five terms" --verify "test -s docs/glossary.md" --modules docs/glossary.md --class tooling --serves none --next-action dispatch --apply --commit-kb
tools/syn/syn coord-add-entry T2 --goal "[handed-over] FAQ, three questions" --verify "test -s docs/faq.md" --modules docs/faq.md --class tooling --serves none --next-action dispatch --apply --commit-kb
```

Table before:

| id | title | entry | status | sha | serves | class | modules | blocked-by |
|---|---|---|---|---|---|---|---|---|
| T1 | [handed-over] Glossary, five terms | entries/T1.md | ready | - | none | tooling | docs/glossary.md | - |
| T2 | [handed-over] FAQ, three questions | entries/T2.md | ready | - | none | tooling | docs/faq.md | - |

The coordinator ranks them (`coord-next`) and starts two background subagents in one message, each with
`isolation: "worktree"` and the [worker prompt](../kb/skills/coordinate/prompts.md#worker) taken whole and filled in; the hook
creates a tree for each under `../wt`. For T1:

| Field | Value |
|---|---|
| `<id>` and goal | `T1`: add `docs/glossary.md` with five terms, one per line |
| `<files>` | `docs/glossary.md` |
| `<command>` | `test -s docs/glossary.md` |

Each worker replies with `status: done`, a SHA, its tree path and the verify evidence. `test -s` prints nothing, so here that is
the command and its exit code (`test -s docs/glossary.md`: exit 0); a command that prints a result line has it quoted
exactly. A bare "verify: pass" is bounced back to the worker. The coordinator lands them one at a time (`worktree-land` takes the Maven
result line; a change with nothing to build, like this one, is landed with `--no-verify-claim` and a reason):

```
tools/syn/syn worktree-land <tree-1> --no-verify-claim "docs-only, checked with test -s"
tools/syn/syn worktree-land <tree-2> --no-verify-claim "docs-only, checked with test -s"
```

`<tree-1>` and `<tree-2>` are the tree paths the workers replied with (the hook makes them `../wt/<name>/<project>`).
`worktree-land` refuses a tree made by hand with `git worktree add`; land that one with git, as above.

T2's rebase (inside `worktree-land`) picks up T1's commit; the files do not overlap, so it succeeds. A verifier agent (the skill's verifier prompt) then runs
each verify command on the main tree and replies with at most three lines per module: pass or fail, the test count and any
failing test names.

```
docs/glossary.md: pass, 1 check, no failures
docs/faq.md: pass, 1 check, no failures
repo: pass, 1 check, no failures
```

The `repo:` line is the coordinator's extra check that the kit's own rules still hold after landing
(`tools/syn/syn script-check-conventions`). It is a convention, not a requirement.
The coordinator then closes both rows, cleans up and commits the plan:

```
tools/syn/syn coord-close-row T1 --sha <sha-1> --serves none --reason "example task" --apply --commit-kb
tools/syn/syn coord-close-row T2 --sha <sha-2> --serves none --reason "example task" --apply --commit-kb
tools/syn/syn coord-round-end --no-push
```

`<sha-1>` and `<sha-2>` are the commits on the main branch that each `worktree-land` printed (`landed <sha> on <branch>`); a rebase
changes the worker's SHA, so do not copy the one from its reply. A closed row leaves the table. `coord-round-end` pushes `kb`
unless given `--no-push`; omit it only when you have asked for pushes.

## Hard rules

- Only the coordinator touches the main tree. Workers commit in their own tree and never land or push.
- Land one task at a time, fast-forward only. A `worktree-land` that refuses or hits a conflict changes nothing: mark the row
  `done-unlanded`, and make the conflict a follow-up task.
- Tasks that touch the same files run one after another; all other ready tasks are dispatched together. A task that does not
  fit the worker limit (for example about 120k tokens of context) is split.
- Never push unless you asked for it; landing is local. Workers never deploy or touch shared data unless the task says so.
- Never put a secret in a prompt. Delegating does not widen authority.
- Land only on a quoted verify result line. A claim is only as strong as its evidence: a check that could not run is
  *unproven*, recorded as an Open item, never reported as done. Spot-check the load-bearing parts of a worker's report.
- The coordinator does bookkeeping only (the list is in the skill's "Rules that keep it cheap"). Everything else is an
  agent's task.
- A finished item or row is closed in the session that finishes it, with its evidence; none is left for a later session.
- Every turn ends with agents running, the next round started, or the handover skill run and the end of the session. Otherwise
  the coordinator is waiting on one batched question about every blocked or waiting item, with a recommendation first.
- Correctness and maintainability come before ease. The coordinator decides reversible questions itself and asks only when
  an action is irreversible or outward-facing, goals conflict, or only you know the answer.
- Every command is one simple command per call: a chained command that a permission prompt refuses runs nothing at all.

## What to watch

- **Context.** Keep going while context is under your limit (for example about 150k) and the last call was recent (a call
  after the prompt cache expires re-pays for the whole context). Past the limit, or when your tool's remaining-context
  indicator runs low, run the [handover skill](../kb/skills/handover/SKILL.md) and start a fresh session before
  auto-compaction fires. It writes `coordinator-handover.md` in `kb/plans`; the next session reads that first and deletes it.
  Never resume a session that is days old for new work.
- **Spend.** A context limit does not bound total spend. You can set a session budget at the top of the plan.
- **Plan size.** The plan is re-read at every start, so keep it small (for example about 40 KB at most): finished items are
  closed to a dated archive file as they finish, and each item stays about 300 characters.
- **Decisions.** Reversible choices taken without asking are written with `coord-log-decision`, and outlive the rows.
- **Hooks.** A hook block names its own remedy; the usual one is the whole-file read guard, answered by grep or a ranged read.
- **Collisions.** Besides files, parallel trees share anything outside the checkout: ports, container names, a shared build
  cache. Run those tasks one at a time. Installing a shared library changes what other trees resolve: give each tree its own
  package cache, or run such a task alone.
- **Leftovers.** `git worktree list` should show only the main tree when a round ends cleanly. `worktree-sweep --apply` removes
  landed, clean trees without asking and archives any other tree before it removes it.

## Verify

After the example, the main tree has both files and no extra trees:
`git worktree list && test -s docs/glossary.md && test -s docs/faq.md && tools/syn/syn kb-check-links`
The list shows one line, and the other commands exit 0. Only the last command needs Java 25 and Maven; the rest need git alone. The first `syn` run downloads from Maven Central, so it needs network access.
