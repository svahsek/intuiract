# Local development setup for {project or component}

> **For the writer:** Replace the placeholders with project-specific, verified information. Remove sections that do not apply, and label optional or unverified paths. Do not include real credentials or invent commands, versions, or expected results. See the [template guide](./guide_installation-guide.md) and [authoring process](./process_installation-guide.md).

## Introduction

{Describe the project or component, the intended contributor, and what the reader will be able to do after setup. State the supported scope and any important limitations. Link to product installation or deployment documentation if needed.}

## Choose a setup path

{Describe each supported setup path and when to choose it. Include platform and shell differences. Recommend a path only if supported by project guidance. Remove this table if there is only one path.}

| Setup path | Suitable for | Supported environments | Instructions |
|---|---|---|---|
| {Path} | {Development goal or use case} | {Verified operating systems, architectures, and shells} | {Link to procedure} |

{For multiple paths, provide a clearly labeled sequence for each path or link to its verified procedure. Identify any shared steps.}

## System requirements

{List the verified requirements for each relevant setup path, such as operating system, architecture, disk space, memory, network access, and required runtime or tool versions. Explain how to check important requirements.}

## Before you begin

{List required knowledge, accounts, repository permissions, tools, services, and other dependencies. Mark optional requirements and explain when they apply. Link to project-approved installation or access instructions.}

| Prerequisite | Requirement and purpose | How to obtain or verify |
|---|---|---|
| {Tool, access, or dependency} | {Supported version or access requirement} | {Verified check or link} |

## Repository and service access

{Explain how to obtain the repository and service permissions needed for the selected setup path before attempting commands that require them. Link to the project's approved access instructions.}

## Get the source

{Describe how to obtain the source and enter the correct working directory. Include the branch, tag, revision, submodules, or related repositories only if required for this setup.}

1. {Verified instruction.}
2. {Verified instruction and expected result.}

{Add project-specific commands and explain where to run them.}

## Configure the development environment

{Describe how to install dependencies and prepare required services for the chosen path. State the working directory, shell, platform-specific differences, and expected results. Link to the project's supported setup script or manual procedure as applicable.}

### Configuration and secrets

{Explain how to configure required environment variables or files using the project's approved method. Identify the purpose of each required value without including real credentials. Mark mock services or test credentials as optional only when the project supports them.}

> {Add project-specific security guidance. Do not commit credentials, tokens, or private keys.}

### Prepare dependencies and services

1. {Verified dependency or service setup instruction.}

   ```sh
   {verified command for the stated shell and platform}
   ```

   {Verified expected result.}

2. {Verified configuration instruction.}

## Start the project

{Provide the verified sequence for starting the required components. Explain which components are optional, how to view relevant logs, and what to do if startup fails.}

1. {Start the required service or component.}
2. {Start the project or supported subset.}

## Verify the setup

{Provide a verified readiness check and expected result. Distinguish a running process from an application or service that is ready to use. Include any known limitations or environment-dependent output.}

1. {Run the readiness check in the stated working directory and shell.}

   ```sh
   {verified readiness command}
   ```

2. {Describe the expected result and where to find troubleshooting guidance.}

## Make a change and run checks

{When supported, describe a safe, project-approved way to confirm that a source change is reflected locally. Provide an appropriate test, lint, or smoke check, its working directory, and its expected result. Link to the contribution guide for the full workflow.}

1. {Make or observe a safe development change, or link to the relevant instructions.}
2. {Run the verified check.}
3. {Explain what success demonstrates and any limitations.}

## Daily use and stopping services

{Describe or link to the supported commands for restarting components, inspecting logs, running common checks, and stopping services.}

## Data management and reset

{If applicable, describe how local data is stored, seeded, backed up, and reset. Do not assume that local data or volumes are disposable.}

> **Warning:** {If documenting a destructive action, identify affected data, what may be lost, and required backup or confirmation. Remove this warning if no destructive action is documented.}

{Include verified, project-approved reset or cleanup instructions only when supported. Separate them from routine restart or shutdown instructions.}

## Troubleshooting

{List verified common problems, possible causes, safe diagnostic steps, and solutions. Do not include secrets or request sensitive logs.}

### {Symptom or problem}

**Possible cause:** {Verified cause or conditions.}

**Solution:** {Verified steps and expected result.}

**Further help:** {Project support or issue-reporting link.}

## Next steps

{Link to the contribution guide, component architecture, development workflow, other setup guides, and support resources as appropriate.}

## Verification and limitations

{State which setup paths and environments were verified, the relevant project revision or version, and any known unverified steps or limitations. Follow the project's convention for maintaining this information.}
