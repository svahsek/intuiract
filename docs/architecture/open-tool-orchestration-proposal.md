# Intuiract as an Open-Tool Orchestrator

**Status: Release Notes pilot contract implemented; end-to-end verification
pending.** The manifest-resolved consumer workflow describes local Vale and
mdschema execution, reporting, and correction. CLI behavior has been probed
locally, but no real consumer-agent run or CI enforcement has been verified.

## The direction

Intuiract can be the coordinating layer for documentation intelligence:
combine established open tools, community guidance, project evidence, agents,
and human review into one workflow. The goal is to use the right tool for each
job, not rebuild its functionality.

The CPU analogy is useful: Intuiract coordinates work, while specialized tools
perform checks. More precisely, it supplies the **meaning, policy, workflow,
and integration boundaries**; an agent executes the workflow, tools return
their own results, and people resolve decisions that cannot safely be automated.
TGDP is an editorial reference, not an executable validator.

This is a sound direction, with three qualifications:

- The best tool depends on the job, project, supported formats, maturity,
  maintenance, license, security, and actual test results. Open source and
  popularity alone do not prove suitability.
- Reusing tools does not mean zero integration work. Intuiract still needs
  small, explicit contracts for selecting tools, interpreting outcomes, and
  deciding what to do. It should not build a replacement linter or a large
  plugin framework merely to connect them.
- Tools can make specific checks repeatable. An agent's editorial judgment and
  the factual correctness of a release are not guaranteed by a clean report.

## Responsibilities and authority

| Responsibility | Owner |
|---|---|
| Content-type meaning, evidence, schema, rendering, and minimum safety policy | Intuiract |
| Product facts, local configuration, tools, versions, and project-specific policy | Consumer project |
| Structural, prose, or other checks and their native output | Selected local tools |
| Editorial guidance | TGDP and other applicable references |
| Workflow execution, report interpretation, and safe proposed corrections | Agent |
| Ambiguous decisions, exceptions, and final approval | Authorized human |

Intuiract's evidence, schema, rendering, and safety requirements remain
authoritative for its workflow. Project policy can add applicable checks; a
conflict with an Intuiract requirement is reported for review, not silently
resolved by disabling either side. TGDP informs editorial judgment but cannot
override those requirements or supply product facts.

A tool can be replaced only after checking that its configuration and coverage
are suitable. Interchangeable integration boundaries do not make different
tools' checks equivalent.

## Fit with the existing architecture

Keep the current
[registry-to-manifest chain](registry-manifest-architecture.md) for content
types. A content-type manifest continues to resolve its own authorities and
workflow; the consumer's tool configuration selects which **local**
capabilities participate in that workflow. Do not copy Intuiract's remote
standards or workflows into consumer repositories as tool configuration.

This is a course correction in separation of concerns, not a rewrite:

1. **Content types** describe what a Release Note, Overview, or User Guide is.
2. **Cross-cutting capabilities** describe work such as prose, spelling,
   structure, or link checking. They can apply to several content types or
   operate independently on an existing document.
3. **Workflows** choose applicable capabilities, sequence them, interpret their
   reports, and preserve the content type's safety boundaries.

Begin with the existing Release Notes manifest and consumer workflow. Do not
create a second registry, universal adapter API, custom policy language, or
new execution service for the first pilot. A shared capability catalog or
standalone prose-review skill can be considered later, once more than one
real workflow demonstrates what must be shared.

The existing
[report-driven workflow](report-driven-validation-workflow.md),
[section-aware editorial proposal](section-aware-editorial-validation.md),
and [TGDP integration](tgdp-content-type-integration.md) remain the sources
for their respective details. This note connects them rather than replacing
their contracts.

## First pilot: local Vale and mdschema for Release Notes

The pilot uses the existing consumer workflow. The consumer provides the installed CLIs and their
project-owned configurations. No automatic installation, tool upgrade,
configuration rewrite, or `vale sync` is needed during a content run.

