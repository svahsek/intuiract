# TGDP Content-Type Integration

The first integration should connect corresponding content types in The Good
Docs Project (TGDP) and Intuiract, while preserving each project's own
structure. Deeper cross-file modularity is possible later; it should not be
mistaken for the immediate integration requirement.

## The revised idea

Treat a TGDP content type as an **external editorial reference for an
Intuiract content type**.

```text
Intuiract content type                    TGDP content type

Release Notes       ────────────────────→ Release Notes
Installation Guide  ────────────────────→ Installation Guide
Troubleshooting     ────────────────────→ Troubleshooting
```

Each Intuiract content type remains an independent sibling. Each can reference
an appropriate TGDP content type without making TGDP the parent of Intuiract or
making one Intuiract type inherit another.

Where the match is not exact, we should say so:

```text
Intuiract Local Development Setup
        └── uses TGDP Installation Guide
            as a related editorial reference
```

Local Setup still has its own purpose and audience. TGDP's Installation Guide
helps inform it; it does not define the entire scope.

TGDP's repository organizes separate content types into packs. The repository
organization alone does not establish that avoiding nesting was the specific
historical motivation, but the resulting organization supports this design
principle.

## What "using TGDP" means in the first stage

For a selected TGDP content type, Intuiract could reference its original,
unchanged files:

```text
TGDP Release Notes
├── template
├── guide
├── process
└── resources
```

These are not interchangeable:

- The **template** informs possible structure and presentation.
- The **guide** explains how to write the content type.
- The **process** informs research, authoring, review, and maintenance.
- The **resources** provide background and examples.

