# Local development setup template guide

## Purpose and audience

A local development setup guide helps a contributor prepare a development environment for a specific project. A successful setup should enable the reader to obtain the source, run the relevant components, make a change, and perform an appropriate verification or test, as supported by the project.

The audience can include new team members, external contributors, and engineers working on a specific component. State the expected experience and access so readers can decide whether the guide applies to them.

This guide adapts the installation-guide materials in this directory for development setup. A product installation guide generally helps someone install or operate a product; a local development setup guide focuses on contributing to it. The two can overlap, and a local setup can also involve installing prebuilt dependencies. Link to the product installation or deployment guide when those tasks are outside the local development scope.

Use the accompanying [template](./template_installation-guide.md) to create a project-specific guide, and the [process](./process_installation-guide.md) to research, verify, review, and maintain it. The [resources](./resources_installation-guide.md) provide installation-guide examples and background; adapt them rather than assuming they describe this project.

## Before writing

Identify and verify:

- The reader's goal, supported development tasks, and the project or component covered.
- Supported operating systems, architectures, shells, and setup paths.
- Required tools, versions, services, accounts, permissions, and network access.
- The source of each instruction, including project configuration, setup scripts, existing documentation, and input from maintainers.
- How to start, verify, test, stop, and, where supported, reset the environment.
- Known limitations and any instructions that need further verification.

Use project-specific evidence. Do not invent commands, versions, expected output, ports, credentials, or troubleshooting solutions. Ask a maintainer when sources conflict or a step cannot be verified.

## Writing the guide

### Introduction and scope

Describe the project or component and what a reader can do after setup. State what is covered and link to related guides for other components, deployment, or product installation. Avoid promising that all development tasks work if only a subset has been verified.

### Setup options

When the project supports multiple paths, explain the differences and link to each applicable procedure. Options might include a project-provided script, manual setup, or a development container. Identify a recommended path only if the project supports that recommendation.

State which operating systems, architectures, and shells each path supports. If a path is unverified or unsupported, say so rather than implying it works everywhere. Do not present a manual alternative unless there is a supported and verified one.

### System requirements and prerequisites

Separate environment requirements from the things the reader must obtain or do before starting. Include, where applicable:

- Operating system, architecture, and verified runtime or tool versions.
- Hardware, disk space, container runtime, and network requirements.
- Required accounts, repository access, permissions, and service dependencies.
- Expected knowledge and links to the project's prerequisite instructions.

Mark optional dependencies and explain when they are needed. Give version ranges only when supported by project evidence. Explain how readers can check whether they meet important prerequisites.

### Access, configuration, and secrets

Explain how to obtain authorized access and configure the environment using project-approved methods. Identify required environment variables or configuration files, their purpose, and where to find approved example files.

Use placeholders for secrets. Do not include real credentials, tokens, private keys, or sensitive configuration in the guide. Never suggest committing secrets. If authentication, mock services, or test credentials are supported, describe their intended environment and limitations; do not assume they exist.

### Get the source and prepare the environment

Explain where to obtain the source and which branch, tag, or revision to use when the project specifies one. Document required repository access, submodules, and related repositories only when applicable.

Give a clear sequence for installing dependencies and configuring services. Note the directory and shell in which commands must run, and explain steps that differ between setup paths or platforms. Link to existing authoritative instructions instead of duplicating lengthy procedures unnecessarily.

### Start and verify the project

Describe how to start the supported components and how to confirm that they are ready. Include verified checks and expected results, such as a health check, log message, or local page, when available. Clearly distinguish a process starting from the application actually being ready.

Do not present sample output as exact if it varies by environment. If the project cannot be fully run locally, state the limitation and the supported verification path.

### Make a change and run tests

Where supported, show how to confirm that a source change is reflected in the local environment and how to run an appropriate test, lint, or smoke check. Explain what each check establishes and what a successful result looks like.

Use a project-approved, non-destructive example or link to the contribution guide. Do not assume hot reload, a particular test suite, or a specific contribution workflow exists.

### Daily use and stopping services

Describe the common commands or links needed to restart the environment, run checks, inspect logs, and stop services. Keep this section focused on supported local development tasks.

### Data management and reset

Explain how local data is created, persisted, backed up, seeded, and reset where relevant. Local data and volumes are not necessarily disposable.

Before any destructive action, identify what will be affected, what may be lost, and any backup or confirmation required. Separate a routine restart from a reset or cleanup. Include reset, seed, or mock-data instructions only when they are supported and verified.

### Troubleshooting

Organize common, verified problems by symptom, likely cause, and solution. Give safe diagnostic steps and expected results. Include access, dependency, configuration, startup, and test issues where relevant, and link to the project's support channel or issue-reporting process.

Do not imply that one cause or solution covers every occurrence of a symptom. Do not ask readers to share secrets or sensitive logs.

### Next steps

Link to the contribution guide, architecture or component documentation, development workflow, and support resources as appropriate. Include optional advanced setup separately from the minimum working path.

## Writing and verification principles

- Write ordered, actionable steps with the relevant commands and verified expected results.
- Make platform-specific differences and working directories explicit.
- Distinguish required steps from optional or conditional ones.
- Use realistic placeholders without exposing secrets or inventing values.
- Explain the effects of commands that change system settings, download or run scripts, or modify data.
- Verify the documented path in a representative environment when feasible, and record any limitations.
- Keep the guide aligned with the project's maintained configuration and scripts.
