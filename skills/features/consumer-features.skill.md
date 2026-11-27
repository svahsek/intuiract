---
name: features-consumer
description: "Maintain this repository's incremental features catalog from central standards and canonical release evidence."
---

# Features Consumer Skill

## Standards Configuration

```yaml
standards_mode: "remote"                  # remote | vendored; remote is required by default
intuiract_repository: "svahsek/intuiract"
standards_revision: "main"                # branch, commit SHA, or tag; resolved once per run
standards_vendor_root: ""                 # required only when standards_mode is vendored
```

When invoked through the consumer bootstrap, reuse its distribution settings, resolved snapshot,
and explicitly supplied `workflow_inputs`; do not resolve the branch again. Otherwise, in
`remote` mode resolve the requested revision once to a commit SHA using the GitHub commits API.
Fetch the registry, its distribution policy, the Features manifest, and all resolved entrypoints
from that SHA only into the agent's ephemeral session workspace. Never copy
standards into the consumer repository. If the resolved revision cannot be loaded, stop with an
error; do not skip validation or fall back locally.

`vendored` mode is an explicit offline exception. Load standards only from
`standards_vendor_root`; never switch modes implicitly.

## Workflow

1. Resolve the Features manifest and its entrypoints from the configured mode.
2. On first use, map the existing product features page into `features.yaml`.
3. For each shipped release, load `release-evidence.yaml` through the resolved release-notes
   manifest. Filter to shipped features with confidence at least 85.
4. Upsert qualifying features by `item_id`. Preserve prior groups and non-empty editorial
   fields; append net-new features without a group for operator classification.
5. Validate `features.yaml` before rendering `features.md`. Do not render invalid output.
   Record the standards mode, requested revision, manifest URL, resolved commit SHA, and SHA-256 hash of every
   loaded entrypoint in the validation report.
