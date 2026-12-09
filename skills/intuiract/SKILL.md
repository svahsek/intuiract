---
name: intuiract
description: "Load the current Intuiract workflow for a content type and run it with consumer configuration."
argument-hint: "Provide a content type, operation, and any workflow inputs."
---

# Intuiract Consumer Entrypoint

Copy this small entrypoint once to
`consumer-repo/.github/skills/intuiract/SKILL.md`. Keep project configuration
here; load the workflow and standards from Intuiract on each run. Updating
Intuiract does not update older copied entrypoints automatically.

For an existing copied consumer skill, move its project and run settings into
`workflow_inputs` or an operation-specific `workflow_profiles` entry once.
Put distribution settings at the top level instead. Keep the old copy until
the new entrypoint has been verified; do not overwrite or delete its
configuration.

## Configuration

```yaml
standards_mode: "remote"               # remote | vendored
intuiract_repository: "svahsek/intuiract"
standards_revision: "main"             # branch, commit SHA, or tag
standards_vendor_root: ""              # explicit offline mode only
content_type: ""                       # release-notes | overview | features | user-guide
operation: ""                          # generate | maintain | review | author
workflow_profiles: {}                   # optional: content_type -> operation -> inputs
workflow_inputs: {}                    # project/run inputs for the selected workflow
```

The user may provide `content_type`, `operation`, and workflow inputs when
invoking the skill. Merge the selected `workflow_profiles` entry, configured
`workflow_inputs`, and invocation inputs in that order; later keys override
earlier ones. CI environment overrides defined by the selected workflow retain
their existing precedence. Pass values by key, including explicit `false` and
empty lists. The distribution settings above are authoritative; do not allow
workflow inputs or profiles to override them. Ask for missing workflow inputs
according to the selected workflow; never fill product facts by inference.

For example, one entrypoint can retain distinct settings for two operations:

```yaml
workflow_profiles:
  release-notes:
    generate:
      product_name: "Example"
  features:
    review:
      target_page: "docs/features.md"
      mode: "audit"
  user-guide:
    author:
      application: "Example app"
      reader_goal: "Create a workspace"
      product_version: "v1.0"
      target_page: "docs/guides/create-workspace.md"
    review:
      target_page: "docs/guides/create-workspace.md"
      mode: "audit"
```

## Resolve and Dispatch

1. In `remote` mode, resolve `standards_revision` once to a full commit SHA
   using the GitHub commits API or an equivalent Git operation. For the
   default repository and branch, an example is:

   ```bash
   gh api repos/svahsek/intuiract/commits/main --jq .sha
   ```

   The command is illustrative; use the configured repository and revision,
   encoding a revision containing special URL characters as necessary. Stop
   if resolution fails. Fetch `standards/content-types.yaml` from the resolved
   SHA into the agent session workspace, then load its `distribution_policy`
   and the selected content type's manifest from that same SHA. In explicitly
   configured `vendored` mode, instead load the registry, policy, and selected
   manifest from `standards_vendor_root` before dispatch.
2. Select the workflow from the manifest, not from a hardcoded file path:

   | Content type | Operation | Manifest entrypoint |
   |---|---|---|
   | `release-notes` | `generate` | `consumer_skill` |
   | `overview` | `maintain` | `consumer_skill` |
   | `features` | `maintain` | `consumer_skill` |
   | `features` | `review` | `review_and_remediate_skill` |
   | `user-guide` | `author` | `consumer_skill` |
   | `user-guide` | `review` | `review_and_remediate_skill` |

   If the request is ambiguous, ask which supported operation is intended.
   If the entrypoint is absent, stop rather than guessing a path.
3. In `remote` mode, load the selected workflow into the session workspace
   from the same resolved SHA. In `vendored` mode, load it from the explicit
   vendor root. Follow it with the merged `workflow_inputs` and a run context
   containing the configured repository, requested revision, resolved SHA,
   registry and manifest URLs, and loaded entrypoint hashes. The workflow must
   reuse this context for every Intuiract asset and upstream dependency. External
   editorial references use the separate revisions and availability policies
   declared in the manifest. Do not resolve `main` again or discard supplied
   inputs in favor of embedded defaults.
4. Record the requested revision, resolved SHA, mode, manifest URL, and
   hashes in the workflow report. If resolution or a required fetch fails,
   stop; never silently use a stale or local copy.

In `vendored` mode, load all assets only from `standards_vendor_root`. Record
the mode and hashes of loaded files; include the source revision if known, or
`null` for an unknown requested revision and resolved SHA. Do not silently
switch modes. Never copy remote standards or workflows into the consumer
repository.

The resolved workflow retains its own validation, evidence, approval, and
safe-edit gates. Following `main` changes between runs; it does not authorize
unreviewed edits or replace a product release's tag boundary.
