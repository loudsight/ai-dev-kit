# Command guards: an example

A rule in `AGENTS.md` is advice. This example makes a few of those rules mechanical with standard Claude Code settings: no
script file and nothing from this kit's `syn` commands. It is **not switched on** in the kit; merge it into your
`.claude/settings.json` if you want it. It needs `jq` and a POSIX shell.

| Command | Decision |
|---|---|
| `git add -A`, `git add --all`, `git add .`, `git add ./` | deny |
| `--no-verify` on any git subcommand, `git commit -n` | deny |
| `git push` with `--force`, `-f`, `--force-with-lease`, `--delete`, `-d`, `--mirror`, or a `+branch` or `:branch` refspec | ask |
| `git reset --hard`, `git clean -f`, `git branch -D` | ask |
| `rm` with `-r`, `-R` or `--recursive` | ask |

*Deny* refuses the call and gives the agent the reason, so it can do the right thing instead. *Ask* shows you a permission
prompt.

## The settings

Merge the `PreToolUse` entry beside any you already have (this kit ships one for large file reads); do not replace the file.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "command -v jq >/dev/null 2>&1 || { echo 'command guard: jq is not installed' >&2; exit 2; }; jq -c '((.tool_input.command // \"\") | gsub(\"\\n\"; \";\")) as $c | \"(^|[;&|( ])git( +-[Cc] +[^ ;&|]+)* +\" as $git | \"($|[ ;&|)])\" as $end | def hit($re): $c | test($re); def out($d; $r): {hookSpecificOutput: {hookEventName: \"PreToolUse\", permissionDecision: $d, permissionDecisionReason: $r}}; if hit($git + \"add( [^;&|]*)? (-A|--all|[.]/?)\" + $end) then out(\"deny\"; \"Stage exact paths, not everything.\") elif hit($git + \"[a-z-]+( [^;&|]*)? --no-verify\" + $end) or hit($git + \"commit( [^;&|]*)? -[aeiopqsvz]*n[a-zA-Z]*\" + $end) then out(\"deny\"; \"Do not skip hooks. Fix what the hook reports.\") elif hit($git + \"push( [^;&|]*)? (-f|-d|--force|--force-with-lease(=[^ ]*)?|--delete|--mirror|[+:][^ ;&|]+)\" + $end) then out(\"ask\"; \"This push can destroy remote history.\") elif hit($git + \"(reset( [^;&|]*)? --hard|clean( [^;&|]*)? (-[a-zA-Z]*f[a-zA-Z]*|--force)|branch( [^;&|]*)? -D)\" + $end) then out(\"ask\"; \"This can discard work that is not recoverable.\") elif hit(\"(^|[;&|( ])rm( [^;&|]*)? (-[a-zA-Z]*[rR][a-zA-Z]*|--recursive)\" + $end) then out(\"ask\"; \"Recursive delete.\") else empty end' || exit 2",
            "timeout": 15
          }
        ]
      }
    ]
  }
}
```

The command reads the tool call as JSON on standard input. It prints a decision for a match and nothing otherwise, which
leaves the normal permission flow in charge. If `jq` is missing or the input cannot be parsed, it exits 2, which blocks the
call: a guard that cannot check must not wave commands through.

## Try it before you rely on it

Save the block above as `guard.json`, then:

```
jq -r '.hooks.PreToolUse[0].hooks[0].command' guard.json > guard-command.sh
echo '{"tool_name":"Bash","tool_input":{"command":"git add -A"}}' | sh guard-command.sh
echo '{"tool_name":"Bash","tool_input":{"command":"git add src/app.txt"}}' | sh guard-command.sh
```

The first prints a `deny` decision; the second prints nothing. Delete both files afterwards.

## Limits

- **It matches command text, so it is a guard against slips, not a security boundary.** A script, an alias, `sh -c`, a
  variable, a quoted flag, another global git option before the subcommand (`git --no-pager add -A`) or a bundled form
  (`git add -Av`) gets past it. Keep server-side protections (protected branches, required checks).
- It can match words inside quoted text, for example a commit message that mentions `git reset --hard` or `git commit -n`,
  or that has ` -n` as a separate word. Reword the message.
- Other spellings are not covered, for example `git add :/`, `git add '*'`, or a quoted refspec such as `git push origin
  '+main'`.
- Add your own destructive commands (infrastructure, database, container tools) as further branches, and test each with a
  command that must match and one that must not.
- Claude Code also has `permissions.deny` and `permissions.ask` rules, such as `"ask": ["Bash(git reset --hard *)"]`. They
  are simpler, but a rule matches the command as written, so `git -C dir reset --hard` is not caught by that one.
- Other agents do not read these settings. Keep the rule in `AGENTS.md` too, and enforce what you can in git hooks.
