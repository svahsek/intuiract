# Software Product Documentation Portfolio

**Purpose:** A practical classification of the documentation to plan, produce,
and maintain when building a complex software product or platform.

**Audience:** Program and product owners, business analysts, architects,
designers, engineers, QA, security and operations teams, partners, support
teams, and technical communicators.

## 1. The organizing principle

Plan documentation around **who needs to make which decision or complete which
task at each stage of the product lifecycle**. Do not start with a list of
departments or a list of file names.

Documentation begins when the product is conceived and evolves as the product
does. Requirements, design decisions, interfaces, test evidence, deployment
guidance, and user help are connected outputs of product development—not a
writing phase that starts after coding.

The lifecycle below is iterative. Teams may revisit stages, produce some
artifacts continuously, or combine them. The artifact names are a broad
portfolio, not a requirement to create every document for every product.
Create an artifact when it helps an audience, manages a material risk, or
preserves an important decision.

## 2. Audience groups and what they need

| Audience | Main questions | Documentation they use |
|---|---|---|
| **Sponsors, program owners, and decision-makers** | Why build or adopt this? What outcomes, investment, dependencies, risks, and governance decisions are involved? | Vision, business case, product scope, roadmap, options analysis, risk register, architecture overview, adoption plan, status |
| **Evangelists, partnerships, and ecosystem teams** | Who is this for? What can it do? How do we explain and demonstrate it accurately? | Approved product brief, capability overview, use cases, demos, FAQs, adoption stories, limitations, roadmap statements |
| **Product managers and business analysts** | What problem and requirements are in scope? How will success and acceptance be judged? | Product requirements, user needs, personas, workflows, use cases, acceptance criteria, domain glossary, decision and traceability records |
| **Policy, legal, risk, and governance owners** | Which rules, roles, controls, obligations, and local decisions apply? | Policy and process documents, responsibility model, data governance, risk assessments, compliance mappings, exception and escalation procedures |
| **Users and service administrators** | How do I use, configure, or recover from the product? What choices and support are available? | User guides, task guides, onboarding, administration guides, privacy/help content, troubleshooting, accessibility guidance |
| **Solution and enterprise architects** | How does the product fit with existing systems and constraints? What are the trust, data, deployment, and integration boundaries? | Architecture description, context and deployment diagrams, design decisions, data flows, interface contracts, security and privacy design |
| **Developers and technical integrators** | How do I build, extend, configure, and integrate the product correctly? | Tutorials, local setup, developer/contributor guide, API and configuration reference, SDKs, samples, integration guides, migration notes |
| **QA, test automation, and assurance teams** | What must be tested, against which requirements and configurations, and what did testing establish? | Quality strategy, test plans, traceability matrix, test environments/data, execution reports, conformance and interoperability reports, known gaps |
| **Operations, SRE, and DevOps** | How is the product deployed, monitored, scaled, upgraded, backed up, and recovered? | Installation/deployment guide, operations handbook, configuration reference, monitoring and alerting, runbooks, disaster recovery, incident procedures |
| **Security and privacy specialists** | What assets, threats, data, controls, residual risks, and response procedures apply? | Threat model, security architecture, data-flow and privacy documents, hardening guide, vulnerability policy, security test evidence, advisory process |
| **Support and service teams** | How do we diagnose common problems, guide users, and escalate issues? | Troubleshooting, known issues, support boundaries, diagnostic procedures, incident communications, escalation runbooks |
| **Maintainers and open-source contributors** | How is the project organized, built, tested, reviewed, released, and extended? | Repository overview, contribution guide, development setup, architecture records, coding/testing standards, release process, maintainer policy |
| **Procurement and independent evaluators** | What is being supplied, supported, tested, and expected of the adopting organization? | Product and capability statements, requirements responses, deployment model, support lifecycle, security/assurance evidence, limitations |

One person may occupy several roles. A partner may be both evaluator and
integrator; an administrator may also operate the service. Organize navigation
by their task and role, not by their job title alone.

## 3. Documentation through the product lifecycle

The following matrix connects lifecycle stages to outputs, audiences, and
contributors. Inputs can be structured records, diagrams, tested examples,
reports, or prose. A technical communicator can curate the material without
requiring every contributor to write a finished document.

