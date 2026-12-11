---
title: Single-Feature Page Writing Guidelines
description: A repeatable, reader-centered structure for documenting one product feature.
content_type: guidelines
scope: A standalone page about one product feature under a parent capability.
audience:
  - technical writers
  - product managers
  - subject-matter experts
---

# Single-Feature Page Writing Guidelines

## Purpose and scope

Use this guidance for the leaf document about one identifiable feature in a
capability's Features catalog. The page should help its primary reader
understand what the feature enables, how it behaves, whether it applies to
them, and where to go to use it or learn more.

The feature's canonical parent is defined by the containing Features catalog.
Do not assign or change parent capability membership from the article itself.

This is a repeatable Intuiract structure, not an industry-mandated template.
Keep the core sequence consistent, but include optional sections only when
they provide verified, useful information.

This guidance is distinct from both catalog levels:

- The [Capabilities catalog](../capabilities/readme.md) indexes broad product
  abilities and links to each capability's Features catalog.
- A **Features catalog** lists the specific features under one capability.
- A **single-feature page** explains one feature in enough context for a
  reader to understand its behavior and next step.
- A **release note** communicates what changed in a particular release.
- A **How-to guide** helps a reader complete a specific task.
- A **reference page** provides precise details for lookup.

A single-feature page may link to or briefly include task, concept, or
reference material. Its subject is one feature; its editorial form depends on
the reader's need. Do not turn every feature name in a catalog into a
standalone page.

## When to create a standalone page

Create a separate page when the feature has a distinct reader outcome and
enough information to be useful as an independent destination. A page is
usually warranted when one or more of these apply:

- Readers are likely to search for or link to the feature by name.
- The feature has important behavior, scope, prerequisites, or limitations
  that need explanation.
- Different user roles interact with it in meaningfully different ways.
- Its setup, operation, or troubleshooting needs more than a short catalog
  summary.
- Its content has a distinct owner or change lifecycle that needs independent
  maintenance.

Keep the feature as a summary in the catalog and link to an existing relevant
page when a standalone article would only repeat the same sentence. Do not
split a page merely to satisfy the structure below.

## Core page structure

Use this order by default. Change the order only when the reader's decision or
task requires important prerequisites or limitations earlier.

```markdown
---
title: "<Feature name>"
featureId: "<stable feature ID from the parent Features catalog>"
capabilityId: "<stable parent capability ID>"
---

# <Feature name>

<One or two sentences: who the feature is for, what it enables, and the
outcome or context in which it applies.>

## How it works

<Explain the feature's observable behavior, important actors, trigger, and
result. Use a short sequence or diagram when it clarifies the interaction.>

## Availability and limitations

<State applicable roles, versions, plans, platforms, prerequisites, supported
cases, and important boundaries. Omit inapplicable details; do not invent
availability or claim there are no limitations.>

## Use or configure the feature

<Include a short, verified procedure only when it belongs on this page.
Otherwise link to the specific how-to guide.>

## Related information

- <Relevant task guide>
- <Reference, concept, integration, or troubleshooting page>
```

The title, accurate lead, explanation of behavior, and useful next step are
the core. The availability-and-limitations assessment is required; render it
as a section when it contains useful information. A procedure is conditional:
include it only when it is short, focused, and does not turn the feature
overview into a full task manual. Do not publish empty headings or template
instructions.

## Writing requirements

### SF-01 - Identify the reader and feature scope

Name the primary reader or role when it changes what the feature means or
whether the reader can use it. State the relevant product, module, version,
edition, or context when those affect behavior. Do not try to address every
stakeholder on one page; link to role-specific material when the needs differ.

Use the product's established terminology for the feature. The parent
capability is a separate, broader product ability; preserve the relationship
declared by the Features catalog and do not duplicate or rename that taxonomy
without owner approval.

### SF-02 - Lead with the feature and outcome

The lead must let a reader answer:

- What is the feature?
- Who can use or benefit from it?
- What does it enable or change?

Prefer a direct description over a promotional slogan. Explain a benefit only
when it is specific, relevant to the reader, and supported by approved product
information. Avoid unsupported superlatives, guarantees, metrics, and
security, privacy, or compliance claims.

Do not require separate `What`, `Why`, and `How` headings. Put a short
motivation in the lead or overview when it helps the reader decide whether
the feature is relevant.

### SF-03 - Explain behavior, not implementation trivia

Describe the feature from the reader's point of view:

- What triggers or enables it?
- Which actors or system components participate, if that matters to the
  reader?
