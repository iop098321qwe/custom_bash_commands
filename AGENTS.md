# AGENTS.md

## Purpose

AGENTS.md describes how to work in this repository for automated and human
contributors. All work must follow best practices and industry standards where
applicable.

## Scope

This document covers repository layout, scripts, commands, and documentation.
It does not define user-specific shell configuration outside the references in
the scripts (for example, `~/.bashrc`).

## Formatting Rules

- Limit lines to 80 characters.
- Allow exceptions only for URLs, code blocks, tables, hashes, or unbreakable
  commands. Call out exceptions inline.

## Quick Start

```bash
mkdir -p ~/Documents/github_repositories
git clone https://github.com/iop098321qwe/custom_bash_commands \
  ~/Documents/github_repositories/custom_bash_commands
cd ~/Documents/github_repositories/custom_bash_commands
./install_cbc.sh
```

## Environment

- Requires a Linux environment with `xdg-open`, `setsid`, and `wl-copy`
  available (scripts call these directly).
- Requires Bash (`custom_bash_commands.sh` and `cbc_aliases.sh` use bash).
- Requires Python 3.10 or newer for Zensical builds, startup benchmarks,
  JSON diagnostics tests, and PTY banner tests. Shell runtime has no Python
  startup dependency.
- Zensical is pinned in `requirements-docs.txt` for documentation builds.
- Release tooling needs Node.js and npm/npx. Verified with
  `commit-and-tag-version` 13.3.0, which requires Node.js 22 or newer.
- Config variables set in `custom_bash_commands.sh`:
  - `CBC_CONFIG_DIR` (default `~/.config/cbc`)
  - `CBC_CONFIG_FILE` (default `~/.config/cbc/cbc.config`)
  - `CBC_MODULE_ROOT` (default `~/.config/cbc/modules`)
  - `CBC_PACKAGE_MANIFEST` (default `~/.config/cbc/packages.toml`)
  - `CBC_MODULE_ENTRYPOINT` (default `cbc-module.sh`)
  - `CBC_USE_GUM` (default `auto`)
  - `CBC_OMARCHY_COLORS_FILE` (empty by default for terminal colors;
    accepts a shell-variable override before or after sourcing CBC)

## Repository Overview

- `.github/` holds issue templates and the GitHub Pages workflow.
- `docs/commands/` holds command reference pages.
- `docs/operations/` holds SOP guidance.
- `docs/repository_docs/` holds documentation-site symlinks to root docs.
- `docs/` holds dependencies, command references, and root doc symlinks.
- `tests/` holds shell/PTY regression checks and startup benchmarks.
- Repository root holds scripts, docs config, installer, and branding assets.

## Tracked Files Overview

- `.github/ISSUE_TEMPLATE/bug_report.md`: GitHub bug report template.
- `.github/ISSUE_TEMPLATE/config.yml`: GitHub issue template settings.
- `.github/workflows/docs.yml`: GitHub Pages documentation workflow.
- `.gitignore`: Git ignore rules for local and generated files.
- `.versionrc.cjs`: Release config and custom shell-version updater.
- `AGENTS.md`: Contributor and automation instructions.
- `CHANGELOG.md`: Release history (managed outside this repository).
- `LICENSE`: License text.
- `PLAN.md`: Draft AUR and alias-module migration plan for future work.
- `README.md`: User-facing documentation.
- `cbc_aliases.sh`: Alias catalog sourced by the main script.
- `cbc_logo_00001.png`: CBC logo asset.
- `custom_bash_commands.sh`: Main entry point script.
- `docs/LICENSE`: Symlink to the root license.
- `docs/README.md`: Symlink to the root README.
- `docs/commands/command_changes.md`: Reference page for `changes`.
- `docs/commands/command_display_version.md`: Reference page for
  `display_version`.