| Stage | Primary documentation and information products | Main audiences and contributors |
|---|---|---|
| **0. Initiation and direction** | Product vision and problem statement; business case and outcome measures; product charter and scope; stakeholder and audience map; ecosystem/context overview; feasibility and options analysis; initial risk/dependency register; roadmap assumptions | Sponsors and program owners, product leadership, architects, domain experts, research |
| **1. Discovery and requirements** | User and stakeholder research; user journeys and service blueprints; product requirements document (PRD); system/software requirements specification (SRS); functional and non-functional requirements; use cases and user stories; acceptance criteria; domain model and glossary; requirements traceability; external constraints and assumptions | Product owners, business analysts, users, policy/governance owners, architects, QA, security/privacy |
| **2. Experience and service design** | Information architecture; navigation/content model; interaction flows and wireframes; service and operational workflows; design system and component guidance; accessibility requirements; notification/error language; usability findings and design decisions | Product/design, users, service owners, developers, accessibility specialists, content designers |
| **3. Architecture and detailed design** | System architecture description; context/container/component and deployment views as needed; architecture decision records (ADRs); data model and schemas; API/protocol/interface specifications; integration contracts; sequence and state diagrams; threat model and trust boundaries; privacy/data-flow assessment; capacity, availability, and failure design | Architects, technical leads, API owners, security/privacy, operations, integrators, product |
| **4. Implementation and contribution** | Repository/module overview; local development setup; build and test instructions; contributor and code-review guide; code-level/API/configuration/CLI reference; schemas and generated references; extension/plugin guidance; examples and sample applications; implementation notes and change records | Developers, maintainers, integrators, technical writers, QA |
| **5. Verification and readiness** | Quality and test strategy; test plans and cases linked to requirements; test data and environment specifications; automated and manual test reports; security, performance, resilience, and accessibility results; conformance/interoperability reports; compatibility matrix; defect and known-limitations register; release-readiness evidence | QA, engineering, security/privacy, operations, product/release owners, evaluators |
| **6. Release and adoption** | Release notes and change notices; installation and deployment guides; configuration and integration guides; upgrade/migration guide; product/version compatibility and support matrix; administrator guide; user guide and task-based help; onboarding and training; adoption/rollout playbook; support model and known issues | Adopters, integrators, administrators, users, support, operations, product, release teams |
| **7. Operation and continuous improvement** | Operations handbook; monitoring and alerting; service objectives and capacity guidance; backup/restore and disaster-recovery procedures; operational runbooks; incident and problem-management procedures; troubleshooting and FAQ; security advisories and vulnerability response; post-incident reviews; feedback and roadmap updates | Operators/SRE, support, security, service owners, administrators, users, maintainers |
| **8. Change, deprecation, and retirement** | Deprecation and end-of-life policy; migration and replacement paths; support-window updates; data export/retention/deletion guidance; shutdown and decommission procedures; archive and successor information; final status and known residual risks | Product and program owners, operators, users, integrators, support, governance and legal owners |

### 3.1 What “from kickoff to user guide” means

The user guide is one late-visible outcome, not the whole documentation
programme. It depends on earlier knowledge:

```text
Product vision and outcomes
  -> user needs and requirements
  -> service and interaction design
  -> architecture, interfaces, and policies
  -> implementation and testable behavior
  -> test evidence and release scope
  -> deployment, integration, and user guidance
  -> operations, feedback, upgrades, and retirement
```

Keep traceability between these artifacts. A requirement should connect to
design and implementation decisions, relevant tests, release status, and the
user-facing instructions or limitations it affects.

## 4. Cross-cutting policy, process, and governance content

Some documentation is not specific to one lifecycle stage. Establish and
maintain it alongside product work:

| Cross-cutting area | Typical content |
|---|---|
| **Product governance** | Decision rights, scope/change control, roadmap status definitions, ownership, approval and exception handling |
| **Requirements and quality** | Requirement-writing policy, acceptance criteria, quality strategy, verification/validation responsibilities, traceability |
| **Architecture and engineering** | Architecture principles, ADR process, interface/versioning policy, coding and review standards, dependency policy |
| **Security and privacy** | Secure development process, threat-model policy, data classification and handling, vulnerability disclosure, incident response, retention rules |
| **Release and support** | Versioning, release approval, compatibility, support lifecycle, deprecation, end-of-life, customer communications |
| **Operations and service management** | Change management, access control, monitoring, incident/problem management, backup/recovery, escalation and service ownership |
| **Documentation governance** | Content ownership, review triggers, source-of-truth rules, terminology, accessibility, localization, publication and archival |
| **Compliance and assurance** | Applicable requirements, evidence mapping, assessment status, exclusions, risk acceptance and review dates |

