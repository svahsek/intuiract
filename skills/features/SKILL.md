---
name: features
description: "Maintain the feature catalog for one parent capability using canonical release evidence."
argument-hint: "Provide a capability ID, that capability's features.yaml, release-evidence.yaml, and approved new-item assignments."
---

# Features

## Scope and canonical inputs

This skill maintains one capability's Features catalog. Resolve
`standards/content-types/capabilities.yaml` first, then resolve the child
Features manifest at `standards/content-types/features.yaml`. Do not hardcode
asset paths.

The selected capability ID and name must match the parent Capabilities
catalog. Every feature in this `features.yaml` inherits that one parent.
Feature groups, release labels, and the `feature_key_capabilities` evidence
field do not determine parent membership.

## Workflow

1. **Select the parent:** load the Capabilities catalog and choose the
   capability identified by the operator. Stop if its ID is unknown or its
   child catalog belongs to another capability.
2. **Bootstrap once:** ingest that capability's existing Features catalog into
   its long-lived `features.yaml`. Set `metadata.capabilityId` and
   `metadata.capabilityName` from the parent catalog. Preserve established
   feature IDs and operator-refined prose.
3. **Load evidence:** resolve the Release Notes manifest and load canonical
   `release-evidence.yaml`. Never use rendered release notes as evidence.
4. **Filter and assign:** consider only shipped `feature` items with
   confidence of at least 85. Upsert a matched item in its existing catalog.
   Add a net-new item only when an operator-approved assignment maps its
   `item_id` to this catalog's capability ID. Keep unassigned items in
   unresolved review output; do not infer a parent from feature names or
   descriptions.
5. **Protect ownership:** a feature has one canonical parent capability.
   Check sibling catalogs for duplicate IDs before writing. A reassignment
   requires explicit approval and a move from the prior catalog; never
   duplicate the record.
6. **Validate and render:** apply `features-schema.yaml` and
   `rules/features/features-rule.yaml`; verify the parent ID and feature-page
   links, then render this capability's `features.md`. Do not render invalid
   output.

Release evidence may supply a feature's `keyBehaviors`, but it does not
establish the parent Capability → Feature relationship. A standalone page
for an individual feature is optional: link it from the catalog when it
exists, and use the manifest-resolved `single_feature_page_template` and
`single_feature_page_guidelines` when authoring or reviewing that leaf
document. Do not generate one for every
catalog entry.

The catalog is incremental. Do not delete features solely because they are
absent from one release's evidence.