- `docs/commands/command_readme.md`: Reference page for `readme`.
- `docs/commands/command_releases.md`: Reference page for `releases`.
- `docs/commands/command_wiki.md`: Reference page for `wiki`.
- `docs/dependencies.md`: Dependency list for CBC usage and docs builds.
- `docs/operations/standard_operating_procedures.md`: SOPs for changes.
- `docs/repository_docs/AGENTS.md`: Symlink to root agent instructions.
- `docs/repository_docs/CHANGELOG.md`: Symlink to the root changelog.
- `done.txt`: Completed todo.txt task entries.
- `inbox.txt.tuxedo-lock`: Empty todo.txt lock file.
- `install_cbc.sh`: Installer script for local setup.
- `requirements-docs.txt`: Pinned Zensical dependency list.
- `tests/benchmark_startup.py`: Fresh-shell and first-use timing harness.
- `tests/test_banner.py`: Interactive PTY banner and color-control checks.
- `tests/test_doctor.py`: Sectioned JSON diagnostics and startup report checks.
- `tests/test_lazy_loading.sh`: Lazy module lifecycle and recovery checks.
- `tests/test_manifest_dates.sh`: Manifest timestamp lifecycle checks.
- `tests/test_pkg_update.sh`: Local Git upstream and lazy update checks.
- `tests/test_startup.sh`: Config, module, banner, and startup fork checks.
- `tests/test_theme_reload.sh`: Reload and package-table color regression check.
- `tests/test_version_updater.cjs`: Release updater regression checks.
- `todo.txt`: Open todo.txt task entries.
- `zensical.toml`: Zensical documentation site configuration.

## Architecture

- `custom_bash_commands.sh` is the main entry point. It defines UI helpers,
  command functions, and update helpers. It loads
  `~/.config/cbc/cbc.config` when present, then sources `~/.cbc_aliases.sh`
  if present and warns when missing. It uses `curl` with
  `--connect-timeout 10` and `--max-time 30` for update checks. Gum usage is
  controlled by `CBC_USE_GUM` (`auto`, `true`, or `false`). Gum helpers use
  terminal ANSI colors and default foreground/background colors unless
  `CBC_OMARCHY_COLORS_FILE` explicitly selects an RGB palette file.
  Helpers fall back to plain-text
  output when gum is inactive. It parses
  JSON with `awk` and `sed` for update checks. Package list and update outputs
  use gum tables when active and plain aligned tables otherwise. Startup
  sources installed module entrypoints from `~/.config/cbc/modules`; manifest
  alignment runs only when users call `cbc pkg load` or related package
  commands.
- Startup config parsing and module discovery avoid subprocesses. The
  terminal-palette banner uses Bash ANSI output and honors `NO_COLOR`,
  `CLICOLOR`, and `CLICOLOR_FORCE`; RGB overrides retain Gum rendering.
- Doctor commands accept `--json` for a single schema-versioned document.
  Bash built-ins escape JSON strings without a Python or jq dependency.
  Schema version 2 groups checks into sections with typed data, consistent
  global/section summaries, context, and check-linked recommendations.
  Diagnostic failures return 1; startup profiling reports step failures
  in its document and retains its reporting-only exit status of 0.
- `cbc_lazy_register <implementation> <function...>` lets module entrypoints
  defer definition-only implementations. Keep startup effects eager and
  register every top-level function. The loader preserves alias parsing,
  later function overrides, current-shell effects, and retryable failures.
  Core commands remain eager; module entrypoints re-register on reload.
- Terminal palette references allow existing output to recolor when the
  terminal updates its palette, subject to terminal scrollback support.
  Explicit RGB palettes are cached and checked before each render.
  They accept named and legacy `colorN` palette keys. Missing or invalid
  values use derived theme colors or Catppuccin-Mocha defaults. Pass palette
  variable names (for example, `CATPPUCCIN_RED`) to `cbc_style_message` and
  `cbc_style_box` so roles resolve after refresh. Literal colors remain
  supported for module compatibility. No theme-change hook is required;
  RGB output and active RGB Gum processes retain their launch-time colors.
  Gum's built-in
  keybinding help is hidden because its colors are not configurable.
- Reloading over older CBC versions migrates their inherited legacy palette
  path to terminal colors and removes `cbc_theme_get_file_mtime`.
  Custom palette paths and subsequent explicit overrides are preserved.
- Package listing uses local refs by default; `--refresh` contacts remotes.
  Manifest entries optionally store `commit_date` (Git committer time with
  its offset) and `installed_at` (last CBC installation/update time in UTC)
  as ISO 8601 strings. Registration and no-op updates preserve known times;
  legacy installation times are not inferred. Non-Git commit dates are
  omitted. Load/update can backfill locally available commit timestamps.
  Update fetches up to four distinct Git directories concurrently, then
  merges and writes metadata sequentially. `--jobs 1` fetches in the
  foreground for terminal authentication. Parallel workers require
  noninteractive credentials and are stopped as process groups on cancel.
  A missing or deleted upstream falls back to `origin/HEAD` in cached
  checks, or origin's advertised HEAD when refreshing remote refs.
- `cbc_aliases.sh` defines aliases that the main script loads during startup.
- `install_cbc.sh` copies scripts into `~`, appends a sourcing block to
  `~/.bashrc` when missing, and creates common directories under
  `~/Documents/Temporary` and
  `~/Documents/github_repositories`.
