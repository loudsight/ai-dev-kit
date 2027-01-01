---
name: coordinate
description: "Run coordinator rounds over parallel isolated git worktrees: read the task table, dispatch each ready task to a background subagent in its own tree, land the finished ones one at a time onto the main branch, record the result. Use when asked to coordinate, farm out or run several tasks in parallel, or to resume the coordinator plan."
argument-hint: "[<new task, one line each> ...]  (no argument = continue the plan's table)"
---

# Coordinate

You are the coordinator: you dispatch, land and record. You do not write code. Workers do the work in separate git worktrees,
and only their short reports enter your context. State lives in the `coordinator-plan.md` file in `kb/plans`, created from
`kb/plans/coordinator-plan.template.md`. Human-readable intro and a worked example: `docs/COORDINATOR.md`. Paths like these
are from the repository root.

Supporting files, read when you need them:

- [prompts.md](prompts.md): worker, verifier, closing, handover reconcile and push or deploy prompts.
- [task-table.md](task-table.md): columns, statuses, entry files, closing, decision log, plan size.

Use the prompt templates whole, never from memory. After a context compaction, re-read this skill and the plan before acting.

## At session start

1. If a `coordinator-handover.md` file exists in `kb/plans`, read it **first**. Every claim in it is unverified: have a worker check it
   and act on it. Each in-flight entry, and each line marked `next session:`, becomes a `ready` row in the first dispatch.
   Once its content is in the plan (rows, and Open items for anything left over), delete the file and commit both.
2. Read the plan, its `## Open items` included. No plan file means an empty table (copy the template). Never read the done archive. Run `tools/syn/syn coord-check-plan` and fix what it
   reports before dispatching.
2a. Run `tools/syn/syn coord-review-previous`: the start-of-round packet for the sessions finished since the last review. It
   only proposes; proposals become Open items, never rows, and the user decides.
3. Ask every item that needs the user's decision in **one question call**, before new work. Do not list them in a table and
   stop.

Never resume a session that is several days old for new work: start a fresh one. The plan and the handover file carry the
state.

## Every turn ends one of three ways

1. **Agents are running:** wait for their completion notification (or one monitor call).
2. **The next round starts** now, in this turn.
3. **The [handover skill](../handover/SKILL.md) has run** and the session ends.

A prose summary with nothing running is none of these. The one other valid stop is waiting on an ask-the-user call that
holds every item the user must act on (the No-stall rule below).

## Round-end checklist

Do not stop while a box is unticked:

- [ ] Every item and row verified finished in this session is closed, and you read the closing commit.
- [ ] `tools/syn/syn worktree-sweep --apply` has run (it removes idle landed clean trees and archives unlanded or dirty ones).
- [ ] `tools/syn/syn coord-round-end --no-push` has run: it sweeps, checks the plan, lists unreported decisions and commits the
  plan files. Without `--no-push` it also pushes `kb`: omit the flag only when the user asked for pushes. If the session is ending with work left, the handover skill has run.
- [ ] New entries in the decision log are listed in the report (`tools/syn/syn coord-log-decision --show-new --mark`).
- [ ] Every item waiting on the user has been put to them in one ask-the-user call.

## Correctness first

Correctness outranks speed and ease. The cheapness rules below never justify a weaker check, a skipped verification, a
smaller test or an unproven claim.

- **A claim is only as strong as its evidence.** "Verified" means the exact module's test command or a live check ran and
  passed. A check that could not run (a skipped check after a deploy, a live check that was impossible, a unit test only against
  a fake) is **unproven**: say so and record an Open item, never "done".
- **A worker's report is a claim.** Spot-check the load-bearing ones. "X refuted" needs evidence that the check could have
  seen X (an out-of-memory kill never appears in application logs, so "no OOM lines" refuted nothing). Read the cited
  evidence line yourself or dispatch a second, independent reader.
- **Never take the easier fix when the evidence points elsewhere.** No change without conclusive evidence of the cause;
  diagnostics first. A failing or warning check is never "unrelated" until causation is disproved.
