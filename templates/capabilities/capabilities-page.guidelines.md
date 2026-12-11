---
title: Capabilities Catalog Writing Guidelines
description: Guidelines for a stable, curated catalog that links each capability to its Features catalog.
content_type: guidelines
scope: Product-level Capabilities catalog.
audience:
  - technical writers
  - product managers
  - subject-matter experts
---

# Capabilities Catalog Writing Guidelines

## Purpose and scope

The Capabilities catalog is the product-level index of broad product
abilities and outcomes. Each entry has a stable ID, a concise description,
and a link to exactly one Features catalog for that capability.

```text
Capabilities catalog
└── Capability entry → that capability's Features catalog
    └── Feature entry → optional individual feature page
```

Capabilities are product taxonomy, not documentation forms. A capability
may be explained by multiple editorial forms elsewhere, but those pages do
not become additional capabilities solely because they have different
audiences or tasks.

## Catalog requirements

- Describe the broader ability or outcome in terms a reader can recognize.
- Give each capability one stable `CAP-*` ID; retain it across wording and
  release changes.
- Link each capability to its own Features catalog using a descriptive title,
  and record the repository-relative source path to that catalog's
  `features.yaml`.
- Keep each description concise. Put feature-specific behavior on the child
  catalog or its optional standalone feature pages.
- Order entries consistently using an intentional product or reader-oriented
  sequence. Do not reorder or rename entries automatically from one release.

## CA-01 - Define capabilities deliberately

Create or rename a capability only with an explicit product-owner decision.
Release evidence may suggest a new feature, but it does not by itself define
a new capability or its boundary. Do not infer the hierarchy from labels,
feature names, stakeholder groups, or `feature_key_capabilities`.

## CA-02 - Preserve child catalog ownership

Each capability entry must link to the Features catalog whose
`metadata.capabilityId` matches that entry's `id`. A missing child catalog or
mismatched ID is a hierarchy defect; do not silently point to a different
capability's catalog.

## CA-03 - Keep the index distinct from feature detail

Do not list every feature's behavior in the Capabilities catalog. Summarize
the capability, then let its Features catalog provide discovery and links to
more detailed documents.

## Review checklist

- [ ] Each entry represents a distinct broad product ability or outcome.
- [ ] Every entry has a stable, unique `CAP-*` ID.
- [ ] Every entry links to its own Features catalog and records that catalog's
      canonical YAML source path.
- [ ] The child catalog declares the same capability ID and name.
- [ ] Descriptions do not duplicate the child feature list or make unsupported
      claims.
- [ ] Release evidence has not silently created, removed, or renamed a
      capability.
