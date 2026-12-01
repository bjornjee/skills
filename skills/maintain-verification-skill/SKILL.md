---
name: maintain-verification-skill
description: Reconcile a project-owned verification skill and feature map with current source and live behavior. Use when verification instructions drift or the user requests an application harness audit.
---

# Maintain a Verification Skill

Locate the existing skill, helpers and feature map from the request and repository.
Resolve genuine ambiguity before changing the wrong target. When none exists, use
create-verification-skill.

Limit edits to the verification skill and helpers it owns. Distinguish documentation
drift, harness gaps and product regressions. Product fixes need separately authorized
scope. An approved requirement change can update expected behavior. A regression
alone cannot justify weakening acceptance.

1. Reconcile the map's index with its feature files. Inspect source and recent
   changes for missing entry points or changed prerequisites.
2. For each mapped feature, trace source and prepare a concise live recipe.
   Delegate independent reads only when useful and permitted. One owner coordinates
   shared application driving.
3. Exercise every mapped feature through the documented launch model. Recheck the
   instance after unexpected behavior, then reset or relaunch when the check cannot
   establish the state needed for the next action.
4. Preserve evidence through resets and teardown. Clean only run-owned residue.
   Track inaccessible features with the attempted route and missing prerequisite,
   and leave them unverified.
5. Fix proven instruction or harness drift within scope and rerun the affected live
   recipe. Run relevant normal checks for changed executable helpers.
6. Finish cleanup and verify retained artifacts. Report coverage, changes, product
   findings and gaps. Mark the run clean only after source and live checks cover
   the map. Mark partial coverage or unavailable proof explicitly.

Reuse repository review and publication procedures for authorized changes.
Maintenance scope does not authorize altering product code, sending private evidence
to external services or removing unrelated resources.

Adapted from pstack’s [maintain-verification-skill](https://github.com/cursor/plugins/tree/43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9/pstack/skills/maintain-verification-skill) by Lauren Tan. See [MIT license](../correct/LICENSE).