- `docs/` captures command references, SOP guidance, repository docs, and
  dependency guidance.
- `zensical.toml` configures the documentation site with `docs/` as source
  and `site/` as generated output.

## Commands

- `./install_cbc.sh`: Install the scripts into the home directory.
- `source ~/.custom_bash_commands.sh`: Load CBC after a manual copy.
- `cbc list` or `cbc list -v`: List available commands and descriptions.
- `cbc config [-f]`: Write the CBC config file to
  `~/.config/cbc/cbc.config`.
- `cbc config edit [--reset]` or `cbc config -e [--reset]`: Open the
  CBC config file in an editor, writing defaults when missing or
  resetting.
- `cbc doctor`: Run diagnostics for config, dependencies, modules, and update
  access.
- `cbc doctor startup`: Profile CBC startup timing and print troubleshooting
  hints.
- `cbc doctor --json` or `cbc doctor startup --json`: Emit structured
  diagnostic checks or numeric microsecond timings without styling.
- `cbc update check`: Query the latest GitHub release and report the current
  and latest versions plus the release link.
- `cbc update`: Pull the latest scripts via sparse checkout and reload them.
- `cbc pkg`: Manage CBC modules (subcommands support `-h`).
- `cbc pkg install <creator/repo|git-url|path>`: Record a module source.
- `cbc pkg list`: Show installed module versions, status, and last update
  dates using local metadata without contacting remotes.
- `cbc pkg list --refresh`: Refresh remote refs for live update checks.
- `cbc pkg load`: Install missing manifest modules, refresh metadata, and
  source installed module entrypoints.
- `cbc pkg uninstall <creator/repo|module-name>`: Remove a module.
- `cbc pkg update [--jobs N]`: Fetch with four workers by default,
  fast-forward modules, and show from/to installed versions in a table.
  Use `--jobs 1` for sequential foreground fetches.
- `cbc test`: Reload CBC scripts from the current repository root.
- `python3 -m venv .venv`: Create the docs virtual environment.
- `source .venv/bin/activate`: Activate the docs virtual environment.
- `python -m pip install -r requirements-docs.txt`: Install Zensical.
- `zensical serve`: Preview the documentation site locally.
- `zensical build --clean`: Build the documentation site into `site/`.
- `npx commit-and-tag-version --dry-run`: Preview the release without writing
  files, committing, or tagging.
- `node --test tests/test_version_updater.cjs`: Check the release updater.
- `display_version` or `dv`: Print the current CBC version banner.
- `changes [-c]`: Open the changelog or copy the URL.
- `releases [-c]`: Open the releases page or copy the URL.
- `readme [-c]`: Open the README or copy the README URL.
- `wiki [-c|-C|-A|-F]`: Open the wiki or jump to reference pages.
- `dotfiles [-h]`: Open the dotfiles repository.

## Testing

- Run `python3 tests/test_doctor.py` for JSON parsing, escaping, check totals,
  typed section data, module states, network failures, unavailable facts,
  startup step statuses, advice links, repeated reports, argument errors,
  and readable-output compatibility using isolated homes and network mocks.
- Run `bash tests/test_theme_reload.sh` from the repository root.
- Run `bash tests/test_startup.sh` for config compatibility, module ordering,
  shell-option preservation, process-free startup, banner fallback, and the
  installed two-file layout using the real installer in a temporary home.
- Run `bash tests/test_lazy_loading.sh` for discovery, completion registration,
  arguments, shell state, overrides, reloads, and failed-load recovery.
- Run `bash tests/test_manifest_dates.sh` for Git/non-Git installations,
  timestamp round trips, no-op preservation, uninstall alignment, and
  legacy-manifest backfill without invented installation times.
- Run `bash tests/test_pkg_update.sh` for deleted-upstream fallback, valid
  upstream preference, serial/parallel updates, manifest metadata, and
  lazy implementation reloads using isolated local Git remotes.
  It also checks diverged-history failures and, when Gum is installed,
  spinner error visibility and exit-status preservation.
- Run `python3 tests/test_banner.py` for interactive PTY banner colors,
  once-per-session output, and color environment controls.
- Run `python3 tests/benchmark_startup.py --runs 40` for isolated median/p95
  startup measurements. Add `--modules <path>` and `--aliases <path>` to
  exercise trusted module entrypoints and aliases. Compare saved scripts
  with repeated `--script <path>`; put `--command <name> <args...>` last for
  first/repeated-use measurements. Do not run benchmarks concurrently.
