# Quickstart

Needs: Java 25 and Maven on `PATH`, git, and (for the file-size guard) `jq`. The kit assumes one [layout](LAYOUT.md); step 1
creates it.

1. **Create your repository from this template,** or copy these files into an existing repository: `AGENTS.md`, `CLAUDE.md`,
   `kb/`, `tools/syn/`, `scripts/`, `.claude/`, `.syn/`, `.gitattributes` and `.gitignore` (if you already have one, add its
   lines to yours), and `docs/`.

   In an existing repository, commit your own work before copying, then read `git status --short`: a line starting ` M` is a
   file of yours that the copy replaced (an existing `kb/README.md`, say). Restore it with `git checkout -- <path>` and merge
   the kit's text into it by hand, before the commands below move `kb` out.

   Then make the layout. With the project at `<workspace>/code/<project>` and no `<workspace>/code/kb` yet, run from
   the project root (macOS and Linux). Both commits need an identity: `git config user.name` and `git config user.email` must print
   one. If it is set only in the project's own config, not globally, set the same in `../kb` after `git init`
   (`git -C ../kb config user.name "<name>"`, and `user.email` likewise). The `symbolic-ref` line gives `kb` the project's branch
   name, whatever `init.defaultBranch` says.

   ```
   git rm -r -q --cached --ignore-unmatch kb
   mv kb ../kb
   git -C ../kb init
   git -C ../kb symbolic-ref HEAD "refs/heads/$(git branch --show-current)"
   git -C ../kb add README.md architecture decisions explorations issues plans recipes skills
   git -C ../kb commit -m "Start kb"
   git -C ../kb status --short
   ln -s ../kb kb
   git add kb
   ```

   The `status` line must print nothing. If the project already had a `kb/`, any file or directory of its own outside the ones
   named above is listed there. The first line has already untracked it from the project, so add each one by exact path
   (`git -C ../kb add <path>`) and commit (`git -C ../kb commit -m "Add existing kb files"`), or it is in neither repository.

   Add each component as a submodule (`git submodule add <url> <module>`) and list it in a root `pom.xml` of `pom` packaging.
   The project is committed after step 5. Give `kb` a remote of its own when you share it; on another machine clone it as `../kb` beside a
   `git clone --recurse-submodules` of the project (`kb` is the committed link).
2. **Run `tools/syn/syn catalog`.** The first run has Maven fetch `syn` and its generic commands from Maven Central into
   `tools/syn/.syn-cache/` (a few seconds; a mismatched download fails instead of warning). Ignore `.syn-cache/` in git (the
   `.gitignore` here does).
3. **Install the hooks:** `scripts/git-hooks/install.sh`. From now on a commit runs `script-check-ceiling`, and
   `script-check-conventions` when it touches scripts, plugins or `AGENTS.md`.
