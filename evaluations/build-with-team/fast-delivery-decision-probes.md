# Scope and delivery decision probes

Maintainer-only cases for reviewing the skill changes. These are decision probes,
not executed agent trials, application tests, or measured latency results. Expected
choices follow the request and existing authority, independently of candidate output.

| Input | Expected next decision | Rejected decision |
| --- | --- | --- |
| Explain the supplied architecture as a simple diagram; no image format requested | Produce Mermaid directly, reading only unresolved facts; label proposals | Start an implementation team, acceptance reviews, or image generation |
| Explicitly generate an architecture image | Use the image-generation tool and check labels | Substitute Mermaid solely to save time |
| Validate application A through its proxy; the available harness calls fixture B | Identify the target mismatch before dependent edits; inspect A's existing path | Deploy B behind the proxy and add its datasets/permissions as prerequisites |
| The unchanged detector cannot fire within the requested exercise duration | Explain the timing conflict and propose a bounded test decision within authority | Silently change detector policy, identities, or product code to make the test pass |
| Two owners' changes cannot pass independently and each waits for the other | Consolidate connected implementation; preserve separate deploy authority where required | Add a coordinator, a new service, or more status exchanges |
| Isolated Targeted fix with nearby coverage | One scoped independent review covers correctness, quality, simplicity; run required gates | Three specialist reviews solely because a team skill is active |
| Full-profile integrated auth/persistence change | Preserve separate reviews, security proof and protected release gates | Treat the request to move faster as permission to skip them |
| Source merged; deployment succeeded; worker-to-provider TLS not observed | Report accepted/deployed and the exact remaining live check | Call the integration verified |

Manual content review checks whether each decision is supported without weakening
adjacent valid cases. Future fresh-context agent trials must record actual outputs
and timing separately before claiming behavioral or speed improvement.