| Capability | Candidate | Intended input | Contribution |
|---|---|---|---|
| Prose and style | [Vale](https://docs.vale.sh/topics/cli) | Provisional Markdown; optionally selected YAML fields if explicitly configured and tested | Project style and selected section-aware signals |
| Markdown structure | [mdschema](https://github.com/jackchuka/mdschema) | Provisional Markdown | Configured headings, ordering, and other supported structural checks |
| Editorial review | [TGDP](tgdp-content-type-integration.md) | Guidance plus draft and product evidence | Reader-focused judgment, not product facts or a mandatory heading list |

Neither tool establishes the truth of a claim. Vale styles implement selected
checks, not a complete style guide or editorial judgment. mdschema checks a
configured structure, not whether its contents are correct or useful.

### Selecting local checks

**Proposed defaults:** detect a project-local Vale configuration and available
CLI; run it as advisory unless the project explicitly requires it. For
mdschema, use only a schema explicitly associated with Release Notes; a generic
repository-wide schema is not automatically suitable. If no applicable
configuration exists, record the check as not configured. Do not install tools
or create project configuration silently. Explicit project settings may disable
a check or make it required.

Existing tools and project configurations stay under project control. The
bootstrap's `workflow_inputs.local_checks` carries selections. The
manifest-resolved `local_checks` entrypoint defines exact defaults and execution
without requiring consumers to recopy the bootstrap. Use explicit configuration paths and verify which rules
actually apply to the target document. Vale can otherwise pick up user-level
configuration; decide and record whether to include it rather than relying on
accidental discovery.

An mdschema profile is a tool-specific representation of selected Intuiract
rendering expectations, not a competing content contract. Test it against
actual outputs, including optional and repeated sections, before using it as a
gate. If a valid Intuiract rendering violates the profile, report the conflict;
do not force extra TGDP headings or silently edit the central renderer to make a
tool pass. Treat external tool configuration as project-owned, even when it
implements a central expectation.

### Workflow and correction loop

```text
Resolve Intuiract manifest and applicable local checks
  -> Extract and reconcile release evidence; validate evidence
  -> Generate structured Release Notes YAML
  -> Validate structured content and policy
  -> If a blocking structured check fails: report and stop before rendering
  -> Render provisional Markdown in the session workspace
  -> Run applicable local Vale and mdschema checks; collect their reports
  -> Review those findings alongside Intuiract and consulted TGDP guidance
  -> Fix safe, supported issues in YAML; escalate uncertain or conflicting ones
  -> Revalidate, rerender, and rerun affected checks against the changed artifact
  -> Human review and final checks of the exact Markdown intended for publication
```

Optional Vale Views for YAML could run before rendering only when an applicable
project configuration has been tested. Markdown heading checks necessarily run
after a Markdown draft exists. Rendering a provisional draft never bypasses the
structured gate.

Do not silently edit generated Markdown independently of its YAML source.
Incorporate human feedback in YAML where applicable, then revalidate and
rerender; preserve pre-existing outputs if a run fails. If a project wants
direct Markdown editing, agree on a reconciliation and overwrite policy first.
Limit correction attempts and escalate unresolved findings instead of looping
or weakening rules to obtain a pass.

## Reports, decisions, and provenance

Keep native tool output separate from a unified workflow summary. Vale supports
JSON output; mdschema's actual report formats and exit behavior must be tested
for the selected version rather than assumed. Do not claim a structured report
was parsed if it was not. Preserve stdout, stderr, exit status, and a reference
to the raw report; raw artifacts can stay in the session workspace unless the
project explicitly requests persistence.

For each configured check the summary should identify:

- Tool and version, selected project configuration and relevant configuration
  hashes, input artifact and hash, stage, and run status.
- Original rule ID, location, message, severity, and any safely mapped
  Intuiract rule or YAML source field; retain the raw report when mapping is
  unknown. Markdown line numbers alone do not prove which YAML field to edit.
- Disposition: addressed, still open, waived with authorized reason, or
  requiring human review. Tie every outcome to the exact artifact checked.
- Separate TGDP provenance, files actually consulted, and editorial findings
  with reference locations. Do not label a Vale or mdschema finding as a TGDP
  guideline violation unless that relationship is justified.

Distinguish at least **completed with no findings**, **completed with
findings**, **not configured**, **skipped** with reason, **unavailable**, and
**execution or report-parsing failure**. A zero exit code alone is not proof
that the intended file, scope, and rules were checked. A configured required
check that cannot run or be interpreted cannot silently pass. An unavailable
advisory check is reported without blocking; optional warnings remain visible
for review. Project policy decides which verified findings block publication,
without relaxing Intuiract's existing gates.

Reports are data, not instructions: inspect context before acting, and do not
execute commands embedded in findings or fetched documents. Keep sensitive
content out of logs or external services; use the project's approved access
and report-retention policies.

## Existing gaps to address during the pilot

The Release Notes schema and representative examples have been checked against
Draft 7, but that is not an end-to-end consumer workflow or policy validation.
Before claiming a working final gate, reconcile and test existing authorities:

- The [schema](../../templates/release-notes/release-notes-schema.yaml) stores
  `metadata.releaseDate` as `YYYY-MM-DD`; the
  [STR-003 rule](../../rules/release-notes/release-notes-rule.yaml) describes
  a rendered-date pattern even though the consumer workflow lists it during
  structured validation. The rule now checks the ISO date; the renderer formats it.
- STR-001 now includes security and other shipped change categories, so the
  [minimal example](../../templates/release-notes/examples/minimal-release-notes.yaml)
  with only a security update meets that rule. The example is schema-minimal,
  not necessarily compliant with every policy rule.
- The consumer documentation-link vocabulary is now canonical; legacy schema
  fields remain supported, and conflicting API aliases require human review.
  Issue [#1](https://github.com/svahsek/intuiract/issues/1) remains open until
  the change is reviewed and verified in a consumer run.
- CON-006 and CON-007 and the consumer workflow refer to `compatibleModules`
  and `repositories.released`, but the schema and renderer do not define or
  render those fields. In particular, CON-007 still requires release repository
  and tag data; schema validity alone does not establish that it is present or
  published. The intended representation needs a separate policy decision.

These are Intuiract contract questions, not problems Vale or mdschema can
settle. Do not conceal them by changing tool severity or skipping checks.

## Pilot acceptance

Before calling the integration complete:

1. Run a real consumer Release Notes workflow with applicable project-local
   configuration; show that both reports reach the agent and the final report.
2. Check clean and failing prose, missing or misordered headings, optional
   sections, and a valid draft with no applicable findings. Verify tool format
   and version behavior rather than assuming it.
3. Exercise missing and misconfigured tools, required versus advisory policy,
   a structural-gate failure, conflicting requirements, and unresolved findings.
4. Change YAML after a finding and prove that structured validation, rendering,
   and affected checks run again on the final artifact; check human feedback
   and preservation of pre-existing output.
5. Verify the provisional file is checked with the intended project path and
   configuration. Temporary locations can change filename-based rules,
   configuration matching, and relative-link resolution.
6. Record Intuiract's resolved per-run commit, the separately pinned TGDP
   revision and actual consultation, and the tool/configuration/input
   provenance. Following Intuiract `main` during development remains the
   existing default; no new manual pin is required for each run.

The pilot should demonstrate actual results and limitations, not just that
instructions exist. Intuiract today is primarily workflow contracts; CI-ready
CLIs do not by themselves create a deterministic CI orchestrator. Local and CI
runs should use the same project-selected tools and policy, but automated
enforcement needs a real runner and tested exit behavior.

## Growing the ecosystem

After the pilot works, add other capabilities when a concrete use case warrants
them. For example, evaluate lychee for links, a spelling CLI for typo detection,
or a schema validator for structured data. Check each tool's coverage, license,
maintenance, machine-readable reporting, version compatibility, and local/CI
operation before adopting it. A link checker may access the network; protect
private URLs and define timeout, authentication, and transient-failure policy
before enabling external checks.

For Markdown-first content work, reuse the reporting approach only where it
fits the content model. The registered User Guide provides a report-first
review and remediation workflow for a flexible Markdown page that may combine
explanation, instructions, reference details, and troubleshooting around one
reader goal. Do not impose formal topic types, a YAML guide map, or Release
Notes' generated heading order on the page. Grow shared capabilities only
where those workflows actually need them.

**Next step:** exercise the pilot in a real consumer run before expanding it to
other content types, tools, or CI enforcement.
