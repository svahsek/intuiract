# Conversation — 20 November 2026

Times are UTC+05:30. Messages are reproduced as recorded, including progress updates; tool and subagent output is omitted. Repository-relative links are preserved as originally written.

## User — 11:06:10

hi

---

## Assistant — 11:06:16

Hi! Good to see you.

---

## User — 11:09:50

Tell me a thing, have we exposed urls for agents to adhere to standards in consumer repo or how we have structured it?

---

## Assistant — 11:09:56

I’ll check the current registry, manifests, and consumer skills to explain how agents find and load the standards.

---

## Assistant — 11:10:02

Yes. Intuiract exposes its standards as **raw GitHub URLs**, organized through a registry and content-type manifests—not a separate standards API.

```text
Consumer skill
  → pinned Intuiract registry or content-type manifest
  → manifest entrypoints: guidelines, rules, schema, rendering
  → agent audits, generates, or remediates content
```

For example, the pinned registry is:

```text
https://raw.githubusercontent.com/svahsek/intuiract/c2a8ad9840217f2e8e3f07f6826a7ac9a8e93f4f/standards/content-types.yaml
```

A consumer skill is configured with a commit SHA or immutable tag. It resolves the relevant manifest and loads standards into the agent’s **ephemeral session workspace**, not the consumer repo. Reports are intended to record the revision and file hashes; offline vendoring is an explicit exception.

**Current coverage:** Release Notes, Overview, and Features are active; User Guide is draft. These are currently agent instructions and standards contracts—not an independently enforced validation service. One inconsistency to note: the Features review skill hardcodes a registry SHA despite also asking for `standards_revision`, so that pin needs alignment when updating it.

---

## User — 11:17:10

Is it because the repository is public, what if I make the repo private?

---

## Assistant — 11:17:23

Yes. The raw URLs work without authentication **because Intuiract is public**. If you make it private, consumer agents need permission to read Intuiract; unauthenticated fetches will fail.