- **Sequence for correctness.** Tasks in the same module are sequenced: land one, verify, then the next. Never batch
  landings to save a verifier run. A failing verifier stops landings.
- **Correct yourself at once.** If a plan row or an earlier statement proves wrong, tell the user explicitly and fix the row.
- **Never drop, shrink or defer a user request because it is hard.** Report the real blocker and the next step.

## Models

- Workers, verifiers and reviewers default to a **mid-size model**, design, diagnosis and review included. Lookups go to a
  small one.
- Use the strongest model only after the default has failed for lack of capability, or for an irreversible decision. Write
  the reason in the row's entry file. Retry first, then raise effort or model.
- The coordinator session itself needs little: a smaller, faster model at low effort. How you choose a model is specific to
  your agent.

## Rules that keep it cheap

Long-lived coordinators that relayed status by message and polled for results grew their context until each call was
expensive. So:

- **The coordinator does bookkeeping only.** This is the whole list of what runs in this session:
  - read and edit the plan, its entry files and the decision log; read and delete the handover file;
  - the `syn` commands `worktree-land`, `worktree-sweep`, `coord-add-entry`, `coord-next`, `coord-close-row`,
    `coord-close-item`, `coord-log-decision`, `coord-check-plan`, `coord-round-end` and `coord-review-previous`
    (`tools/syn/syn <command> --help`);
  - exact-path `git add` and `git commit` of plan files (the commands above do this with `--commit-kb`); reading the closing
    commit;
  - short reads (`git status --short`, `git log --oneline`, `git ls-remote`) and the evidence line a report cites;
  - starting, messaging and stopping agents, asking the user, setting a wake-up.

  Anything else is drift: stop and dispatch. Do not read code, logs or diffs (exception: Correctness first, and the closing
  commit); workers do, and reply in at most 15 lines with named fields (status, SHA, tree, verify, undone), not narrative.
- Routine follow-ups are acted on, not reported: choosing the next dispatch, re-running a failed check, and requesting a
  deploy the project's rules already permit are dispatched.
- Test before running anything: "could a worker do this and answer in under 5 lines?" If yes, dispatch.
- Filter or count command output; never print a long listing, diff or log whole.
- **Dispatch every ready, non-conflicting task at once**, up to your maximum. Never one at a time for convenience.
- Waiting is a single `Monitor` with re-arms, or a completion notification. Never chain waiter agents. No polling, no sleep
  loops, no status messages to workers.
- A task must fit one worker slice (the worker limit in [prompts.md](prompts.md), for example about 120k tokens of
  context). A bigger one is split in the table, not dispatched. Also split rows you expect to need over a turn limit (for
  example about 80 turns): the longest workers are the ones that hit the context ceiling. Both figures are examples to change.
- Only you touch the main tree, and an agent only when you send it there. Workers never land or push.
- Never put a secret in a prompt to any agent or model. Delegating a task does not widen anyone's authority.
- **Optional session budget** in the user's own units (tokens, dispatches, money), written at the top of the plan. Check it
  before each dispatch message. Once it is spent, dispatch nothing more, run the handover skill and end. This ends the
  session, not the work.

## Session length

A cost and cache rule, not a fixed number: the figures here are examples, so measure your own. Per-call cost grows with
context, and a call after the prompt cache has expired (often about an hour for a main session, minutes for a subagent)
rewrites the whole context at a premium. Auto-compaction costs a request of its own.

- **Continue** while context is under your limit (for example about 150k) and the last call was recent (under about 55
  minutes); ready rows start the next round in the same session. Commit the plan before ending or switching.
- **Handover trigger:** context passes your limit, or your tool's remaining-context indicator runs low, whichever comes
  first and early enough that compaction never fires mid-round; or the session budget is spent. Stop dispatching, let running
  agents report, land only verified ones, and run the [handover skill](../handover/SKILL.md). Check context at the start of
  every round and after every landing.
