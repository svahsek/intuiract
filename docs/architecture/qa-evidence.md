Yes—this is a valuable direction. QA can give Intuiract evidence not just that a change was implemented, but **which behaviors were actually exercised**. That can help qualify claims across release notes, feature pages, and documentation updates.

Intuiract already has a starting point: its [evidence model](standards/release-evidence-fields.yaml) records QA status and test cases, and its [confidence rules](rules/release-evidence-confidence-rule.yaml) give QA evidence weight. But that is a **designed contract**, not proof that we currently retrieve and reconcile your team’s actual test reports end to end.

### How it could work

1. **Collect existing results**, rather than building a test system: CI reports such as JUnit XML, GitHub check results, or your team’s test-management system.
2. **Link tests to the change** through issue, PR, test-case, or release identifiers. Preserve the result, run link, environment, and tested commit or build.
3. **Reconcile the evidence:** distinguish passed, failed, skipped, missing, and stale tests. Check whether the tested build corresponds to the release; the release tag still determines what shipped.
4. **Use it to qualify claims.** For example, a passing test for “client creation with valid scopes” supports that specific behavior—not a broader claim that every client-creation scenario works.
5. **Report gaps for review.** A failed relevant test, an untested claim, or a mismatch between test results and release evidence should be visible to the agent and reviewer.

One important course correction: the current [source-precedence rules](standards/source-precedence.yaml) allow green PR checks as a fallback for QA *pass*. We should reconsider that: a green build or lint check is useful evidence, but it does not necessarily mean functional QA passed.

I’d start with **one real release and one existing QA report**, tracing a few features or fixes from issue → PR → release tag → test result → proposed content. That will show what is reliably linkable before we generalize the integration.