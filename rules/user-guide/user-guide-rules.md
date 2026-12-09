# User Guide rules

These are human-review rules for the Markdown page model. They are
not machine validation rules and do not require a fixed section sequence.

**Must** rules protect factual accuracy, safety, and usability. **Should**
rules are strong recommendations to apply when relevant.

TGDP, Diátaxis, and DITA are editorial references, not additional enforcement
rules. Their optional patterns must not be used to require one form per page
or a fixed composition. See [Markdown topic guidance](../../templates/user-guide/markdown-topic-guidance.md)
for the source links and intended use.

## Must

| ID | Rule |
|---|---|
| UG-001 | Keep the page centered on a clear reader goal or closely related workflow. |
| UG-002 | Verify product behavior, UI labels, permissions, and action order against an approved source, SME, or authorized walkthrough. |
| UG-003 | State the applicable product/module, role, or version when any of these affect the instructions. |
| UG-004 | Do not infer actions or behavior from a screenshot alone; mark unresolved facts for product review. |
| UG-005 | Use the actual UI labels and action order for the version being documented. |
| UG-006 | Write task steps as actions the reader can perform; include an observable outcome when it helps confirm progress or completion. |
| UG-007 | Give screenshots meaningful alt text, place them near the relevant content, and remove credentials, personal information, and customer data before publication. |
| UG-008 | Identify screenshot version, screen, and role in nearby text or a caption when those details affect interpretation. |
| UG-009 | Describe troubleshooting causes and recovery steps only when verified; distinguish a confirmed cause from a possibility. |
| UG-010 | Check links, spelling of product terms, and Markdown rendering before publication. |

## Should

| ID | Rule |
|---|---|
| UG-011 | Put context before an action when readers need it to make a safe or informed choice. |
| UG-012 | Place reference details near the task step or decision where they are needed. |
| UG-013 | Keep a coherent workflow on one page; split only for a distinct goal, independent navigation, or page length that harms usability. |
| UG-014 | Use headings that tell readers what they can learn or do in that section. |
| UG-015 | Prefer concise tables for comparable fields or options; explain important constraints in prose as well. |
| UG-016 | Include a related-page link when it helps readers continue, but avoid duplicating a second page's full content. |

## Review outcome

Before publication, record any unresolved product behavior, missing evidence,
or screenshot/privacy concern and route it to the appropriate SME or owner.
Do not treat an incomplete review as approval.
