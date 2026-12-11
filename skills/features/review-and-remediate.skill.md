---
name: capability-features-review-and-remediate
description: >
  Audit, propose, and safely improve a Capabilities catalog, per-capability
  Features catalog, or individual feature page against centralized standards.
argument-hint: "Configure target_page, page_kind, and mode in Step 0; standards follow main by default."
---

# Capability, Features, and Single-Feature Page Review

## Purpose and Scope

Use this consumer-facing skill to improve an existing Markdown page at any of
these hierarchy levels: the product Capabilities catalog, one capability's
Features catalog, or a standalone page about one feature. The page itself is
the required content input. Do not require structured YAML, release evidence,
or source-code access.

This skill improves editorial quality; it does not verify product facts. Do not invent,
remove, expand, or correct a feature claim unless the operator supplies an authoritative source
and explicitly requests that change.

## Step 0 - Review Configuration

```yaml
# ─── REQUIRED ──────────────────────────────────────────────────────────────
target_page: ""                           # repo path or GitHub blob/raw URL; e.g. "docs/features.md"
mode: "audit"                             # audit | suggest | apply

# ─── INTUIRACT STANDARDS ────────────────────────────────────────────────────
standards_mode: "remote"                  # remote | vendored; remote is the default
intuiract_repository: "svahsek/intuiract"
standards_revision: "main"                # branch, commit SHA, or tag; resolved once per run
standards_vendor_root: ""                 # required only when standards_mode is vendored

# ─── OPTIONAL REVIEW CONTEXT ───────────────────────────────────────────────
page_kind: "auto"                         # auto | capabilities_catalog | capability_features_catalog | single_feature_page
repository_style_guide: ""                # repo-relative path, if one exists
approved_finding_ids: []                  # required for review_required changes in apply mode
report_path: "docs/reports/features-remediation-report.yaml"
```

`target_page` is the entry gate:

- A repository-relative Markdown path supports `audit`, `suggest`, and `apply`.
- A GitHub blob/raw URL must identify a file in the current repository. Resolve and verify its
  local path before editing.
- An external published-page URL supports `audit` and `suggest` only. Stop with an error for
  `apply`, because there is no verified writable source file.

Bootstrap `workflow_inputs` override this block by key, including explicit `false` and empty
lists. When a bootstrap run context is supplied, reuse its distribution settings and resolved
snapshot; do not resolve the branch again. Do not begin until `target_page` and `mode` are
resolved.

## Step 1 - Load Intuiract Hierarchy Standards

Do not assume `standards/content-types/features.yaml` exists in the consumer repository.

In `remote` mode, reuse the bootstrap's registry, manifests, and resolved SHA when supplied.
Otherwise resolve `standards_revision` (default `main`) once to a commit SHA using the GitHub
commits API, then:

1. Fetch the registry and its distribution policy from the resolved commit:
   `https://raw.githubusercontent.com/{intuiract_repository}/{resolved_commit_sha}/standards/content-types.yaml`.
2. Resolve `content_types.capabilities.manifest` and
   `content_types.features.manifest` from the registry; fetch both manifests
   from the same commit.
3. Use the manifest relevant to the target page:
   - Capabilities catalog: load its schema, rendering, rules, overview, and
     catalog writing guidance.
   - Per-capability Features catalog: load the Features schema, rendering,
     rules, overview, and catalog writing guidance; verify its parent through
     the Capabilities manifest.
   - Single-feature page: load the Features manifest's
     `single_feature_page_guidelines`; use catalog assets only to check its
     parent and link context.
4. Download only applicable entrypoints to the agent's ephemeral session
   workspace.
5. Record the requested revision, registry URL, applicable manifest URLs,
   resolved commit SHA, and SHA-256 hash of every loaded entrypoint in the
   review report.

Never write Intuiract standards into the consumer repository. If the registry, manifest, or
resolved revision cannot be loaded, stop with an error; do not review against unverified
standards.

`vendored` mode is an explicit offline exception. Load standards only from
`standards_vendor_root`, record hashes and the selected mode in the report, and never switch
modes automatically.

## Standards Precedence

Use the Capabilities catalog guidance for the product-level index, the
Features `writing_guidelines` for a catalog scoped to one capability, and
`single_feature_page_guidelines` for an individual feature article. These
are distinct hierarchy levels; do not apply catalog rendering requirements
to a leaf page.

- The target repository's documented style guide and terminology as higher-priority guidance
  when it exists.
