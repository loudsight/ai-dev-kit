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
- [task-table.md](task-table.md): columns, statuses, task files, closing, decision log, plan size.

Use the prompt templates whole, never from memory. After a context compaction, re-read this skill and the plan before acting.

## At session start

1. If a `coordinator-handover.md` file exists in `kb/plans`, read it **first**. Every claim in it is unverified: have a worker check it
   and act on it. Each in-flight entry, and each line marked `next session:`, becomes a `ready` row in the first dispatch.
   Once its content is in the plan (rows, and Open items for anything left over), delete the file and commit both.
2. Read the plan, its `## Open items` included. No plan file means an empty table. Delete the template's `EXAMPLE` row and
   item if still there. Never read the done archive.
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
- [ ] Landed trees are removed; `git worktree list`, in each repository that had a task, shows only trees the table accounts for, or trees that are not yours.
- [ ] The plan is committed. If the session is ending with work left, the handover skill has run.
- [ ] New entries in the decision log are listed in the report.
- [ ] Every item waiting on the user has been put to them in one ask-the-user call.

## Correctness first

Correctness outranks speed and ease. The cheapness rules below never justify a weaker check, a skipped verification, a
smaller test or an unproven claim.

- **A claim is only as strong as its evidence.** "Verified" means the exact module's test command or a live check ran and
  passed. A check that could not run (a skipped post-deploy check, a live check that was impossible, a unit test only against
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
  the reason in the row. Retry first, then raise effort or model.
- The coordinator session itself needs little: a smaller, faster model at low effort. How you choose a model is specific to
  your agent.

## Rules that keep it cheap

Long-lived coordinators that relayed status by message and polled for results grew their context until each call was
expensive. So:

- **The coordinator does bookkeeping only.** This is the whole list of what runs in this session:
  - read and edit the plan, its task files and the decision log; read and delete the handover file;
  - `git worktree list`, `add` and `remove`; `git switch` a submodule to its main branch; commit a submodule pointer; `git stash push` to save a tree before dropping it; `git branch -d`;
  - `git rebase` in a task tree (and `--abort`), `git merge --ff-only` in the main tree;
  - exact-path `git add`, `git rm` and `git commit` of plan files; reading the closing commit;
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

`../wt` and `../kb` are outside the directory your agent was started in (`docs/LAYOUT.md`). In Claude Code, once per session
and before the first dispatch, ask the user to run `/add-dir ../wt` and `/add-dir ../kb`, or to start the session with
`claude --add-dir ../wt ../kb`. Only the user does this; never edit settings to widen access yourself. Without it, a read,
edit or command there can stop at a permission prompt, which names the subagent that asked. If it is declined, or cannot be
asked, the tool call fails with a permission error: the worker replies `blocked` and must not work in the main tree instead.
The step grants access to the directories; your other permission rules still apply, so commands may still prompt.

## Round

1. **Intake.** Add each new task as a row (`T<n>`, goal, `touches`, `blocked-by`, verify command, status `ready`). Ask only
   when a goal or verify command is unclear.
2. **Choose.** Dispatch all `ready` rows whose `blocked-by` rows are `landed`, up to your maximum (for example 4 to 6). Two
   tasks that touch the same files or module are sequenced, not parallel. Tasks that use a shared fixed resource (a port, a
   container name) run one at a time. So does a task that installs a shared library into a package cache other trees resolve
   from, unless each tree has its own cache. If the main branch has a `broken` row, dispatch only its fix. If the plan is over
   its [size limit](task-table.md#plan-size), dispatch only work that shrinks it.
3. **Create a tree per task** in the repository it changes (`<repo>`: `.` for the superproject, a submodule folder, or `kb`;
   see `docs/LAYOUT.md`), on a branch named for the task: `git -C <repo> worktree add -b t<n> <wt>/t<n> main`, where `<wt>` is
   the absolute path of `../wt` (`main` here and below stands for that repository's main branch). Record the repository and
   path in the row, set it `running`. First run `git -C <repo> worktree list` and deal with leftovers (step 8).
4. **Dispatch** one background subagent per task, all in one message, each with the [worker prompt](prompts.md) filled in
   with its tree's **absolute path** and branch. A subagent starts in your directory, the main tree, and Claude Code's Agent
   tool has no working-directory parameter: only the prompt keeps the worker in its tree. Do not use the Agent tool's
   `isolation: "worktree"` option instead: it makes its own temporary tree, by default from the remote's default branch, not
   the tree and branch in the row. The default agent for workers and verifiers is
   `worker-lean` (`.claude/agents/worker-lean.md`); use a general agent only when the task needs a tool it lacks (a
   browser, a skill, a connector, a subagent). A `blocked: missing tool` reply is dispatched again to an agent that has the
   tool.
5. **Wait** for notifications. Do not inspect the trees.
6. **On each report**, record the commit SHA and verify result in the row. `blocked` and `needs-split` go to the row's next
   action, not into more dispatches this round. Every "left undone", "unrelated problems" and "could not determine" line
   becomes an Open item at once (one line each) unless it was fixed this round.
7. **Land**, one at a time, only rows whose report **quotes the verify command's exact result line** (for example Maven's
   `BUILD SUCCESS` and test-count line, or pytest's `5 passed in 0.12s`), or, for a command that prints nothing, **names the
   command and its exit code** (`test -s docs/faq.md`: exit 0). A bare "verify: pass" is not evidence: send the hand-back
   back to the worker. A row with no commit closes on a named passing check instead. Land with `git -C <wt>/t<n> rebase main`, check that
   `git -C <repo> branch --show-current` prints `main`, then `git -C <repo> merge --ff-only t<n>`. If `<repo>` is a submodule,
   commit its new pointer in the superproject (`git add <module>`, `git commit`). A conflict or a refusal: run `git -C <wt>/t<n> rebase --abort`, record the
   reason, mark the row `done-unlanded`, go on. Never push unless the user asked.
   Then dispatch a **verifier** for the changed modules. Pass: `landed`. Fail: `broken`, the fix becomes a task, and land
   nothing further this round.
8. **Clean up.** Remove landed, clean trees without asking: `git -C <repo> worktree remove <wt>/t<n>` then
   `git -C <repo> branch -d t<n>`.
   Unlanded trees stay, and stay in the table. To drop one (its row is `dropped` and no agent is in it), save it first:
   `git -C <wt>/t<n> stash push --include-untracked -m t<n>` for uncommitted changes (ignored files are not saved), and keep
   the branch for its commits. If saving fails, keep the tree. Never remove a tree this plan did not create, or the `<wt>/kb` link.
9. **Record.** Update rows and `## Open items` ([how](task-table.md#open-items-and-closing)), and close what is verified
   finished, now. Read the closing commit before accepting it.
10. **Report** the table in a few lines (landed, broken, waiting, needs-split, what the user must decide, new decision-log
    entries, rows and items removed) and commit the plan file with an exact-path `git -C kb add`. Run the Round-end checklist, then
    end the turn in one of the three ways above: if the user gave more work or ready rows remain, start the next round; if
    rows are blocked or waiting on the user, apply the No-stall rule; when the session rule says to, run the handover skill.
