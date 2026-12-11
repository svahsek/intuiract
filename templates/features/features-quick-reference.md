# Features Quick Reference

1. Resolve `standards/content-types/capabilities.yaml`, then its child Features
   manifest `standards/content-types/features.yaml`.
2. Maintain one long-lived `features.yaml` per capability. Set its
   `metadata.capabilityId` and `metadata.capabilityName` from the parent
   Capabilities catalog.
3. On each release, read canonical `release-evidence.yaml`, not rendered release notes.
4. Include only `change_type: feature`, `shipped.included_in_release: true`, and confidence `>= 85`.
5. Upsert an existing item only in the capability catalog that already owns it.
   Require explicit owner assignment before adding a new item or moving one.
6. Preserve operator-refined prose and existing feature-page links. A feature
   page is optional; do not generate one for every catalog entry.
7. Validate against the schema and `rules/features/features-rule.yaml` before
   rendering that capability's `features.md`.
