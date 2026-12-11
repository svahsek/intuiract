---
name: capabilities-consumer
description: "Bootstrap, validate, and render the product-level Capabilities catalog from Intuiract standards."
---

# Capabilities Consumer Skill

## Standards configuration

Use the consumer bootstrap's repository, revision, and distribution settings
when supplied. Otherwise resolve `main` for `svahsek/intuiract` to one commit
SHA and fetch the registry, Capabilities manifest, and required entrypoints
from that same snapshot. Keep downloads in the agent's ephemeral workspace;
never write Intuiract standards into the consumer repository. Stop with an
error if the manifest or required assets cannot be loaded.

`vendored` mode is an explicit offline exception. Use only the configured
vendor root and record hashes and mode in the validation report.

## Workflow

1. Resolve the Capabilities manifest and its entrypoints.
2. Bootstrap or update the consumer's `capabilities.yaml` from existing
   product information and operator-approved capability boundaries.
3. Give every capability a stable `CAP-*` ID, a rendered Features catalog
   link, and the repository-relative source path to its canonical
   `features.yaml`. Resolve the child contract through the manifest's
   `features` relationship.
4. Do not infer new capabilities from release notes or create capability
   entries from feature names. Flag taxonomy changes for owner approval.
5. Validate `capabilities.yaml`, capability IDs, and child catalog links
   against the declared schema and rules before rendering `capabilities.md`.
6. Record the standards mode, requested revision, resolved SHA, loaded
   entrypoint hashes, and unresolved hierarchy links in the report.

The Capabilities catalog is curated and long-lived. It is not regenerated
from release evidence.
