# Backlog

## Automate baseline distribution

**Deferred.** The approach is agreed. Wait for an explicit request before implementation.

### Phase 1 — GitHub

- Run GitHub Actions on pushes to `main` that change `AGENTS.md`, shared skills or distributed licenses. Support manual runs and a dry run that previews changes without publishing.
- Test a private GitHub App with minimal permissions. Discover accessible personal repositories dynamically and read each default branch. Use the existing baseline markers for enrollment, with no per-repository routing list.
- Treat forks like any other repository. Target the fork itself for both pushes and PRs. Never open a baseline PR against its upstream.
- Skip the source repository and archives. Report missing or unmarked instructions and flag malformed markers for migration. Reuse `sync.ps1` to preserve project-specific content. Publish only actual changes.
- Push directly to unprotected default branches. For protected branches, create or update one sync PR per repository. Merge when immediately eligible or enable auto-merge where available. Respect required checks and human reviews. Report blocked PRs and skip publication when protection status is unknown.
- Serialize distribution runs, isolate failures by repository and summarize direct updates, merges, pending checks or reviews, unchanged repositories, skips and failures.
- Keep the local scripts available. Remote distribution leaves local checkouts untouched. Users pull updates when returning to a project.

### Phase 2 — GitLab

Reuse the sync logic from GitHub Actions. Adapt project discovery, branch protection checks and merge requests to GitLab. Choose credentials based on the GitLab instance, plan and project scope.
