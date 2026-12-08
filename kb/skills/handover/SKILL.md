---
name: handover
description: "Pause a coordinator or other long session safely: stop intake, let every live agent reach a safe-to-pause state, reconcile trees and unpushed commits, and write a handover file with resume instructions so the next session can pick up without trusting anything stale. Use when asked to pause, hand over or end a coordinator or long session, or when context is genuinely nearly full. Ends the session only after the handover is committed."
argument-hint: "(no argument)"
---

# Handover

A deliberate pause. It works inside a `/coordinate` session and obeys its rules
([the coordinate skill](../coordinate/SKILL.md), "Rules that keep it cheap" and the Round steps for landing and clean-up):
the coordinator does bookkeeping only here, and everything else goes to short-reply agents. State lives in
`coordinator-plan.md` and `coordinator-handover.md` in `kb/plans`.

**When.** The user asks to pause, or the coordinate skill's handover trigger fires (context, the tool's remaining-context
indicator, or a spent session budget). Measure, do not guess: check actual context before declaring pressure.

## Steps

1. **Stop intake.** Dispatch no new tasks; land nothing unverified. No polling or `sleep`: wait for completion
   notifications (or one monitor call). List the live agents to see what is running.
2. **Classify every live agent and task** and act by its safe-to-pause state. Never stop an agent in the middle of a git
   operation, a landing, a push or a deploy.

   | State | Action |
   |---|---|
   | Worker committed and replied | Done: land per the coordinate Round if the report quotes a passing verify line |
   | Verifier mid-build | Wait (read-only, short) |
   | Push agent | Wait until it reports; never interrupt a push |
   | Deploy running | **Never stop.** Wait for the post-deploy verdict; record the run id and log path; have an agent summarise the log |
   | Anything writing to a shared environment's data or a remote host | Wait |
   | Long worker not near done | Ask the user: wait, message it to reach a clean commit point and report, or stop it and record its tree and last commit as unlanded |

3. **Reconcile** through a read-only short-reply agent ([reconcile prompt](../coordinate/prompts.md#handover-reconcile)). It
   reports: `git status` of the main tree and of `kb`; unpushed commits per repository (superproject, `kb`, each submodule);
   the worktree list (live, landed, unlanded trees); whether the main tree holds any of this session's own uncommitted
   changes; and anything waiting on the user.
   **Push only when asked** (through a short-reply push agent; a public repository may need a pull request); otherwise list
   the unpushed commits in the handover. **Never deploy as part of a handover.**
4. **Write the handover.** Rewrite `coordinator-handover.md` beside the plan, whole: a separate file, never the plan; state
   only; never appended to. Start it with `**Handover <date>**` (what is merged, in flight, unverified, unpushed). Add
   `### Resume instructions` under it: one entry per in-flight item (template below), any other action the next session must
   take as a line starting `next session:`, then the rules for the next coordinator (below), copied in or linked here.
5. **Open items check** as in [task-table.md](../coordinate/task-table.md): add items as they arise, close one only with
   named evidence, have a short-reply agent run `git -C kb diff plans/coordinator-plan.md`, and list every removed bullet to
   the user before saving. Commit exact paths: `git -C kb add plans/coordinator-plan.md
   plans/coordinator-handover.md`, then `git -C kb commit`. Push it only under the rule in step 3.
6. **Report** in a few lines:

   | landed | unlanded | stopped | unproven | unpushed | waiting on user |
   |---|---|---|---|---|---|

   Ask anything waiting on the user in one question call. End with "Start a fresh session with /coordinate". End the
   session on this skill's authority only **after** the handover is committed.

## Resume instructions entry (template)

```
- <id> — tree: <path> — last commit: <sha> (<repo>)
  done: <what is committed>
  undone: <what is left>
  verified: <named evidence: module and its verify result, post-deploy verdict, ...> | unproven: <claim, why>
  first action: <exact safe first step for the next coordinator>
```

## Rules for the next coordinator (put these under Resume instructions)

- Read this file **first**. Every claim is unverified until re-checked by a worker: `git log` in the tree, `git cherry`
  against the main branch, the verify command re-run.
- Each in-flight entry and each `next session:` line becomes a `ready` row in the first dispatch, not a note.
- Once acted on, delete this file; anything left over becomes an Open item.
- The live-agent list is empty in a new session: the old agents are gone, and a message cannot cross sessions.
- A stopped worker's tree is resumed by dispatching a **new** worker whose prompt names the tree path and last SHA and says
  "continue in that tree" (or discard and redo: the user's choice). Never assume the old agent lives.
- Interrupted deploy: first have an agent read the run's summarised log, the current container or service state and whether
  a deploy lock is still held. Never re-run the deploy until the post-deploy verdict is known; a rollback needs the user's
  go.
- Landed-but-unverified row: dispatch the main-tree verifier before anything else.
- Unpushed commits: list them; push only when asked.
- Waiting-on-user questions: ask them at the start, in one call.
- Dirty main-tree files that are not ours: leave alone.

## Rules

- Ask open questions through your agent's question tool, all in one batched call.
- Reports to the user are terse: a table or a few lines, naming what ran, what it showed and what is unproven.
- Never drop or shrink a user request; an unfinished one becomes an Open item.
- Correctness first: a claim is only as strong as its evidence; anything not re-checked is **unproven**.
