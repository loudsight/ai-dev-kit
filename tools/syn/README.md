# syn launcher

syn is a task CLI for a repository: tiered, scriptable commands (`syn catalog` lists them) that an agent or a person runs by
name. This directory is all a repository needs to use it. Nothing here becomes part of your product.

**Needs:** Java 25 and Maven on the PATH, and a git repository.

1. Copy `pom.xml` and `syn` into your repository (anywhere; a `tools/syn/` directory works), and keep `syn` executable
   (`chmod +x`). Ignore `.syn-cache/` in git.
2. Run `./syn catalog`. The first run has Maven fetch syn and `syn-plugin-kit` (the generic commands) from Maven Central into
   `.syn-cache/`, failing if a downloaded file does not match Central's published SHA-1 (`--strict-checksums`; Maven only warns by
   default). Delete `.syn-cache/` to update.
3. Settings live in `.syn/config.properties` at your repository root (committed, so changes are reviewed). Every key has a
   default, so the file can be empty or absent. The keys by command are in each command's class comment in `syn-plugin-kit`:
   `kb.*` (`kb-check-links`), `scaffold.*` (`script-create-scaffold`), `catalog.*` (`script-list-catalog`), `conventions.*`
   (`script-check-conventions`), `ceiling.*` (`script-check-ceiling`), `publish.*` (`publish-install-hooks`) and `sessions.*`
   (`session-list-open`). `plugins.dir` moves the plugin directory. Any key can be overridden for one run with
   `-Dsyn.<key>=...`.

   **Opt-in publishing block (syn 0.0.4):** `publish-check-private` and its hooks no longer refuse commits or pushes by time of
   day. To block certain times on a public repository, set the `publish.block-*` keys (see the `publish-install-hooks` and
   `publish-check-private` class comments in `syn-plugin-kit` for the exact names and formats) in the `.syn/config.properties` of
   the repository that owns the schedule. Without those keys nothing is blocked. This kit sets none.

## Which repository a command works on

The one you are in, not the one that holds the launcher (as with `git`): the launcher takes the git top level of the current
directory, or the current directory outside git. So `/path/to/kit/tools/syn/syn script-check-ceiling`, run from another
repository, checks that other repository, with its `.syn/config.properties`. To name a repository explicitly, set `REPO_ROOT`:
`REPO_ROOT=/path/to/repo /path/to/kit/tools/syn/syn script-check-ceiling`.

## Your own commands

The full contract, with a tested example: [the plugin guide](https://github.com/loudsight/dev-toolbox/blob/master/docs/PLUGIN_SPI.md).

A command is a class implementing `com.loudsight.syn.spi.SynCommand` (from `syn-spi`), registered in
`META-INF/services/com.loudsight.syn.spi.SynCommand`. `syn script-create-scaffold NAME --plugin P` writes one, with the
conventions `syn script-check-conventions` enforces. Publish the jar (or `mvn install` it) and add an `<execution>` for it to
`pom.xml`, as in the commented example; it is laid out as `plugins/NAME/current/libs`, which is where syn looks.

Two plugins offering a command of the same name is an error until your configuration says which wins:
`override.<command>=<plugin>`. `syn --list-plugins` shows what each plugin provides and any problem.
