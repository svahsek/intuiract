# How-to / task pattern

Use this pattern when readers need to accomplish a practical goal in the
product. TGDP names this form **How-to**; "task" can describe the reader's goal
but is not a separate required User Guide type. Diátaxis also uses How-to for
goal-oriented guidance. A tutorial is a different learning-oriented form; it
is not required for this User Guide model.

The standalone pattern usually benefits from one clear goal, relevant
prerequisites, verified actions, and observable results. A broader User Guide
page may keep directly useful concept context, reference details, or
troubleshooting near the workflow rather than splitting them out.

## Optional section starter

```markdown
## <Action-oriented goal>

<State the result the reader will achieve.>

**Before you begin:** <Include only relevant permission or prerequisite.>

1. <Name the verified UI location and describe the action.>
   - **Result:** <State what the reader should see.>
2. <Describe the next action.>
   - **Result:** <State what confirms progress or completion.>
```

Break or branch steps when the UI, role, or product version changes the path.
Include a warning before the action it affects. Do not invent a successful
outcome from a screenshot alone.

## Sources

- TGDP: [How-to guide](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/how-to/guide_how-to.md)
- TGDP: [How-to Markdown template](https://gitlab.com/tgdp/templates/-/raw/1677459a919208d3bc14e91466d24760e767ecc2/how-to/template_how-to.md)
- Diátaxis: [How-to guides](https://diataxis.fr/how-to-guides/)
- Diátaxis: [Tutorials and how-to guides](https://diataxis.fr/tutorials-how-to/)
