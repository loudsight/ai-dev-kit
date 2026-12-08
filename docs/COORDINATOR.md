# Coordinator

A coordinator is one agent session that does no coding. It keeps a table of tasks, gives each ready task to a background
worker in its own git worktree, lands the finished ones onto your main branch one at a time, and has a verifier agent check
the result. You get parallel work without parallel agents editing one checkout.

**Why a table and short sessions.** Early coordinators ran for days, relayed status by message and polled for results. The
context grew with every call, and long-lived sessions became expensive. This design keeps state in a file, lets workers report
in 15 lines, never polls, and ends the session when context gets large.

```
task table (file)  ->  coordinator  ->  worker A (worktree wt/t1)  ->  report
                                    ->  worker B (worktree wt/t2)  ->  report
                       coordinator lands A, then B (fast-forward)  ->  verifier  ->  table updated
```

**Terms.** A *worktree* is a second checkout of the same repository in its own directory, on its own branch, so a worker can
edit without touching your files. *Rebase* replays a branch's commits on top of the latest main. *Fast-forward* moves main
forward to that branch with no merge commit. Row statuses: `ready` (can be dispatched), `running` (a worker has it), `landed`
(merged into main and verified), `broken` (merged but the verifier failed); the full list is in the plan template.

Needs: git 2.17 or later, an agent that can start background subagents (Claude Code does), a test or check command per
task, and the kit's [layout](LAYOUT.md), created by [QUICKSTART.md](QUICKSTART.md) step 1 (copy `docs/` too: the skill and
template name it). Link the skills as in step 6 (`coordinate` and `handover`). Java 25 and Maven run `syn` and the build.
Examples use `main`; use your main branch's name.

The kit also ships [`.claude/agents/worker-lean.md`](../.claude/agents/worker-lean.md), the default agent for workers and
verifiers: a short tool list, with no browser, skill, connector or subagent. Use a general agent only when a task needs one of
those. When a step needs a tool it lacks, it replies `blocked` instead of substituting a weaker check.

**Models.** A mid-size model does everything, design, diagnosis and review included; lookups go to a small one. The strongest
is used only after the default has failed for lack of capability, or for an irreversible decision, with the reason written in
the row.

Trees live in one place, `<workspace>/code/wt/` (`../wt` from the superproject root). A task's tree belongs to the repository
the task changes (the superproject, a submodule or `kb`); the example below changes the superproject. `../wt` and `../kb` are
outside the project, so give Claude Code access once per session: `/add-dir ../wt` and `/add-dir ../kb` (or start it with
`claude --add-dir ../wt ../kb`). Without it, expect a permission prompt naming the subagent when a worker touches its tree; if
it is declined or cannot be asked, the call fails with a permission error and the worker replies `blocked`.

Without an agent that can run background subagents, run each worker yourself: open one agent session per worktree (in that
directory), paste the same worker prompt, and bring the reply back to the coordinator session.

## Set up

0. **Commit the kit files first** (QUICKSTART step 1, which also makes the layout) so that worktrees cut from `main` contain
   `AGENTS.md`, the `kb` link and the rest:
   `git add AGENTS.md CLAUDE.md .gitignore .gitattributes kb docs tools scripts .claude .syn && git commit -m "Add ai-dev-kit"`
   Never commit `tools/syn/.syn-cache/` (a downloaded cache; `.gitignore` excludes it, so do not copy it over).
1. **Link the skills** (skip if QUICKSTART step 6 already linked all of `kb/skills/`):
   `mkdir -p .claude/skills && ln -s ../../kb/skills/coordinate .claude/skills/coordinate`
   `ln -s ../../kb/skills/handover .claude/skills/handover`
2. **Create the plan from the template:** `cd kb/plans && cp coordinator-plan.template.md coordinator-plan.md && cd ../..`, then open the new file and **delete the `EXAMPLE` row (keep the table header) and the `EXAMPLE` open item**. The `## Open items` checklist is the standing list of follow-ups; the coordinator edits it in place and asks you about the ones that need a decision, in one question, at the start of each session.
3. **Commit both** so the main tree is clean: `git -C kb add plans/coordinator-plan.md && git -C kb commit -m "Add coordinator plan" && git add .claude/skills/coordinate .claude/skills/handover && git commit -m "Link coordinator skills"` (skip the second commit if the links are already committed)
4. **Start your agent in the main tree,** give it access (`/add-dir ../wt`, `/add-dir ../kb`), and run `/coordinate` followed by one quoted line per task. Say which files each task touches in the line (as below); if you leave it out, the coordinator infers it from the goal and asks when unsure.

