Intuiract is **not missing policy or domain-model ideas**. Many already exist. What is less explicit today is a **shared, consistently defined model of those ideas** and a clear separation between:

1. What Intuiract understands.
2. What Intuiract requires or recommends.
3. How a particular workflow or tool carries that out.

This distinction becomes increasingly important as you add content types, repositories, validators, and agent environments. But it does **not** mean you need to build a big framework or rewrite Intuiract.

## 1. What is a domain model?

The *domain* is the area of work your system understands. For Intuiract, that is not merely “Markdown files.” It includes documentation, product changes, evidence, validation, review, and publication.

A **domain model** describes the important concepts in that area and their relationships and rules.

For Intuiract, some concepts are already recognizable:

```text
Content type       Release Notes, Overview, Features, User Guide
Source             Issue, PR, commit, test result, existing page
Evidence           Information collected from a source
Claim              A statement proposed for documentation
Content artifact   Structured payload or Markdown document
Rule               An expectation or constraint
Finding            A detected issue or uncertainty
Review decision    A human’s decision about content or a finding
Validation run     An attempt to check an artifact
```

And the relationships matter:

```text
A claim is supported by evidence.
Evidence originates from one or more sources.
A validation run examines an artifact.
A run may produce findings.
A finding may require a review decision.
A content artifact is generated from structured content.
```