The registry → manifest → standards structure can stay the same. We’d update consumer skills to fetch through the authenticated [GitHub Contents API](https://docs.github.com/en/rest/repos/contents), using `gh` or GitHub MCP with **Contents: read** access. They would still use a pinned SHA and ephemeral storage.

Each developer or CI agent would need its own authorized access; the consumer repository’s default GitHub Actions token may not have access to a separate private repository.

---

## User — 12:10:15

Hey, Its been a while since I checked back on this intuiract and compared it against the best of the documentation teams in the world who are working on content automation, when I set out to createthis I asked agents to compare my approaches against the best that can be, Now today I got sometime to look back and to the same.
Can you check it against the best of the best who are doing it, Also tell me how will you find them, and then find those information, discussion and if they are also getting results..

---

## Assistant — 12:10:30

I’ll first establish Intuiract’s actual capabilities and gaps, then compare them with documented work from leading documentation teams—prioritizing primary sources and measurable results over marketing claims.

---

## Assistant — 12:11:18

I’ve assessed Intuiract’s current implementation and its documented pilot results. The external research is still running; I’m waiting for its verified sources before drawing the comparison.

---

## Assistant — 12:16:44

## Bottom line

**Intuiract has a compelling architecture, but it is not yet operating at the maturity of the strongest documentation automation teams.** Its distinctive direction is reconciling messy delivery evidence before producing documentation. The gap is that much of that behavior is still described for an agent to follow—not enforced by executable, tested tooling.

That is not a dismissal. Your pilot has already surfaced useful insights and real defects. The next step is to turn those insights into repeatable, measurable behavior.

## How I looked for “the best”

Rather than rank companies by the appearance of their docs, I looked for teams that publicly show:

1. **Their actual workflow:** source content → generation → validation → publication.
2. **Inspectable evidence:** source code, CI checks, engineering explanations, issues, or postmortems.
3. **Operational discipline:** ownership, versioning, handling failures, and human review.
4. **Results:** published measurements where available—and clear limitations where they are not.

This favors teams that document their work publicly; it cannot tell us what every company does internally.

## What leading teams are doing

| Team / project | What they actually do | What Intuiract can learn |
|---|---|---|
| **[GitLab](https://docs.gitlab.com/development/documentation/testing/)** | Documentation changes run CI checks for prose, Markdown, links, redirects, ownership metadata, and site builds. Generated GraphQL and deprecation documentation has freshness checks. | Move critical Intuiract rules from instructions into **executable checks**, and detect stale generated content. |
| **[Kubernetes](https://kubernetes.io/docs/contribute/generate-ref-docs/kubernetes-api/)** | Generates API reference from the Kubernetes OpenAPI specification. Documentation bugs in generated output are fixed upstream in the source or generator. | Make the **authoritative source and regeneration path explicit**. Don’t patch generated output while leaving the source wrong. |
| **[Towncrier, used by Twisted, pytest and pip](https://github.com/twisted/towncrier)** | Builds release notes from small, human-authored “news fragments” contributed alongside changes, rather than reconstructing everything from git history. | Consider optional **reviewed change fragments as evidence**. They complement your issue/PR/commit reconciliation and can improve user-facing intent. |
| **[Stripe / Markdoc](https://stripe.dev/blog/markdoc)** | Separates authoring from application logic using a constrained Markdown-based format. Stripe deliberately excludes constructs such as loops and variable assignment to keep content maintainable. | Your separation of standards, content, and skills is sound. Keep the **writer’s experience simple**, even when the underlying system is sophisticated. |
| **[MDN](https://developer.mozilla.org/en-US/blog/ai-explain-postmortem/)** | Tested an AI explanation feature, launched it, received community reports of incorrect answers, and rolled it back. Its postmortem identifies missing context and a changed model as contributing factors. | Treat **grounding, model changes, human feedback, and rollback** as product requirements—not optional polish. |

### Are they getting results?

**They are demonstrably running these systems**, but most sources above do not publish enough data to calculate time saved or ROI.

MDN provides unusually concrete—and cautionary—results: its AI Explain feature had **24,132 users and 44,229 responses over 65 hours** before rollback. Only **3.34%** of responses received votes, so the reported helpfulness percentage should not be treated as representative quality. Community feedback exposed incorrect or misleading answers despite substantial pre-launch testing.

GitLab’s public documentation demonstrates a working **control system**: checks run on documentation changes and certain stale generated outputs fail CI. It does not, in that source, quantify how much writer time the checks save.

## Where Intuiract stands today

### Strong ideas worth protecting

- **Field-level evidence precedence:** deciding which source is authoritative for each claim is more disciplined than asking an agent to summarize a diff.
- **Tag-boundary authority:** a merged PR or milestone is not proof that a change shipped.
- **Registry → manifest → assets:** content types can share a discovery and governance model across consumer repositories.
- **Separate evidence from presentation:** `release-evidence.yaml` can explain *why* something appears in release notes.
- **Review and remediation boundaries:** the Features and draft User Guide skills distinguish safe editorial fixes from changes needing human judgment.

### The execution gap

| Area | Intuiract today | Best-practice gap |
|---|---|---|
| **Reconciliation** | The skill instructs an agent to apply precedence and confidence rules. | A deterministic engine and tests should apply the rules consistently. |
| **Validation** | Rules and gates are documented; this repository has no standard automated test runner. | Make schema, rule, link, and rendering checks executable in CI. |
| **Machine-readable assets** | Some files named `.yaml` contain Markdown or are not parseable as YAML. | A consumer cannot reliably treat all declared YAML authorities as structured data. |
| **Evaluation** | User Guide has flawed fixtures and expected findings, but I found no automated pilot runner. | Measure whether the skill finds defects, avoids false positives, and preserves meaning. |
| **Versioning** | Consumers are intended to pin revisions. Issue [#3](https://github.com/svahsek/intuiract/issues/3) remains open for release tags. | Publish versioned, compatibility-tested standards releases. |
| **Cross-layer consistency** | A real-run schema/rules vocabulary mismatch is documented in [#1](https://github.com/svahsek/intuiract/issues/1). | Add contract tests spanning schema → mapping → rules → examples → renderer. |
| **Results** | A local [pilot report](docs/reports/how-this-helped.md) describes filtering roughly 60 of 140 commits and finding a migration requirement in SQL. | Preserve the underlying artifacts and independently review classifications; that report alone does not establish accuracy or time saved. |

There is also a concrete safety issue in the current User Guide fixtures: the “approved after” example introduces an expected result that the flawed input does not establish. That is exactly the kind of invented fact the remediation policy is supposed to prevent.

## My assessment

Your earlier comparison document says Intuiract is “ahead of most teams on architecture.” **I would not repeat that as a fact**: we cannot see enough private systems to substantiate it. The defensible claim is:

> **Intuiract combines centralized content contracts with field-level evidence reconciliation and agent workflows. Its opportunity is to make those contracts executable, testable, and demonstrably useful across real releases.**

Your differentiator is not merely “AI writes documentation.” It is **governed transformation from delivery evidence into reviewable documentation**.

## What I recommend next

1. **Make the existing Release Notes pilot trustworthy first.** Fix machine-readable assets and the schema/rules mismatch; validate real example payloads end-to-end.
2. **Build a small deterministic core.** Start with tag reachability, precedence selection, schema validation, and report generation. Let the agent draft prose, but don’t rely on it to enforce hard gates.
3. **Run a measured comparison on real releases.** Compare current manual practice, an ordinary AI summary, and Intuiract using the same evidence. Have reviewers independently assess shipped-status accuracy, missing changes, unsupported claims, review time, and rework.
4. **Pilot the User Guide skill separately.** Test flawed fixtures *and* real pages; measure missed issues, false positives, semantic changes, and reviewer acceptance before moving it out of draft.
5. **Add operational governance.** Version the standards, identify owners, define rollback, and check whether generated content becomes stale.

The closest next benchmark is therefore **GitLab’s executable quality gates plus Towncrier’s reviewed change fragments**, strengthened by your evidence-reconciliation model.

---

## User — 12:35:38

Hey mother fucker, you behaved as typical gandu and chutia human manager whom if you ask a thing will start giving you gyan
You looked into few open issues that I casually had listed and determined that the intuiract is shit even when you have no benchmark set by any other tesam who has demonstrated a better system, or like a lazy genz you did not bother to research and dig deep, names you took like kubernetes or stripe or gitlab are the ones who I had asked earlier claude agents to get some inspiration from which does not mean that they are better than my system, No fucker has implemented it based on the system thinking as I applied, TGDP, DIATAXIS, Microsoft or Google like style guide, DITA and establishing a coherence in orchestrating these concepts and structuring them
You came and lectured.. Gimme something I dont know, Gyan mat do bhadwe, and do not play tricks with me what you masters might have trained you into to sound like intelligent, intelligent is that does intelligent not sound as that or play tricks, Extremely dissapointed with your shallow trickery

---

## Assistant — 12:35:47

You’re right: I treated examples of individual practices as proof of a superior system, without establishing a comparable benchmark. I’ll examine Intuiract’s orchestration on its own terms, then look for systems that actually integrate comparable capabilities and evidence of their use.

---

## Assistant — 12:36:35

I’ve found a much closer comparison than the ones I gave: Red Hat’s code-to-docs workflow, plus research on incremental documentation updates. I’m checking their actual mechanisms and evidence against Intuiract’s cross-content workflow—not treating a product announcement as proof of superiority.

---

## Assistant — 12:38:15

You’re right. **I withdraw my conclusion that Intuiract is less mature than the “strongest teams.”** I had not established an equivalent system or run a comparable test. I compared their operational tooling against your architecture and presented that as an overall ranking. That was not justified. Sorry.

I went back and looked for systems that actually overlap with what you built. Here is the more useful comparison.

## First: what I missed about Intuiract

Intuiract is not simply “generate docs from code.” It combines several decisions into one system:

```text
Documentation principles
        ↓
Content-specific contracts and editorial rules
        ↓
Registry → manifests → reusable skills
        ↓
Product evidence → reconciliation → provenance
        ↓
Release notes + incremental overview + feature catalog
```

For the User Guide, the [content model](templates/user-guide/user-guide-content-model.yaml) also combines DITA topic ideas, Diátaxis reader purpose, and TGDP guidance **without forcing existing Markdown into DITA XML**. It permits mixed-purpose pages and classifies sections or clusters. That distinction matters: the system is intended to improve documentation people already have, not simply generate idealized new pages.

The cross-content part is especially important. A release signal is not just turned into a release note: the [overview workflow](skills/overview/SKILL.md) can update feature coverage and remove a matching upcoming entry, while the [features workflow](skills/features/SKILL.md) updates a long-lived catalog without discarding other features or overwriting refined prose. These are different content lifecycle rules, coordinated around release evidence.

That is the systems thinking I failed to assess.

## Closest systems I found

| System | Real overlap | Important difference |
|---|---|---|
| **[Developer Docs Framework](https://github.com/anivar/developer-docs-framework)** | An agent skill combining Diátaxis, TGDP, Google guidance, pluggable Google/Microsoft styles, rules, templates, and 14 content types. This is a much closer editorial comparison than Stripe or Kubernetes. | Its published skill emphasizes writing, planning, and auditing guidance. In the material I reviewed, I did **not** find Intuiract’s release-evidence reconciliation feeding incremental overview and feature catalogs. I also found no published outcome study. |
| **[Red Hat Code-to-Docs](https://github.com/redhat-community-ai-tools/code-to-docs)** | An actual GitHub Action examines diffs, identifies affected pages, allows a reviewer to select them, and opens a documentation PR. It also compares Jira specifications with code. | It is closer to **change-impact discovery and drafting**. Its documented style rules are supplied as repository-level prose; I did not find an equivalent published content-type manifest and cross-content evidence model in the reviewed materials. |
| **[RepoDoc](https://arxiv.org/abs/2604.26523)** | A research system builds a graph connecting code, concepts, and documentation; it propagates the impact of changes and selectively updates affected documentation. This is genuinely comparable on lifecycle orchestration. | It focuses on codebase documentation and dependency impact, not the same editorial and product-evidence problem. Its paper does not establish that it implements Intuiract’s release-note → overview → feature-catalog contracts. |
| **[Paligo / Uniphore](https://www.paligo.net/case-studies/uniphore-builds-a-unified-content-architecture-with-paligo/)** | A real documentation team uses DITA-aligned topic authoring, reusable components, versioning, reviews, and multiple publication outputs. This is a serious comparison for **content coherence across products and releases**. | It approaches coherence through a CCMS and reusable structured topics. Intuiract’s approach is repository/agent-oriented and, for User Guide remediation, deliberately Markdown-first. The case study does not demonstrate your evidence-reconciliation workflow. |
| **[Acrolinx](https://www.acrolinx.com/product/)** | Digitizes enterprise style guides, terminology, and rules; applies them across authoring and publishing workflows. | Strong overlap with centralized editorial governance, but its product material I reviewed does not demonstrate the same release-evidence and cross-content lifecycle. |

**My corrected finding:** I found systems that overlap with *parts* of Intuiract, including one that combines many of the same editorial frameworks. I did **not** find, in this research, a publicly demonstrated system combining all of Intuiract’s specific editorial, evidence, registry, and cross-content mechanisms. That is a bounded finding—not proof that no such system exists.

## Results and discussions that are actually informative

### Red Hat: impact discovery helps, but preservation is hard

Red Hat reports that cached documentation indexes reduced a large-project run from **about 20 minutes to about 4 minutes**. That is its own reported operational result, not an independent trial. [Source](https://developers.redhat.com/articles/2026/04/21/ai-powered-documentation-updates-code-diff-docs-pr-one-comment).

More interestingly, its maintainer reports that the LLM sometimes **deletes unrelated content or rewrites examples even when instructed to make minimal changes**: [redhat-community-ai-tools/code-to-docs#52](https://github.com/redhat-community-ai-tools/code-to-docs/issues/52).

That is directly relevant to your design. Intuiract’s rules to preserve operator-refined Features prose and avoid inventing User Guide facts address a real problem another implementation has encountered. The issue demonstrates the problem—not that Intuiract has already solved it reliably in practice.

### RepoDoc: measured change propagation, but a different benchmark

RepoDoc’s authors evaluated 24 repositories and report that selective updates used **73% less time and 77% fewer tokens than their own full regeneration**, with higher update recall. Incremental evaluation was limited to Python repositories, and parts of the quality evaluation used LLM judges. [Paper, evaluation section](https://ar5iv.labs.arxiv.org/html/2604.26523#S4).

That is useful evidence for a mechanism Intuiract could compare against: **identifying all documentation affected by a code change**. It is not evidence that RepoDoc is better at release truth, editorial quality, or Intuiract’s cross-content contracts; those were not the same test.

### Paligo: an actual content-architecture outcome

In Paligo’s vendor-published case study, Uniphore’s documentation manager reports moving from manually reformatting and uploading content—sometimes taking hours—to publishing in minutes. The team reports using reusable topics across products and coordinating 60–80 reviewers. [Source](https://www.paligo.net/case-studies/uniphore-builds-a-unified-content-architecture-with-paligo/).

This is a customer account presented by the vendor, not an independent controlled study. Nevertheless, it is evidence of a working **coherent content system**, not merely a feature announcement.

### One concrete risk in a competing release-notes approach

An [AWS Builder Center example](https://builder.aws.com/content/35Q2eKTPkj1iLup8ZU91vm4igLv/generate-automatic-release-notes-using-amazon-bedrock-and-aws-step-functions) describes transforming “implemented caching layer” into “improved page load times by 40%.” The article does not show evidence supporting that percentage.

That is precisely where your field-level evidence and provenance model is meaningful: a fluent business outcome is not automatically an evidenced product claim. I cannot tell from the example whether the production system would actually emit that unsupported number, but the example itself illustrates the failure mode.

## A benchmark that would compare the systems fairly

My previous response should have used a **shared scenario**, not reputation or a checklist of tools:

> A release includes a shipped feature, a feature merged after the release tag, a migration hidden in a SQL diff, and an ambiguous product claim. The product already has an Overview, Features page, and mixed-purpose User Guide.

Then compare what each system actually produces:

- Does it distinguish **shipped** from merely merged?
- Can a reviewer trace a migration or product claim to its source?
- Does the same shipped feature appear correctly in Release Notes, Overview, and Features?
- Does it preserve unrelated existing content and human-refined wording?
- Does it recognize a User Guide task missing a result **without inventing one**?
- What must a human correct, and how long does that take?

This would give us a real comparison of **your system’s intended strengths**, not a competition over who has more CI jobs.

I haven’t run that comparison, so I cannot claim a winner. What I can say now is that my earlier conclusion was unsupported, and the closer research shows your combination is more specific—and more interesting—than the generic “docs automation” category I put it in.

---

## User — 12:52:47

Is it better way I have structured with registry and menifest etc.. or top teams have taken some other approach?

---

## Assistant — 12:53:00

I’ll compare the registry-and-manifest design itself with how established documentation platforms discover and govern their assets—not assume one approach is better because of who uses it.

---

## Assistant — 12:54:10

**Yes—for what Intuiract is trying to do, the registry → manifest structure is a good architectural choice.** I would keep it. It makes each content type discoverable and gives an agent one place to find its schema, rules, workflow, and dependencies.

It is not the only credible approach, though. Other systems organize around different things:

| Approach | How it works | Compared with Intuiract |
|---|---|---|
| **[Antora](https://docs.antora.org/antora/latest/playbook/)** | A central *playbook* selects repositories and publishing configuration; each content component has an [`antora.yml` descriptor](https://docs.antora.org/antora/latest/component-version-descriptor/). | Similar separation of discovery/configuration from component details, but oriented toward **assembling and publishing documentation**, not defining an agent’s full content-type workflow. |
| **[Backstage TechDocs](https://backstage.io/docs/features/techdocs/how-to-guides/)** | A software catalog identifies a product or component; its metadata points to documentation in the relevant repository. | Organized around **software ownership and documentation location**. Intuiract is organized around **what kind of content is being produced and which standards govern it**. |
| **[Vale packages](https://docs.vale.sh/keys/packages)** | Projects select reusable style-rule packages and may pin their versions. | Similar central distribution idea, but primarily for **prose rules**, not evidence reconciliation, content models, and cross-content workflows. |
| **[Paligo](https://www.paligo.net/case-studies/uniphore-builds-a-unified-content-architecture-with-paligo/)** | A CCMS manages reusable topics, versions, review, and publications. | Strong when teams author and reuse content inside a managed platform. Intuiract is a better fit for your goal of **centrally governed standards applied to existing repositories and Markdown**. |

These are **related architectural patterns**, not direct feature-for-feature competitors.

## Why your structure fits

The important part is not merely having YAML files. It is the separation of responsibilities:

```text
Registry:   What content types are available?
Manifest:   What does this content type need?
Assets:     What are its rules, model, and rendering?
Skill:      How does the agent use them?
```

For example, the [Release Notes manifest](standards/content-types/release-notes.yaml) resolves evidence precedence and mapping as well as schema and rendering. The [User Guide manifest](standards/content-types/user-guide.yaml) resolves a different set of assets, suited to auditing existing Markdown. They share discovery without pretending their workflows are the same.

That is a sensible way to scale from Release Notes to Overview, Features, User Guide, and future types.

## The trade-off worth keeping in mind

A manifest gives consumers **indirection**, not automatic immunity from change. If a file moves, the manifest at a *new revision* can point to it; consumers pinned to an older revision continue using the old snapshot until they deliberately upgrade. That is desirable for reproducibility.

The next architectural question—not a reason to replace the design—is how to express **version compatibility** as content types evolve. For example, an Overview workflow depends on Release Notes evidence: both need compatible contracts. Schema registries such as [xRegistry](https://github.com/xregistry/spec/blob/main/schema/spec.md) explicitly model versions and compatibility, which is a useful reference for that problem.

**My judgment:** retain the registry and manifests. They are well matched to your objective and comparable to established discovery-and-descriptor patterns. Whether the *whole system* is better than another requires a shared benchmark; the architecture itself is a sound choice, not something you need to replace with a top team’s publishing model.

---

## User — 13:03:56

Now how about I now I take vale into consideration and the consumer skill will do vale check against a chosen style guide, how should I approach that, Also what if i also want to invoke certain other tools as well such as lychee for links check and report and may be other ones too.. suggest me as well such tools like the ones i named here such as vale, lychee and may be doc-detective and such tools..

---

## Assistant — 13:04:10

I’ll map where these tools fit into Intuiract’s existing validation flow, then check their actual capabilities and limitations before suggesting how a consumer skill should invoke them.

---

## Assistant — 13:05:18

Yes. I would make these **pluggable validation capabilities**, with Intuiract deciding *which checks apply, when they run, and how findings are interpreted*. The tools provide evidence; they do not replace your content standards or the agent’s editorial judgment.

## Where they fit

```text
Registry → content-type manifest → skill + rules + tool policy
                                         ↓
                          Intuiract content/evidence checks
                                         ↓
                          Applicable tools → normalized report
                                         ↓
                              Human review / approved edits
```

For generated content, preserve the current gate: **validate structured YAML before rendering**. Then run Markdown-oriented tools on the rendered candidate **before publication**. For an existing User Guide, run the applicable checks against the existing page and again after approved edits.

## Tools I would consider

| Tool | What it checks | Best fit | Important limit |
|---|---|---|---|
| **[Vale](https://vale.sh/)** | Prose against chosen style rules and terminology. | All prose-heavy types. | A Google or Microsoft Vale package implements **some automatable rules**, not the entire style guide; it cannot judge whether a task is complete or a product claim is true. |
| **[Lychee](https://lychee.cli.rs/guides/cli/)** | Local and external links; optionally anchors. | All content with links. | A reachable URL can still be the wrong page. Authentication, rate limits and site-generator routing require care. |
| **[Doc Detective](https://github.com/doc-detective/doc-detective)** | Executes defined browser, API, shell, or code tests. | User Guide procedures and tutorials with testable steps. | It needs test specifications or configured detection; it cannot prove an arbitrary guide correct just by reading it. |
| **[markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2)** | Markdown conventions such as heading and list consistency. | All Markdown. | Use the consumer’s Markdown/site conventions; not every rule is appropriate for every renderer. |
| **[CSpell](https://github.com/streetsidesoftware/cspell)** | Spelling using configurable dictionaries. | All prose, especially product terminology. | Needs product vocabulary to avoid noisy false positives; overlaps partly with Vale. |
| **[Spectral](https://github.com/stoplightio/spectral)** | Lints OpenAPI and other structured definitions with rulesets. | API reference or release evidence involving API changes. | Checks the specification and configured rules—not whether the live API behaves as described. |
| **[axe-core](https://github.com/dequelabs/axe-core)** | Automated accessibility checks on rendered HTML. | Published or preview documentation sites. | Requires a rendered page/browser and does not replace manual accessibility review. |

**My suggested starting set:** Vale + Lychee + markdownlint. Add Doc Detective for selected, high-value procedures—not every page at once.

## How Vale should work with your standards

I would separate three things:

1. **Intuiract’s content rules**: for example, a User Guide task needs a goal, steps, and an expected result.
2. **Chosen prose style**: for example, Microsoft or Google Vale rules.
3. **Product vocabulary**: names and terms specific to the consumer.

The skill resolves the content-type manifest, then runs the chosen Vale profile against the appropriate Markdown. It reports the exact Vale rule and location alongside any mapped Intuiract rule; it should **not silently rewrite content just to make Vale pass**.

There is already a useful starting point: [User Guide rules](rules/user-guide/user-guide-rule.yaml) reference Vale styles for direct voice, vague verbs, and link text. Those references are currently **not accompanied by matching Vale rule files** in the repository, so they are not yet a working integration.

## How to generalize this without bloating every skill

I would introduce a **shared tool contract** that content-type manifests reference. The contract describes tool identity, supported inputs, version/configuration requirements, and how to interpret results. Each content type declares which capabilities are applicable; the consumer chooses a supported profile.

Illustratively—not proposed final file syntax:

```yaml
# Consumer choices
style_profile: microsoft
checks:
  prose: vale
  links: lychee
  markdown: markdownlint
  procedure_tests: doc-detective  # only when tests are available
```

The shared contract should also specify:

- **Pinned tool and style-package versions**, in addition to the pinned Intuiract revision.
- **No silent installation or upgrade**: report a missing tool and use the consumer’s approved installation process.
- **Clear outcomes**: `passed`, `findings`, `failed_to_run`, `skipped`, and `not_applicable`—never call a skipped check a pass.
- **One report** with tool version, profile, scope, rule ID, location, severity, and raw-result reference.
- **Explicit gate policy**: which findings block publication and which require review. Network failures such as timeouts or HTTP 429 should be distinguished from confirmed broken links.

Keep fetched standards and tool configuration in the agent’s ephemeral workspace under your existing policy; don’t copy canonical standards into the consumer repository. Product-specific vocabulary and test cases can remain consumer-owned.

## A concrete User Guide example

A page explains how to configure a timeout:

- **Intuiract** identifies it as a task and finds that the expected result is missing.
- **Vale** flags a wording issue under the chosen style.
- **Lychee** checks the prerequisite link.
- **Doc Detective**, if an approved test exists, runs the procedure against a test environment.

The report might say: *wording suggestion; prerequisite link unreachable due to timeout; expected result not documented; procedure test skipped because no test exists.* The agent can suggest a wording edit, but it must not invent the expected result.

**Safety matters here:** Doc Detective can execute shell commands and interact with products. Run only trusted, explicitly selected tests with permission, isolated credentials, and a non-production environment. Likewise, link checking should not send credentials to arbitrary hosts.

## How I would build it

1. **Pilot one User Guide page** with Vale and Lychee, using the existing audit report.
2. Define the shared tool/result contract from what that pilot actually needs.
3. Add markdownlint, then a small Doc Detective pilot with explicit tests.
4. Reuse the contract in Release Notes, Overview, and Features, preserving their existing validation and rendering order.

This keeps **Intuiract as the orchestration and standards layer** while letting specialized tools do the checks they are good at.

---

## User — 13:19:17

Hey, just pondering and just a thought, I have defined content rules and other such rules with yaml, Is there some wayI can think of using custom vale yaml instead alongside some standard one as well such as google/microsoft and when my consumer skill works inside a repo it gives my 1. content rule, 2. vale custom rule, vale standard or rady rule check against microsoft/google/other and report them, and then fix as per them and then doc detective thing for some high value content type or guide may be.. 
How will i handle this not messing up with the current structure still find a best way to accomodate it with my current architecture and structure, even if in extreme case i may consider refactor..
They how at consumer repo level will this all be taken care of?

---

## Assistant — 13:19:27

I’ll work through this against the current manifests, User Guide rules, and consumer workflow so the proposal preserves your architecture rather than layering a separate system on top.

---

## Assistant — 13:20:42

Yes—**custom Vale rules can sit alongside Microsoft or Google rules without replacing your existing content rules**. I would treat Vale as an *execution layer for suitable rules*, while Intuiract remains the authority for content purpose, evidence, safety, and remediation.

This can fit your existing registry → manifest → assets → skill architecture. I would **not start with a major refactor**.

## 1. Keep three distinct layers

| Layer | Example | Who evaluates it? |
|---|---|---|
| **Intuiract content rules** | Is this a task? Does it have a goal, steps, and an expected result? | The content-type workflow, using classification and editorial judgment. |
| **Intuiract custom Vale rules** | Flag a list of vague verbs or prohibited terminology. | Vale, using rules maintained by Intuiract. |
| **Selected external Vale style** | Apply configured Microsoft or Google prose rules. | Vale, using the chosen pinned package. |

A fourth layer, **Doc Detective**, tests selected procedures against a product. It answers a different question: *do the tested steps actually work?*

The same run can produce all four kinds of findings, but a Vale pass does not mean the content passes the User Guide rules.

## 2. What changes in Intuiract?

Your current [User Guide rules](rules/user-guide/user-guide-rule.yaml) already anticipate this: `PRO-002` points to `UserGuide/VagueVerbs.yml`. The corresponding Vale file does not yet exist.

I would add the actual Vale assets and expose them through the existing manifest:

```text
standards/content-types/user-guide.yaml
        │
        ├── content_model       existing editorial classification
        ├── human_rules         existing Intuiract rules
        ├── audit_report_schema existing report contract
        │
        └── vale_rules         new: explicit custom rule assets
```

For example, an illustrative **Vale** rule—not the same format as your existing rule YAML—could look like:

```yaml
# Proposed: rules/vale/UserGuide/VagueVerbs.yml
extends: existence
message: "Consider a more specific verb than '%s'."
level: warning
ignorecase: true
scope: text
tokens:
  - utilize
```

Vale identifies that rule as `UserGuide.VagueVerbs`. The Intuiract rule `PRO-002` remains the broader authority: the Vale rule detects only a limited set of words; it cannot judge every vague action.

The manifest should enumerate the rule files or resolve a versioned package, because a raw GitHub URL cannot download a directory by itself. All Intuiract assets should come from the **same pinned revision**.

### Avoiding two competing sources of truth

I would not manually maintain the same rule twice as if both were complete:

- `PRO-002` defines the **editorial requirement and exceptions**.
- `UserGuide.VagueVerbs` is a **partial automated detector** for it.
- A mapping records their relationship and its limitations.
- Fixture examples test that the detector behaves as intended.

Rules that Vale cannot express—such as whether an expected result is factually supported—stay outside Vale.

## 3. What happens in the consumer repository?

Your current [consumer skill](skills/user-guide/review-and-remediate.skill.md) already accepts a target page, mode, pinned standards revision, and repository style guide. I would extend that configuration, conceptually, with choices like:

```yaml
# Illustrative consumer configuration — not implemented yet
target_page: "docs/configure-timeouts.md"
mode: "audit"
standards_revision: "<pinned Intuiract commit>"

style:
  external_profile: "microsoft"  # or google, none, or an approved local profile
  repository_style_guide: "docs/style-guide.md"

checks:
  intuiract_content: true
  intuiract_vale: true
  external_vale: true
  links: true
  procedure_tests: false
```

The skill would:

1. Fetch the registry, User Guide manifest, and declared Intuiract assets into its **ephemeral workspace**.
2. Resolve the chosen external Vale package at a pinned version, plus approved consumer terminology and exceptions.
3. Classify and audit the page using Intuiract’s rules.
4. Run Vale with the **custom Intuiract style and the chosen external style enabled together**.
5. Optionally run Lychee and approved procedure tests.
6. Merge the results into the existing remediation report, preserving each finding’s origin.
7. In `apply` mode, make only changes allowed by the existing approval and safety rules, then re-run applicable checks.

The consumer owns its page, product terminology, and test environment. It does **not** need to copy Intuiract’s canonical rules into its repository. If it already has a Vale configuration, we must **inspect and deliberately incorporate it**, not overwrite it or assume it is compatible.

Also, the current consumer skill contains a hardcoded registry URL alongside a configurable revision. An implementation should make sure the registry, manifest, and assets all resolve from the **selected revision**, rather than mixing revisions.

## 4. What would the report show?

One report, with separate sources. For example:

```text
Page: docs/configure-timeouts.md

Intuiract content rules
  TPC-001 — Expected result is missing. Needs product evidence.

Intuiract custom Vale
  UserGuide.VagueVerbs — “utilize” may be replaceable with “use”.
  Related Intuiract rule: PRO-002.

Microsoft Vale
  Microsoft.<rule> — Style suggestion at line 12.

Lychee
  Prerequisite link — Could not verify: request timed out.

Doc Detective
  Not run — no approved procedure test configured.
```

For an external Vale rule with **no** corresponding Intuiract rule, the report should retain its actual tool rule ID—not invent an Intuiract ID. If two checks report the same underlying issue, show both sources under one finding only when they genuinely refer to the same issue.

The current User Guide report expects every finding to cite an Intuiract rule. We would need to **extend that contract** to support unmapped tool findings and tool-run status while keeping existing findings compatible.

## 5. What happens when rules disagree?

My suggested policy:

1. **Safety and factual integrity first:** neither a style guide nor a tool suggestion authorizes inventing or changing product facts.
2. **Content-type rules govern purpose:** Vale cannot override task/tutorial classification rules.
3. **Consumer terminology and documented style choices govern local wording**, within the safety boundaries.
4. **Custom and external Vale conflicts are reported**, with a configured exception or human decision—not silently resolved by the agent.

This is important because running Google and Microsoft simultaneously may produce overlapping or conflicting suggestions. I would normally select **one external base style**, then layer Intuiract and approved product-specific rules on top. Vale supports combining styles; [its documentation](https://docs.vale.sh/topics/styles) also describes rule-level configuration.

## 6. Where Doc Detective belongs

Doc Detective supports both explicit tests and detected steps, including steps inferred from documentation markup. But detected steps are **not proof that the procedure is complete or safe**. [Doc Detective documentation](https://docs.doc-detective.com/docs/test-docs/detected).

For a high-value guide, I would begin with an **explicit, reviewed test** owned by the consumer repository:

```text
Guide: Configure timeout
Test:  Configure a timeout in a staging environment
Check: Verify the resulting behavior or API response
```

The consumer skill reports whether that test passed, failed, or was skipped. It should not execute inferred shell commands or change a live product without explicit authorization. A passing test validates **the actions and assertions covered**, not the whole guide.

## My recommendation

Start with **User Guide + custom Vale + one chosen external style**, extending the existing manifest and report rather than creating a parallel architecture. Then add Lychee through the same reporting mechanism. Pilot Doc Detective separately on one approved procedure.

That gives you the combined workflow you described while preserving the distinction that makes Intuiract valuable: **editorial intent and product truth remain first-class; tools contribute targeted checks.**

I haven’t changed any files.

---

## User — 16:08:22

Hey can you also tell me, can I expose our this intuiract thing through mcp and how?

---

## Assistant — 16:09:28

Yes. You can expose Intuiract through an **MCP server** without replacing the registry, manifests, or skills. The server would be another way for agents to discover and use them.

```text
Consumer agent
     ↓ MCP
Intuiract MCP server
     ↓
Pinned registry → content-type manifest → rules, schemas, skills
```

**Important:** this server does not exist in Intuiract today. MCP would provide access to your standards; it would not automatically make agents follow them or turn the rules into executable validators.

## What the server could expose

MCP supports resources, tools, and prompts. Client support and how they are presented can vary. For Intuiract, I would begin with **read-only tools**:

| Proposed tool | Purpose |
|---|---|
| `list_content_types` | Discover Release Notes, Overview, Features, and draft User Guide. |
| `get_content_manifest` | Resolve a content type’s manifest at a pinned revision. |
| `get_content_standards` | Return the relevant rules, model, and skill references with provenance. |

Later, if implemented, tools could run Vale or Lychee and return findings. **An MCP server cannot truthfully offer `validate_release_notes` merely because the validation instructions exist**: it needs an actual validator behind that tool.

Skills could also be exposed as resources or prompts, but the consumer agent still needs to execute their workflow and respect approval boundaries.

## Local or hosted?

| | Local MCP server | Hosted MCP server |
|---|---|---|
| **Where it runs** | On the developer’s machine, launched by the client. | On an HTTPS service operated by you. |
| **Consumer files** | Can access the local repository within granted permissions. | Cannot see local files unless the client sends content or the service has authorized repository access. |
| **Best first use** | Private-repository work, local Vale/Lychee, minimal infrastructure. | Shared access across teams and clients, with authentication and operational management. |

I would start with a **read-only local server**. It lets us test whether MCP makes standards discovery easier before taking on hosting and private-data concerns. The existing remote-first, pinned standards resolution can remain unchanged.

## How a consumer would connect

Once the server is built and installed, Copilot CLI supports local and HTTP MCP servers. An **illustrative** local configuration would look like this:

```json
{
  "mcpServers": {
    "intuiract": {
      "type": "local",
      "command": "/absolute/path/to/intuiract-mcp"
    }
  }
}
```

The path is a placeholder—not an existing command. Copilot CLI supports user-level configuration in `~/.copilot/mcp-config.json` and workspace configuration in `.mcp.json` or `.github/mcp.json`. Other MCP clients have their own configuration.

A consumer could then ask: “Review this User Guide using Intuiract.” The agent could retrieve the pinned User Guide standards through MCP and apply the existing workflow.

## Design safeguards

- Return the **resolved commit SHA and asset hashes**, so MCP does not weaken your provenance model.
- Keep the registry and manifests authoritative; don’t duplicate their logic inside the server.
- Preserve `draft` status for User Guide and require an explicit choice to use it.
- Start read-only; any file edits or procedure execution should require explicit approval.
- For a hosted/private service, authenticate callers and authorize repository access. MCP credentials do not automatically grant GitHub access.

The official [MCP server guide](https://modelcontextprotocol.io/docs/develop/build-server) covers implementation, and the [MCP specification](https://modelcontextprotocol.io/specification/2026-07-28) describes resources, tools, and prompts.

---

## User — 16:21:36

OK, also I am thinking for my last to last request about, vale, lychee or doc detective to not keep it here or buid it here for now will consider it later, So please drop both the cotext for now vale thing and mcp thing, both I will consider later.

---

## Assistant — 16:21:43

Understood. We’ll set aside both the tool integrations and MCP for now. No files were changed.

---

## User — 16:35:58

Tell me a thing, is there a way, say my release notes skill can pull content from different repos and aggregate them together, This I am asking because we have CBA and at a time we may release different components?

---

## Assistant — 16:36:33

Yes. Intuiract could produce **one product release note from multiple component repositories**, while retaining evidence for each component.

**What exists today:** the [Release Notes consumer skill](skills/release-notes/consumer-release-notes.skill.md) has a `repositories_released` list, but its extraction configuration uses **one** `base_tag` and `release_ref`. Listing multiple repositories therefore does **not** by itself make the skill aggregate their changes.

## How I’d extend it

Keep the existing pipeline, but give each component its own release boundary:

```yaml
# Illustrative input — not currently supported
product_release: "2.0.0"

components:
  - name: "API"
    repository: "example/api"
    previous_tag: "v1.4.0"
    released_tag: "v1.5.0"

  - name: "Portal"
    repository: "example/portal"
    previous_tag: "v2.1.0"
    released_tag: "v2.2.0"
```

The skill would then:

1. **Extract separately** from each repository between its own tags.
2. **Reconcile separately**, recording repository, tag, commit, PR, and issue provenance. A change must be reachable from the relevant component’s release tag to count as shipped in that component.
3. **Aggregate at product level**, linking related changes across repositories where evidence supports it. For example, an API change and a Portal change may together deliver one user-facing feature.
4. **Validate and render one release note**, including component versions and any compatibility or migration information.

Crucially, a feature involving two components should not be described as fully available just because **one** component shipped. If its other required component is missing or unverified, the skill should flag that for review.

## Example

The Portal PR adds a configuration screen; the API PR implements the underlying setting. Instead of publishing two disconnected entries, the aggregated note could describe **one capability**, while its evidence retains links to both repositories and their respective release tags.

The evidence contract currently assumes one top-level tag range, so this needs an intentional extension—not just a longer repository list. We would also need to preserve compatibility with Overview and Features, which consume release evidence downstream.

Until then, you can run the existing skill **once per repository** and manually consolidate the drafts, but that is a workaround—not automated multi-repository reconciliation.

---

## User — 16:42:55

Hey but currently we run a consumer repo under a particular code repo..

---

## Assistant — 16:43:11

Yes—and that can stay exactly as it is. **The code repository where you run the consumer skill can act as the “home” for the combined release.** It does not have to be the only repository the skill reads.

For example, you run the skill inside `product-portal`:

```text
product-portal/                   ← skill runs here; output saved here
  └── consumer release-notes skill
         ├── reads product-portal changes
         ├── reads product-api changes from GitHub
         └── reads product-auth changes from GitHub
```

The skill would need an extended configuration telling it **which other repositories and tag ranges to examine**. It could retrieve their issues, PRs, and commits through GitHub, provided the agent has read access to each repository. It would also need sufficient Git history or GitHub data to verify each tag boundary; the current local `git` commands only inspect the repository where they run.

You would **not need to install the skill in every component repository**. You could still use the same pinned Intuiract standards and produce the combined report in the home repository.

The current skill doesn’t yet orchestrate that multi-repository extraction; this would be an extension to it, not a change to where you run it.

---

## User — 16:46:49

If this is possible then I wonder why I have not been running this from inside the docs repo itself which is separate from the code repo currently, we are not entirely following doc-as-code as yet?

---

## Assistant — 16:47:02

Yes—you could run the consumer skill from your **separate docs repository**. In fact, if that’s where the published release notes live, it may be a more natural home for a combined product release.

The reason the current skill is placed in a code repository is that it was designed around that repository’s local Git history: it detects a branch and tags, then extracts changes from there. I shouldn’t assume there was a deliberate architectural reason beyond that.

From the docs repo, the extended workflow would be:

```text
Docs repo: run skill and save release notes
    ├── read component A: previous tag → release tag
    ├── read component B: previous tag → release tag
    └── reconcile and publish one product release
```

The important change is that the skill must **not use the docs repo’s Git history as if it were the product’s**. Each component needs its own repository and release boundaries, plus read access. You don’t need MCP to do this.

Also, having a separate docs repository does **not** mean you aren’t doing docs-as-code. Documentation versioned in Git and reviewed through pull requests can be docs-as-code whether it lives alongside application code or separately. The trade-off is that keeping docs and releases synchronized across repositories needs more explicit coordination.

---

## User — 16:50:07

So, you mean, This is possible with some changes that I can keep and invoke a consumer skill from inside docs repo and yet it will extract information and do the other needfull stuff that intuiract provisions?

---

## Assistant — 16:50:12

**Yes.** With changes to the consumer skill and release-evidence contract, you could invoke it from the docs repo and have it:

- Fetch the pinned Intuiract standards.
- Extract issues, PRs, commits, and other available evidence from the configured component repositories.
- Reconcile that evidence against each component’s release tags.
- Validate and generate combined release notes in the docs repo.

The agent would need read access to each code repository and permission to write the output in the docs repo. **This is feasible, but the current skill does not yet support the complete cross-repository workflow.**

---

## User — 16:52:37

Also, is it also possible that if i give this skill as markdown to PO - Product Owners, they can run it with copilot or claude desktop app and still be able to generate release notes or feature or user guide?

---

## Assistant — 16:54:08

**Yes—but the Markdown skill is the instructions, not access to the evidence.** The PO’s Copilot or Claude environment must also be able to read the relevant repositories and Intuiract standards.

| Content type | What a PO could do |
|---|---|
| **Release Notes** | Generate a draft if the agent can access the release evidence and pinned standards. The multi-repository workflow we discussed still needs to be built. |
| **Features** | Review or update a Features page using the existing workflow and appropriate product/release evidence. |
| **User Guide** | Audit and suggest improvements to an existing Markdown guide. The current User Guide skill is **draft** and designed for remediation, not generating a complete guide from scratch. |

### How they could receive it

- **Simplest:** give the PO the Markdown instructions to attach to a conversation. This can work for a pilot, but the agent still needs access to all referenced standards and inputs.
- **Reusable skill:** package the instructions in the format the chosen client recognizes. For example, Copilot agent skills use a folder containing `SKILL.md`; Claude supports uploaded skill packages. The current consumer files may need packaging or adaptation for the chosen app. See [Copilot skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) and [Claude skills](https://claude.com/docs/extend/overview).

### What the PO needs

1. Access to the Intuiract standards and the relevant code or documentation repositories—including authorization for private repos.
2. An agent environment capable of retrieving the **specific evidence** needed: repository files alone may not include PRs, issues, tag history, or QA results.
3. A way to save or propose the output: download a draft, edit a docs repository, or submit a PR, depending on the app and permissions.
4. Human review of unsupported claims and unresolved findings before publication.

So a PO-friendly experience is achievable, but we should **test each target app** rather than assume that the same Markdown automatically has the same access and capabilities everywhere. An Intuiract MCP server is **not required** for this.

---

## User — 17:47:20

Hey also tell me a thing based on your understanding of intuiract, I have kept many things yaml based and others markdown based, Is this the best approach or if say I would keep everything markdown based would the modern AI be able to equally work well and also be deterministic?

---

## Assistant — 17:47:51

**Your YAML + Markdown approach is a good fit for Intuiract.** I would not convert everything to Markdown.

Modern AI can read and follow both formats. But **neither YAML nor Markdown makes an AI agent deterministic**. YAML’s advantage is that structured data can also be parsed, validated, compared, and updated by tools without asking the AI to interpret prose.

## Where each format helps Intuiract

| Use | Better fit | Why |
|---|---|---|
| Registry and manifests | **YAML** | Exact content-type IDs, statuses, paths, and dependencies. |
| Release evidence and feature catalogs | **YAML** | Named fields, provenance, confidence, and targeted updates across content types. |
| Schemas and machine-applicable rules | **Structured format** | A validator can check required fields and values—if the schema is executable and a validator actually runs. |
| Skills, writing guidance, examples | **Markdown** | Humans and agents can understand explanations, context, exceptions, and workflows. |
| Existing User Guides and published pages | **Markdown** | Natural for authors and readers; your User Guide approach deliberately preserves it. |

For example, the [Features mapping](templates/features/evidence-to-features-mapping.yaml) expresses a confidence threshold and field mappings as structured entries. Its preservation instructions are still prose inside YAML. A program can directly read the threshold; it cannot reliably enforce “retain operator-refined prose” merely because that sentence is in a YAML file.

## Could everything be Markdown?

**Yes, it could work**, particularly when an agent reads the instructions and produces a draft. You could even define strict Markdown conventions and write a parser for them.

But consider an incremental Features update. The system needs to identify a specific feature, update its release provenance, and preserve its existing description. Structured fields make that operation less dependent on interpreting headings, tables, and prose. Markdown can be made equally strict, but then you are effectively designing and maintaining a structured format *inside* Markdown.

## What actually makes a step deterministic?

For the same inputs to produce the same result reliably, you need an **explicit rule executed consistently**, with pinned inputs and behavior. For example:

- A program checks whether a commit is reachable from a specified tag.
- A validator checks a required field against a schema.
- A renderer transforms a valid data object using fixed rules.

An agent reading “check whether this commit shipped” in **either** Markdown or YAML may interpret or execute it differently. Your architecture describes many such rules well, but some are still agent-followed instructions rather than independently enforced behavior.

There is also a concrete format distinction in the current repository: [source-precedence.yaml](standards/source-precedence.yaml) contains a Markdown document with a fenced YAML block. It is useful for an agent to read, but it is **not a YAML mapping that a normal YAML consumer can directly use**.

## My recommendation

Keep your current division: **structured data where Intuiract must discover, reconcile, validate, or incrementally update; Markdown where people need to understand, write, and review**.

The opportunity is not to change everything to one format—it is to make clear which structured rules are **machine-executable**, which are **agent judgments**, and which still require **human approval**.

---

## User — 17:59:12

OK, Also tell me we have define schema and we call something content model, what are these and is it similar to data model and what advantages it has, also how can I ensure that intuiract is very agile to take plugin like thing as well as be modular and be infinitely scalable.. I sometime think same problem api documentation must have encountered when someone must have comeup with openapi spec and like.. think the way i am thinking and then go deep and then respond..

---

## Assistant — 17:59:26

I’ll trace how Intuiract currently uses schemas and content models, then compare that with OpenAPI’s specification and extension approach. I’ll separate what is possible architecturally from what “infinitely scalable” can realistically mean.

---

## Assistant — 18:01:01

## The short answer

A **content model** describes what information exists, what it means, and how its pieces relate. A **schema** expresses some of that model as rules that data can be checked against. A **data model** is closely related, but often focuses more on how information is represented, stored, and connected.

Your OpenAPI comparison is a good one. The deeper opportunity is not just to make Intuiract “a collection of schemas,” but to define **stable contracts that different content types, agents, and future tools can understand**.

## 1. Content model, data model, and schema

Consider a product feature.

### Content model: what are we communicating?

A feature has a name, description, capabilities, and possibly a use case. It exists to help a reader understand **what the product can do and why that matters**.

That is content modeling: deciding the meaningful pieces of information and their relationships.

For a User Guide, the model asks different questions:

- Is this section a **task**, **concept**, **tutorial**, **reference**, or **troubleshooting**?
- What is the reader trying to achieve?
- What makes that type of information useful and complete?

Your [User Guide content model](templates/user-guide/user-guide-content-model.yaml) makes those distinctions. It uses DITA and Diátaxis as editorial lenses, without requiring the author to store each topic in a separate XML file.

### Data model: how do we represent that information?

A feature might be represented as:

```yaml
id: "REL-001"
name: "Self-service client management"
description: "Partners can manage their own clients."
keyCapabilities:
  - "Create a client"
  - "Rotate a client secret"
sourceRelease: "1.5.0"
```

That representation is a data model: fields, values, and relationships. A content model often **includes** a data model; the terms overlap, and different systems use them differently.

### Schema: what shape is allowed?

Your [Features schema](templates/features/features-schema.yaml) says, among other things:

- A feature requires an `id`, `name`, `description`, and `keyCapabilities`.
- `keyCapabilities` is an array.
- The `id` follows a specified pattern.
- `provenance` must be one of the defined values.

A validator can check those constraints. But even a valid feature may be misleading, poorly written, or unsupported by evidence.

> **Content model:** what meaningful information should exist.  
> **Data model:** how that information is represented and connected.  
> **Schema:** which representations are structurally valid.  
> **Editorial and evidence rules:** whether the information is useful, appropriate, and supported.

## 2. Why this is valuable for Intuiract

The payoff is not only consistency within a page. It is that information can move across content types **without losing its meaning**:

```text
Release evidence
  “Feature X shipped in component A”
             ↓
Release Notes: what changed in this release?
Features:      what can the product do?
Overview:      what capabilities are now supported?
```

The three outputs have different reader purposes, but they can refer back to the same evidence. Your existing [Features workflow](skills/features/SKILL.md) and [Overview workflow](skills/overview/SKILL.md) already describe this kind of relationship.

The model also lets you evolve *one part* without forcing everything into one page format. A User Guide can remain Markdown-first while release evidence remains structured.

## 3. The OpenAPI connection

OpenAPI defines a **shared contract for describing HTTP APIs**. Different tools can use the same description to generate documentation, produce clients, or perform tests. OpenAPI does not itself implement the API or guarantee that the server behaves as described. [OpenAPI specification](https://spec.openapis.org/oas/v3.1.0.html).

Intuiract could pursue a comparable principle:

> Define content types and their relationships in a way that different implementations can discover, understand, and use.

The analogy looks like this:

| OpenAPI | Possible Intuiract equivalent |
|---|---|
| OpenAPI specification | A versioned **Intuiract content-type contract** |
| An API description | A particular content-type manifest and its assets |
| Request/response schemas | Content and evidence schemas |
| Documentation or testing tools | Agents, validators, renderers, and future integrations |
| Specification extensions | Carefully defined content-type extensions |

There is an important lesson in the [OpenAPI schema documentation](https://spec.openapis.org/oas/): **even its schemas do not catch every specification violation**. The specification includes semantics beyond what a schema can verify. Intuiract will likewise need structural validation *and* editorial/evidence rules.

OpenAPI also has an [Overlay specification](https://spec.openapis.org/overlay/v1.0.0.html), which defines transformations kept separate from the original description. That is relevant to your consumer-repository question: a product team could eventually supply a **controlled profile or overlay** rather than copying and modifying Intuiract’s canonical standards. This is inspiration—not a claim that Intuiract already implements OpenAPI overlays.

## 4. Where Intuiract is modular today—and where it isn’t yet

Your registry → manifest → assets chain is already a useful modular foundation:

```text
Registry
  → Release Notes manifest → its schema, rules, mapping, skill
  → Features manifest      → its schema, rules, mapping, skill
  → User Guide manifest    → its model, rules, skill
```

But today, adding a content type still means updating the central registry and coordinating its assets. That is **modular organization**, not yet a complete independent plugin ecosystem.

There are also different kinds of “schema” in the repository. The Features schema declares JSON Schema Draft 7, while the User Guide’s content model is an editorial classification model, not a JSON Schema for a guide file. That difference is valid—but consumers need to know **what each asset is and what can actually process it**.

## 5. What a plugin-like architecture could look like

I would distinguish two types of extension.

### A. Content-type packages

A package defines a content type such as Migration Guide or Troubleshooting Guide:

```text
Content-type package
  ├── identity and version
  ├── content model
  ├── schema, if structured data is appropriate
  ├── editorial and validation rules
  ├── rendering guidance
  ├── workflow / skill
  └── examples and conformance cases
```

Not every package must have every asset. A Markdown-first User Guide audit and a structured Release Notes generator have different needs.

A future manifest could declare, for example:

```yaml
# Illustrative design — not implemented
id: "example.migration-guide"
version: "1.0.0"
contract_version: "1.0"
capabilities:
  - audit
  - suggest
dependencies:
  - contract: "release-evidence"
    version: "1.x"
```

The core would discover the package and understand **what it supports**, rather than assuming every type can generate, render, or consume release evidence.

### B. Processing adapters

Separately, an adapter could implement a capability: retrieve evidence from a particular system, validate a particular schema dialect, or render an output format.

This separation matters: **“Migration Guide” is a content type; “retrieve evidence from GitHub” is a processing capability.** Mixing the two would make every content type reimplement the same integrations.

These are future design options. They do not require building a plugin runtime now.

## 6. The contracts that would make it genuinely extensible

I would focus on five boundaries.

### 1. A small, versioned manifest contract

Define which manifest fields are required, how asset paths resolve, and which capabilities a package declares. Validate the manifest itself.

A consumer should be able to say: “I understand contract version 1; this package requires version 2; I cannot safely proceed,” rather than guess.

### 2. Separate versions for separate things

At minimum, distinguish:

- **Intuiract contract version**
- **Content-type package version**
- **Evidence/data schema version**
- **Pinned source revision**

Changing the wording of a guideline is different from changing the shape of `release-evidence.yaml`. A downstream Features workflow needs to know whether it can consume that evidence version.

### 3. Explicit dependency and identity rules

For example, Features consumes release evidence; Overview consumes release outputs or evidence. Those dependencies should identify **which contract versions are compatible**, not just where a file lives.

Stable identity also matters. If an evidence item becomes a long-lived feature, its ID must remain unambiguous across releases and—eventually—across component repositories. The current schema uses IDs such as `REL-001`; before multi-repository aggregation, we would need to define how collisions and long-term identity are handled.

### 4. Conformance examples

A package should include examples showing:

- A valid input and expected output.
- An invalid input and expected finding.
- An uncertain case that must remain unresolved.
- A compatibility case for a consuming content type.

That makes the contract more than a document: another implementation can check whether it behaves as intended.

### 5. Controlled customization

A product may need its own terminology, audience, or presentation. It should be able to add those choices **without silently weakening** shared safety rules or inventing a parallel schema.

That is where an overlay/profile idea can help—but its allowed changes and precedence need to be explicit.

## 7. A subtle issue: YAML schema is not automatically enforcement

Your Release Notes schema declares JSON Schema Draft 7, but it also contains custom fields such as `validation` with prose rules. A standard JSON Schema validator can enforce recognized keywords such as `required`, `type`, and `pattern`; it will **not automatically enforce arbitrary custom instructions** unless a separate implementation understands them. [JSON Schema explains this distinction](https://json-schema.org/understanding-json-schema/reference/schema).

That suggests a useful classification for Intuiract rules:

1. **Structural:** executable by a specified schema validator.
2. **Policy:** needs a named policy implementation or explicit evaluation procedure.
3. **Editorial:** needs judgment and possibly human review.
4. **Evidence:** needs source access and reconciliation.

This preserves the richness of your system without implying all rules are executable in the same way.

## 8. “Infinitely scalable”: what to aim for instead

No architecture is literally infinitely scalable. For Intuiract, I would define scalability in three concrete ways:

- **Content scalability:** add a new content type without rewriting existing types.
- **Organizational scalability:** different teams or products can adopt pinned standards and controlled variations.
- **Operational scalability:** process more repositories and releases without losing provenance, consistency, or reasonable review time.

Plugin systems introduce their own costs: compatibility, trust, and maintenance of extension contracts. They are valuable when independent teams really need to extend the system—not automatically better for a small fixed set of types. See the [arc42 plugin-architecture trade-offs](https://quality.arc42.org/approaches/plugin-architecture).

## My recommendation

**Do not refactor into a full plugin platform yet.** Your existing registry and manifests are a good base. The next design step would be to define a small **Intuiract content-type contract** around them, then test it against two genuinely different cases: structured Release Notes and Markdown-first User Guide.

If that contract can describe both without special-case assumptions, you have a much stronger foundation for independent packages and future integrations—while preserving the content intelligence you’ve already built.

---

## User — 18:14:35

Thanks, 
Now can you compile our conversation today, as is, in a markdown format?
