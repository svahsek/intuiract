---
name: capabilities
description: "Maintain the product-level capability catalog and its links to per-capability Features catalogs."
argument-hint: "Provide capabilities.yaml and the capability catalog page path."
---

# Capabilities

## Scope

This skill maintains the stable, product-level Capabilities catalog. A
capability is a broad product ability or user outcome. Each catalog entry
links to that capability's Features catalog, which is maintained under the
Features content type. Individual feature pages are leaf documents linked
from those catalogs.

Do not treat release evidence as authority to create, rename, or remove a
capability. Do not turn feature groupings, audiences, or editorial forms into
capabilities without an explicit product decision.

## Workflow

1. Resolve `standards/content-types/capabilities.yaml` and its entrypoints.
2. Bootstrap `capabilities.yaml` from existing product information and
   operator-approved taxonomy. Preserve established names and stable IDs.
3. Give each capability one stable `CAP-*` ID, a link to its rendered
   Features catalog, and the repository-relative source path to its
   `features.yaml`. Resolve the child contract through the manifest's
   `features` relationship; do not hardcode standards asset paths.
4. Keep each capability description concise and outcome-focused. Avoid
   duplicating the full feature catalog on this page.
5. Validate `capabilities.yaml` against the schema and rules, verify child
   catalog links and IDs, then render `capabilities.md`.

The Capabilities catalog is curated and long-lived. Update it only when the
product taxonomy changes, not for every release signal.
