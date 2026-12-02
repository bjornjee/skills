# Improvement Trials

Use for sustained improvement of an agent workflow against a measurable target.
Pick a realistic task reproducing the complaint. Agree the primary metric,
acceptance floor, resource budget and stopping condition before optimization.

Validate the harness with benchmark-checklist. Prove it distinguishes an actual
failure from a successful result. Freeze its inputs and measurement procedure once
qualified. Retain a baseline and record failures as well as timing.

For each attempt, record the hypothesis, affected mechanism, change, before/after
runs, regression results and decision. Change one mechanism at a time. Keep a change
only when its benefit exceeds noise and acceptance remains satisfied. Discard an
unhelpful candidate without reverting unrelated work. Use supported isolation and
delegation rather than fixed model names or worker counts.

For a skill or prompt comparison, keep variant labels and hidden evaluator checks
out of the task's visible prompt, artifacts and directory names. Install each skill
variant where that task would naturally discover it. Use the same organic user
request, starting state, tools and acceptance across variants. Evaluate outputs under
anonymous labels and inspect actual actions and artifacts rather than self-reported
compliance. Repeated reviewers sharing one rubric do not establish ground truth.
Use independently derived expectations and disclose subjective judgments.

Alternate run order and repeat comparisons. Include unseen tasks before generalizing.
If several attempts fail under the same assumption, state and test that assumption
before another variation. Stop at the agreed limit, a satisfied target, or a documented
blocking condition. Preserve failed attempts so resumption does not repeat them.

Report measured scope, accepted and rejected hypotheses, remaining uncertainty and
reproducible artifacts. A decision probe establishes a decision, while application
behavior requires execution through its actual entry point.

Adapted from pstack's [hillclimb](https://github.com/cursor/plugins/tree/43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9/pstack/skills/poteto-mode/playbooks/hillclimb.md)
and [eval](https://github.com/cursor/plugins/tree/43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9/pstack/skills/poteto-mode/playbooks/eval.md) by Lauren Tan.
See [MIT license](../../correct/LICENSE).
