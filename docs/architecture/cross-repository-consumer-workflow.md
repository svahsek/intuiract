# Running a Consumer Workflow from a Documentation Repository

You can run the skill from a documentation repository, gather evidence from a
separate code repository, and write the outputs into the documentation
repository. It can be **equally effective** if it has access to the same code
history, GitHub evidence, and release tags.

**The current skill does not reliably support this separation yet.** Its Git
commands assume the current repository is the code repository, so running it
unchanged from the documentation repository could inspect the wrong branch,
tags, or commits.

The two roles should be explicit:

- **Source repository:** code, tags, commits, PRs, and issues. The agent uses an
  accessible checkout or a temporary clone with the necessary history.
- **Documentation repository:** output files, editorial inputs, and local
  Vale/mdschema configuration.

GitHub API-only extraction is also possible, but a checkout is the closer match
to today's workflow, especially for targeted diffs and verifying tag
reachability. Access permissions and complete history still matter.

This separation fits Intuiract's orchestration direction. It needs workflow
changes and an end-to-end comparison before we can claim equivalent results.
