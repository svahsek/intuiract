# TGDP topic-template review

## Scope and snapshot

Reviewed the [TGDP templates repository](https://gitlab.com/tgdp/templates)
at commit
[`1677459a919208d3bc14e91466d24760e767ecc2`](https://gitlab.com/tgdp/templates/-/commit/1677459a919208d3bc14e91466d24760e767ecc2).
The inventory below describes that snapshot; check the upstream repository
before relying on it as current guidance.

TGDP describes a template pack as potentially including a Markdown template,
guide, process, resources, and example. The exact files differ by pattern.
Concept, Reference, and Troubleshooting each have several supporting files;
the How-to folder has a guide and template in the reviewed snapshot.

## Findings

| TGDP pattern | Editorial value for this User Guide |
|---|---|
| Concept | Prompts for defining a subject and supplying useful context, background, or relationships. TGDP's Concept process relates its terminology to Diátaxis Explanation. Use only the context needed by the page's reader. |
| How-to | Focuses on a reader goal, relevant prerequisites, and tested actions. It is the closest TGDP form to task-oriented product help. Its standalone focus on a goal should not prevent a combined User Guide page from retaining directly relevant explanation, reference, or recovery material. |
| Reference | Encourages factual, concise, consultable information that reflects the product's structure. Use it for labels, options, settings, and constraints; avoid burying facts in procedural prose. |
| Troubleshooting | Organizes help around recognizable symptoms, supported causes, recovery or workarounds, and a way to confirm success. Do not present uncertain causes as facts; verify remedies and involve support expertise where appropriate. |

These are source-derived editorial observations, not rules to copy wholesale.
The child patterns in `templates/user-guide/editorial-patterns/` are concise
original prompts for the active User Guide model.

## Terminology and fit

- Diátaxis names four forms: Tutorial, How-to, Reference, and Explanation.
  TGDP's Concept is related to Explanation; the names are not a reason to
  mandate either label in an Intuiract page.
- TGDP calls its task-oriented form How-to. "Task" is a useful description of
  the reader's goal here, not a separate required type.
- Troubleshooting is a TGDP template family, not a fifth Diátaxis form. A
  troubleshooting passage may be problem-oriented action guidance, factual
  reference, or a mixture depending on what the reader needs.
- Tutorials are a Diátaxis form, but this request does not add a separate
  tutorial child template. If a future User Guide needs a guided learning
  experience, consult the official [Tutorials](https://diataxis.fr/tutorials/)
  guidance as another optional lens.

Therefore, keep one Markdown page as the current authoring unit. Use patterns
at page, section, or paragraph level and combine them when useful. They do not
create required labels, files, ordering, schema, or guide maps.

## Source and license notes

The TGDP repository's README identifies the project as MIT-0; its
[LICENSE](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/LICENSE)
is titled "MIT No Attribution." This package links to TGDP and summarizes its
approach in original language rather than reproducing its template text.

## Source files reviewed

All TGDP links below resolve to the reviewed commit:

- Concept: [guide](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/concept/guide_concept.md),
  [template](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/concept/template_concept.md),
  [process](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/concept/process_concept.md),
  [resources](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/concept/resources_concept.md),
  [example](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/concept/example_concept.md)
- How-to: [guide](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/how-to/guide_how-to.md),
  [template](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/how-to/template_how-to.md)
- Reference: [guide](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/reference/guide_reference.md),
  [template](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/reference/template_reference.md),
  [process](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/reference/process_reference.md),
  [resources](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/reference/resources_reference.md)
- Troubleshooting: [guide](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/troubleshooting/guide_troubleshooting.md),
  [template](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/troubleshooting/template_troubleshooting.md),
  [process](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/troubleshooting/process_troubleshooting.md),
  [resources](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/troubleshooting/resources_troubleshooting.md)
- Diátaxis: [Compass](https://diataxis.fr/compass/),
  [Explanation](https://diataxis.fr/explanation/),
  [How-to](https://diataxis.fr/how-to-guides/),
  [Reference](https://diataxis.fr/reference/),
  [Tutorials](https://diataxis.fr/tutorials/),
  [Tutorials and how-to guides](https://diataxis.fr/tutorials-how-to/),
  [How to use Diátaxis](https://diataxis.fr/how-to-use-diataxis/)
