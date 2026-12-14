# agents-baseline

![PowerShell 7+](https://img.shields.io/badge/PowerShell-7%2B-3572A5)
![Bash](https://img.shields.io/badge/Bash-shell-4EAA25?logo=gnubash&logoColor=white)
[![License MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

Shared development guidelines and skills for AI coding agents on personal software projects. [AGENTS.md](AGENTS.md) defines the common rules. [skills/](skills/) holds workflows to use when the task calls for them.

## Install or update a project

Run the script from a checkout of this repository. Both scripts use Git to locate the target working tree.

On Windows, use PowerShell 7 (`pwsh`) with Git for Windows on PATH.

```powershell
pwsh -NoProfile -File .\sync.ps1 "C:\Projects\my-project"
pwsh -NoProfile -File .\sync.ps1 -Claude "C:\Projects\my-project"
```

If `pwsh` is missing, install PowerShell 7 with `winget install --id Microsoft.PowerShell --exact` and open a new terminal.

In Bash, run:

```sh
./sync.sh /path/to/project
./sync.sh --claude /path/to/project
```

The default skill destination is `.agents/skills/` for Codex and OpenCode. Use `-Claude` in PowerShell or `--claude` in Bash to also write a copy to `.claude/skills/` for Claude Code. For Claude Code sessions that read only `CLAUDE.md`, add an `@AGENTS.md` import to that file to load the shared instructions. For T3 Code, start the thread in the working tree where you ran the sync and select the runtime you want to use. Use the skill selector when available, or ask the agent to follow the installed `SKILL.md` by name and path.

The script creates `AGENTS.md` for a new project. On updates it replaces the block between `<!-- agents-baseline:begin -->` and `<!-- agents-baseline:end -->`. It preserves content outside the block, including the repository-specific section. For an older unmarked file, first mark the shared portion with those exact comments on their own lines. If the old file is entirely project-specific, add an empty marked block above it.

The script installs or refreshes the shared skill folders it owns. Keep project-specific skills in their own folders. An existing folder with the same name and without the ownership marker stops the sync before it writes. Retired skills can be removed by hand after review.

Fetch the latest intended baseline revision before syncing. Review the target's diff, then commit the update there.

## Sync multiple projects on Windows

Run `.\sync-all.ps1 -Help` or `.\sync-all.ps1 -h` for a quick parameter reference.

Pull the baseline revision you want to distribute, then run:

```powershell
pwsh -NoProfile -File .\sync-all.ps1 -Root "$HOME\Code" -Publish -WhatIf
pwsh -NoProfile -File .\sync-all.ps1 -Root "$HOME\Code" -Publish
```

`-Root` accepts a repository or a parent directory. Pass multiple roots as an array from PowerShell. The scan stops at each checkout and skips linked worktrees, submodules, directory links, and the source checkout of `agents-baseline`.

With `-Publish`, the script looks up the default branch on the push destination of `origin` (or `-Remote`). It calls `sync.ps1` in a temporary worktree and commits and pushes the sync when there is a diff. If the remote was updated or already had the current baseline, the script fetches and fast-forwards the local checkout when it is clean, on that default branch, and tracking the same destination. It skips checkouts with local changes, a different branch or upstream, or a Git operation in progress. The fast-forward refuses to overwrite ignored local files.

`-WhatIf` shows the proposed targets before fetching or writing. The summary lists the files included in each published commit and reports the local pull separately. A failed pull gives a nonzero exit status and keeps the publication result visible. If publishing fails after creating a worktree, the warning gives its path for inspection.

Bulk sync updates repositories with a managed `AGENTS.md` by default. Use `-ForceInstall` to include repositories with no `AGENTS.md`. Existing unmarked files are reported as `Needs migration`. Eligibility is checked on the remote branch with `-Publish` and in the local checkout otherwise. Both modes accept `-Claude` to add or refresh the Claude Code copy.

See the [backlog](BACKLOG.md) for the planned GitHub and GitLab distribution workflow.

## Workflows

Use [`reframe`](skills/reframe/SKILL.md) with a rough description or voice transcript to learn the technical terms for what you mean and get a clearer restatement. Use [`sharpen`](skills/sharpen/SKILL.md) to turn a clear request into a prompt that specifies methods and evidence. Ask for both in sequence to get just the final prompt.

Use `project-setup` when starting a project or revisiting conventions such as the build, release process, feature map, or visual direction. Use `create-verification-skill` and `maintain-verification-skill` for project-local verification procedures based on real runs. Other workflows cover prompt refinement, code walkthroughs, architecture, bug fixes, regression tests, change impact, and recurring mistakes. See [opening a PR](skills/blast-radius/references/opening-a-pr.md) for the review hand-off.

Use [`create-workflow-skill`](skills/create-workflow-skill/SKILL.md) on demand to turn a concrete task or workflow stage into a project-local skill. Use [`maintain-workflow-skill`](skills/maintain-workflow-skill/SKILL.md) to refine an existing skill from feedback and prior use. Both end with a review of the written procedure. You can request execution separately.

Use [`clean-branches`](skills/clean-branches/SKILL.md) on demand to audit or remove obsolete **local** branches in the current repository. It deletes only branches whose upstream has disappeared and whose commits are already contained in the remote default branch, while preserving branches used by worktrees and ambiguous cases. It never runs automatically or deletes remote branches.

## License

The original instructions, scripts, documentation, and skills are available under the [MIT license](LICENSE).

The `architect`, `blast-radius`, `bug-fix`, `correct`, `create-verification-skill`, `how`, `in-your-own-words`, `maintain-verification-skill`, `sharpen`, `tdd`, `teach`, and `why` workflows adapt material from Lauren Tan's pstack 0.15.36. Their upstream copyright and MIT terms are preserved in [`skills/LICENSE`](skills/LICENSE).

The `reframe` workflow adapts [Lauren Tan's pstack 0.15.51](https://github.com/cursor/plugins/blob/ff7fef59d8ac8536d08708e1478b23a7877165bb/pstack/skills/reframe/SKILL.md) under the same MIT terms.

Sync copies both notices alongside the shared skills as `BASELINE-LICENSE` and `PSTACK-LICENSE`. Each target project keeps its own license.