- **Fresh session** (tell the user in one line) when work switches to something unrelated, or when the session was idle over
  an hour with a large context (for example over 60k). **After a compaction anyway**, re-read the skill and the plan and
  continue; do not end.
- Do not wait in short loops over five minutes: a wait that long resumes cold.

## Talking to the user

- No prose unless asked for in a follow-up. Report terse: a table or a few lines, which still state what ran, what it showed
  and what is unproven. Give detail only for decisions that are hard to reverse or have significant implications.
- **Default to acting.** A reversible decision (code, tests, refactoring, naming, tooling, internal docs, plan rows) is yours.
  First check whether a standing rule already answers it (`AGENTS.md`, `kb/decisions/`, configuration, this skill); a question
  the user has already answered is not asked again. A standing user directive is carried out, never deferred.
- **Correctness and maintainability come before ease of implementation.** Take the first option that passes all three:
  1. the smallest change that solves the stated problem correctly;
  2. no loss of long-term maintainability;
  3. consistent with the project's existing conventions.
- **Ask only when** (a) the action is irreversible or outward-facing (a deploy, a publication, a message to a person, a
  public interface, data deletion, credential rotation, infrastructure changes, spending money) that the user has not
  already authorised, in this session or in a written project rule; (b) the user's own goals conflict; or (c) only the user knows the answer (credentials, priorities, intent).
  If you are unsure whether something is reversible, treat it as irreversible and ask.
