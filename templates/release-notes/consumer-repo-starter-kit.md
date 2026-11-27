# Consumer Repo Starter Kit — Release Notes

## Purpose

This guide shows the minimum setup required in any product (consumer) repository to use the release-notes standards from this standards repository.

Use the small consumer entrypoint for project configuration. It loads the current central
workflow and standards at run time, so routine central workflow updates do not require
recopying a full skill.

---

## What You Need In Consumer Repo

### Required

1. Local copy of the [Intuiract consumer entrypoint](../../skills/intuiract/SKILL.md),
   configured for this repo
2. Output folder for generated artifacts

### Generated Each Release Run

1. `release-evidence.yaml` (normalized, reconciled, scored)
2. `release-notes.yaml` (structured content)
3. `release-notes.md` (publishable markdown)
4. `validation-report.txt` (rule outcomes)

### Optional

1. `release-notes-classification-overrides.yaml` (product-specific categorization rules)
2. An explicitly configured vendored standards root for offline/air-gapped use
3. A PO-written release notes draft and/or a `.github/release.yml` taxonomy — both are
   conditional accelerants the skill probes for automatically; neither needs to exist for the
   skill to produce full-quality output. See the skill's "Extraction Philosophy" section.
4. Project-owned Vale config and an explicitly selected Release Notes mdschema profile.
   The project installs and maintains these tools and configurations.

---

## Minimal Folder Layout (Consumer Repo)

```text
consumer-repo/.github/
  skills/
    intuiract/
      SKILL.md                              # local configuration; workflow and standards stay remote
  release-notes-classification-overrides.yaml # optional product taxonomy

docs/
  releases/
    v1.2.3-release-evidence.yaml            # generated
    v1.2.3-release-notes.yaml               # generated
    v1.2.3-release-notes.md                 # generated
    v1.2.3-validation-report.txt            # generated
    po-notes/
      v1.2.3.md                              # optional accelerant, only if a PO draft exists
```

There is no `release-inputs.yaml` in this layout. Project configuration lives in the
entrypoint's `workflow_inputs`.

---

## Setup Steps

1. Copy [`skills/intuiract/SKILL.md`](../../skills/intuiract/SKILL.md) once to
   `consumer-repo/.github/skills/intuiract/SKILL.md`.
2. Set `content_type: release-notes` and `operation: generate`. Put existing per-repo
   configuration (`product_name`, `product_name_abbr`, `jira_project_key`, `output_dir`,
   `target_audience`, `documentation`, `compatible_modules`, and `repositories_released`)
   under `workflow_inputs`.
3. Keep `standards_mode: remote` and `standards_revision: main` for the development default.
   The agent resolves the branch once per run and downloads the registry, workflow, manifest,
   and entrypoints only into its ephemeral session workspace.

Existing consumers with a copied full skill need a **one-time migration**: retain their Step 0a
values under the new entrypoint's `workflow_inputs`, then invoke the new entrypoint. Do not
delete or overwrite the old skill or its configuration during migration. An existing standalone
copy must be updated separately if it is still used; editing Intuiract does not update that copy.

---

## Optional Local Tool Checks

Configure these under the entrypoint's `workflow_inputs`:

```yaml
workflow_inputs:
  local_checks:
    vale:
      mode: advisory
      config: ".vale.ini"
      blocking_severity: warning
    mdschema:
      mode: required
      schema: "docs/release-notes.mdschema.yml"
```

Paths are relative to the consumer repository root; the example schema is a
project-owned file, not supplied by Intuiract. Create and test it separately
against the Intuiract renderer's optional and repeated sections before making
it required. A generic mdschema configuration is not automatically selected.
Without `local_checks`, the workflow detects a root Vale config and runs it
advisory if present; mdschema is not configured. Set either `mode` to
`disabled`, `advisory`, or `required` to override `auto`. In required Vale
mode, `blocking_severity` defaults to `warning` and also blocks higher
severities; required mdschema blocks on any violation. A required unavailable,
misconfigured, uncovered, or uninterpretable check holds publication.

