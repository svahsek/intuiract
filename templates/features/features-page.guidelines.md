---
title: Per-Capability Features Catalog Guidelines
description: Guidelines for a catalog that lists the specific features under one capability.
content_type: guidelines
scope: One Features catalog linked from a capability entry.
audience:
  - technical writers
  - product managers
  - subject-matter experts
---

# Per-Capability Features Catalog Guidelines

## Purpose and scope

A Features catalog lists the specific features that deliver one parent
capability. It is the middle level of the documentation hierarchy:

```text
Capabilities catalog
└── One capability's Features catalog
    └── Optional standalone page for an individual feature
```

The Capabilities catalog describes broader product abilities and links to
each capability's Features catalog. A Features catalog summarizes its
children and links to standalone feature pages when those pages add useful
detail. A feature page is optional; the catalog entry itself remains useful
without one.

The catalog is scoped by `metadata.capabilityId` and
`metadata.capabilityName`. Every feature in that catalog inherits the same
single parent capability. Do not model user journeys, audiences, modules, or
editorial forms as parent capabilities.

## Catalog structure

Use the schema-driven catalog structure:

1. **Catalog title:** identify the parent capability and that this page lists
   its features.
2. **Overview:** briefly state the capability's audience and scope. Do not
   repeat the product overview or the parent capability's full description.
3. **Feature entries:** list each distinct feature with its established
   name, concise behavior or outcome, and relevant key behaviors. Include a
   status only when it has an approved, current source.
4. **Feature-page link:** when a standalone page exists, link it using a
   descriptive title. Do not create a page solely to satisfy the catalog.

Keep the list in a stable, reader-useful order. Do not create a global
"Recently Added" section or group features by user journey: release timing
and editorial groupings do not define the Capability → Feature relationship.

## Writing requirements

### FC-01 - Preserve the parent capability

Use the capability ID and name from the parent Capabilities catalog. Do not
rename the parent or assign features to another capability during a release
update without explicit owner approval.

### FC-02 - Describe features distinctly

Each entry must identify a specific product behavior, not restate the parent
capability in smaller words. Lead with what the feature enables or changes.
Keep implementation detail, long procedures, and reference tables on their
own pages when they distract from catalog scanning.

### FC-03 - Keep release evidence separate from taxonomy

Use shipped release evidence to identify and update feature candidates, not
to create or infer parent capabilities. A new item needs an explicit
capability assignment before it is added. If ownership is uncertain, report
the candidate for review instead of placing it in a plausible-looking
catalog.

An existing feature belongs to one canonical capability catalog. If a
feature supports another capability, use a cross-reference rather than
duplicating the feature record.

### FC-04 - Link only to useful detail

Link a feature entry to a standalone page when it explains behavior,
availability, constraints, or next steps beyond the catalog summary. Use
[`single-feature-page.guidelines.md`](single-feature-page.guidelines.md) and
[`single-feature-page.template.md`](single-feature-page.template.md) for that
page. Other documentation links may point to a How-to, reference, concept, or
troubleshooting page; label the destination by its purpose.

### FC-05 - Preserve facts and provenance

Do not invent product behavior, benefits, availability, parent membership, or
release status. Preserve existing operator-refined prose and provenance. An
editorial improvement must not silently change a product claim.

## Review checklist

- [ ] This catalog is linked from exactly one capability entry.
- [ ] Its capability ID and name match that parent entry.
- [ ] Every listed feature has one canonical parent capability.
- [ ] Feature descriptions distinguish each behavior and avoid repeating the
      parent capability description.
- [ ] Net-new release items have an approved capability assignment.
- [ ] Existing feature prose, IDs, and provenance are preserved unless an
      owner approves a change.
- [ ] Standalone feature pages are linked only where they add meaningful
      detail.
- [ ] Links resolve, headings are ordered, and no empty or placeholder
      sections remain.
