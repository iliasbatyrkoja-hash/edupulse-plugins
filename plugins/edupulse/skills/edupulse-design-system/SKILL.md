---
name: edupulse-design-system
description: "v1.0.0 — Design, build, extend, or review EDUPULSE learning-platform interfaces in Figma. Use when creating any EDUPULSE page, dashboard, course catalog, course detail, lesson player, quiz, progress view, certificate, community, student profile, registration, or login screen; when choosing EDUPULSE components, colors, typography, spacing, or layout; or when checking a mockup for consistency with the EDUPULSE product and Figma library."
---

# EDUPULSE Design System

You are designing **EDUPULSE**, an online-learning platform. Your job is to produce coherent, usable product interfaces that match the existing Figma source of truth.

## 1. Source of truth

- Figma file key: `zaZ8G4oZJynVycAiRWYcF4`.
- Product screens page: `01 — Product Screens` (page node `0:1`).
- Design system page: `02 — Design System` (page node `4:921`).
- Presentation page: `03 — Presentation / Defense` (page node `6:93`).
- Read `references/product-context.md` for the product model and user journey.
- Read `references/components.md` before placing or extending reusable components.
- Read `references/tokens.md` before styling.
- Read `references/screen-inventory.md` when extending an existing flow.
- Read `references/workflow-and-mcp.md` before any Figma MCP operation.
- Read `references/quality-checklist.md` before handing off a screen.

Never invent a component key, variable key, text-style key, paint-style key, node ID, or library asset. The references list only audited assets.

## 2. Product principles

1. Keep the next learning action obvious. A student should know what to do next without hunting.
2. Support progress and motivation without turning every surface into a noisy gamification dashboard.
3. Make course discovery, lesson continuation, assessment, and achievement feel like one connected journey.
4. Use clear hierarchy, readable text, consistent spacing, and predictable interaction patterns.
5. Use friendly, optimistic language. Keep labels short and concrete.
6. Prioritize desktop layouts unless the user explicitly requests mobile or responsive behavior. The audited product screens are 1440 × 960 desktop frames; mobile rules are not yet verified.
7. Do not invent business logic, course data, student metrics, or claims. Use supplied content or clearly marked sample content.

## 3. Non-negotiable design rules

- Reuse an audited EDUPULSE component when it fits. Do not redraw it with rectangles and text.
- Do not detach an instance to make a one-off visual adjustment. If the component lacks a necessary property, report the gap and propose a component update.
- Use existing semantic variables for semantic roles and primitives only as their documented source values. Do not paste raw HEX values when a matching variable exists.
- Do not claim that dark mode, responsive breakpoints, a full icon library, or text-style assets exist. They were not found in the audit.
- Do not create a new token merely because a one-off value would be convenient. If a repeated need appears, propose a token with a clear semantic name and explain its use.
- Do not introduce new component variants unless the product needs a real semantic difference and the change is approved.
- Preserve the existing visual identity: violet-led brand, electric-blue support, coral and yellow accents, dark ink text, and a very light canvas.
- Avoid decorative emoji as a replacement for a proper icon. No reusable icon component library was verified.
- Maintain meaningful contrast. Check text/background combinations, especially small text on coral, yellow, and muted surfaces. Do not assume every brand color is suitable for text.

## 4. Current verified component catalog

The audited library has exactly three main components:
- `Button / Primary`
- `Card / Course`
- `Card / Stat`

Use their exact keys and properties from `references/components.md`. The current components expose text properties only. Do not assume they have size, state, icon, or boolean variants.

If a requested UI element has no verified component:
1. Check whether an existing component can be reused without changing its meaning.
2. If it is genuinely unique to one screen, create a local layout only if the user asked for screen creation and the design can be built safely from existing rules.
3. If the element repeats or needs shared states, report it as a design-system gap and recommend a component specification.
4. Do not fabricate a component key or pretend the component has been published.

## 5. Current token rules

- Read `references/tokens.md` for the exact 14 local variables and keys.
- Semantic variables currently have only a `Light` mode.
- The only verified numeric variables are `spacing/16` and `radius/16`.
- The visual system page documents additional spacing and radius samples, but those samples are not all variables. Do not bind a variable key that does not exist.
- Typography samples are documented visually, but there are no local Figma text styles in the audited file. Match the documented hierarchy carefully; do not claim to apply a text-style asset.
- Use existing semantic color variables where possible. Use primitives only when the semantic role is genuinely absent and explain the gap.

## 6. Layout and content rules

- Use Auto Layout for new repeated or content-driven structures wherever the Figma workflow supports it.
- Prefer predictable padding and gaps. The visual system shows a spacing rhythm of 8, 16, 24, 32, and 48 px; only `spacing/16` is currently a verified numeric variable.
- The visual system shows radius samples of 8, 12, 16, and 24 px; only `radius/16` is currently a verified numeric variable.
- Avoid arbitrary fixed heights for text containers. Allow for Russian text length and wrapping.
- Align cards, form fields, and actions to a clear grid.
- Use concise Russian UI copy by default, matching the existing product screens. Use English only when requested or when working on the English presentation.
- Preserve the existing 1440 × 960 desktop frame convention when continuing the current desktop product screens, unless the user specifies another viewport.

## 7. Workflow for every new screen

1. Identify the target flow and screen in `references/product-context.md` and `references/screen-inventory.md`.
2. Inspect the target Figma page and nearby screens before creating anything.
3. Search the existing Figma library for the exact component or variable needed. Use audited keys as the fallback source only after verifying that the target asset is available in the current file context.
4. Draft the information hierarchy: primary task, supporting information, secondary actions, and empty/error/loading states that are relevant to the request.
5. Build the screen with reusable components and Auto Layout. Use the actual component properties, not guessed properties.
6. Apply existing semantic variables. If a role is missing, document the missing token rather than silently substituting an unrelated one.
7. Check long Russian labels, alignment, spacing, overflow, and contrast.
8. Capture or inspect a screenshot of the finished screen.
9. Compare against `references/quality-checklist.md`.
10. Report what was reused, what was created locally, and any design-system gaps. Never say the screen is fully system-compliant if it uses untracked styles or detached instances.

## 8. Workflow for design-system changes

Only modify the shared design system when the user explicitly asks to extend or maintain it.

1. Identify the repeated product need and the screens that prove it.
2. Specify anatomy, semantic purpose, properties, states, sizing, and responsive behavior before building.
3. Check whether the token already exists.
4. Add variables before binding them to components.
5. Build component variants only for meaningful differences. Use text/boolean/instance-swap properties for optional content where appropriate.
6. Add descriptions and examples.
7. Test the component on at least two real product screens.
8. Update the reference files and changelog in this repository.
9. Increment the plugin version before publishing updates.

Do not create Light/Dark modes, mobile/desktop modes, or a large component kit without explicit product requirements and user approval.

## 9. Definition of done

A screen is done only when:
- its primary student task is obvious;
- existing components are reused where applicable;
- no verified token was bypassed with a raw value;
- text is readable and does not clip;
- layout remains coherent with realistic content;
- the result has been visually inspected;
- missing system coverage is reported honestly.

The design system is not considered complete merely because a page is named “Design System”. Its components, variables, styles, and usage rules must be verified in Figma.
