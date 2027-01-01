# Coordinator prompt templates

Used by the [coordinate skill](SKILL.md). Each prompt is self-contained: the agent sees nothing else. Copy a template whole
and fill the `<...>` fields; do not retype one from memory. `<worker limit>` is yours to set to suit your model's window (for
example about 120k tokens of context; an example, not a requirement). It is separate from the coordinator's own limit.

Never put a secret in a prompt.

## Worker

```
You start in your own git worktree (a detached checkout of the superproject with its submodules, created for you under ../wt).
Work only there and never change the main tree. Run `git branch --show-current` and `pwd` once before any change; if the
directory is the main tree, or a path is refused for permission, change nothing and reply `blocked:` with what you saw.
Use one simple command per call: a `cd` on its own does not carry over to the next call, so use the command's directory option.
Task <id>: <goal in 1-3 sentences, or: read <absolute path of kb/plans/entries/<id>.md> for the goal and the verify command>.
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
file in your scratch or temporary directory (the one thing you may write outside your tree), then grep it for the result and
failure lines and read the ranges around failures.
If a hook blocks a command, read the block message: it names the remedy. The common one is the whole-file read guard
(a large file read in full): grep, or read with an offset and a limit, instead of `cat` or a whole-file read.
Commit in your tree with exact-path `git add` (never `git add -A` or `git add .`).
Do NOT push, merge, rebase onto other trees, or touch anything outside your tree. The coordinator lands your commit.
At <worker limit, for example about 120k tokens> of context, or if the task is bigger than it looked, stop at a safe point (commit what is complete)
and reply `needs-split:` with a proposed split and what a fresh worker needs to continue. Do not compact mid-task.
Reply in at most 15 lines: status (done | blocked | needs-split), commit SHA, tree path, files changed,
the verify command's result (quote its exact result line, for example Maven's `BUILD SUCCESS` and `Tests run:`;
if it prints nothing, give the command and its exit code, for example
`test -s docs/faq.md`: exit 0; add failing test names; the coordinator bounces a hand-back without this), anything left undone, a `hooks:` line naming any unhelpful hook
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

## Closing agent

Sent to the `worker-lean` agent, working in the main tree, when an item or row is verified finished
([rules](task-table.md#open-items-and-closing)).

```
Work in the main tree at <absolute path>. Close these finished rows and Open items in the coordinator plan, one command
each, with `--apply --commit-kb`: a row with `tools/syn/syn coord-close-row <ID> --sha <landed sha>` (add
`--serves none --reason "<text>"` when its `serves` cell is `none`, and `--evidence <ITEM>=<TEXT>` for each Open item that
names it), an item with `tools/syn/syn coord-close-item <ITEM> --evidence <TEXT>`. Evidence per entry (commit SHA and result line, or the named
check, about 300 characters at most):
<id or item: its evidence, one per line>.
Run each command without `--apply` first and read what it would remove. If an entry is not clearly finished, or another row
depends on it, leave it and say why. Do not touch other changes. Do NOT push.
Use one simple command per call (no chains, command substitution, heredocs or loops).
Reply in at most 5 lines, plus one line per row or item: commit SHA, what you removed, what you left and why.
```

## Handover reconcile

Sent to the `worker-lean` agent by the [handover skill](../handover/SKILL.md). Read only.

```
Report the state of the repository whose main tree is at <absolute path>. Change nothing: no edits, commits, pushes,
stashes or removals. This session's trees: <paths, from the worker reports or `tools/syn/syn worktree-sweep` (a dry run)>.
The repositories are the superproject at <path>, `<path>/kb` and each submodule. For each one (call it <repo>) check:
`git -C <repo> status --short`; `git -C <repo> worktree list`; for each tree its `status --short` and whether its
HEAD is in <main branch> (`git -C <repo> branch --contains <sha> <main branch>`); unpushed commits
(`git -C <repo> log --oneline --branches --not --remotes`; say so if there is no remote).
Use one simple command per call (no chains, command substitution, heredocs or loops). Filter or count long output.
Reply in at most 15 lines: dirty files (and which are this session's, or unknown), unpushed commits per repository, trees as
live, landed or unlanded with their last SHA, and anything you could not determine.
```

## Push or deploy

Only for a push the user asked for, or a deploy the user asked for or a written project rule authorises.

```
Do this one action: <push <branch> to <remote> | deploy <what> to <environment>>, from <path>.
Authority: <the user's request; for a deploy it may instead be a project rule and where it is written>. It covers this action and environment only;
if anything else seems needed, stop and report.
Use <the project's command>. Push a submodule before the superproject commit that points at it. Never force, never bypass a hook or check.
Afterwards run: <post-check command>. Do not start another attempt or a rollback without being told to.
Reply in at most 5 lines: what ran, what was pushed or deployed (SHA), the post-check's exact result line, anything unproven.
```
