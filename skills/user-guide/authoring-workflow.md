# User Guide authoring workflow

## Intuiract run context

Run this workflow from the project-facing User Guide skill or a compatible
Intuiract consumer bootstrap. Require its resolved User Guide manifest,
selected `author` operation, merged workflow inputs, and run context. When
called by `/user-guide`, that skill creates the context itself; a separate
`/intuiract` skill is not required. Use the manifest entrypoints for the
content model, human rules, Markdown guidance, authoring guide, page template,
examples, and editorial patterns needed for subtype diagnosis. For a Tutorial,
use `editorial_references.diataxis_tutorial`. In remote mode, load them from
the already resolved commit SHA; in vendored mode, load only from the explicit
vendor root. Do not fetch a new revision, use an incubator path, or rely on a
cached copy. Do not copy Intuiract standards into the consumer repository.

The review/remediation workflow is a separate manifest entrypoint. The
orchestrator selects and executes it for a requested review; do not assume
that authoring itself has produced a formal audit report.

## Required inputs

- Application and module in scope.
- Reader goal and intended audience.
- Product version and relevant user role/permissions.
- Approved product documentation, SME walkthroughs, UI access, screenshots,
  or recordings that establish behavior.
- Target page (if updating), output location, and review owner.

If behavior-sensitive inputs are missing, ask for sources or record the
uncertainty. Do not invent product behavior, UI labels, task order, or
screenshots from assumptions.

## Workflow

1. **Clarify the page goal.** Confirm the reader, goal, product/module,
   version, and role. Do not force the page into a fixed content-type sequence;
   perform the required lens diagnosis in step 3.
2. **Inspect sources.** Use approved product material, SME explanations, and
   authorized UI walkthroughs. If updating an existing page, preserve
   verified material and identify claims needing confirmation before editing.
3. **Diagnose the intended lens before drafting.** Establish the reader's
   starting point and promised outcome, then justify the best-fit primary and
   secondary lenses using the brief and approved source material. Consult the
   matching manifest-resolved editorial pattern and its pinned TGDP guide and
   Markdown template. If Tutorial is the lens, consult the manifest-resolved
   Diátaxis Tutorial guidance; do not invent a TGDP Tutorial template. Record
   the rationale, evidence, confidence, and exact guidance consulted in the
   completion note. Record the URL, revision or retrieval time, and SHA-256
   for each external source. If essential context or source access is unclear,
   ask one focused question or record the uncertainty; do not claim a source
   was consulted when it could not be retrieved.
4. **Plan the reader path.** Use the diagnosis to guide emphasis and order.
   Combine explanation, procedures, reference information, and
   troubleshooting in the same page when that makes the workflow easier to
   understand and complete. Split only when separate navigation or page
   length makes it genuinely more usable. The diagnosis does not prescribe
   headings, sections, labels, or a fixed sequence.
5. **Write the Markdown page.** Start from the manifest-resolved page template
   when useful. Use specific, verified UI labels and actions; state observable
   outcomes. Add screenshots inline near the text they support, with useful
   alt text and version/role context.
6. **Verify and review.** Check claims against sources, links, task outcomes,
   screenshot accessibility/privacy, and consistency with the target product
   version using the manifest-resolved rules and Markdown guidance. Flag
   unresolved behavior; do not turn uncertainty into confident instructions.
7. **Preview the rendered page.** Check its presentation and navigation in the
   target publishing system. Ask the product SME/owner to review
   behavior-sensitive content; publish only after required approval.

## Output

- One Markdown page, or a focused edit to the requested existing page.
- A concise note of the diagnosed primary/secondary lenses and rationale,
  guidance consulted, sources used, unresolved questions, and review/approval
  state.

Do not generate or require a page schema, YAML guide map, fixed section
sequence, or a deterministic renderer. If a persistent audit report is
requested, use the manifest-resolved review/remediation workflow and retain its
separate report contract.