Policies state decisions and responsibilities; procedures explain how to carry
them out. Keep product-neutral organizational policies separate from product
behavior and from local adopter policy. Legal, regulatory, and organizational
obligations must be approved by the appropriate authority.

## 5. Reusable information types

The portfolio contains many named artifacts, but most are built from a smaller
set of information types. Use the type that matches the reader's need:

| Information type | Purpose | Examples |
|---|---|---|
| **Concept / explanation** | Explain what something is, why it exists, and how it fits | Product concepts, architecture overview, domain model |
| **Tutorial** | Teach through a guided first experience | Build a first application, complete a sample integration |
| **Task / how-to** | Help a capable reader complete a concrete goal | Install, configure, deploy, upgrade, rotate credentials |
| **Reference** | Provide accurate facts to consult while working | API, CLI, configuration, schema, error-code reference |
| **Specification / contract** | Define required behavior, interfaces, requirements, or quality criteria | SRS, API contract, data schema, acceptance criteria |
| **Policy / process** | State rules, responsibilities, decisions, or repeatable organizational procedures | Security policy, release process, governance workflow |
| **Report / evidence record** | Record what was reviewed, tested, measured, or decided | QA report, conformance report, risk assessment, ADR |
| **Runbook / troubleshooting** | Diagnose an operational condition or safely execute a response | Incident, restore, monitoring alert, recovery procedure |
| **Change / status notice** | Explain a version change, support state, required action, or limitation | Release notes, deprecation, security advisory, known issue |
| **Learning / enablement** | Develop skills across a curriculum or workshop | Training module, onboarding course, workshop material |

Diataxis distinguishes tutorials, how-to guides, reference, and explanation by
reader need. DITA provides reusable topic structures such as concept, task,
reference, troubleshooting, and glossary. These are useful design patterns;
they do not require a particular file format or authoring tool.

## 6. Contributor inputs and ownership

Ask contributors for the information they are best positioned to verify.
Documentation specialists organize it, identify gaps, and shape it for readers.

| Contributor | Useful input |
|---|---|
| Program sponsor / product owner | Problem, outcomes, users, scope, priorities, supported commitments, roadmap state, approvals |
| Business analyst / domain expert | Requirements, workflows, business rules, terminology, exceptions, acceptance criteria |
| User researcher / designer | Research findings, task journeys, interaction flows, usability issues, accessibility decisions |
| Architect / technical lead | System boundaries, rationale, trade-offs, constraints, data/interfaces, deployment and failure models |
| Developer / API owner | Implemented behavior, defaults, APIs/configuration, examples, compatibility impact, source locations |
| QA / test engineer | Test identifiers, scope, exact build/environment, outcome, exclusions, defects, report links |
| Security / privacy / legal specialist | Threats, controls, data handling, residual risks, approved policy and limitations |
| Operations / SRE / DevOps | Deployment reality, monitoring, capacity, recovery steps, incident learnings, support requirements |
| Support / customer-facing teams | Recurring questions, symptoms, diagnostic steps, unresolved user friction |
| Partner / adopter / evaluator | Integration experience, local dependencies, deployment variations, evidence of usability gaps |
| Technical communicator | Audience structure, information design, terminology, editorial quality, publication and maintenance |

Contributors need not submit polished prose. A useful input may be a tested
command, an approved decision, a linked issue, a diagram, a test report, or a
known limitation. Record source, version, owner, date, and status so the
information can be reviewed and reused.

## 7. Evidence, status, and approval

For material technical or product claims, capture:

- The claim and its subject: product, component, version, interface, audience,
  environment, and applicable configuration.
- Supporting sources: requirements, decisions, code/specification, test run,
  release artifact, operational record, or approved policy.
- Status distinctions: proposed, implemented, tested, released, deployed,
  supported, deprecated, or retired. Do not infer one state from another.
- Test scope and limitations, when the claim relies on QA or conformance
  evidence.
- The accountable owner, reviewer, approval date, and event that should trigger
  revalidation.

A passing test supports only the behavior it tested under the recorded
conditions. It does not by itself prove broad product quality, legal
compliance, production readiness, or compatibility with every implementation.
Keep failed, skipped, blocked, stale, and untested states visible; unknown is
not the same as pass.

Route decisions to the correct authority: product owners for product scope,
engineering for implementation behavior, QA for test interpretation,
security/privacy for their assessments, operations for operational commitments,
and local authorities for local policy.

## 8. Choosing what to produce first

Do not treat the portfolio as a mandatory checklist. Prioritize a gap by:

