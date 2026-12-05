# EDUPULSE component inventory

Audited from the Figma file `zaZ8G4oZJynVycAiRWYcF4`.

## Verified components

| Component | Node ID | Component key | Size reported by Figma |
|---|---|---|---|
| Button / Primary | `4:2` | `2d9fd8adb0baacf1f571c2078e2db9c6013298ce` | 160 × 100 |
| Card / Course | `4:4` | `c1833dc0127a21e984ce83985af8f17d2fecba64` | 290 × 167 |
| Card / Stat | `4:11` | `2f55cb39c47f891c21fe2de2c3ea743359d5d449` | 210 × 112 |

These are the only main components found in the audited local component inventory. The reported Button component bounds are unusually tall for a button; inspect the actual visual/component structure before using its dimensions as a sizing rule.

## Button / Primary

- Node ID: `4:2`
- Key: `2d9fd8adb0baacf1f571c2078e2db9c6013298ce`
- Verified property:
  - `Label` — TEXT — default: `Начать обучение`
- No verified size, variant, state, icon, or boolean properties.
- Use for the single main action where a primary CTA is needed.
- Do not assume a secondary or ghost button exists.

## Card / Course

- Node ID: `4:4`
- Key: `c1833dc0127a21e984ce83985af8f17d2fecba64`
- Verified properties:
  - `Category` — TEXT — default: `ДИЗАЙН`
  - `Title` — TEXT — default: `Продуктовый дизайн`
  - `Meta` — TEXT — default: `12 уроков · 4,9 ★`
- Child structure observed:
  - `Artwork` — FRAME
  - category text
  - title text
  - metadata text
- No verified image-swap or category badge variants. Do not invent them.

## Card / Stat

- Node ID: `4:11`
- Key: `2f55cb39c47f891c21fe2de2c3ea743359d5d449`
- Verified properties:
  - `Label` — TEXT — default: `Курсы в процессе`
  - `Value` — TEXT — default: `08`
  - `Delta` — TEXT — default: `+2 за месяц`
- No verified trend, icon, color, or state properties.

## Missing component coverage

The current file does not contain verified main components for:
- text input / password input;
- checkbox, radio, switch;
- tabs / navigation item;
- sidebar / top navigation;
- badges / tags;
- progress bar;
- lesson list item;
- quiz answer option;
- modal / drawer;
- avatar;
- certificate;
- icon set.

Some of these patterns are drawn as ordinary frames or text on product screens. Do not claim they are reusable library components.

## Rules for reuse

1. Search the current Figma library for a matching component before using a literal key.
2. Reuse the exact component key and actual property names.
3. For text properties, use the property name exactly as Figma exposes it.
4. Do not fabricate a property such as `Size`, `State`, `Icon Left`, or `Show Icon`.
5. If the component does not cover the requested state, flag the gap. Do not detach and patch the instance.
6. If a pattern repeats on multiple screens, recommend adding it to the shared library after defining its anatomy and properties.