The agent runs checks on provisional Markdown after structured validation,
records native outputs and provenance, and resolves safe findings in YAML
before revalidating and rerendering. Review the final report, including
advisory findings and any coverage or policy conflicts. Native reports stay
in the session workspace by default. See the manifest-resolved `local_checks`
entrypoint for execution details and path-matching limitations.

---

## What To Edit Per Release

Edit only:
1. Supply the **PER-RELEASE** fields (`version`, `base_tag`, `release_ref`, `release_type`,
   `release_date`) to the entrypoint as needed — or, in CI, set the equivalent env vars
   (`RELEASE_VERSION`, `RELEASE_BASE_TAG`, `RELEASE_REF`, `RELEASE_TYPE`, `RELEASE_DATE`).
2. `unresolved` items in `release-evidence.yaml` (only if confidence < 60 or validation fails).

Do not edit per release:
1. Source-precedence rules
2. Confidence scoring model
3. Rendering rules
4. Schema definitions
5. The per-repo `workflow_inputs` — those are set once, not per run

Those are standards-level assets and should remain centralized.

---

## Central Standards You Fetch (Read-Only, Ephemeral)

1. `standards/content-types/release-notes.yaml` (manifest)
2. `standards/source-precedence.yaml`
3. `standards/release-evidence-fields.yaml`
4. `rules/release-evidence-confidence-rule.yaml`
5. `templates/release-notes/release-notes-schema.yaml`
6. `templates/release-notes/evidence-to-release-notes-mapping.yaml`
7. `templates/release-notes/release-notes-rendering.yaml`
8. `rules/release-notes/release-notes-rule.yaml`
9. The manifest's `local_checks` entrypoint

Resolve the requested revision once and load every file from the manifest at that commit. Record
the requested revision, manifest URL, resolved commit SHA, and SHA-256 hash of every entrypoint
in the validation report. If the
remote revision is unavailable, stop; do not skip validation. Use local files only when
`standards_mode: vendored` was deliberately configured for an offline exception.

The manifest also declares an advisory TGDP Release Notes editorial reference. In remote mode,
the workflow fetches its separately pinned files into the session workspace and records their
availability and actual use separately in the validation report. Missing TGDP files do not
block the run; in offline vendored mode the external download is skipped. TGDP does not replace
the required Intuiract evidence, schema, validation, or rendering rules.

---

## Run Modes

### Manual (Agent in VS Code)

1. Invoke the Intuiract entrypoint with the PER-RELEASE fields.
2. Let it resolve and follow the current Release Notes workflow.
3. Review the validation report.
4. Publish markdown if no blocking errors.
5. Commit the generated outputs and any intentionally changed project configuration.

### CI Mode

The CLIs can run in CI, but this repository does not supply or verify an agent
runner or CI enforcement. A project-provided runner must provision the tools,
invoke the workflow, preserve reports, and fail the job on its blocking outcomes.
When `CI=true`, the workflow also accepts `RELEASE_VERSION`, `RELEASE_BASE_TAG`,
`RELEASE_REF`, `RELEASE_TYPE`, and `RELEASE_DATE` as per-run overrides.

---

## Decision Rule

If validation fails, stop publication and fix data first.

No partial release-notes publication.

---

## Quick Adoption Checklist

- [ ] Added `consumer-repo/.github/skills/intuiract/SKILL.md` to consumer repo
- [ ] Filled per-repo `workflow_inputs` once
- [ ] Set `standards_mode: remote` and `standards_revision: main`
- [ ] Confirmed output folder `docs/releases/`
- [ ] Confirmed validation reports record standards provenance and hashes
- [ ] Dry-run completed on one past release
- [ ] Validation report reviewed and accepted
- [ ] CI env var mapping confirmed, if using CI mode