- `--shell-startup` opts into executing the real `~/.bashrc` while replacing
  only the installed CBC source. It measures startup plus exit, not the
  first prompt or terminal-emulator creation, and edits no configuration.
- Theme reload checks use an isolated temporary home and mocked Gum calls.
  They cover terminal palette defaults, legacy-default migration, package
  table refresh, and custom RGB overrides without remote access. When Gum
  is installed, real output checks verify ANSI styling without RGB escapes
  and preservation of literal module colors.
- Run `node --test tests/test_version_updater.cjs` for release updater checks.
  They cover version assignment updates, prereleases, preserved formatting,
  and rejection of missing, duplicate, or malformed assignments.

## Linting and Formatting

- No linting or formatting tooling is documented.
- Verification needed: confirm if any lint/format commands exist outside
  this repository.

## CI and Release

- `.github/workflows/docs.yml` builds the Zensical site and deploys it to
  GitHub Pages on pushes to `main` or manual dispatch.
- `CHANGELOG.md` is generated by external tooling only; never edit it
  manually or with AI.
- Releases use `commit-and-tag-version`; the optional `verg` CBC module
  wrapper invokes it for preview and release.
- Conventional Commit headers must describe standalone, changelog-ready
  outcomes; bodies provide supplemental context. Verification needed:
  release type filters and section mappings use unpinned upstream defaults.
- `.versionrc.cjs` uses Git tags as the release-version source and registers
  `custom_bash_commands.sh` as a bump target. Its custom updater changes only
  `CBC_VERSION`, preserves the `v` prefix, and rejects invalid assignments.
  The tool includes the script update in the generated release commit.

## Conventions

- Follow `docs/operations/standard_operating_procedures.md` when adding or
  modifying functions and aliases.
- Keep `cbc list` output in `custom_bash_commands.sh` aligned with current
  functions and aliases by updating `function_names`, `alias_names`,
  `function_descs`, and `alias_descs`.
- Maintain `cbc_aliases.sh` as the alias catalog loaded by the main script.
- Single-letter aliases in `cbc_aliases.sh` are limited to `c`, `s`, `v`,
  `x`, and `z`.
- Use Conventional Commits. Prefer amending small related corrections into
  the relevant current-branch commit only when explicitly authorized;
  otherwise create a separate commit rather than rewriting history.
- Agents must never read, create, edit, delete, move, stage, commit, or
  otherwise touch `todo.txt`; only the user may modify it manually.

## Security and Compliance

- Do not commit secrets, credentials, or private keys.
- Verification needed: no security or compliance policy is tracked.

## Dependencies and Services

- `docs/dependencies.md` required tools:
  - bash
  - git
  - curl
  - sed
  - awk
  - find
  - xargs
  - man
  - xdg-open
  - setsid
  - env and external kill
  - mktemp
  - Python 3.10 or newer
  - fzf
  - bat or batcat
  - eza
  - imv-x11
  - nvim
  - wl-copy
- `docs/dependencies.md` strongly recommended tools: gum.
- `docs/dependencies.md` documentation build tools: pip and Zensical.
- Release tools: Node.js and npm/npx for `commit-and-tag-version`.
- External service: GitHub is used by `cbc update check`, `cbc update`,
  `cbc pkg load`, `cbc pkg update`, `cbc doctor`, and GitHub Pages
  deployment.

## Troubleshooting

- Installer path errors: `install_cbc.sh` requires the repo at
  `~/Documents/github_repositories/custom_bash_commands`.
- Sourcing line missing: rerun `install_cbc.sh` or add the
  `source ~/.custom_bash_commands.sh` line manually.
- Manifest modules missing after startup: run `cbc pkg load` to install
  packages listed in `~/.config/cbc/packages.toml`.
- Zensical command missing: activate `.venv` or run the command through
  `.venv/bin/zensical` after installing `requirements-docs.txt`.

## Refining Existing AGENTS.md

- Verify every statement against repository files or explicit user input.
- Remove stale, duplicated, or speculative guidance.
- Enforce the template section order and formatting rules.
- Replace vague statements with exact commands and file paths.
- Add "Verification needed" notes when information is not confirmed.
- Optimize for AI consumption with short, atomic bullets.

## Maintenance

- Always commit `AGENTS.md` changes in a separate `chore` Conventional
  Commit containing only `AGENTS.md` changes. Never use `docs` for them.

- After any code or documentation change, re-check this file against the
  repo.
- Re-scan tracked files and update the file list immediately.
- Re-verify commands, paths, and workflows for accuracy.
- Update AGENTS.md to resolve mismatches without delay.
- Do not record update notes or logs in this file.
