# User Guide

**Status:** Active, public content type.

The User Guide content type defines one Markdown page as its authoring unit.
The page is organized around a reader goal and may combine context, task
instructions, reference details, and troubleshooting when they belong
together.

The content type is registered in the [Intuiract registry](../../standards/content-types.yaml)
and resolved through its [manifest](../../standards/content-types/user-guide.yaml).
Consumer workflows must use that registry-to-manifest route rather than
hardcoding asset locations.

## Content-type contract

The [content model](user-guide-content-model.md) is the human-readable contract
for page purpose, information components, relationships, and boundaries.
This is direct Markdown authoring: there is intentionally no page schema,
YAML guide map, fixed section sequence, or Markdown renderer.

The model is supported by human-review
[rules](../../rules/user-guide/user-guide-rules.md),
[Markdown guidance](markdown-topic-guidance.md), an optional
[page template](user-guide-page.template.md), and
[examples](examples/). The agent must diagnose and justify relevant editorial
lenses before authoring or review; patterns are not required page types,
headings, or section sequences.

## Consumer workflows

- **Project entrypoint:** copy
  [`skills/user-guide/SKILL.md`](../../skills/user-guide/SKILL.md) to
  `consumer-repo/.github/skills/user-guide/SKILL.md` and invoke `/user-guide`.
  It resolves Intuiract's registry and manifest itself; no separate `/intuiract`
  skill is required.
- [Author or update a page](../../skills/user-guide/authoring-workflow.md)
  from SME-provided product information.
- [Review and remediate a page](../../skills/user-guide/review-and-remediate-workflow.md)
  with project-installed checks and a persistent report.
- [Local-check contract](../../skills/user-guide/local-checks.md) for Vale,
  lychee, spelling, grammar, and optional mdschema.

The review workflow assumes SME-supplied product facts are approved and does
not independently source or verify them. It keeps deterministic tool results
separate from editorial findings. Project tools and their configuration remain
owned by the consumer repository; Intuiract does not install or configure them.

## Quick links

- [Quick reference](user-guide-quick-reference.md)
- [Authoring guide](authoring-guide.md)
- [Editorial patterns](editorial-patterns/)
- [Content-type architecture](../../docs/architecture/user-guide-content-type.md)