At the pinned revision inspected, both
[Release Notes](https://gitlab.com/tgdp/templates/-/tree/41645d9cc4b7d80db06d03cd7b862c16ece849b8/release-notes)
and
[Installation Guide](https://gitlab.com/tgdp/templates/-/tree/41645d9cc4b7d80db06d03cd7b862c16ece849b8/installation-guide)
contain those four files. Other TGDP types may have a different set.

The agent can read and apply the relevant material **as editorial guidance**,
rather than Intuiract copying and rewriting TGDP's knowledge into its own files.

## How this fits Intuiract's existing architecture

The natural point of connection is the existing content-type manifest:

```text
Intuiract registry
        ↓
Release Notes manifest
        ├── Intuiract schema
        ├── Intuiract evidence and validation rules
        ├── Intuiract rendering rules
        ├── Intuiract skill
        └── TGDP Release Notes editorial reference  ← proposed
```

For illustration only, a future manifest might express something like:

```yaml
# Illustrative proposal; not an existing manifest contract.
editorial_references:
  - source: "https://gitlab.com/tgdp/templates"
    revision: "41645d9cc4b7d80db06d03cd7b862c16ece849b8"
    content_type: "release-notes"
    files:
      template: "release-notes/template_release-notes.md"
      guide: "release-notes/guide_release-notes.md"
      process: "release-notes/process_release-notes.md"
      resources: "release-notes/resources_release-notes.md"
```

The exact fields would need design before implementation. The important point
is that **the existing manifest remains the discovery point**. We do not need a
new plugin system or a universal TGDP gateway to begin.

A consumer skill would resolve the Intuiract manifest, fetch the selected TGDP
files at the specified revision into its session workspace, and consider them at
appropriate editorial stages.

## What each project contributes

```text
TGDP
  How should this kind of document serve its readers?
  What should the writer consider?
  How can it be researched, written, and maintained?

Intuiract
  What is this content type in our system?
  What evidence is trustworthy?
  How is content structured, validated, and rendered?
  How should an agent carry out the workflow?

Consumer project
  What is actually true about this product and release?
  What are the project's audience and editorial requirements?

Human reviewer
  Is the result accurate, useful, and appropriate?
```

This is more than adding a citation. The agent should use TGDP's original
guidance to **inform its planning, writing, and review** while keeping product
facts grounded in project evidence.

## Example: Release Notes

The existing
[Release Notes manifest](../../standards/content-types/release-notes.yaml)
already resolves evidence, schema, validation, and rendering assets. Its
[rendering guidance](../../templates/release-notes/release-notes-rendering.yaml)
already mentions TGDP, but that is not the same as resolving and using a pinned
TGDP content-type reference in the workflow.

A possible first-stage flow would be:

```text
Resolve Intuiract Release Notes manifest
        ↓
Resolve pinned TGDP Release Notes editorial materials
        ↓
Extract and reconcile product evidence
        ↓
Generate and validate the structured payload
        ↓
Render a provisional document
        ↓
Review its editorial quality using TGDP guidance
        ↓
Record findings and propose evidence-supported improvements
        ↓
Human review, correction, and final validation
```

The existing rule remains: **blocking structured-validation failures prevent
Markdown rendering**.

If an editorial improvement changes content represented in the YAML, the
authoritative payload should be corrected and validated before rendering again.
The agent should not silently edit generated Markdown in a way that leaves the
source payload inconsistent.

### A real design issue this reveals

The TGDP Release Notes template and Intuiract's renderer do not have identical
layouts. For example, TGDP's template places known issues under bug fixes,
whereas Intuiract renders known issues as a separate major section.

That does not make the integration invalid. It shows why we must distinguish:

- **Using TGDP as editorial guidance**, and
- **Adopting its template as the exact output contract**.

For the first stage, the recommendation is the former. If Intuiract later
changes its structure based on TGDP, that should be an explicit, reviewed
standards change, not an accidental consequence of reading a template.

## Example: Local Development Setup

For the material currently being matured:

```text
Original TGDP Installation Guide
        +
Intuiract local-development setup guidance
        +
Verified facts from the consumer project
        ↓
Local development setup documentation
```

TGDP can inform how we approach prerequisites, procedural clarity,
verification, troubleshooting, and maintenance. Our local guidance supplies
what is specific to contributors and development environments.

The three previously adapted files are **our adaptations**, not unchanged TGDP
originals. They can still be useful, but they should not be confused with the
pinned upstream materials.

The Local Setup material can first be matured and its relationship with TGDP
evaluated editorially, **without registering a new content type yet**.

## Where deeper modularity fits later

Markdown, YAML, JSON, and XML can support cross-file modularity. It is a real
architectural possibility, not something to dismiss because the sources are
currently separate files.

In a later stage, Intuiract could explore relationships such as:

```text
Independent content-type contracts
        +
Explicit cross-file references
        +
Reusable guidance or content components
        +
Composition and validation rules
```

That could enable controlled reuse without forcing content types into an
inheritance hierarchy. Different formats offer different mechanisms, for
example links, schema references, or explicit inclusion mechanisms, but those
relationships and their semantics would need to be designed and validated.

We do not need to solve section extraction or cross-file composition before
getting value from TGDP. Those are potential capabilities, not prerequisites
for the first integration.

## Versioning and independence

Pin the selected TGDP revision and record the files consulted. Intuiract's own
revision and TGDP's revision are distinct pieces of provenance. If the TGDP pin
lives in an Intuiract manifest, changing that pin would normally mean changing
the manifest and adopting a new Intuiract revision; an independently
configurable override would need its own agreed rules.

New TGDP contributions would be adopted through a reviewed version update,
rather than silently changing the guidance on every run.

This introduces an **external editorial dependency for workflows configured to
use TGDP**, but not ownership of Intuiract's domain model or a hard dependency
on TGDP for every content type. We should also define whether a configured
reference is optional or required, and report when it could not be consulted
rather than pretending it was used.

## Recommendation

**Start at the content-type boundary, not the fragment boundary.**

1. Keep Intuiract and TGDP content types independently organized.
2. Connect an Intuiract content type to the most relevant pinned TGDP content
   type.
3. Use the original TGDP files as editorial guidance in the Intuiract workflow.
4. Preserve Intuiract's evidence, validation, and rendering authority.
5. Evaluate the approach first with the Local Setup material already being
   matured; Release Notes provides a strong direct-match example for a later
   pilot.
6. Explore deeper cross-file modularity when there is a concrete need, not
   because the first integration requires it.

This gives Intuiract a practical way to benefit from TGDP's community work now,
without limiting a more ambitious modular architecture later.

This is a proposed design; the integration has not been implemented.
