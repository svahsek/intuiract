# Authoring a User Guide page

The User Guide content type targets a Markdown page. Start from a real
reader goal and the product UI, not from a list of mandatory content
categories.

Use the [content model](user-guide-content-model.md) to understand the page
contract, the [rules](../../rules/user-guide/user-guide-rules.md) for quality
requirements, and the [Markdown topic guidance](markdown-topic-guidance.md) for
presentation conventions. The [template](user-guide-page.template.md) is a
starting point, not a required outline.

## Diagnose the intended editorial lens

Before drafting, establish the reader, starting point, goal or learning
outcome, and promised result. Diagnose the best-fit primary lens and any
meaningful secondary lenses from the brief. Distinguish a practical How-to
goal from a Tutorial's guided learning outcome and learner progression.

Resolve the matching editorial pattern through the User Guide manifest, then
consult its linked TGDP guide and Markdown template. For a Tutorial, consult
the manifest-resolved Diátaxis Tutorial guidance; TGDP has no Tutorial
template in this source set. Record the rationale and guidance used in the
authoring completion note. If the goal is too unclear to diagnose, ask a
focused question or record the uncertainty instead of guessing.

This diagnosis guides editorial judgement. It does not require the page to
carry a type label or follow the selected template's sections. Pattern
section starters remain optional; use, combine, or omit them according to the
reader's goal.

## Establish scope and sources

Identify the application/module, intended readers, relevant roles or
permissions, and product version. Gather SME explanations and approved
product material. Where possible, verify interactions in the UI for the
appropriate role and version.

Use source material to establish what the product does. A screenshot can
confirm visible labels and a UI state, but it does not by itself establish the
action that produced that state or what happens next. Confirm those details
with a walkthrough, approved source, or SME. Record unresolved questions
rather than filling gaps by inference.

## Shape one page around the reader's goal

Keep related information together when it helps someone complete a workflow.
A page about setting up a workspace, for example, might explain what the
workspace is, show how to create it, define its settings, and include recovery
advice for common errors.

Use headings and sections that follow the reader's path through the subject.
The diagnosed lens guides what to assess and emphasize; explanation,
instructions, reference details, and troubleshooting remain mixable
information components—not separate files or a prescribed order. A page does
not need to include all of them.
For example, the standalone TGDP How-to template generally focuses on one
goal, but a broader User Guide page may keep directly relevant context,
reference details, and recovery advice alongside that workflow.

Remove, rename, combine, or reorder template sections to fit the product and
user goal. Keep supporting information near the action or decision where the
reader needs it.

## Decide when a second page helps

Keep a coherent workflow together. Make a separate page when content
has a distinct reader goal, needs independent navigation, or has grown so long
that readers cannot use it effectively as one page. Do not split a page just
to separate explanation from procedure, reference, or troubleshooting.

Use the publishing system's ordinary page navigation. Do not add a YAML guide
map or IDs for separately typed content units.

## Use screenshots responsibly

Place each approved screenshot close to the text it clarifies. Write useful
alt text, identify the relevant screen and product version in nearby text or a
caption, and make the user's role clear when permissions affect what they see.
Redact customer data, personal information, credentials, and other sensitive
values. Refresh images when the UI changes.

## Review before publication

Check that instructions match the verified UI and role, actions have
observable outcomes, links work, and screenshots are accessible and safe to
publish. Have an appropriate product SME confirm behavior-sensitive details.
Preview the rendered Markdown in the target publishing system before
publication.

The example in [`examples/create-workspace-user-guide.md`](examples/create-workspace-user-guide.md)
is fictional and demonstrates how several kinds of information can share one
page; its product behavior is not factual guidance.