1. **User impact:** What happens if the information is missing or wrong?
2. **Frequency and blockage:** How often is the task needed, and does the gap
   prevent progress?
3. **Risk:** Could misunderstanding affect security, privacy, safety,
   availability, data integrity, or a consequential decision?
4. **Lifecycle timing:** Is this needed to make a decision, begin implementation,
   release, or operate the product?
5. **Evidence and ownership:** Is there a source of truth and a qualified owner
   who can verify the content?
6. **Maintenance cost:** What will cause the content to change, and who will
   keep it current?

For a typical complex software product, a practical baseline to establish
early is:

- Product purpose, scope, intended audiences, and limitations.
- Requirements and acceptance criteria with traceable decisions.
- System architecture and key design decisions.
- Developer setup, build/test instructions, and contribution process.
- Interface/API and configuration references for supported integration points.
- Test strategy, release-specific QA results, and known gaps.
- Installation/deployment, operations, support, upgrade, and troubleshooting
  guidance appropriate to the product.
- User and administrator guidance for the real tasks the product enables.
- Security, privacy, data handling, and support lifecycle information at the
  level the product and its adopters require.

Add specialized policy, compliance, training, performance, localization, or
adoption materials where stakeholder needs and product risk justify them.

## 9. Lifecycle and maintenance rules

For each maintained artifact, define:

- **Purpose and audience:** who uses it and to do what.
- **Accountable owner:** who verifies product facts and who maintains the
  content.
- **Source of truth:** where requirements, interfaces, configurations, tests,
  or policy originate.
- **Version scope:** which product and component versions it describes.
- **Review trigger:** code/API change, test failure, release, policy change,
  incident, support change, or scheduled review.
- **Publication state:** draft, reviewed, current, deprecated, or archived.
- **Risk and approval:** which specialist must review high-impact statements.

Do not use a “last reviewed” date as a substitute for checking whether the
product, interface, test evidence, or policy has changed.

## 10. A reusable planning checklist

At product kickoff and at major release or adoption milestones, ask:

- Who are the distinct decision-makers, implementers, operators, users, and
  evaluators?
- What journey or task does each audience need to complete?
- What requirements, policies, architecture, interfaces, and test evidence must
  exist to support that task?
- Which artifact or information type is appropriate?
- Who provides the underlying facts, who reviews them, and who approves them?
- Which product version, environment, role, or configuration is in scope?
- How will we test that the instructions work and that claims are supported?
- What remains unknown, unsupported, or specific to a local deployment?
- What product event should trigger an update?
- Where will readers discover the next step in their journey?

## 11. Tailoring example

For a platform with multiple technical roles, the common portfolio can be
specialized without changing the overall model. A digital identity platform,
for example, might add role-specific issuer, wallet, verifier, or federation
integration paths; credential and trust lifecycle explanations; profile and
format support matrices; and role-scoped conformance evidence. A data platform,
in turn, might emphasize ingestion, governance, lineage, and analytics. These
are domain-specific extensions to the same lifecycle and audience framework,
not universal document requirements.

## 12. Reference foundations

The classification above synthesizes established approaches; no single source
defines the complete portfolio for every product.

1. **Diataxis** — tutorial, how-to, reference, and explanation patterns based
   on reader needs: <https://diataxis.fr/>
2. **OASIS DITA 1.3** — topic-oriented authoring and information typing:
   <https://docs.oasis-open.org/dita/dita/v1.3/os/part3-all-inclusive/dita-v1.3-os-part3-all-inclusive.html>
3. **OpenAPI Specification** — machine-readable HTTP API descriptions:
   <https://spec.openapis.org/oas/latest.html>
4. **C4 model** — audience- and purpose-oriented architecture diagrams:
   <https://c4model.com/diagrams>
5. **NIST SP 800-218 (SSDF)** — secure software development practices:
   <https://csrc.nist.gov/pubs/sp/800/218/final>
6. **NIST SP 800-63-4** — digital identity guidelines, applicable to its
   stated scope and context:
   <https://csrc.nist.gov/pubs/sp/800/63/4/final>
7. **W3C VC Data Model 2.0 interoperability report** — an example of
   implementation results scoped to a specification:
   <https://w3c.github.io/vc-data-model-2.0-test-suite/>
8. **OpenID Foundation OpenID4VCI conformance testing** — an example of
   role/profile-specific tests and explicit test limitations:
   <https://openid.net/certification/conformance-testing-for-openid-for-verifiable-credential-issuance/>

Use the current normative specification and applicable organizational
requirements when making a real product, security, or compliance decision.
