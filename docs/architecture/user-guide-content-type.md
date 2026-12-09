# User Guide content type

The User Guide is an active, public Intuiract content type for UI-grounded
product documentation. It brings the former incubation package into the
canonical registry and manifest system while retaining its intentional
Markdown-first, flexible page model.

## Discovery and consumer route

The project-facing `skills/user-guide/SKILL.md` can be copied as a standalone
`/user-guide` skill. It resolves `standards/content-types.yaml`,
`standards/content-types/user-guide.yaml`, and the selected workflow itself.
The generic Intuiract bootstrap remains an alternative. Both resolve the
requested revision once, load the manifest and selected workflow from that
same commit, and pass the run context to the workflow. The `author` operation
selects `consumer_skill`; `review` selects `review_and_remediate_skill`.

The manifest is authoritative for asset paths. Remote assets are fetched at
the resolved SHA into a run-scoped ephemeral system-temp directory or another
already-allowed session scratch path. Vendored mode is the explicit offline
exception and must be recorded with source hashes.
Consumer workflows must not use incubator paths, cached standards, or
hardcoded asset locations.

## Content model and enforcement

The authoring unit is one Markdown page organized around a reader goal or
closely related workflow. A page may combine context, task instructions,
reference details, and troubleshooting. Split content only for a distinct
reader goal, navigation need, or usability problem—not because its information
forms differ.

The content model is human-readable and is not a data schema. The content type
has no page schema, YAML guide map, fixed section sequence, or deterministic
Markdown renderer. Human-review rules and Markdown guidance define the
standards contract. TGDP, Diátaxis, and DITA remain optional editorial lenses;
their categories do not become page types or required headings.

The manifest intentionally has no `schema` or `rendering` entrypoint. A
consumer repository may run an applicable project-owned Markdown schema if
one exists, but Intuiract does not supply or imply one.

## Authoring and review responsibilities

- **Authoring** uses approved product sources and UI/SME context to create or
  update one page. Behavior-sensitive claims must be verified; unresolved
  behavior is recorded for SME review.
- **Review** audits the page against the content model, human rules, local
  repository context, and project-configured tools. The report preserves
  standards provenance, hashes, checks, findings, and remediation attempts.
- **Fact boundary**: the current review workflow assumes SME-supplied facts are
  approved and explicitly records that they were not independently
  fact-checked.
- **Tool ownership**: Vale, link, spelling, grammar, and optional schema tools
  must already be installed and configured by the consumer repository. The
  workflow does not install or change those tools.

See the [User Guide manifest](../../standards/content-types/user-guide.yaml)
for the canonical asset set and
[registry-manifest architecture](registry-manifest-architecture.md) for the
shared discovery contract.
