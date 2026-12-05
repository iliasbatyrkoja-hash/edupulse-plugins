# EDUPULSE screen quality checklist

Use this before presenting a screen as complete.

## Product and UX

- [ ] The primary student task is obvious.
- [ ] The next learning action is easy to find.
- [ ] Content supports the actual screen purpose.
- [ ] No unsupported product claims or invented metrics were introduced.
- [ ] Empty, loading, error, and success states are considered where relevant.
- [ ] Navigation labels are clear and consistent with the existing product.

## Visual consistency

- [ ] Existing EDUPULSE components are reused where applicable.
- [ ] Existing semantic variables are used for their documented roles.
- [ ] No raw HEX value bypasses an available matching variable.
- [ ] No unsupported component variant or token was assumed.
- [ ] Inter typography and the documented hierarchy are respected.
- [ ] Spacing and radii are consistent with the documented visual rhythm.
- [ ] Color combinations are readable; small text is not placed on low-contrast accent fills.
- [ ] No emoji is used as a fake icon.

## Layout

- [ ] Auto Layout is used for repeated/content-driven structures where practical.
- [ ] Text does not clip or overlap.
- [ ] Long Russian labels and realistic content have been checked.
- [ ] Cards and controls align consistently.
- [ ] The screen works at the requested viewport.
- [ ] Desktop assumptions are not silently presented as mobile rules.

## Figma integrity

- [ ] No component instance was detached to patch a one-off screen.
- [ ] No guessed node ID or component key was used.
- [ ] The finished screen was visually inspected.
- [ ] Any missing component/token coverage is documented.
- [ ] Shared-system changes are reflected in references and changelog.

## Handoff report

State:
1. what screen was created or updated;
2. which verified components and tokens were reused;
3. what local-only elements were needed;
4. what remains missing from the shared system;
5. whether visual QA was completed.
