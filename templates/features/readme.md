# Features Content Type

Each capability has its own long-lived Features catalog. The product-level
Capabilities catalog links to these child catalogs. A Features catalog
describes the specific product features that deliver one parent capability;
it is not a release-specific changelog or a global product feature index.

For each catalog, set `metadata.capabilityId` and `metadata.capabilityName` to
the matching entry in `capabilities.yaml`. The single-parent relationship is
the authority for membership. Feature groups, user journeys, and audience
labels are not substitutes for capability ownership.

For release updates, resolve canonical `release-evidence.yaml` through the
Release Notes manifest. Upsert shipped feature items with confidence of at
least 85 only after their parent capability is known and approved. Update
existing items in their current catalog. Keep unassigned and reassignment
candidates in review output; do not place them based on title or prose alone.

An individual feature page is optional. When one exists, link it from the
catalog entry and use the manifest's `single_feature_page_guidelines` and
`single_feature_page_template`. Do not turn every catalog entry into a
standalone page.

Resolve assets through `standards/content-types/features.yaml`; the parent
relationship is declared by the Capabilities manifest. For editorial
remediation without `features.yaml`, use the manifest's
`review_and_remediate_skill`.
