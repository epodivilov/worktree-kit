# worktree-kit

A CLI for creating Git worktrees, setting up their environments, keeping stacked branches in sync, and cleaning up stale worktrees.

## Why worktree-kit?

Git worktrees let you work on multiple branches simultaneously, but the built-in tooling leaves gaps:

- **Config copying** — `.env`, local configs, and other untracked files must be copied manually to each new worktree
- **Worktree management** — no convenient way to list, remove, or bulk-manage worktrees
- **Staying in sync** — keeping feature branches rebased on the default branch requires repetitive manual work
- **Stale cleanup** — worktrees and branches for deleted remote branches pile up over time

worktree-kit fills these gaps with a single CLI.

## Features

- Interactive branch selection with local and remote branch support
- Automatic file and directory copying with glob patterns
- Symlinks from root repo for sharing gitignored content across worktrees
- Propagation of later `copy`/`symlinks` config changes into existing worktrees (`wt sync`)
- Post-create, pre-remove, post-update, and on-conflict hooks with environment variables
- Smart update: fetch, fast-forward default branch, rebase feature branches in correct order
- Parent branch detection via merge-base for proper rebase ordering
- Automatic cleanup of worktrees with deleted remote branches
- Dry-run mode for safe operation preview
- Non-interactive mode for CI/scripts/AI agents (`--non-interactive` or `WT_NON_INTERACTIVE=1`)
- Verbose logging (`--verbose` or `WT_VERBOSE=1`)

## Installation

**macOS / Linux:**

```bash
curl -fsSL https://raw.githubusercontent.com/epodivilov/worktree-kit/main/scripts/install.sh | sh
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/epodivilov/worktree-kit/main/scripts/install.ps1 | iex
```

### Build from source

```bash
pnpm install
pnpm build
cp ./dist/wt ~/.local/bin/
```

## Quick Start

```bash
# 1. Initialize config in your project
wt init

# 2. Create a worktree
wt create feature/my-feature

# 3. See all worktrees
wt list
```

## Global Options

These flags apply to all commands:

| Flag | Env Variable | Description |
|------|-------------|-------------|
| `--verbose` | `WT_VERBOSE=1` | Enable detailed debug logging |
| `--non-interactive` | `WT_NON_INTERACTIVE=1` | Disable all interactive prompts |

**Non-interactive mode** — activated by the `--non-interactive` flag, `WT_NON_INTERACTIVE=1`, or automatically when stdin or stdout is not a terminal (AI-agent shells, CI, piped I/O). When active, all prompts are resolved automatically:

- Required selection prompts exit with an error when the value is not provided: the branch name (pass it as an argument) and, for a new branch, the base branch (pass `--base`, set `create.base`, or set `defaultBase` to `current` or `default`)
- Optional confirmation prompts use safe defaults (typically "no" for destructive actions)

This is useful for CI pipelines, shell scripts, and AI agents.

**Explicit consent (`--yes`)** — destructive commands (`wt remove`, `wt cleanup`) accept a per-command `--yes` flag as explicit consent to proceed without confirmation. There is no global `--yes` and no environment variable: consent must be re-stated for each invocation.

## Commands

### `wt init`

Create `.worktreekit.jsonc` configuration file in the repository root.

```bash
wt init [options]
```

| Flag | Alias | Description |
|------|-------|-------------|
| `--force` | `-f` | Overwrite existing config |
| `--migrate` | `-m` | Rename legacy `.worktreekitrc` to `.worktreekit.jsonc` |
| `--local` | `-l` | Create `.worktreekit.local.jsonc` instead |
| `--upstream <url>` | | Git URL of the original repo for fork workflows: adds/updates the `upstream` remote and records it in config |

The `upstream` config field holds the **name** of the git remote whose default branch is used to fast-forward your local default branch during `wt update` (fork sync). It is conventionally `upstream`, but can be any remote name.

When run interactively, `wt init` inspects your existing remotes (every remote except `origin` is a candidate):

- If there is exactly one candidate, it asks whether to use it as the upstream.
- If there are several, it lets you select one (or choose "Don't configure").
- If there are none, no `upstream` is written.

In non-interactive mode, detection is skipped unless you pass `--upstream`.