- Generic style guidance only to resolve a gap not covered by repository or Intuiract standards.

## Modes

| Mode | Result |
|---|---|
| `audit` | Report findings only. This is the default. |
| `suggest` | Report findings and a proposed remediation plan; do not edit the page. |
| `apply` | Apply only safe edits and explicitly approved review-required changes. |

## Workflow

### 2. Load and Classify the Page

1. Read the complete target page and preserve its front matter, links, code blocks, and local
   conventions.
2. Determine whether the target is a Capabilities catalog, a per-capability
   Features catalog, or an individual feature page. Do not infer the level
   from its filename alone.
3. For a Features catalog, verify its declared capability ID against the
   parent catalog when that source is available. For a feature page, verify
   that it is linked from the correct Features catalog when that context is
   available; report missing ownership rather than inventing it.
4. Use only the applicable manifest-resolved guidance; do not hardcode asset
   paths or force the page into a different level.

### 3. Audit

Record each finding with a location, severity, class, applicable standard, explanation, and
proposed change.

| Area | Check |
|---|---|
| Structure | Heading hierarchy, correct catalog/page level, capability ownership and links, scanability, list consistency, and Markdown validity |
| Editorial quality | Spelling, grammar, punctuation, active voice, plain language, terminology consistency, and concise benefit-first descriptions |
| Style and accessibility | Descriptive links, readable list/table structure, code and UI formatting, and accessible heading order |
| Links and placeholders | Malformed links, unresolved placeholders, empty headings, and broken local links when they can be checked |
| Content integrity | Ambiguous claims, unsupported metrics, missing context, or unclear ownership; report these as review-required, not factual errors |

Use schemas and rendering rules as structural references for their respective
catalogs, not as a demand to convert an existing Markdown page into YAML.

### 4. Classify Findings

| Class | Examples | Apply automatically? |
|---|---|---|
| `auto_fix` | Typo, punctuation, obvious grammar error, Markdown spacing, malformed emphasis, inconsistent list marker | Yes, in `apply` mode |
| `review_required` | Rewriting a feature description, changing benefit language, changing parent-capability assignment, changing a heading with inbound anchors, adding a cross-reference | Only after explicit approval |
| `blocked_or_uncertain` | Product claim appears inaccurate, metric lacks a source, missing feature detail, link destination cannot be determined | No; explain what source or decision is needed |

Never classify a factual feature claim as `auto_fix`.

### 5. Report and Suggest

In `audit` and `suggest` modes, return a report in this shape:

```yaml
target_page: "path/to/features.md"
mode: "audit"
standards_provenance:
  standards_mode: "remote"
  requested_revision: "main"
  registry_url: "..."
  manifest_url: "..."
  resolved_commit_sha: "..."
  entrypoint_hashes: {}
summary:
  auto_fix: 0
  review_required: 0
  blocked_or_uncertain: 0
findings:
  - id: "FTR-001"
    location: "line or heading"
    severity: "warning"
    class: "review_required"
    standard: "Single-feature page guideline SF-02: lead with the feature and outcome"
    finding: "Description identifies an implementation detail but not a user outcome."
    proposed_change: "Rewrite after operator approval."
unresolved: []
```

In `suggest` mode, group approved candidates into a minimal edit plan. Do not silently turn a
suggestion into an edit.

### 6. Apply and Verify

1. In `apply` mode, make all `auto_fix` changes and only the `review_required` changes explicitly
   approved by the operator.
2. Keep the diff narrow. Preserve feature claims, product names, URLs, anchors, code, and
   examples unless their change was approved.
3. Re-run the structural, Markdown, link, and style checks applicable in the target repository.
4. Write the final report to `report_path`, including applied, deferred, and unresolved
   findings. If an edit fails a validation check, revert only that edit and report the failure.

## Completion Rules

- Never publish or claim factual verification without a supplied authoritative source.
- Do not create `capabilities.yaml` or `features.yaml` as part of page remediation.
- Do not alter unrelated pages.
- Do not apply a semantic rewrite solely because a general style guide prefers different wording.


<!-- Guide 
target_page: "docs/features.md" # actual repository-relative path
mode: "audit"

standards_mode: "remote"
intuiract_repository: "svahsek/intuiract"
standards_revision: "main"

repository_style_guide: ""      # set if that repo has one
report_path: "docs/reports/features-remediation-report.yaml"

-->