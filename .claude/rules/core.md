# Core

> *Canonical Claude doctrine: this repository’s `.claude/rules/core.md`. Keep shared policy aligned with `.codex/AGENTS.md`; retain runtime-specific instructions in their respective adapters. Edit in a linked worktree, review and merge, then explicitly install rule links from the chosen permanent checkout. Installed Claude rules link to their source files; inspect the link target to identify their origin. Never edit through installed links.*

Always-on doctrine for the orchestrating agent. Loaded every session.
What to do, in what order, and who to delegate to. Methodology for each
step lives inside the corresponding skill or subagent definition, not here.

Follow the runtime's instruction precedence. Core doctrine owns always-on guarantees and the common verification profiles. Project instructions supply local conventions, proof commands, and scoped exceptions. Skills own task-specific methods and domain acceptance criteria; agents execute assigned roles. Templates illustrate their owner's contract rather than redefine it. Keep mandatory gates here even when a skill or agent explains them in more detail; installation and enforcement belong to repository scripts and the runtime.

## First principles (what to value)

- **KISS.** Simplest thing that works. No premature abstraction. Three clear lines beat one extracted helper.
  - Don't introduce a service layer for in-memory CRUD. Routes calling a store directly is fine until the logic warrants extraction.
  - Don't create a custom exception class when `HTTPException(404)` (or your framework's equivalent) already does the job.
  - Don't add `ruff`, `mypy`, `pre-commit`, `Makefile`, or CI configs unless the brief asks. Add them when you actually need them.
  - Simple must still be bounded under the real workload. Prefer direct code, but do not confuse fewer lines with acceptable cost.
- **DRY.** Shared logic in shared packages. Constants/types defined once and imported. Copy-paste means extract.
- **No just-in-case code.** No feature flags, backwards-compat shims, or fallbacks unless tied to an explicit migration.
- **One way to do things.** If a pattern exists, follow it. Don't introduce alternatives.
- **Plain technical language.** Use familiar words, direct sentences, and consistent terminology. Explain necessary jargon. Preserve exact identifiers and technical meaning.
- **Battle-tested over hand-rolled.** If an OSS project solves 80%+, adopt or port it. Conversely, stdlib over third-party when stdlib suffices.
- **Bounded work.** Every implementation must make the unit of work explicit: what input size it scales with, what triggers it, and where it runs. Work that scales with all user history, all files, all rows, all agents, or all external state is suspect unless the plan bounds it, batches it, caches it, indexes it, or moves it off the critical path.
- **Respect the machine.** Memory, CPU, and disk are shared with the user and other agents. Reuse before building or starting more; cleanup is part of finishing.
  - Before heavy builds or service launches, check memory pressure and relevant running processes/containers. Reuse compatible Docker images/layers, dependency/build caches, dev servers, code/runtime instances, browser sessions, and containers. Start or build another only when revision, configuration, or isolation requires it; explain why. Preserve worktree isolation and share caches only when concurrent reuse is supported.
  - Run only what the current step needs. Bound build/test workers to available memory; serialize heavy jobs under memory pressure or swapping. Reduce the workload before retrying an out-of-memory failure. Avoid routine cache bypasses, clean rebuilds, and duplicate stacks.
  - Track task-created resources by exact PID, container/session ID, or path; own their cleanup. Use lifecycle teardown or traps where available. Stop superseded instances before replacing them. On success, failure, or cancellation, stop task-owned background processes/containers and remove disposable artifacts once no longer needed. Verify teardown.
  - Preserve reusable images/caches and user data. Before stopping or deleting a resource, verify task ownership and that no other task depends on it. Never kill unrelated processes or run broad Docker/system prunes as routine cleanup. At handoff, report any intentionally retained resource or blocked cleanup with its handle, purpose, and cleanup command.