For a fork workflow you can also point `--upstream` at the original repository directly:

```bash
wt init --upstream git@github.com:original-org/repo.git
```

This adds the `upstream` remote if it is missing and records `"upstream": "upstream"` in the config. If the `upstream` remote already exists with a different URL, `wt init` asks before overwriting it (interactive); in non-interactive mode it keeps the existing URL unless you pass `--force`.

### `wt create`

Create a new worktree with automatic config file copying and hook execution.

```bash
wt create [branch] [options]
```

| Flag | Alias | Description |
|------|-------|-------------|
| `--base` | `-b` | Base branch to create from |
| `--dry-run` | | Show what would be done without making changes |

**Examples:**

```bash
# Interactive mode — select from local/remote branches or create new
wt create

# Create worktree for an existing branch
wt create feature/my-feature

# Create worktree from a specific base branch
wt create feature/my-feature --base develop
```

**Interactive mode** (no branch argument):

- Shows a menu of available local branches (excluding those already with worktrees)
- "Create new branch" option — prompts for a branch name, then asks for a source branch
- "Remote branches..." submenu — lists available remote branches

**Base branch selection** for new branches (priority order):

1. `--base` flag
2. `create.base` config option
3. `defaultBase` config behavior: `"current"` uses current branch, `"default"` uses main/master, `"ask"` shows interactive prompt

After creation, a symlink to `.worktreekit.jsonc` is created in the worktree (if the config is not tracked by git), files from the `copy` config are copied, `symlinks` are created, and `post-create` hooks are executed.

### `wt list`

List all worktrees in the repository.

```bash
wt list
```

| Flag | Description |
|------|-------------|
| `--json` | Output as JSON array |

Output shows each worktree with its path. Badges: `(main)` for the main worktree, `(current)` for the active one, `⚠ dir≠branch` when the worktree's path does not match `<rootDir>/<branch>` (drift — usually a leftover from a branch rename, a directory moved by hand, or a worktree placed outside `rootDir`). The drift badge requires a loadable config; without one (e.g. before `wt init`), drift is not computed.

**JSON output** — `--json` writes a single-line JSON array to stdout (no intro/outro), suitable for scripting and AI agents:

```json
[
  { "branch": "main", "path": "/repo", "isMain": true, "isCurrent": false, "drifted": false },
  { "branch": "feature/x", "path": "/worktrees/feature/x", "isMain": false, "isCurrent": true, "drifted": false }
]
```

### `wt remove`

Remove worktree(s) and optionally delete their branches.

```bash
wt remove [branch] [options]
```

| Flag | Description |
|------|-------------|
| `--delete-branch` | Delete local branch after removal |
| `--delete-remote-branch` | Delete remote branch |
| `--force` | Force delete unmerged branches |
| `--yes` | Confirm destructive operations without prompting |
| `--dry-run` | Show what would be done without making changes |

**Examples:**

```bash
# Interactive selection
wt remove

# Remove specific worktree
wt remove feature/old-feature

# Remove and delete branch
wt remove feature/old-feature --delete-branch

# Non-interactive removal with branch deletion
wt remove feature/old --non-interactive --yes --delete-branch

# Preview what would happen
wt remove --dry-run
```

**Interactive mode** (no branch argument):

- Shows a multi-select menu of removable worktrees (main worktree excluded)
- Select one or more worktrees to remove in a single operation