4. **Set your shell ceiling.** `scripts/legacy-scripts.tsv` is the high-water mark for shell and Python files (it ships with the
   mark for this kit's own five files). `git add` your files, then run `tools/syn/syn script-check-ceiling`. A repository with
   shell or Python files of its own fails it until you accept the new figures with a reason the reviewer sees:
   `tools/syn/syn script-check-ceiling --raise "existing scripts"`. From then on the mark may only fall (`--lower`). Then `tools/syn/syn script-list-catalog --markdown` rewrites `scripts/INDEX.md`, the generated
   index of commands and scripts (`script-check-conventions` fails when it is stale). Both read git's file list, so `git add`
   your files first, and `git add scripts/legacy-scripts.tsv scripts/INDEX.md` again afterwards to pick up what they rewrote.
5. **Edit `AGENTS.md`:** fill in the build and verify commands and the local-tooling notes, and delete what does not fit. Keep it
   under 12,000 characters; `tools/syn/syn script-check-conventions` checks. Tune `.syn/config.properties` too (instruction file
   name and size cap, ceiling manifest, the directories the catalog scans) and the bulk-read guard's threshold.

   Then commit the project, including what steps 4 and 5 changed (add your submodules and root `pom.xml` if you have them):
   `git add AGENTS.md CLAUDE.md .gitignore .gitattributes kb docs tools scripts .claude .syn && git commit -m "Add ai-dev-kit"`
6. **Give your agent the skills.** Claude Code reads skills from `.claude/skills/`:
   `mkdir -p .claude/skills && for d in kb/skills/*/; do ln -s "../../$d" ".claude/skills/$(basename "$d")"; done`.
   Commit the links (`git add .claude/skills && git commit -m "Link skills"`), so that other clones and task worktrees have them.
7. **Send plan-mode output to the inbox.** Claude Code writes plans to `~/.claude/plans`; point it at the inbox so plans become
   files in your repository. An existing `~/.claude/plans` is moved aside first, not deleted (`ln -s` onto a directory nests the
   link inside it):

   ```sh
   mkdir -p ~/.claude
   [ ! -e ~/.claude/plans ] || mv ~/.claude/plans ~/.claude/plans.old-$(date +%Y%m%d%H%M%S)
   ln -s "$PWD/kb/plans/inbox" ~/.claude/plans
   ```

   Copy across any old plans you want to keep in the repository. The link breaks if you move the repository, and other agents keep
   their plans elsewhere (`~/.windsurf/plans`, `~/.devin/plans`).
8. **Check it:** `tools/syn/syn script-check-conventions && tools/syn/syn kb-check-links`.

## Windows (git bash)

Run everything from **git bash** (Git for Windows), not PowerShell or cmd. **Status:** one cold-start run on Windows 10, git 2.52, JDK 25 and Maven 3.9 (2026-10-11) confirmed that
LF endings survive checkout, that `ln -s` produces copies, that a junction works (in a scratch home directory), and that the bulk-read guard
denies a large read and fails open without `jq`. It found the classpath failure below; a rerun with the fixed launcher then passed the catalog, the ceiling check with `--raise`, and the conventions check.
Treat the rest as what to expect, and tell us where it differs. Claude Code on Windows also runs its shell commands through git bash.

- **Line endings.** The kit ships a `.gitattributes` that forces LF on shell scripts, because Git for Windows defaults to
  `core.autocrlf=true`, which would otherwise give them CRLF and break `#!/bin/sh`. If a script fails with `\r: command not found`, check
  that `.gitattributes` came across, then re-checkout: `git rm --cached -r . && git reset --hard`.
- **Toolchain.** Install a JDK 25 and Maven for Windows, and put both on the Windows `PATH`. Point the three "Your toolchain" lines in
  `scripts/myEnv.sh` at them with git bash paths (`/c/tools/jdk-25`), or delete the file if `PATH` already has them. `mvn` is a `.cmd`
  file; git bash runs it by that name.
- **`jq`** is not in git bash. Install it (for example `winget install jqlang.jq`). Without it the bulk-read guard lets every read through.
- **Symlinks (steps 1, 6 and 7).** The `kb` links of step 1 need real symlinks or junctions (**unverified** on Windows). `ln -s` in git bash copies the target unless Windows Developer Mode is on and `MSYS=winsymlinks:nativestrict` is
  exported (and `git config core.symlinks true` before cloning). A copy of `kb/skills` goes stale; a copy of the plans inbox would
  silently catch plans in the wrong place. For the plans inbox, a directory junction needs no elevation:
  `cmd //c mklink //J "%USERPROFILE%\.claude\plans" "<repo path>\kb\plans\inbox"`.
- **The `syn` launcher** and the classpath. On the first Windows run, `java` failed with `ClassNotFoundException: com.loudsight.syn.cli.Syn`:
  git bash converts POSIX-looking arguments to Windows paths for `java.exe` but skips any argument containing a wildcard, so
  `-cp .syn-cache/lib/*` arrived as `/c/...` and matched no jar. `MSYS_NO_PATHCONV=1` does not help, because it only disables
  conversion. The launcher now passes the drive-letter form on Windows (`cygpath -m`); that change was confirmed on Windows by a second run. If it still
  fails, run `java` once from `cmd.exe` or PowerShell with `-cp C:/path/to/.syn-cache/lib/*`.
- **A failing pre-commit hook may not mean a ceiling breach.** `script-check-ceiling` runs through the launcher, so if `syn` cannot
  start, the hook rejects every commit with a ceiling message. Read the output above that line.
- **Executable bit.** NTFS has none. `script-check-conventions` reports scripts as not executable when git does not record the bit:
  `git update-index --chmod=+x <file>` records it.

## Adding your first command

When you repeat a task for the second time, `tools/syn/syn script-create-scaffold <area-verb-object> --plugin <name>`. A command is a
Java class implementing the `syn-spi` interface; see
[the plugin guide](https://github.com/loudsight/dev-toolbox/blob/master/docs/PLUGIN_SPI.md) for the contract and an example.

The scaffold writes into a Maven module that already exists, `plugins/<name>/` by default (`scaffold.plugin-dir`). For the first
command of a plugin, here `app`:

1. Create `plugins/app/pom.xml`: a jar (`com.example:app:1.0.0`) with `maven.compiler.release` 25 and three `provided`
   dependencies, `com.loudsight:syn-spi` and `com.loudsight:syn-core` (both at the `syn.version` of `tools/syn/pom.xml`) and
   `info.picocli:picocli:4.7.7`.
2. `tools/syn/syn script-create-scaffold app-thing-check --plugin app`, then fill in its description and keywords.
3. `mvn install -f plugins/app/pom.xml`.
4. In `tools/syn/pom.xml`, turn the commented "Your own commands" block into an `<execution>` for `com.example:app:1.0.0`, with
   output directory `${syn.home}/plugins/app/current/libs`.
5. `rm -rf tools/syn/.syn-cache`, `tools/syn/syn catalog thing`, then `tools/syn/syn script-list-catalog --markdown`.

The launcher now needs that jar: on a new machine run step 3 before the first `syn` command (the pre-commit hook runs `syn` too).

## If your repository is public

`tools/syn/syn publish-install-hooks --help`. It installs hooks and a CI workflow that fail a commit or push containing a private
string or a secret. The list of private strings lives outside the repository.

The template carries a CI workflow, `.github/workflows/public-guard.yml`, that is switched off in your repository: its job runs only in
the repository named in its `if` line, because the check needs a denylist you do not have yet. When you have one, set the repository secret
`PRIVATE_DENYLIST` and delete that `if` line (or rerun `publish-install-hooks --ci`, which writes the unconditional version).
A repository set up with [BOOTSTRAP.md](BOOTSTRAP.md) does not have the workflow: there, `publish-install-hooks --ci` adds it.
