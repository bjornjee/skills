---
name: create-verification-skill
description: Create a project-owned skill that launches, checks and drives the real application and preserves verification evidence. Use when a project needs a reusable UI, CLI or service verification procedure.
---

# Create a Verification Skill

Inspect existing scripts, tests and runtime before generating a verification skill.
Reuse supported launch and drive commands. Follow the project's skill conventions
and active runtime's discovery path. For Codex, use a project-owned
.agents/skills/verify-<app>/ when no convention exists.

Determine user-facing surfaces, startup requirements, auth, seed data, observable
results and isolation requirements. Ask only for indispensable inputs the repository
and authorized configuration cannot supply. A broken startup is a recorded
prerequisite failure. Fixing product code requires its own scope.

## Write the application contract

Produce a SKILL.md with valid name and description and concrete commands covering:

- Launch from an empty test data directory, including supported migrations and
  seeds. Define readiness as a usable application, including initialized storage.
- A read-only instance check for intended revision, process, port ownership, auth
  and required data. Repeat after surprising behavior. A healthy process may still
  need its UI reset to a known state.
- Drive the real user action through an existing harness, stable selector, CLI or
  supported public interface. Verify visible and persisted effects. State what
  any mock or dry-run omits and check its actual side effects.
- Capture action and result evidence at named paths. Preserve it through cleanup.
- Clean only owned processes, containers and scratch state. Identify resources
  created by the run and how ownership is established. Shared instances require
  compatible configuration and coordinated driving.
- Document invocation of necessary executable helpers. Reuse helpers before adding
  scripts and keep them within the verification skill's responsibility.

Use one long-lived instance for a server or UI when supported. A short-lived CLI
can use a fresh isolated invocation per drive. Respect real device, network and
environment requirements when they affect the claim.

Seed a small feature map from actual routes, menus, commands or documented behavior.
Record each feature's user entry point, required state, drive recipe and observable
success. Missing prerequisites remain explicit gaps. The map's index defines
coverage, so unlisted features cannot silently count as verified.

## Prove the generated instructions

Run launch, the instance check, one mapped feature, evidence capture and cleanup
through the documented commands. Verify the evidence still exists after cleanup.
Clean failed-attempt residue before retrying. If tools or permissions prevent this
run, deliver an unverified draft with the exact blocked step. A stand-in environment
proves only the stages it actually exercises.

Use maintain-verification-skill to reconcile later changes with source and live
behavior. Installation, publication and application data changes follow the user's
authorized scope and runtime permissions.

Adapted from pstack’s [create-verification-skill](https://github.com/cursor/plugins/tree/43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9/pstack/skills/create-verification-skill) by Lauren Tan. See [MIT license](../correct/LICENSE).
