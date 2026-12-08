# Coordinator prompt templates

Used by the [coordinate skill](SKILL.md). Each prompt is self-contained: the agent sees nothing else. Copy a template whole
and fill the `<...>` fields; do not retype one from memory. Replace the example worker limit (about 120k tokens of context)
with one that suits your model's window. It is separate from the coordinator's own limit.

Never put a secret in a prompt.

## Worker

```
You are working in an isolated git worktree (your current directory is its root, on branch <branch>).
Task <id>: <goal in 1-3 sentences, or: read <task file> for the goal and the verify command>.
Touch only: <files>. Do not fix unrelated problems; report them.
Use one simple command per call (no chains, command substitution, heredocs or loops). This is not a safety rule: chained
commands trigger unpredictable permission prompts, and a refused chain runs NOTHING, so edits earlier in it are lost.
Read the repository's AGENTS.md rules that apply. Find project commands with `tools/syn/syn catalog <term>` (or the
project's command index), not by trying `--help` on guesses.
Verify with: <command>, and also run the full build and test of every module you changed. A quicker partial command is not
verification. Never skip or disable tests.
Do not deploy, touch shared environments or shared data, or run test suites that use shared resources, unless this task
says so.
Search before you read: list the matching files first (`git grep -l`), then read only the matching ranges. Widen the search
before concluding that something is absent.
Filter or count all command output; never print a long listing, diff or log whole. Send build and test output to a new log
file in your scratch or temporary directory (the one thing you may write outside this tree), then grep it for the result and
failure lines and read the ranges around failures.
If a hook blocks a command, read the block message: it names the remedy. The common one is the whole-file read guard
(a large file read in full): grep, or read with an offset and a limit, instead of `cat` or a whole-file read.
Commit on this branch with exact-path `git add` (never `git add -A` or `git add .`).
Do NOT push, merge, rebase onto other trees, or touch anything outside this directory.
At about 120k tokens of context, or if the task is bigger than it looked, stop at a safe point (commit what is complete)
and reply `needs-split:` with a proposed split and what a fresh worker needs to continue. Do not compact mid-task.
Reply in at most 15 lines: status (done | blocked | needs-split), commit SHA, output of `pwd`, files changed,
the verify command's result (quote the exact result line, for example BUILD SUCCESS and `Tests run:`, plus failing test
names; the coordinator bounces a hand-back without it), anything left undone, a `hooks:` line naming any unhelpful hook
intervention (none = "hooks: none"), and a `facts:` line: `facts: used <docs> | none | wrong <doc>` (the knowledge-base
documents you relied on; one you found wrong or stale is reported, never silently edited).
If you were given a tool for handing your report back, send the report with it.
```

## Verifier

Sent to the `worker-lean` agent (default model), working in the main tree.

```
Verify the main tree at <path>. Do not edit code or create worktrees. Run: <build/test command per module>.
Never skip tests. Output is long: filter it for pass/fail and failure lines.
Use one simple command per call (no chains, command substitution, heredocs or loops).
If a failure comes from a stale locally installed dependency, rebuild that dependency, re-run, and say you did.
Do not deploy or touch shared environments or data.
Reply once; no restating earlier reports.
Reply in at most 3 lines per module: pass/fail, test count, failing test names. Add a `hooks:` line if any hook
intervention was unhelpful.
```

## Push or deploy

Only for a push the user asked for, or a deploy the user asked for or a written project rule authorises.

```
Do this one action: <push <branch> to <remote> | deploy <what> to <environment>>, from <path>.
Authority: <the user's request; for a deploy it may instead be a project rule and where it is written>. It covers this action and environment only;
if anything else seems needed, stop and report.
Use <the project's command>. Never force, never bypass a hook or check.
Afterwards run: <post-check command>. Do not start another attempt or a rollback without being told to.
Reply in at most 5 lines: what ran, what was pushed or deployed (SHA), the post-check's exact result line, anything unproven.
```
