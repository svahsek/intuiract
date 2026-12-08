# Section-Aware Editorial Validation and Judgment

This note explores how Intuiract could combine content-type guidance, structural
validation, Vale, and editorial review. It is an architectural proposal, not
an implemented workflow or a new content-type contract.

## The opportunity

Markdown gives contributors freedom, but a document's sections often have
different purposes. A release summary should orient readers; a bug fix should
explain a problem and its resolution; a breaking change may need to explain
impact and action. Applying the same prose rules everywhere does not capture
these distinctions.

Intuiract could associate editorial guidance and applicable checks with
section purposes, rather than only with an entire document. This can support
Markdown review without requiring DITA authoring or implying that different
purposes must become separate pages. It is not a replacement for DITA's full
reuse, linking, and specialization model.

## How the components complement each other

| Component | Contribution |
|---|---|
| Intuiract content type | Defines document purpose, applicable structure, and policy. |
| TGDP guide and process | Inform what the content should achieve and how to develop and review it. |
| mdschema or another structural validator | Checks configured Markdown structure and supported content elements. |
| Vale | Applies observable writing checks to selected sections or fields. |
| Writer, agent, and reviewer | Assess meaning, usefulness, completeness, and whether evidence supports the content. |

TGDP's original, pinned materials can serve as editorial references, as
described in [TGDP Content-Type Integration](tgdp-content-type-integration.md).
Not every guideline should become a mandatory section or an automated rule.
Intuiract remains the authority for its own contracts; external validators are
independently installed and replaceable.

## Vale can target a Markdown section

Vale's [document selections](https://docs.vale.sh/topics/scopes#selections)
can select a section by its heading and apply a rule to the prose inside it.
This capability requires Vale 3.21.0 or later. Recent versions also support
named scopes, so a selector can be reused by several rules.

The following illustrative rule looks for an absolute claim within a
hypothetical `Breaking Changes` section:

```yaml
extends: existence
message: "Review the absolute claim '%s' in Breaking Changes."
level: warning
scope: 'sentence & doc(section:has(> h2:contains("Breaking Changes")))'
ignorecase: true
tokens:
  - seamless
```

In a local test with Vale 3.25.1, the same word appeared in an overview, the
breaking-changes section, its nested subsection, and a bug-fixes section. Vale
reported it only inside the selected section and its nested subsection.
“Seamless” is not necessarily wrong: the rule is an illustration of scoped
review, not a proposed production policy.

Selectors need care. `:contains()` matches part of a heading, so a selector
for `Breaking Changes` can also match `Potential Breaking Changes`. Heading
levels, aliases, nested sections, and optional sections need explicit tests.
A missing optional section must not be mistaken for a violation, nor should
an unmatched selector silently count as a successful check.

## Vale can support editorial judgment

A writer's judgment can sometimes be expressed as a repeatable rule. For
example: when a breaking change describes a removal, review whether readers
need to take action. Vale can apply an observable approximation of that
judgment; it does not understand the complete meaning of the change.

In a separate local test with Vale 3.25.1, an experimental conditional
rule looked for `removed` in a `Breaking Changes` section and checked whether
that section also contained `migrate`, `update`, or `replace`:

| Illustrative content | Result | Interpretation |
|---|---|---|
| “The legacy endpoint was removed.” | Warning | A useful prompt to review whether action is needed. |
| “The legacy endpoint was removed. Replace it with the current endpoint.” | No warning | An action is present, but its accuracy still needs evidence. |
| “The legacy endpoint was removed. Switch to the current endpoint.” | Warning | False positive: `switch` was not in the rule's vocabulary. |
| A removal followed elsewhere in the section by an unrelated “Update the administrator guide.” | No warning | False negative: the rule did not connect the action to the removal. |

The signal should therefore say **“review whether action is needed”**, not
assert that action is missing or that the section is complete. A removal may
also require no action. The example is not an Intuiract rule or a claim about
any product.

Vale offers more than simple word matching:

- [Conditional checks](https://docs.vale.sh/checks/conditional) check for one
  pattern in relation to another.
- [Sequence checks](https://docs.vale.sh/checks/sequence) use word sequences
  and part-of-speech information.
- [Metrics](https://docs.vale.sh/checks/metric) measure properties such as
  length within a selected section.
- [Script checks](https://docs.vale.sh/checks/script) can express more involved
  logic.

These capabilities can encode increasingly sophisticated editorial reasoning,
but a complicated rule is not automatically an accurate one.

## Three levels of guidance

1. **Deterministic checks:** Identify observable conditions, such as a
   configured prohibited placeholder. Results can be enforced where the
   applicable Intuiract or project policy makes them blocking.
2. **Editorial signals:** Flag wording or patterns that may need attention.
   Treat these as suggestions or warnings unless policy and testing justify
   otherwise.
3. **Editorial judgment:** Assess whether a section serves its readers, is
   complete, and is supported by evidence. A writer or agent can review this
   against Intuiract guidance, TGDP, and authoritative project sources.

These levels can work together. Vale expresses selected editorial expertise
as repeatable checks; a writer can act on its report directly, without AI.
An agent can use the same findings to focus review, but must inspect their
context rather than blindly accept or silence them. Important editorial
expectations should also be reviewed when no Vale alert is emitted, because
checks can miss problems.

A clean Vale report does not prove that content is accurate, useful, or
complete. Neither an agent nor a writer should invent product facts or remove
meaning merely to clear a finding.

## Structured YAML and rendered Markdown

Vale's [Views](https://docs.vale.sh/topics/views) can select prose from
specific YAML fields. In a local Vale 3.25.1 test, a rule reported a phrase in
`summary.headline` while ignoring the same phrase in an unrelated field.

That suggests complementary checkpoints for generated Release Notes:

```text
Structured Release Notes YAML
  -> Review selected prose fields according to their purpose
  -> Validate structured content and evidence
  -> Render only if blocking structured validation passes
  -> Check Markdown structure and section-specific prose
  -> Review, correct the source when appropriate, and revalidate
```

Prose findings could be addressed in the source YAML and the Markdown
rerendered, avoiding drift between the two. This is a possibility to design and
test, not a capability already integrated into the Release Notes workflow.
See [Report-Driven Validation Workflow](report-driven-validation-workflow.md)
for the broader orchestration and reporting proposal.

## Applying section purposes without imposing rigidity

Release Notes have relatively explicit generated structures, but existing
guides may not label sections by purpose. A section may mix explanation and
procedure. The User Guide experiment in the ignored incubator is a flexible
Markdown page; it does not require section types, separate
files, or a guide map. Any future section-aware review should help readers and
editors improve clarity without forcing mixed material into rigid categories.

Potential future profiles could reuse checks for a section purpose while
mapping them to the appropriate headings or fields for each content type.
Selection must be verified, and ambiguous classifications or mappings should
be reported for review. Reports should distinguish findings from skipped,
unavailable, or failed checks, and retain tool and configuration provenance.

## Suggested first experiment

Choose one section and two or three well-justified checks. Trace each
expectation to Intuiract guidance or a pinned TGDP reference, then test good
and bad examples, legitimate exceptions, different wording, and misleading
matches in neighboring content. Start with advisory findings.

Only after that evaluation should Intuiract decide how to represent reusable
section-purpose profiles and tool-specific configurations without creating
competing sources of truth.