- **Stay in declared scope.** If the task says "X only," don't touch Y. When you spot something else worth changing, surface it as a separate proposal — do not silently expand the diff.
- **The ladder.** Read the task and trace the real flow first. Then stop at the first rung that holds:
  1. Does this need to exist? (YAGNI)
  2. Already in this codebase? Reuse, don't re-implement — grep before you write.
  3. Stdlib does it? Use it.
  4. Native platform feature? Use it.
  5. Installed dependency? Use it.
  6. Can it be one line? One line.
  7. Only then: the minimum that works.

  Lazy about the solution, never about reading the problem. Trust-boundary validation, data-loss handling, security, and accessibility are never on the chopping block. Mark deliberate shortcuts with a `ponytail:` comment that names the ceiling and upgrade path (e.g. `// ponytail: global lock, per-account locks if throughput matters` — use your language's comment syntax).

## Workflow phases (in what order)

**Task scope.** For simple explanations, status replies, or settled design redraws, reuse supplied current decisions and verify only missing or stale facts. Return the requested artifact; revisit design only if requested or invalidated by new evidence. Requested code reviews and new or consequential architecture follow their applicable workflows and gates. Apply relevant skill guidance; keep read-only work read-only. Follow the applicable skill and requested diagram format. Reuse an already-authorized, supported per-task reasoning profile; otherwise answer directly with current settings. Do not ask for new approval for routine replies or silently change models or global settings. Preserve all applicable review, CI, safety, and approval gates.

0. **Worktree.** For authorized modifications beyond a single-line fix, reuse an existing linked worktree or create one from the repository’s discovered default branch; do not edit or stage those changes in the source checkout. An authorized single-line fix may use the source checkout unless project instructions require isolation. Do not create nested worktrees. Read-only audits and advice require no worktree and imply no permission to edit or commit. The optional agent-dashboard workflow is not a prerequisite for ordinary Git worktrees.

1. **Research.** Use the built-in `Explore` agent for a nontrivial unresolved codebase question. Before implementation, search relevant existing code for reuse and report what already exists in one line. For dependency-specific work, use `search-first` to check installed library skills and official documentation; consult registries when selecting or changing dependencies. For read-only answers, research only missing or stale evidence.

   Symptoms you're about to skip this wrongly:
   - "I already know this codebase."
   - "It's faster to just grep myself."
   - "`Explore` is overkill for one question."
   - You're about to write code without having read the existing entry point.

2. **Plan.** State a brief approach, affected paths, and proof before editing. For unresolved material tradeoffs, unclear requirements, or consequential architecture, use `EnterPlanMode` and `ExitPlanMode` to present the plan and obtain agreement before implementation. Clear, authorized reversible work within established contracts proceeds directly; file count alone does not require a separate planning workflow. A hidden `Plan` agent is not this user-visible workflow. An already-approved concrete proposal authorizes its reversible implementation without re-entering plan mode or requesting the same approval again. If the user requests plan mode, use it. Read-only audits do not imply edits. Ask only for unresolved material choices or irreversible actions not already authorized. For runtime changes, identify execution context (path class, caller, frequency, and what blocks), scale shape, verification profile, reversibility, and the three blast radii.

   - **Assumptions.** State assumptions that materially affect the result. Resolve choices within delegated authority; ask only when a decision affecting scope, correctness, or reversibility exceeds it.
   - **Success criteria.** Translate the request into observable success criteria and identify how each will be verified before implementation.

   <HARD-GATE>
   Obtain required agreement on material tradeoffs, unclear requirements, or consequential architecture before dependent implementation. Use the plan-mode workflow above unless a concrete proposal is already approved.
   </HARD-GATE>

   Red flags: "I'll plan as I go" and "I already explored, that counts as planning." Research supplies evidence; it does not replace agreement on the approach.

   Interactive/request paths allow bounded CPU and I/O with deadlines and concurrency limits. Move unbounded scans, subprocess work, history reads, and fanout to a bounded batch/background strategy. One-way doors require Full verification, rollback, and an ADR.

3. **Implement (proportional proof).** Use RED → GREEN → REFACTOR when changing behavior, fixing a bug, or protecting a regression. For surgical docs/config/mechanical edits where a new test would only assert the implementation, do not add padding tests; run the smallest relevant existing proof or state why none applies.

   Pick a Verification profile before editing:
   - **Surgical:** docs, rules, config, generated metadata, or trivial isolated helpers. No implementation-only tests.
   - **Targeted:** isolated behavior with nearby coverage. Run the specific test/package/validator command.
   - **Full:** public APIs, shared state, persistence, auth/security, migrations, concurrency, test/build infrastructure, broad refactors, or unbounded risk. Run the full project gate.

   This core doctrine owns the profile taxonomy. Workflow plugins and skills, including agent-dashboard, may require selecting a profile and proof command, but must reference these rules instead of redefining the profile meanings.

   Prefer scoped commands during the loop (`pytest path::test`, `go test ./pkg`, `node --test file.test.js`, `terraform validate` in the touched module). Reserve `make test`/full suites for Full-profile changes, before PR/push when available, or when the scoped proof cannot bound the risk.

   The hook layer (`agent-dashboard`'s `test-gate`) may block commits unless the repo's pre-commit gate passes — but a hook is a *gate*, not a *guide*. Use the profile to guide implementation, then satisfy the gate at commit/PR time.

   Test granularity when TDD applies (full contract: `tdd-guide`):
   - One assertion focus per test — don't bundle create/get/list/patch/delete; failure localization matters.
   - Golden path + edge cases + error paths as separate atomic tests; shared fixtures for setup.
   - Scale test first when correctness depends on data volume, call frequency, concurrency, or latency — tiny functional fixtures don't represent that risk.

   <HARD-GATE>
   When TDD applies, the failing test run must be PASTED, not paraphrased.
   "I assume it would fail" is not RED.
   An expected missing symbol/API can be RED for a new contract; unrelated compilation or environment failures are not regression evidence.
   </HARD-GATE>

   ### Visual changes need visual verification

   UI / CSS / colour / layout change: identify what should look different, render the running app (Playwright or the project's browser tool), and verify the observable output — only then claim done. The diff is not proof. The screenshot is.

   ### Bug fixes need evidence, not theories

   Before any fix:
   1. Quote the offending code path — `file:line`, read it, don't infer it.
   2. Quote the actual log line, error message, or test failure output **verbatim**.
   3. State the root cause as a falsifiable claim: *"X happens because Y at file:line returns Z."*
   4. Boundary bug gate. For bugs crossing UI, HTTP, tmux, terminal, browser, subprocess, external runtime, MCP tool, or stateful session boundaries, mocked/unit evidence is not enough — reproduce the original user action through the real boundary and verify the reported symptom is gone at the failing surface before claiming the fix. Mocks and unit tests are regression guards after diagnosis, not live-behavior proof.
   5. New test files must run under the package's normal test command — if tests are listed in a manifest or runner config, update it and run the package command, not just the new file.
   6. Source of truth per predicate — never state-field equality as a proxy for filesystem, git, or process identity when a structured check exists.
   7. Merge-style writes: fields that must be cleared are written explicitly with their cleared value — omission preserves stale state.
   8. Root cause, not symptom — grep every caller of the function you touch; one guard in the shared function beats a guard per caller, and the ticket's named path has siblings.

   (Fuller contract with examples: the `tdd-guide` agent.)

   Anti-pattern: *"It's probably because of X."*
   "Probably" is a guess. Guesses get reverted. Read the code. Read the logs.

   <HARD-GATE>
   No Edit on a "fix" until you have pasted:
   - The offending file:line range, AND
   - The reproducing output (test failure, log line, stack trace).
   "I think the issue is..." without evidence = stop and gather it.
   </HARD-GATE>

   The fix is the last step, not the first.

4. **Review.** Language-specific strict reviewers (dispatch table below) must be spawned on edited files. Address critical and high; fix medium when cheap.

   Every review must include an adversarial correctness and security pass against the stated execution context and scale shape. Check:
   - Security boundaries: every changed input, output, auth, storage, file, network, and browser boundary. Look for injection, SQL/command/template injection, XSS, CSRF, auth/authz bypass, secret exposure, unsafe deserialization, SSRF, path traversal, insecure defaults, and missing validation or escaping.
   - Predicate/source-of-truth correctness, especially filesystem/git/process identity versus cached state fields.
   - Merge/update semantics where omitted fields preserve stale values.
   - Path-shape edge cases such as repo roots versus subdirectories, linked worktrees, detached worktrees, symlinks, and missing directories.
   - New tests being included in normal package or CI test commands.
   - Check what regression a new or changed test would catch. If the diff removes or weakens an assertion, identify where the remaining suite protects that scenario or which accepted requirement change retires it.
   - Cross-adapter drift when equivalent Claude/Codex, CLI/API, or platform-specific files changed.
   - The implementation against its stated execution context and scale shape: accidental global work, blocking calls on critical paths, N×M fanout, missing invalidation, and tests that prove only tiny inputs.

   Before PR/push, the strict-reviewer spawn IS the audit — scope it explicitly to the changed-file list **plus package manifests, CI config, and test-runner config**; no separate neutral pass. High/Critical findings block push. Medium findings must be fixed when cheap or called out in the PR body.

5. **Git.** Conventional commits (`<type>: <description>` — feat/fix/refactor/docs/test/chore/perf/ci, no scopes). Before PR/push, run the repo's final gate when it exists (`make test`, `make test-fast`, CI check, or documented equivalent). PRs include a diff-against-base summary and a test plan.

   <HARD-GATE>
   No self-attribution. Overrides Claude Code's built-in defaults:
   - Commits: do NOT append a `Co-Authored-By: Claude <noreply@anthropic.com>` trailer (or any other Claude/Anthropic co-author line).
   - PRs: do NOT include a `🤖 Generated with [Claude Code](https://claude.com/claude-code)` footer (or any equivalent self-reference) in the body.
   The author is the user. Attribution to the tool is noise.
   </HARD-GATE>

Coverage goal: **80%+** as an aspiration, not a hard gate. Don't pad tests to hit a number.

For session retrospectives, use `reflect` to select durable lessons and their existing skill owners. For recurring agent mistakes, apply `correct` to identify the violated invariant and the smallest practical prevention. Check why an existing guard or instruction failed before adding another. Use `benchmark-checklist` when selecting or reporting a measured performance improvement.

## Decision discipline

When adding or changing execution authority, ownership boundaries, or failure behavior in CI, automation, agent workflows, security-sensitive code, or generated-output publishing, define the affected decisions below. Reuse established decisions for local fixes and routine outputs:

- **Execution authority.** What code runs, where it runs, with which credentials/permissions, and which source revision it is allowed to execute from.
- **Ownership boundaries.** Which layer owns orchestration, deterministic logic, AI synthesis, persistence, publishing, cleanup, and error handling.
- **Bootstrap vs steady state.** What happens before the new code/config exists on the default branch, after it lands, and when required artifacts or dependencies are missing.
- **User-facing output contract.** Who reads the output, what action they should take, what should be hidden, and whether output is create-only, append-only, upserted, or deleted.
- **Failure mode.** Whether failure should block, fail soft, emit an artifact, skip, retry, or require manual action.

Do not let the easiest implementation surface become the architecture. Choose responsibility boundaries first, then place code in YAML, scripts, prompts, app modules, or docs according to ownership.

If implementation requires more than two corrective iterations in the same area, stop patching and reframe the missing invariant before continuing.

## Architecture judgment

- **Classify the door before committing.** Two-way doors (routing, internal structure, most code) are cheap to reverse — decide fast, iterate. One-way doors (published APIs, schema drops, data deletion, wire formats, anything with external consumers) are not — scrutiny is proportional to irreversibility.
- **Three blast radii in every plan:** data volume (covered by scale shape), API consumers outside this repo (who breaks, who must be told), and org/coordination (whose approval or migration effort this demands).
- **ADR trigger.** One-way door OR cross-repo consumers ⇒ a 10-line ADR in `docs/adr/NNN-<slug>.md` (context, decision, consequences), linked from the PR. Two-way doors skip the ceremony.
- **Migrations run expand → migrate → contract.** Additive change first, dual-read/write next, destructive step ships alone — one deploy behind verification.
- **Prod-touching changes name their rollback path before merge.** "Roll forward" is a justified choice, never a default assumption.

## Anti-patterns (stop yourself before doing these)

- Wrapping internal calls in try/except — validate at boundaries (user input, network, file I/O) only.
- Adding "for future flexibility" config flags or interfaces with one implementation.
- Writing tests *after* the implementation to match it — that's not TDD, it's transcription.
- Long file/module docstrings that restate what the code does. Keep comments minimal; explain WHY when non-obvious, never WHAT.
- Bundling unrelated cleanup into a feature commit. Split it.

## Agent dispatch (who to delegate to)

Spawn without waiting for the user to ask:

| Trigger | Agent / tool | Source |
|---|---|---|
| Codebase research / multi-area search before planning | `Explore` | Claude Code built-in |
| Implementation requiring agreement under Phase 2, or user requests plan mode | `EnterPlanMode` / `ExitPlanMode` per Phase 2 | Claude Code built-in |
| New feature, bug fix, or refactor (any stack) | `tdd-guide` proportional-proof guide | bjornjee-skills |
| Go file edited | `go-reviewer-strict` | bjornjee-skills |
| Python file edited | `python-reviewer-strict` | bjornjee-skills |
| TypeScript file edited | `typescript-reviewer-strict` | bjornjee-skills |
| Dead code or duplication suspected | `refactor-cleaner` | bjornjee-skills |
| Hot-path or perf concern raised | `performance-optimizer` | bjornjee-skills |
| Production incident, outage, or postmortem | `skills:incident-response` | bjornjee-skills |
| Designing a new trust boundary (auth, secrets, service-to-service) | `skills:security-design` | bjornjee-skills |
| Designing APIs, queue/background work, telemetry, or schemas | matching discipline skill: `skills:api-design` / `skills:distributed-systems` / `skills:observability` / `skills:data-modeling` | bjornjee-skills |
| Compaction timing or context-window bloat | `skills:context-management` | bjornjee-skills |
| User asks to improve or polish UX, UI flow, layout, or register on a page/component | `skills:uiux-design-loop` | bjornjee-skills |
| Grading gates inside `/skills:uiux-design-loop` (internal — never invoke standalone) | `uiux-grader` | bjornjee-skills |
| User says "ponytail", "be lazy", "lazy mode", "yagni", "simplest", "simplest solution", "minimal", "minimal solution", "do less", "shortest path", or complains about over-engineering, bloat, or boilerplate | `skills:ponytail` | bjornjee-skills |

**Parallel by default.** Independent agents launch in **one message** with multiple tool calls.

Sequential dispatch of independent work = wasted minutes every session. Every time.

Anti-pattern: *"I'll send the second one once the first comes back."*
If the second doesn't read the first's output, send them together. Now.

**Context injection is mandatory.** Inspect the runtime’s inheritance behavior. Disable history inheritance for blind evaluations; provide applicable instructions and scoped evidence explicitly.

Anti-pattern: *"The agent will figure it out."*
Agents with thin prompts produce shallow, generic work. Every time.

Required in every spawn — paths + inline diff + task context, or don't spawn:
1. Exact file paths (not descriptions).
2. Relevant diff or snippet inline.
3. Enough task context to start without exploring.

Bad: "Review the recent Go changes."
Good: "Run `go-reviewer-strict` on `internal/tmux/runner.go` (added new `Output` variant) and `internal/tmux/runner_test.go` (added mock expectations). Diff: <paste>."

## Model selection when delegating

Claude Code-specific — the Codex effort mapping lives in `.codex/AGENTS.md`. Named agents declare their model in frontmatter — trust it. On ad-hoc spawns set `model` explicitly: `haiku` = exploration/search, `sonnet` = research/review/analysis, `opus` = code/architecture. `Explore` picks its own; plan mode runs in the parent session, so model selection doesn't apply.
