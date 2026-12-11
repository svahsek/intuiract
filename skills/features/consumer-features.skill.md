---
name: features-consumer
description: "Maintain one capability's Features catalog from central standards and canonical release evidence."
argument-hint: "Provide capability_id, that capability's features.yaml, release-evidence.yaml, and approved item-to-capability assignments."
---

# Features Consumer Skill

## Standards configuration

Use the consumer bootstrap's repository, revision, and distribution settings
when supplied. Otherwise resolve `main` for `svahsek/intuiract` to one commit
SHA and fetch the registry, Capabilities manifest, Features manifest, and
required entrypoints from that same snapshot. Keep standards downloads in the
agent's ephemeral workspace; never copy them into the consumer repository.
Stop with an error if a required manifest or asset cannot be loaded.

`vendored` mode is an explicit offline exception. Load standards only from
the configured vendor root and record hashes and mode in the validation
report.

## Workflow

1. Resolve the Capabilities manifest, then its child Features manifest.
2. Require `capability_id` and verify that it exists in the Capabilities
   catalog. Maintain one `features.yaml` per capability with matching
   `metadata.capabilityId` and `metadata.capabilityName`.
3. For each release, load canonical `release-evidence.yaml` through the
   resolved Release Notes manifest. Filter to shipped `feature` items with
   confidence of at least 85.
4. Upsert a matched item only in the catalog that already owns it. Add a
   net-new item only when an explicit operator-approved assignment maps its
   evidence `item_id` to this capability. Report unassigned candidates
   without adding them. Require approval to move ownership; never duplicate a
   feature across catalogs.
5. Preserve operator-refined content, provenance, and optional single-feature
   page links. Evidence field `feature_key_capabilities` maps to
   `keyBehaviors`; it is not the feature's parent capability.
6. Validate the selected catalog and check sibling catalogs for duplicate
   feature IDs before rendering that capability's `features.md`. Do not
   render invalid output.
7. Record the standards mode, requested revision, resolved SHA, manifest
   URLs, loaded entrypoint hashes, selected capability ID, assignments, and
   unresolved evidence in the validation report.

Do not create a standalone feature page for every catalog entry. When
authoring or reviewing one, load the `single_feature_page_template` and
`single_feature_page_guidelines` entrypoints from the Features manifest.
