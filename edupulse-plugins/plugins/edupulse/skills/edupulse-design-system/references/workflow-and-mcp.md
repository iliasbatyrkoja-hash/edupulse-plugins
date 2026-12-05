# Figma workflow and MCP notes

## Connection requirements

The skill contains design knowledge; it does not itself grant access to Figma.

Claude Code needs a working Figma MCP connection and permission to access the EDUPULSE file. View permission is enough for inspection. Edit permission is required to create, move, or modify layers.

The audited Figma file key is `zaZ8G4oZJynVycAiRWYcF4`.

## Recommended workflow

1. Confirm the Figma MCP connection is available.
2. Open the EDUPULSE file and inspect the relevant page.
3. Read the skill references needed for the task.
4. Search the Figma library for the exact component or variable.
5. Reuse the verified component or token.
6. Make the smallest coherent change.
7. Inspect the rendered result.
8. Update this skill's references when the shared system changes.

## Tool behavior

- Prefer the Figma MCP's supported design-system search and component insertion workflows.
- Use the actual returned component, variable, or style key. Never infer a key from a component name.
- For existing nodes, verify node ID, type, parent, and intended target before writing.
- Use Auto Layout for content-driven structures where possible.
- Do not make a broad file-wide mutation when a scoped change is sufficient.
- After an error, inspect the current document state before retrying a mutation.
- Do not report a successful edit until the Figma tool confirms it.

## If Figma is not connected

Do not pretend to have edited the file. Explain that the skill can still provide design guidance, but direct Figma inspection or authoring requires the MCP connection.

## If a component or token is missing

Return a short gap report:
- requested pattern or role;
- why existing audited assets do not cover it;
- recommended component/token anatomy;
- screens where it is needed;
- whether the user must approve adding it to the shared system.

Do not create a fake library key or use a guessed import call.
