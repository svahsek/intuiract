# Markdown topic guidance

Use this guidance to make a User Guide page clear and usable in Markdown. It
is tool-neutral: it does not depend on a particular publishing platform or
custom Markdown extension.

## Headings and page flow

- Use one H1 for the page title.
- Start page sections at H2 and nest headings in order.
- Make headings describe the reader's question, task, or decision.
- Arrange information in the order readers need it. Explanation, actions,
  reference details, and troubleshooting may be combined or reordered.
- Avoid headings that exist only to satisfy a content category.

## Actions and results

- Use numbered lists for ordered UI actions.
- Keep each step focused on an action or a small group of actions that belong
  together.
- Name controls as they appear in the verified UI.
- State the expected visible outcome when it confirms progress or completion.
- Put warnings or prerequisites before the affected action.

## Screenshots and images

- Place an image near the step or explanation it supports.
- Write alt text that conveys the relevant information, not merely "screenshot".
- Add a caption or nearby sentence for version, screen, or role context when
  needed.
- Do not use an image as a substitute for describing an action.
- Redact sensitive values; verify image privacy and accessibility before use.

Example:

```markdown
![Workspace form showing the Name field and Create button](<path-to-approved-image>)

*Shown in version <version> for the <role> role.*
```

## Tables, links, and emphasis

- Use a table when readers need to compare a small set of fields or options.
- Keep table cells concise; use prose for procedures, caveats, or complex
  conditions.
- Use descriptive link text that explains the destination.
- Use bold for exact UI labels or a small number of important terms; do not
  rely on color or styling alone to communicate meaning.

## Markdown hygiene

- Use blank lines around headings, lists, tables, and code blocks.
- Keep code formatting for literal UI values, identifiers, and commands.
- Avoid deeply nested lists and long unbroken paragraphs.
- Preview the rendered page, especially lists, tables, links, and images.
- Remove all template placeholders and author-only notes before publication.

## Editorial references

For every User Guide authoring or review run, the agent must diagnose the
reader's primary and secondary editorial lenses and consult the matching
manifest-resolved source guidance before making editorial judgments. These
sources guide the analysis; they do not require the page itself to declare a
type, follow a template's section order, or split into separate documents. A
single User Guide page can combine relevant parts of several patterns.

| Editorial lens | TGDP guide and Markdown template | Diátaxis perspective |
|---|---|---|
| Concept / explanation | [Concept guide](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/concept/guide_concept.md) · [Concept template](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/concept/template_concept.md) | [Explanation](https://diataxis.fr/explanation/) helps readers build understanding and context. |
| How-to / task | [How-to guide](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/how-to/guide_how-to.md) · [How-to template](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/how-to/template_how-to.md) | [How-to](https://diataxis.fr/how-to-guides/) supports a user working toward a practical goal. TGDP calls this a How-to; "task" describes its goal, not a separate required type. |
| Tutorial | No corresponding TGDP Tutorial template in the reviewed source set. | [Tutorials](https://diataxis.fr/tutorials/) guides the learner through a learning outcome with a guided progression; do not treat an ordinary task walkthrough as a Tutorial. |
| Reference | [Reference guide](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/reference/guide_reference.md) · [Reference template](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/reference/template_reference.md) | [Reference](https://diataxis.fr/reference/) provides concise, consultable facts about the product. |
| Troubleshooting | [Troubleshooting guide](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/troubleshooting/guide_troubleshooting.md) · [Troubleshooting template](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/troubleshooting/template_troubleshooting.md) | Troubleshooting is not a fifth Diátaxis form. Use the user's need to decide whether the material is problem-oriented how-to guidance, reference information, or a mixture. |

Diátaxis explicitly describes itself as a guide rather than a plan to impose
on documentation. Use its [compass](https://diataxis.fr/compass/) to ask what
the reader needs; do not create empty categories or force a mixed page into
one label. Tutorial is a Diátaxis form; this User Guide has no TGDP Tutorial
template. The [editorial patterns](editorial-patterns/) summarize practical
prompts and provide original Markdown snippets for this User Guide.
