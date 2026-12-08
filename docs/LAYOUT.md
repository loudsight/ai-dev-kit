# Layout

The one layout this kit is written for. Every other document assumes it; [QUICKSTART.md](QUICKSTART.md) step 1 creates it.

```
<workspace>/code/
  <project>/          the superproject: a git repository holding the kit (AGENTS.md, .claude/, .syn/, docs/, scripts/, tools/)
    pom.xml           Maven aggregator listing the modules (once there are any)
    <module>/         each component: its own repository, added as a git submodule
    kb -> ../kb       a symlink, committed in the superproject
  kb/                 the knowledge base: its own git repository
  wt/                 task worktrees: wt/t<n>
    kb -> ../kb       a symlink, so that `kb` also resolves inside a superproject worktree
```

## Rules

- **Superproject and submodules.** A change to a module is committed in that module first, then the superproject commits the
  new submodule pointer. Push in the same order, so a pointer never names an unpushed commit. Keep each submodule checked out
  on its main branch (`git submodule update` leaves it detached).
- **`kb` is its own repository.** Commit and push it there (`git -C kb ...`); the superproject never records its contents.
  A document in `kb/` names a file outside `kb/` by its path from the superproject root, not by a relative link.
  `kb-check-links` follows relative links inside `kb` through the symlink, but does not check `kb/...` paths written inside
  `kb` documents.
- **Worktrees.** A task's tree belongs to the repository the task changes (the superproject, one submodule or `kb`) and lives in
  `<workspace>/code/wt/`. A task that changes two repositories is two tasks. A new tree has no submodule contents: a module
  builds in its own tree, resolving its siblings from the local Maven repository (`mvn install` them first).
- **Agent access.** `wt/` and `kb/` are outside the superproject. In Claude Code, once per session: `/add-dir ../wt` and
  `/add-dir ../kb`, or start with `claude --add-dir ../wt ../kb`.
- **Build tool: Maven, on Java 25.** `mvn verify -f <pom>`. The evidence of a pass is its own result lines, `BUILD SUCCESS`
  and `Tests run: <n>, Failures: 0, Errors: 0`. A check that prints nothing is reported as the command and its exit code. For
  another stack see [ADAPT-TO-YOUR-STACK.md](ADAPT-TO-YOUR-STACK.md): the build command and result lines are what you replace.
- **Deploying.** The kit ships no deploy command and defines no deploy lock, containers or run id. Add deploying as your own
  `remote-mutate` `syn` command; where the handover skill mentions those things, they are the ones your command provides.