- What does the product do?
- What outcome or visible state should the reader expect?

Keep the explanation at the level needed to understand the feature. Link to
architecture or implementation details when they are useful to developers
but not necessary for the primary reader. Do not substitute an internal
sequence or protocol description for the user outcome.

### SF-04 - Make applicability and boundaries explicit

Include only facts relevant to deciding whether or how the reader can use the
feature, such as:

- supported roles, plans, platforms, product versions, formats, or regions;
- prerequisites, permissions, dependencies, or configuration;
- known unsupported cases, edge conditions, or operational constraints;
- material cost, data-retention, privacy, or security implications.

Put a decision-critical prerequisite or limitation near the lead. Distinguish
confirmed limitations from behavior that is unknown or not documented. Do not
write "no limitations" merely because none were supplied.

### SF-05 - Keep procedures task-focused

Add a short procedure only if it directly helps readers use or configure this
feature and the steps are independently verified. Use an action-oriented
heading and ordered steps when sequence matters.

Link to a dedicated How-to guide when the procedure has multiple paths,
substantial prerequisites, role or version branches, or troubleshooting.
Do not repeat a full task guide, API reference, or release history on the
feature page. A feature page is not automatically a Tutorial just because it
contains steps.

### SF-06 - Link to the next useful resource

Prefer specific links that help the reader take the next step:

- setup or task instructions;
- API, configuration, or format reference;
- concept or architecture explanation;
- troubleshooting and known issues;
- related release notes when version history matters.

Do not add a generic "Learn more" list without indicating what each resource
helps the reader do.

### SF-07 - Preserve evidence and product meaning

Use approved product documentation, SME input, or another authorized source
for behavior-sensitive claims. Do not infer behavior, outcomes, supported
versions, roles, costs, or limitations from a feature name or an illustration.
Flag missing information for the product owner or SME instead of filling the
gap with plausible wording.

Treat editorial cleanup separately from factual verification. A clearer
sentence must not silently change a feature's behavior, scope, guarantees, or
status.

### SF-08 - Make the page scannable and accessible

- Use one H1 for the feature name and a logical heading hierarchy below it.
- Put the feature's main outcome and decision-critical caveats early.
- Prefer short paragraphs, descriptive headings, and concise lists.
- Use a table only when readers need to compare a small number of properties
  or supported cases.
- Use diagrams to explain a meaningful interaction or state transition, not
  as decoration. Provide useful alt text and explain essential information in
  text.
- Format literal UI labels, commands, identifiers, and values consistently.
- Use descriptive link text; do not rely on color or position alone.

## Mixed content and page boundaries

A feature page may combine a brief explanation, a short task, and a small
reference table. Identify the dominant reader need and keep secondary content
in service of it. Mixed content is not itself a reason to split.

Consider a separate page when a section:

- serves a different primary audience or user goal;
- needs enough procedural detail that it is difficult to scan in the feature
  overview;
- is mainly a reference whose facts readers need to look up independently;
- has separate versioning, ownership, or a more useful navigation location.

If separated, leave a concise explanation on the feature page and link to the
new destination. Do not duplicate the full content in both places.

## Review checklist

Before publication, confirm:

- [ ] The page describes one identifiable feature and its primary reader.
- [ ] The lead states what the feature enables and the relevant outcome.
- [ ] The behavior and expected result are understandable without unsupported
      implementation assumptions.
- [ ] Availability, prerequisites, and meaningful limitations were checked
      and are stated where relevant.
- [ ] A procedure is either short and verified or linked to a dedicated
      task guide.
- [ ] Related reference, concept, and troubleshooting material is linked
      where useful.
- [ ] Benefits and claims are supported; uncertain behavior is identified
      for owner review.
- [ ] The page does not duplicate the catalog, release notes, or a detailed
      task/reference page.
- [ ] Headings, links, tables, diagrams, and alt text are clear and accessible.

## Reference examples

These pages illustrate useful choices; neither defines a universal template:

- [Amazon S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
  introduces the behavior, calls out default state and cost implications,
  then links to enablement, detailed workflows, and troubleshooting.
- [GitHub Code scanning](https://docs.github.com/en/code-security/concepts/code-scanning/code-scanning)
  explains the outcome, alert behavior, licensing scope, tool choices, and
  links to setup and alert-resolution tasks.
- [Diátaxis](https://diataxis.fr/) distinguishes reader needs such as
  explanation, How-to, Tutorial, and Reference. Use it to decide the
  page's dominant editorial purpose, not to impose a page label or section
  sequence.