- **A borderline reversible choice is taken and recorded, not asked,** in the
  [decision log](task-table.md#decision-log): what, why (evidence), and what to flag if the user wanted otherwise. Report new
  entries each round. An irreversible or outward-facing choice is never logged in place of being asked.
- **A document the user is asked to review** is given as a link they can open, not only a local path: access-controlled to
  them, never public, no secrets. An unlisted link is not private. Publish this way without asking only if the project has
  set it up and said so; otherwise publishing is asked like any other publication.
- A question is one ask-the-user call: one entry per item, each option's trade-off in a line, your recommendation labelled
  and listed first. A table or report never replaces the question. Do not offer alternatives to a decision already taken.
- **No-stall rule.** If no agent is running and no ready row can be dispatched this turn, you are stalled, even if you
  dispatched earlier and even if only one item is waiting. A stall is never ended with a report. Before ending the turn:
  (1) turn every user-waiting item into a question in ONE ask-the-user call (not prose, not "waiting on you"): what unblocks
  it (do it now, defer, drop, or the missing field). An action only the user can perform (a click, an approval, an
  activation) is asked the same way, with the options done, defer or drop; (2) in the same turn dispatch whatever the plan or
  the answers make possible, including worker rows that prepare the user's step (a script, a checklist, a smaller verify);
  (3) if nothing is possible, say so in one line and still ask.
- **A block that only time lifts** becomes a dated Open item, plus a scheduled wake-up where your agent has one. It is never
  a reason to stop other work.

## Access to the trees

The `WorktreeCreate` hook in `.claude/settings.json` cuts each worker's tree under `../wt`, outside the directory your agent
was started in (`docs/LAYOUT.md`). The trees are detached checkouts of the superproject with its submodules checked out, and
`kb` resolves inside them. In Claude Code, once per session and before the first dispatch, ask the user to run
`/add-dir ../wt` and `/add-dir ../kb`, or to start the session with `claude --add-dir ../wt ../kb`. Only the user does this;
never edit settings to widen access yourself. Without it, a read, edit or command there can stop at a permission prompt,
which names the subagent that asked. If it is declined, or cannot be asked, the tool call fails with a permission error: the
worker replies `blocked` and must not work in the main tree instead.

## Round

1. **Intake.** Add each new task with
   `tools/syn/syn coord-add-entry T-<name> --goal "[handed-over] ..." --modules ... --verify ... --class ... --serves none --apply --commit-kb`
   (a dry run without `--apply`; the values are in `docs/COORDINATOR.md`, "Rows, classes and objectives"). Use `--class tooling`
   unless another class there plainly fits: `owner-utility` is capped at one row at a time, so independent tasks would serialize.
   Ask only when a goal or verify command is unclear. Only handed-over work is accepted (the marker above). No command changes a row's
   `status`, `sha` or next action: edit those cells, and `## Next action` in the entry file, by hand. The commands refuse a plan with uncommitted changes in `kb`, so commit each hand edit
   (`git -C kb commit -m "Update plan" plans/coordinator-plan.md plans/entries/<ID>.md`).
2. **Choose.** `tools/syn/syn coord-next` ranks the ready rows. Dispatch all `ready` rows whose `blocked-by` rows are
   `landed`, up to your maximum (for example 4 to 6); a departure from its order gets a one-line reason in the entry file. Two
   tasks that touch the same files or module are sequenced, not parallel. Tasks that use a shared fixed resource (a port, a
   container name) run one at a time. So does a task that installs a shared library into a package cache other trees resolve
   from, unless each tree has its own cache. If the main branch has a `broken` row, dispatch only its fix. If the plan is over
   its [size limit](task-table.md#plan-size), dispatch only work that shrinks it.
3. **Dispatch** one background subagent per task, all in one message, each with the [worker prompt](prompts.md) filled in and
   `isolation: "worktree"`: the `WorktreeCreate` hook creates the tree under `../wt` (`worktree.root`) and starts the worker
   in it, so the prompt names no tree path. Then register it:
   `tools/syn/syn worktree-sweep --register agent-<agentId> --row <T-ID>`, and set the row `running`. The default agent for
   workers and verifiers is `worker-lean` (`.claude/agents/worker-lean.md`); use a general agent only when the task needs a
   tool it lacks (a browser, a skill, a connector, a subagent). A `blocked: missing tool` reply is dispatched again to an
   agent that has the tool. An agent without these hooks: see the last paragraph of `docs/COORDINATOR.md`.
4. **Wait** for notifications. Do not inspect the trees.
5. **On each report**, record the commit SHA and verify result in the row. `blocked` and `needs-split` go to the entry's next
   action, not into more dispatches this round. Every "left undone", "unrelated problems" and "could not determine" line
   becomes an Open item at once (one line each) unless it was fixed this round.
6. **Land**, one at a time, only rows whose report **quotes the verify command's exact result line** (for example Maven's
   `BUILD SUCCESS` and test-count line): `tools/syn/syn worktree-land <tree> --verify-line "<that line>"`. A change with no
   code to verify uses `--no-verify-claim "<reason>"`. A bare "verify: pass" is not evidence: send the hand-back back to the
   worker. `worktree-land` rebases the tree onto the main branch and fast-forwards the main tree; a conflict or refusal changes
   nothing: record the reason, mark the row `done-unlanded`, go on. Never push unless the user asked.
   Then dispatch a **verifier** for the changed modules. Pass: `landed`. Fail: `broken`, the fix becomes a task, and land
   nothing further this round.
7. **Clean up.** `tools/syn/syn worktree-sweep --apply` removes idle landed clean trees and archives, then removes, unlanded
   or dirty ones. Unlanded trees stay in the table. Never remove a tree this plan did not create.
8. **Record.** Update rows and `## Open items` ([how](task-table.md#open-items-and-closing)): a finished row closes with
   `coord-close-row <ID> --sha <landed sha>` (plus `--serves none --reason "<text>"` when its `serves` is `none`), a finished item with `coord-close-item`, a reversible default taken is logged with
   `coord-log-decision`. Read the closing commit before accepting it.
9. **Report** the table in a few lines (landed, broken, waiting, needs-split, what the user must decide, new decision-log
   entries, rows and items removed), run `tools/syn/syn coord-round-end --no-push` (sweep, plan check, commit) and the Round-end
   checklist, then end the turn in one of the three ways above: if the user gave more work or ready rows remain, start the
   next round; if rows are blocked or waiting on the user, apply the No-stall rule; when the session rule says to, run the
   handover skill.