## Worked example: two independent toy tasks

In a scratch repository set up as above, start a session and type:

```
/coordinate "Add five terms, one per line. Touches: docs/glossary.md. Verify: test -s docs/glossary.md" "Add three questions. Touches: docs/faq.md. Verify: test -s docs/faq.md"
```

The coordinator adds two rows. The files differ, so the tasks are independent. Table before:

| id | goal | touches | blocked-by | tree | status | sha | verify | next action |
|---|---|---|---|---|---|---|---|---|
| T1 | Glossary, five terms | `docs/glossary.md` | | | ready | | `test -s docs/glossary.md` | dispatch |
| T2 | FAQ, three questions | `docs/faq.md` | | | ready | | `test -s docs/faq.md` | dispatch |

The coordinator creates the trees (you could run these yourself):

```
git worktree add -b t1 ../wt/t1 main
git worktree add -b t2 ../wt/t2 main
```

It then starts two background subagents in one message, each with the
[worker prompt](../kb/skills/coordinate/prompts.md#worker) taken whole and filled in. For T1:

| Field | Value |
|---|---|
| `<branch>` | `t1` |
| `<absolute tree path>` | the full path of `../wt/t1` |
| `<id>` and goal | `T1`: add `docs/glossary.md` with five terms, one per line |
| `<files>` | `docs/glossary.md` |
| `<command>` | `test -s docs/glossary.md` |

Each worker replies with `status: done`, a SHA, its path and the verify evidence. `test -s` prints nothing, so here that is
the command and its exit code (`test -s docs/glossary.md`: exit 0); a command that prints a result line has it quoted
exactly. A bare "verify: pass" is bounced back to the worker. The coordinator lands them one at a time:

```
git -C ../wt/t1 rebase main
git merge --ff-only t1
git -C ../wt/t2 rebase main
git merge --ff-only t2
```

T2's rebase picks up T1's commit; the files do not overlap, so it succeeds. A verifier agent (the skill's verifier prompt) then runs
each verify command on the main tree and replies with at most three lines per module: pass or fail, the test count and any
failing test names.

```
docs/glossary.md: pass, 1 check, no failures
docs/faq.md: pass, 1 check, no failures
repo: pass, 1 check, no failures
```

The `repo:` line is the coordinator's extra check that the kit's own rules still hold after landing
(`tools/syn/syn script-check-conventions`). It is a convention, not a requirement.
The coordinator marks both rows `landed`, cleans up, and commits the plan:

```
git worktree remove ../wt/t1
git branch -d t1
git worktree remove ../wt/t2
git branch -d t2
git -C kb add plans/coordinator-plan.md
git -C kb commit -m "Coordinator: T1, T2 landed"
```

Table after (`<sha>` is what `git log --oneline -1` shows on main right after that task's merge; a rebase changes the worker's SHA, so do not copy the one from its reply):

| id | goal | touches | blocked-by | tree | status | sha | verify | next action |
|---|---|---|---|---|---|---|---|---|
| T1 | Glossary, five terms | `docs/glossary.md` | | | landed | `<sha>` | `test -s docs/glossary.md` | close: nothing depends on it |
| T2 | FAQ, three questions | `docs/faq.md` | | | landed | `<sha>` | `test -s docs/faq.md` | close: nothing depends on it |

## Hard rules

- Only the coordinator touches the main tree. Workers commit on their own branch and never land or push.
- Land one task at a time, fast-forward only. A rebase conflict means: `git -C ../wt/t<n> rebase --abort`, mark the row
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
- **Decisions.** Reversible choices taken without asking go to `coordinator-decisions.md` in `kb/plans`, which outlives the rows.
- **Hooks.** A hook block names its own remedy; the usual one is the whole-file read guard, answered by grep or a ranged read.
- **Collisions.** Besides files, parallel trees share anything outside the checkout: ports, container names, a shared build
  cache. Run those tasks one at a time. Installing a shared library changes what other trees resolve: give each tree its own
  package cache, or run such a task alone.
- **Leftovers.** `git worktree list` should show only the main tree when a round ends cleanly. Landed, clean trees are
  removed without asking; any other tree is saved first (stash, branch kept) before it is dropped, and kept if that fails.

## Verify

After the example, the main tree has both files and no extra trees:
`git worktree list && test -s docs/glossary.md && test -s docs/faq.md && tools/syn/syn kb-check-links`
The list shows one line, and the other commands exit 0. Only the last command needs Java 25 and Maven; the rest need git alone. The first `syn` run downloads from Maven Central, so it needs network access.
