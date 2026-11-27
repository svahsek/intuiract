# Local development setup guide process

This process helps writers and maintainers research, write, verify, and maintain a local development setup guide. Use the [template](./template_installation-guide.md) and its accompanying [guide](./guide_installation-guide.md) for the document structure and writing guidance.

## 1. Define the goal and audience

- Identify the project or component, intended contributors, and supported development tasks.
- Define what success means: for example, obtaining the source, running the supported components, making a change, and running an appropriate check.
- Identify which operating systems, architectures, shells, and setup paths are in scope.
- Establish what belongs in this guide and what should link to an existing installation, deployment, or contribution guide.

Confirm these decisions with the project maintainers. Do not assume that every project supports a complete local environment, every platform, or the same development workflow.

## 2. Research the setup

Gather current information from relevant project sources, such as:

- Existing setup and contribution documentation.
- Dependency manifests, version files, environment examples, and container or development-container configuration.
- Setup, startup, test, and cleanup scripts.
- Service documentation and maintainers or other knowledgeable contributors.
- Existing issues and onboarding feedback.

Identify required tools and versions, repository access, configuration, external dependencies, setup alternatives, verification steps, and known limitations. Record the sources and revision or version used so claims can be checked later.

Compare sources when they disagree. Ask a maintainer to resolve uncertainty; do not guess missing commands, supported versions, service behavior, or expected output.

## 3. Plan the reader's path

- Choose the minimum supported path to a working development environment.
- Document alternative paths only when they are supported and sufficiently verified.
- Put requirements and access steps before commands that depend on them.
- Identify platform-specific instructions and any working-directory or shell requirements.
- Identify steps that change system settings, run scripts, access sensitive resources, or affect persistent data.
- Decide where verification belongs: prerequisite checks, startup readiness, and tests or smoke checks.

Keep secrets out of the guide. Document project-approved ways to obtain and configure them, and plan explicit warnings and confirmation for destructive reset or cleanup steps.

## 4. Draft the guide

Adapt the [template](./template_installation-guide.md) to the project. Replace placeholders with verified information and remove sections that do not apply. Explain why a step is needed when that helps the reader, and link to existing authoritative guidance where appropriate.

Write clear, ordered instructions with commands, working directories, conditions, and expected results. Separate routine use from optional configuration, advanced workflows, and destructive data management.

AI tools can assist with research or drafting when permitted by the organization's policies. Treat their output as a draft: check claims and commands against project sources and never provide secrets or sensitive material without authorization.

## 5. Verify and review

- Walk through each documented path in a representative environment when feasible, preferably with a contributor who did not write the guide.
- Check prerequisite versions, commands, working directories, links, service readiness, and expected results.
- Verify that the reader can perform an appropriate development check, not just start a process.
- Review platform differences, access requirements, security guidance, and the effects of reset or cleanup instructions.
- Have project maintainers review technical accuracy and a documentation reviewer assess clarity and usability.
- Record what was tested, the project revision and environment, and any unverified paths or unresolved issues.

Do not represent an untested platform, command, or output as verified. Resolve blocking gaps or clearly disclose limitations before publishing.

## 6. Maintain the guide

- Keep the guide under version control and assign an owner or maintenance contact.
- Review it when setup scripts, dependencies, supported platforms, services, or development workflows change, and periodically around relevant releases.
- Track issues and contributor feedback using the project's existing process.
- Retest changed instructions and update examples, expected results, and visuals when needed.
- Review changes with the appropriate maintainers and document material limitations or changes.

User testing and onboarding feedback are valuable: a guide can have valid commands and still leave a new contributor unable to complete the task.
