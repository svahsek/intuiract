# User Guide content model

**Status:** Active, human-readable contract  
**Authoring unit:** One Markdown page/topic

## Purpose

A User Guide page helps a defined audience understand and use an application
or module through its interface. It explains a coherent reader goal or
workflow, grounded in verified product behavior and relevant UI context.

This content model defines the page's meaning and useful information
relationships. It is not a fixed outline, taxonomy of page types, data schema,
or machine validation contract.

## Page scope

A page should make clear, in its title and opening context:

- which application, module, or UI area it covers;
- which reader or role it is for, when that affects the workflow;
- which product version or state it applies to, when behavior varies by
  version.

The core organizing principle is the reader's goal. A single page may explain
a concept, guide a task, define relevant settings, and help recover from a
related failure. These forms of information can be combined in the same
section or placed in separate sections where that improves comprehension.

## Information components

The following components are available to authors. They are not required
sections, separate file types, or a prescribed sequence.

| Component | Reader need | Useful content |
|---|---|---|
| Context or explanation | Understand what a product area or capability is for. | Purpose, terminology, relationships, or a mental model. |
| Prerequisites | Know what access, information, or setup is needed. | Role/permission, account state, required data, or cautions. |
| Task or workflow | Complete a user goal. | Actions in the order the UI requires, with observable outcomes. |
| UI evidence | Recognize the screen or state relevant to the instructions. | Verified labels, screenshots, captions, and role/version context. |
| Reference detail | Make a choice or interpret a displayed value. | Field meanings, options, constraints, or status descriptions near the task. |
| Troubleshooting | Recover when the expected outcome does not occur. | Recognizable symptom, verified cause if known, resolution, and confirmation. |
| Next step | Continue to related work. | Links to another page when it has a distinct goal or needs independent navigation. |

### Relationships between components

- Context may explain why a task exists and what the user is trying to achieve.
- Prerequisites apply before the actions they constrain.
- Reference details belong near the step or decision where readers need them;
  a separate table is useful only when it improves scanning or reuse.
- Screenshots support the nearby explanation or action; they do not replace
  instructions or prove an interaction that was not observed.
- Troubleshooting should connect to the task or UI state where the symptom
  occurs, and should not present an unverified cause as fact.

## Page boundaries

Keep related information together when it helps the reader complete the same
goal. Create another page when the material has a distinct reader goal, needs
independent navigation, or has become too long to use effectively as one page.

Do **not** split content merely to isolate explanation, procedures, reference
details, or troubleshooting. Do not require every page to contain every
component.

## Evidence and editorial boundary

Product behavior, UI labels, permissions, and task order must be grounded in
approved documentation, an SME, or an authorized walkthrough of the relevant
product version and role. A screenshot confirms only what it visibly shows;
it does not establish hidden behavior, prior actions, or later outcomes.
Record unresolved questions for review instead of filling gaps by inference.

Product/module, role, audience, and version are scope or classification
dimensions. They do not determine a page's structure.

## Required editorial diagnosis; flexible page structure

For authoring, audit, suggestion, and remediation, the agent must first
identify the reader goal and diagnose the best-fit primary and secondary
editorial lenses. Depending on the dominant reader need, these may include
Concept/Explanation, How-to/Task, Tutorial, Reference, or Troubleshooting.
Use page evidence to justify the diagnosis; describe mixed-purpose pages as
hybrid and identify the dominant need.

The agent must consult the matching manifest-resolved TGDP guide and Markdown
template for Concept, How-to, Reference, and Troubleshooting. Tutorial is a
Diátaxis form; consult the manifest-resolved Diátaxis Tutorial guidance and do
not invent a TGDP Tutorial template. The
[editorial patterns](editorial-patterns/) summarize the lenses and link to
their source material.

This diagnosis is an agent editorial process, not a required page
classification. Do not require a page label, fixed section, section order,
page split, or schema to match the diagnosis. A page may combine forms
wherever that best supports the reader's goal.

## Schema decision

No page schema is defined for this model. Markdown pages are authored directly,
and the content model intentionally permits flexible section composition.
Consider machine-checkable constraints only after this model has been used and
its stable requirements are clear.