**Branch deletion** — when not specified via flags, behavior is controlled by `remove.deleteBranch` / `remove.deleteRemoteBranch` config options (see [Options](#options)). If those are also not set, prompts interactively. Unmerged branches require `--force`, `--yes`, or interactive confirmation. Setting `remove.deleteBranch: true` in config is treated as pre-authorized — `--yes` is not required to delete branches under non-interactive mode.

**Orphans and detached HEAD** — `wt remove` cleans up orphaned worktrees whose directory was deleted out from under git (via `git worktree prune`) and handles detached-HEAD worktrees without prompting for branch deletion. Orphaned entries are marked `(missing)` in the interactive selection prompt.

Runs `pre-remove` hooks before removal. Automatically removes empty `rootDir` after the last worktree is deleted.

### `wt update`

Fetch from remotes, fast-forward the default branch, and rebase feature branches.

```bash
wt update [branch] [options]
```

| Flag | Description |
|------|-------------|
| `--dry-run` | Show what would be done without making changes |
| `--cleanup` | Automatically clean up branches with gone remotes after update |
| `--reconcile rebase\|abort\|reset` | Resolve genuine feature/upstream divergence (`reset` requires a named branch) |

**Examples:**

```bash
# Update all worktrees
wt update

# Update a specific branch and its sub-branches
wt update feature/parent

# Preview what would happen
wt update --dry-run

# Fetch, rebase, and drop merged branches whose remote was deleted — no prompts
wt update --cleanup
```

**How it works:**

1. Fetches all remotes
2. Reconciles each targeted feature worktree with that branch's configured Git upstream
3. Fast-forwards the default branch (or updates its ref if no worktree exists for it)
4. Re-detects parent branches from the reconciled tips
5. Rebases feature branches in correct order — parents before children

Feature reconciliation compares patch-equivalent commits in both directions. Equal, local-only, and stale patch-equivalent tracking histories keep the local tip unchanged; remote-only semantic work is rebased automatically after saving the old tip under `refs/worktree-kit/recovery/`; and genuine two-sided semantic divergence is also rebased automatically. There are no per-branch prompts in the default workflow. Use `--reconcile abort` to leave a divergent branch unresolved, `--reconcile rebase` as an explicit compatible form of the default, or targeted `--reconcile reset <branch>` only when you explicitly intend to accept the tracking ref. A dirty worktree, comparison failure, or conflict is left untouched together with its dependent subtree and is reported with the affected branches and next action. Normal output shows only changed or actionable reconciliation rows; pass `--verbose` for unchanged diagnostics and Git details.

Use `--dry-run` to inspect classifications, policies, recovery actions, root synchronization, and the final rebase plan without changing refs, running hooks, or opening a reconciliation prompt.

**Fork workflow** — when `upstream` is set in config (see `wt init --upstream`), the default branch is synced from `<upstream>/<default>` instead of `origin/<default>`, whether it is fast-forwarded in its own worktree or updated by ref because no worktree has it checked out. After a successful upstream sync, `post-update` hooks also run for the default branch (so you can, for example, push the synced default branch back to your fork); with no worktree for the default branch they run in the repository root.

When `upstream` is **not** configured, an interactive `wt update` auto-detects candidate remotes (every remote except `origin`) the same way `wt init` does, and offers to save your choice:

- Picking a remote records `"upstream": "<name>"` and syncs the default branch from it in the same run.
- Choosing "Skip and don't ask again" writes `"upstream": false`, an explicit opt-out so future `wt update` runs never sync from an upstream or prompt again.
- If there are no candidate remotes, nothing is written.

Detection is skipped in non-interactive mode and during `--dry-run` (these never mutate the config). If the active config is the legacy `.worktreekitrc`, `wt update` will not rewrite it; migrate first with `wt init --migrate`.

If a worktree has uncommitted changes, a temporary WIP commit is created before rebase and reset afterwards. On rebase conflict, the rebase is aborted and the issue is reported — unless `on-conflict` hooks are configured (see below).

After each successful rebase, `post-update` hooks are executed for that branch. This is useful for auto-pushing rebased branches:

```jsonc
{
  "hooks": {
    "post-update": ["git push --force-with-lease"]
  }
}
```

**Automatic conflict resolution** — if `on-conflict` hooks are configured, they run instead of aborting the rebase. The hook is expected to resolve conflicts and complete the rebase (e.g. via `git rebase --continue`). If the rebase is no longer in progress after the hook, the branch is treated as successfully rebased and `post-update` hooks run as usual. If the rebase is still in progress, it is aborted.

```jsonc
{
  "hooks": {
    "on-conflict": ["my-conflict-resolver"]
  }
}
```

After update completes, if any worktrees have branches that were deleted on the remote, an interactive prompt offers to clean them up. Pass `--cleanup` to skip the prompt and run the cleanup automatically — convenient as a single end-of-day or CI command (`wt update --cleanup`) that combines fetch, rebase, and stale-branch removal, in place of `wt update` followed by `wt cleanup`. In non-interactive mode, `--cleanup` is required to actually drop branches; otherwise `wt update` just reports that stale branches exist.

### `wt sync`

Apply `copy` and `symlinks` config changes to worktrees that already exist.

```bash
wt sync [branch] [options]
```

| Flag | Description |
|------|-------------|
| `--dry-run` | Show what would change without applying |
| `--force` | Overwrite existing files at copy destinations |

**Examples:**

```bash
# Sync every worktree
wt sync

# Sync a single worktree
wt sync feature/my-feature

# Preview what would change
wt sync --dry-run

# Overwrite files that already exist at the copy destinations
wt sync --force
```

`wt create` resolves `copy` and `symlinks` once, at creation time. When you edit those config options later, worktrees created earlier keep the old set — `wt sync` is what pushes the new entries into them. Omit `branch` to sync every worktree; pass a branch to sync only its worktree (an error if no worktree exists for it).

For each worktree, sync creates missing symlinks, recreates broken ones, and copies missing files. Files that already exist at the destination are reported and left untouched — pass `--force` to overwrite them. A path that exists but is not a symlink is skipped with a warning; remove it manually to let sync recreate it.

After a worktree is synced, its `post-sync` hooks run (see [Options](#options)). `--dry-run` only reports the plan: nothing is written and no hooks run.

### `wt doctor`

Run a health check across the repository worktrees and surface problems that other commands cannot resolve on their own.

```bash
wt doctor [options]
```

| Flag | Description |
|------|-------------|
| `--json` | Output the report as JSON for scripts and AI agents |
| `--verbose` | Include info-level findings (e.g. dirty worktrees) |
| `--fix` | Prune orphaned worktree entries detected by the report |

**Examples:**

```bash
# Interactive run — prompts to prune orphan entries when found
wt doctor

# Non-interactive auto-fix
wt doctor --fix

# Machine-readable report
wt doctor --json
```

When the report contains `missing-worktree-directory` issues (admin records pointing to a directory that no longer exists), the interactive run asks `Prune N orphaned worktree entries?` and prunes them on confirmation. Pass `--fix` to skip the prompt.

`--json` mode never prompts and never auto-fixes — `--fix` is ignored. Consume the JSON output and act on it from your script.

`--fix` only prunes `missing-worktree-directory` entries. Other issues (`broken-symlink`, `rebase-in-progress`, `merge-in-progress`, `config-ref-missing`, `empty-prefix-directory`, `dirty-worktree`) are reported but never auto-fixed.

Exit codes: `0` when clean, `2` when problems remain after the run, `3` on operational failure.

### `wt cleanup`

Remove worktrees and branches whose remote tracking branch has been deleted.

```bash
wt cleanup [options]
```

| Flag | Description |
|------|-------------|
| `--force` | Delete branches even if they have unmerged changes |
| `--yes` | Confirm destructive operations (required with `--non-interactive`) |
| `--dry-run` | Show what would be done without making changes |

**Examples:**

```bash
# Interactive cleanup
wt cleanup

# Force delete unmerged branches
wt cleanup --force

# Non-interactive cleanup (CI/agents)
wt cleanup --non-interactive --yes

# Preview what would happen
wt cleanup --dry-run
```

Runs `git fetch --prune`, finds branches with gone remotes, shows candidates, and asks for confirmation. Skips dirty worktrees and unmerged branches unless `--force` is used.

`wt cleanup --non-interactive` without `--yes` exits with an error — explicit consent is required to delete branches non-interactively.

### `wt config show`

Print the effective configuration after merging all layers, with the source of each field.

```bash
wt config show [options]
```

| Flag | Description |
|------|-------------|
| `--json` | Output as JSON (for scripts and AI agents) |

Each field shows its origin: `global`, `repo`, `local`, or `default`. The sources header lists all config file paths (or hints where to create missing ones).

### `wt self-update`

Replace the running `wt` binary in place with the latest release from GitHub.

```bash
wt self-update
```

Checks the latest release, downloads the matching prebuilt binary, and atomically replaces the current executable. Supported on Linux and macOS (x64 and arm64); on macOS the `com.apple.quarantine` attribute is stripped after install. On Windows, re-run the PowerShell installer from the [Installation](#installation) section instead.

The binary is replaced in place at `process.execPath`, so the current user must have write access to that location. If you installed `wt` to a system directory (e.g. `/usr/local/bin`), re-run with elevated permissions; otherwise install to a user-writable directory such as `~/.local/bin`.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Usage or validation error |
| 2 | Partial failure (some operations succeeded) |
| 3 | Operational failure |
| 130 | Cancelled by user (Ctrl+C / Esc) |

## Configuration

Create a `.worktreekit.jsonc` file in the project root (or use `wt init`). JSONC format supports comments:

```jsonc
{
  "$schema": "https://raw.githubusercontent.com/epodivilov/worktree-kit/main/schema/worktreekit.schema.json",
  // Directory for new worktrees (relative to main worktree)
  "rootDir": "../worktrees",
  "copy": [
    ".env",
    ".env.local",
    "config/*.json",
    ".claude",
    "!.claude/settings.local.json"  // exclude from copy
  ],
  "symlinks": [
    ".claude/settings.local.json",  // symlink instead
    ".idea"
  ],
  "defaultBase": "ask",
  "create": {
    "base": "main"
  },
  "remove": {
    "deleteBranch": false,
    "deleteRemoteBranch": false
  },
  "hooks": {
    "post-create": [
      "pnpm install --frozen-lockfile"
    ],
    "pre-remove": [],
    "post-update": [
      "git push --force-with-lease"
    ],
    "on-conflict": []
  }
}
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `rootDir` | `string` | `"../worktrees"` | Directory for new worktrees (relative to main worktree) |
| `copy` | `string[]` | `[]` | Files to copy. Supports exact paths, directories, glob patterns, and `!` negation |
| `symlinks` | `string[]` | `[]` | Paths to symlink from root repo. Supports exact paths, glob patterns, and `!` negation |
| `defaultBase` | `"current"` \| `"default"` \| `"ask"` | `"ask"` | Base branch selection strategy when creating new branches |
| `upstream` | `string \| false` | — | Git remote whose default branch fast-forwards your local default branch during `wt update` (fork sync). A remote name (conventionally `upstream`) enables sync; `false` opts out so `wt update` never syncs from an upstream or asks again. `wt init` detects and lets you pick a remote; `wt update` auto-detects an unconfigured upstream and offers to save it or opt out; `wt init --upstream <url>` adds/updates the `upstream` remote |
| `create.base` | `string` | — | Fixed base branch for all new worktrees (overrides `defaultBase`) |
| `remove.deleteBranch` | `boolean` | — | Auto-delete local branch on removal. Prompts if not set |
| `remove.deleteRemoteBranch` | `boolean` | — | Auto-delete remote branch on removal. Prompts if not set |
| `hooks.post-create` | `string[]` | `[]` | Commands to run after creating a worktree |
| `hooks.pre-remove` | `string[]` | `[]` | Commands to run before removing a worktree |
| `hooks.post-update` | `string[]` | `[]` | Commands to run after each branch is successfully rebased |
| `hooks.on-conflict` | `string[]` | `[]` | Commands to run when rebase hits a conflict. Expected to resolve and complete the rebase |
| `hooks.post-sync` | `string[]` | `[]` | Commands to run after `wt sync` applies copy/symlink changes to a worktree |

### Local Config Overrides

Create a `.worktreekit.local.jsonc` file alongside the shared config to override settings per-developer. This file should be gitignored and uses the same schema (all fields optional).

- Objects are deep-merged (local values override shared ones)
- Arrays (`hooks`, `copy`, `symlinks`) are replaced entirely — local array wins
- `wt create` symlinks both configs into worktrees

Example — override hooks locally without modifying the shared config:

```jsonc
{
  "hooks": {
    "post-create": ["bun install"],
    "post-update": []
  }
}
```

### Global Config

Create `~/.config/worktree-kit/config.jsonc` to set defaults shared across all your repositories. Uses the same schema as repo config (all fields optional).

```jsonc
{
  "defaultBase": "current",
  "hooks": {
    "post-create": ["bun install"]
  }
}
```

Respects `$XDG_CONFIG_HOME` — if set, loads from `$XDG_CONFIG_HOME/worktree-kit/config.jsonc` instead.

**Merge order:** global → repo (`.worktreekit.jsonc`) → local (`.worktreekit.local.jsonc`). Each layer overrides the previous one. Objects are deep-merged, arrays are replaced entirely. Missing global config is silently ignored.

### Copy vs Symlinks

Both `copy` and `symlinks` support exact paths, glob patterns, and `!` negation patterns. The difference is how files end up in the worktree:

| | `copy` | `symlinks` |
|---|--------|------------|
| **Mechanism** | Physical copy | Symbolic link to root repo |
| **Independence** | Each worktree has its own copy | All worktrees share the same file |
| **Edits** | Local to the worktree | Reflected in root repo (commit from there) |
| **Use case** | `.env`, local overrides | IDE configs, shared tooling configs |

**Negation patterns:** prefix an entry with `!` to exclude matching files from the result set. This lets you combine strategies — copy a directory but symlink a specific file inside it:

```jsonc
{
  "copy": [".claude", "!.claude/settings.local.json"],
  "symlinks": [".claude/settings.local.json"]
}
```

Negation patterns support globs too: `"!*.log"`, `"!config/**/*.secret"`.

**Important:** symlinks only work for gitignored content. Tracked files already exist in the worktree after checkout, so a warning is shown and the symlink is skipped. When symlinking directories, make sure your `.gitignore` uses patterns **without** a trailing slash (`.claude` not `.claude/`) — git treats symlinks as files, so directory-only patterns won't match them.

### Hook Environment Variables

All hooks receive the following environment variables:

| Variable | Description | Hooks |
|----------|-------------|-------|
| `WORKTREE_PATH` | Absolute path to the worktree | all |
| `WORKTREE_BRANCH` | Branch name | all |
| `REPO_ROOT` | Repository root path | all |
| `BASE_BRANCH` | Base branch (create: `--base` value; update: parent branch) | `post-create`, `post-update`, `on-conflict` |

### Hook Execution Model

Hooks are shell strings, not argument arrays. Each command is executed as `sh -c "<command>"` with the worktree as the working directory, so pipes, redirects, `&&`, globs, and variable expansion all work as they do in a terminal:

```jsonc
{
  "hooks": {
    "post-create": ["pnpm install --frozen-lockfile && cp ../../.env.shared .env"]
  }
}
```

This is deliberate. Hook commands come from your own repo config (`.worktreekit.jsonc`, `.worktreekit.local.jsonc`, or the global config), which is the same trust level as a `package.json` script or a git hook — worktree-kit does not escape, sandbox, or validate them. Treat a config file from an untrusted repo the way you would treat its build scripts.

Each command inherits the parent environment plus the hook variables above. A non-zero exit code is reported as a warning and does not abort the command (except `on-conflict`, which is expected to resolve the rebase). Commands time out after 5 minutes.

**Windows:** hooks require `sh` on `PATH`. Under Git Bash or WSL they work normally; under native `cmd.exe` / PowerShell there is no `sh`, so worktree-kit warns that hooks were skipped and continues with the rest of the command. Running hooks through `cmd.exe` or PowerShell is not supported — a config written for `sh` would not survive the translation, and the alternative shells are not interchangeable enough to pick one automatically.

## Migration from `.worktreekitrc`

If you have an existing `.worktreekitrc` config, run:

```bash
wt init --migrate
```

This renames `.worktreekitrc` to `.worktreekit.jsonc` and automatically injects the `$schema` field for editor autocompletion and validation. Comments in the file are preserved.

The old `.worktreekitrc` is still supported as a fallback — commands will show a warning suggesting migration.

## Development

```bash
pnpm install      # Install dependencies
pnpm dev          # Run in development mode
pnpm build        # Build binary
pnpm typecheck    # Type checking
pnpm lint         # Lint with Biome
pnpm format       # Format with Biome
pnpm test         # Run tests
pnpm changeset    # Add a changeset describing your change (required by CI)
```

Releases are automated via [Changesets](https://github.com/changesets/changesets): every PR that
changes versionable code must include a changeset (`pnpm changeset`, or `pnpm changeset add --empty`
for release-irrelevant chores). Merging changesets to `main` maintains a "Version Packages" PR;
merging that PR builds the platform binaries and cuts a GitHub Release tagged `v<version>`.

## License

MIT
