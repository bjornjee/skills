---
name: github-ops
description: Use for GitHub repo operations via the gh CLI — issue triage, PR and CI management, releases, Dependabot — plus CODEOWNERS, reusable workflows, and monorepo path filtering. For operational tasks beyond plain git.
---

# GitHub Operations

Manage repositories for CI reliability, community health, and contributor experience. Everything here is a `gh` CLI command or a workflow-config pattern.

## Codex Cloud PR publication

In Codex Cloud only, the worker edits, verifies, reviews its diff, and prepares
the PR title/body. It must not use `gh`, direct GitHub credentials, repository
secrets, `git push`, or `/opt/codex` publication helpers. Use the configured
Codex–GitHub capability outside the worker, record its PR URL, and leave merging
to a separate explicit authorization. The `gh` instructions below retain their
existing behavior outside Codex Cloud.

## PR management

Keep one concise current snapshot per repository, PR, and head in the existing
handoff: observed head, review/comment disposition, required CI, and when each was
checked. Coalesce duplicate reads within an inspection pass; batch independent
checks and reuse fields already returned by native tools. For status, request only
needed metadata fields; fetch diffs only for code inspection. Retrieve complete
paginated comments/threads when their contents are needed; do not reload unchanged
full history just to repeat a status.

During authorized CI-only monitoring, poll bounded check/run state and available
activity metadata. Refresh affected review/comment state on relevant activity,
owner completion, a user feedback query, mutation/new head, or the final readiness
pass. Honor requests that also require monitoring reviews. Without a reliable
activity signal, retained review state is last observed, not fresh evidence of
absence; say what remains unassessed.

Before declaring ready or merging, freshly verify the current head, all PR comments
and review threads, and current required CI against that head. Address every
comment; missing, pending, cancelled, or unsuccessful required checks block
readiness. A successful workflow run is not the required-check inventory, and
review approval is not evidence that every comment/thread is addressed. Verify
coverage before treating an empty or partial response as clear. If native tooling
reports no required checks, inspect the full current rollup against repository-declared
gates; that response is not a pass. If the head changes during inspection, refresh
affected evidence. Apply repository conventions and age-based rules only within
authorized scope.

```bash
# One metadata snapshot; comments/threads still need their own complete inspection.
gh pr view <n> -R <owner/repo> --json headRefOid,mergeable,reviewDecision,statusCheckRollup,updatedAt
# During authorized CI-only monitoring, watch check state without reloading history.
gh pr checks <n> -R <owner/repo> --watch
```

For failed checks, inspect the failing step and fix the cause rather than blindly
rerunning. Before issue triage, stale maintenance, CI retries, releases, security
alert actions, CODEOWNERS, or workflow/path-filter changes, read the matching
procedure in [repository operations](references/repository-operations.md).

## Quality gate

Before calling a GitHub task done, check only criteria relevant to the requested
operation and selected objects. For example: a triage task verifies its labels;
a CI task investigates its failures; a release task verifies its notes. Stale
durations, automatic maintenance, and auto-merge are repository policy, not
universal completion criteria.