This is the **conceptual** meaning of domain model. In software engineering, the term can also refer to an implementation containing data and behavior, as in [Martin Fowler’s description](https://martinfowler.com/eaaCatalog/domainModel.html). Intuiract does not need to become an object-oriented application to benefit from clear domain concepts.

### Why does this matter?

Because a tool, a schema, an agent, and a human can all use the same word differently.

For example, consider **“passed”**:

- Does it mean Vale executed without finding errors?
- Does it mean CUE validated the YAML?
- Does it mean the evidence is sufficient?
- Does it mean a human approved the final Markdown?
- Does it mean the content is allowed to be published?

Those are different facts. A clearer domain model helps prevent them from being collapsed into one misleading “passed” label.

## 2. What is a policy?

A **policy** is an explicit decision rule: what should be allowed, required, blocked, or sent for review under particular circumstances.

In Intuiract, examples already include:

- A release tag boundary determines whether a change is included in a release; a milestone alone is advisory.
- Blocking structured-validation errors prevent Markdown rendering.
- A Features review skill should not invent or alter product claims without appropriate evidence and authorization.
- Consumer standards should be resolved from a pinned revision, with provenance recorded.

These are not just formatting preferences. They govern decisions.

A useful distinction is:

```text
Policy:     A required structured check must pass before rendering.
Mechanism:  Run a configured validator and inspect its result.
Tool:       CUE, another validator, or a future implementation.
```

The policy can survive a tool change. The tool is one way of carrying it out.

There can also be policies that require **human judgment**, not a program:

```text
Policy:     An unsupported product claim requires review.
Mechanism:  Put the claim and available evidence in a review report.
Decision:   An authorized reviewer confirms, revises, or rejects it.
```

So “policy” does **not** mean everything must become automatic, or that you need a policy engine.

## 3. What Intuiract already has

Here are concrete examples from the repository:

| Area | Existing asset | What it already expresses |
|---|---|---|
| Content types | [`standards/content-types.yaml`](../../standards/content-types.yaml) | A registry of Release Notes, Overview, Features, and User Guide. |
| Evidence model | [`release-evidence-contract-v1.md`](../course-correction/release-evidence-contract-v1.md) | Release items, sources, evidence, shipped information, confidence, and unresolved items. |
| Source policy | [`source-precedence.yaml`](../../standards/source-precedence.yaml) | Intended field-level precedence and conflict resolution. |
| Content structure | [`release-notes-schema.yaml`](../../templates/release-notes/release-notes-schema.yaml) | Required fields, types, and other constraints for the Release Notes payload. |
| Workflow | [`consumer-release-notes.skill.md`](../../skills/release-notes/consumer-release-notes.skill.md) | Instructions for extraction, validation, rendering, and outputs. |

So if I previously sounded as though Intuiract had **no** domain model or policy, that would have been inaccurate.

The User Guide is now an active content type in the canonical registry. Its
human-readable content model describes a flexible Markdown page; it does not
define a page schema or machine-enforced section structure.

A better statement is:

> **Intuiract has substantial domain concepts and policies, but they are distributed across multiple assets and are not yet all expressed or enforced as one consistent, tested contract.**

For example, we already found that some intended YAML authorities do not load as the expected structured data, and that Release Notes schema and workflow field names have drifted. Those are not reasons to abandon the model—they are reasons to make its boundaries clearer and test the contracts.

## 4. Domain model vs. content model vs. data model vs. schema

These terms overlap, which is why the discussion can become confusing.

| Term | Main question | Intuiract example |
|---|---|---|
| **Domain model** | What concepts and relationships does this system understand? | Evidence supports a claim; a validation run produces findings. |
| **Content model** | What kinds of content exist, and what are their purposes or structures? | A task aims to help a reader accomplish a goal; an overview describes a product. |
| **Data model** | How is information represented and related? | A release item has an ID, sources, shipped status, and confidence information. |
| **Schema** | What shape and constraints must a particular data representation follow? | `metadata.version` is a string matching the required version pattern. |
| **Policy** | What decisions or actions are required under particular conditions? | Do not render when a blocking structured check fails. |
| **Workflow** | In what order are actions performed? | Extract → reconcile → generate → validate → render. |

Each content type has its own purpose within Intuiract’s broader domain
understanding. The User Guide content model is an editorial contract for a
Markdown page, not a formal machine-enforced content model. A page may combine
different kinds of information around one reader goal.

And a schema is not the whole model. A schema may say that `shipped` is a Boolean, but it does not necessarily explain **what evidence justifies setting it to true**.

## 5. A concrete Intuiract example

Imagine a component has this information:

```text
Issue:     Feature planned for release 2.0
PR:        Feature merged
Git tag:   The merged change is not in the 2.0 release tag
```

### Domain concepts

We need to distinguish:

- A **planned feature**.
- A **merged change**.
- A **release boundary**.
- Evidence that a change is **included in a release**.

These must not all be treated as the same thing.

### Policy

For Release Notes, the intended policy is that the tag boundary is the authority for inclusion; the milestone is advisory.

### Mechanism

A workflow checks reachability against the relevant tag and records the sources it used.

### Result

The item must not be presented as shipped in release 2.0 merely because the issue was planned for it.

There is also a subtle case: if the tag does not exist or cannot be checked, **unknown is not the same as false**. The workflow should preserve that uncertainty and apply the appropriate review or blocking policy.

This is why the model and policy matter: they make the distinction understandable to both humans and implementations.

One existing clarification worth addressing in a future pass: the evidence contract’s summary table lists branch and milestone as fallbacks for shipped status, while the precedence material describes the milestone as advisory and the tag as authoritative. Those descriptions should be reconciled so they cannot be read as permitting a milestone alone to prove shipment.

## 6. How this connects to Vale and CUE

Your preferred architecture becomes clearer with these distinctions:

```text
DOMAIN
  What is an artifact, finding, validation run, or evidence item?

POLICY
  Which checks are required?
  What blocks rendering or publication?
  What requires human review?

WORKFLOW
  When does each check run?
  How are findings collected and addressed?

INTEGRATION
  How is a locally installed tool invoked?
  How is its output interpreted?

TOOLS
  CUE, Vale, or another independently installed tool
```

For example:

```text
CUE reports a structured-data problem
        ↓
The workflow records what was checked and what CUE reported
        ↓
Intuiract/project policy decides whether it blocks rendering
        ↓
The agent corrects it if safe, or requests review
```

And:

```text
Vale reports a prose warning
        ↓
The workflow records the tool, rule, location, and message
        ↓
Policy determines whether it is advisory or requires action
        ↓
The agent considers the suggestion without changing unsupported facts
```

Crucially:

- **A CUE success does not prove factual accuracy.**
- **A Vale success does not prove reader-task completeness.**
- **A tool failure is not the same thing as a content failure.**
- **A missing required tool is not a pass.**
- Replacing a tool requires checking what coverage changes; two tools are not automatically equivalent.

The individual tools remain separate. Their results participate in the workflow through explicit boundaries.

## 7. Why this matters more as Intuiract grows

### More content types

A Release Note and a User Guide are different, but both may have sources, findings, and review decisions. Shared concepts can reduce inconsistent reporting without forcing both content types into the same content structure.

For example, one User Guide page may explain a concept, show a task, define
relevant settings, and help recover from a related problem. Those distinctions
can guide clear writing without requiring separate files, formal topic types,
or a prescribed page structure.

### More repositories and components

Your CBA example needs precise meaning for:

- Product versus component.
- Repository versus documentation repository.
- Component release boundary versus product release.
- Included in a tag versus deployed or enabled for users.

Without those distinctions, a multi-repository report could be well formatted yet misstate availability.

### More tools

If Vale, CUE, or another tool returns results in a different format, the workflow needs a common way to understand:

- What was checked.
- Whether the tool actually ran.
- What it found.
- Which artifact and version the result refers to.
- What policy says to do next.

That does **not** mean all tool output must be forced into one oversimplified finding format. Keep the original reports too.

### More agents

Copilot, Claude, and other agents can all read instructions, but they may have different tools, permissions, and behavior. Clear contracts make it easier to test whether each environment respects the same intended boundaries.

They do not make AI output automatically deterministic.

## 8. What I would *not* recommend

I would not recommend, at this stage:

- Creating a huge universal model covering every imaginable documentation use case.
- Introducing a custom policy language or mandatory policy engine.
- Rewriting all content types around one abstract schema.
- Making CUE or Vale the source of Intuiract’s meaning.
- Treating every rule as fully automatable.
- Claiming all documentation teams or tools share the same semantics.
- Duplicating existing rules into a new “domain model” and allowing the copies to drift.

The model should explain and connect existing authorities—not become another competing source of truth.

## 9. A sensible path forward

I would build clarity around one real workflow first:

1. **Identify the shared concepts** needed for Release Notes: source, evidence item, release boundary, structured payload, validation run, finding, and review decision.
2. **Point each concept and rule to its existing authority**, rather than copying all rules into a new file.
3. **Clarify a few important invariants**, such as “unknown is not verified,” “blocking structured errors prevent rendering,” and “a report applies to the artifact version it checked.”
4. **Separate policy from tool output** for the proposed CUE and Vale checks.
5. **Test actual cases**, including missing tools, conflicting evidence, changed artifacts, and human edits.
6. Extend the shared concepts to Features, Overview, and User Guide **only where they genuinely fit**.

That can begin as a concise architecture and terminology clarification. It does not require implementing a new engine.

## My recommendation

**Yes, this is important for Intuiract’s future—but it should be developed incrementally.**

You already have many of the ingredients. The next step is not to invent an elaborate domain model; it is to make the existing concepts, policies, and responsibilities **explicit, consistent, and testable** around one complete workflow.

That gives you the agility you want: Intuiract can keep its identity and quality expectations even as the agents, consumer repositories, validators, and publishing tools change.
