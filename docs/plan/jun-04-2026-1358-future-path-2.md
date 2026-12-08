# Future Path 2: Multi-Output Documentation Pipeline

## The core principle

Don't chain release-driven content from `release-notes.md` when it can consume
the reconciled evidence directly. Features and API changes can be siblings to
Release Notes; Overview consumes resolved Release Notes output. User Guides
follow a separate, UI/SME-grounded topic-authoring path.

```
release-evidence.yaml  (canonical, normalized)
  ├── → release-notes generator     → release-notes.md      ✅ done
  ├── → features page generator     → features-page.md      ← next
  └── → api changes generator      → api-changelog.md      ← later
```

User Guides are not release-evidence siblings in this pipeline. They are
planned as Markdown topics grounded in verified UI and SME sources, assembled
into guide collections by a map. Release signals may route an existing topic
for review but are not enough to generate or rewrite it.

---

## What's missing (and in what order to build it)

### Step 1: Add a routing layer

Right now the pipeline stops at release notes. A step is needed after reconciliation that answers: **given this evidence batch, which content types need updating?**

Add a new file — `standards/content-type-routing.yaml` — that maps evidence field combinations to affected content types:

```yaml
routing_rules:
  features_page:
    condition: change_type == "feature" AND shipped == true
  api_reference:
    condition: api_change == true AND shipped == true
```

This keeps routing deterministic and standards-driven, consistent with the source precedence model.

### Step 2: Extend the evidence model

`standards/release-evidence-fields.yaml` needs two new boolean fields per item:

- `ui_change` — does this change affect a user-visible flow or screen?
- `api_change` — does this change add/modify/deprecate an API endpoint?

Populate these during reconciliation from authoritative signals, not guessed
from paths alone. A `ui_change` signal can nominate existing User Guide pages
for review, but it does not prove current UI behavior or generate guide content.

### Step 3: Build the features page as a full content type

`templates/features/` already has a template and guidelines. What's missing is the rest of the chain — same pattern as release-notes:

1. `standards/content-types/features.yaml` — manifest
2. `templates/features/features-schema.yaml` — schema
3. `templates/features/evidence-to-features-mapping.yaml` — which evidence fields map to which schema fields
4. `rules/features/` — validation rules
5. `skills/features/SKILL.md` — orchestration skill
6. Register in `standards/content-types.yaml`

The features page is the easiest to build first because the evidence signal is clean: `change_type == "feature" AND shipped == true`. No ambiguity.

### Step 4: Incubate the User Guide page approach

Develop this independently from the release-evidence pipeline. The proposed
model targets one Markdown page that can combine explanation,
instructions, reference details, and troubleshooting around a reader goal.
Develop the page template and UI-evidence guidance in the ignored incubator;
do not add a YAML guide map or formal schema for this workflow. Release signals
may help identify a page for review, but they are not a substitute for verified
UI or SME evidence. Revisit structured content modeling only if the publishing
tool or authoring workflow changes.

### Step 5: Dispatch skill

Once 2+ content type skills exist, add an orchestration skill — `skills/dispatch/SKILL.md` — that:

1. Loads `release-evidence.yaml`
2. Runs `standards/content-type-routing.yaml` to get the affected types list
3. Calls each applicable release-driven content type's skill in sequence
4. Reports what was generated and what needs manual review

---

## Practical next step

Before writing new release-driven skills: **open a real `release-evidence.yaml`
from the pilot run and manually tag each item with `ui_change` and
`api_change`**. That exercise will surface whether the evidence model supports
release-page routing. Treat `ui_change` only as a review signal for User Guide
topics, not as authorization to generate or rewrite them.

If the signal is there, the rest is replication of the release-notes pattern. If it's not, the gaps will point exactly to what needs adding in `standards/source-precedence.yaml` before building anything else.
