# EDUPULSE tokens and styles

Audited from local Figma variables and local style APIs.

## Collections

| Collection | Collection ID | Modes | Variables |
|---|---|---|---:|
| EDUPULSE / Primitives | `VariableCollectionId:4:922` | Value | 10 |
| EDUPULSE / Semantic | `VariableCollectionId:4:933` | Light | 4 |

There are 14 local variables in total.

## Primitive color variables

| Variable | Value | Variable key |
|---|---|---|
| `brand/purple` | `#6C4CF6` | `2ffa0a9d6696c800be4d2fe9ccf0020d1e1b1956` |
| `brand/blue` | `#4F7CFF` | `451d2c1056b6564cee260a34ee19359170e91ef2` |
| `brand/coral` | `#FF786B` | `ecf106cf30dfeabcda852f7f6e5f5a5f14147ebd` |
| `brand/yellow` | `#FFC857` | `2ff9edeccacfad7a9f10367b5e6d02ca41d36a05` |
| `neutral/ink` | `#201A3A` | `3cc88b503979d6a94f30e4c350edee168aa5e74f` |
| `neutral/muted` | `#77738E` | `e11d13142c5f2b9b9c96dc5497eb5fd99e8eb538` |
| `surface/canvas` | `#F7F6FC` | `c7f485cee3687c05d4f390b86234ead79b1ece0e` |
| `surface/white` | `#FFFFFF` | `c87e48792f758dbfce2f3cd7a7006584bf5d4e8e` |

## Primitive numeric variables

| Variable | Value | Variable key |
|---|---:|---|
| `spacing/16` | 16 | `395d620e036aea39f1958f8c0fcfc897f57ffec9` |
| `radius/16` | 16 | `8f938b59f7d05379c9ddd0f6818c25f8496c0102` |

## Semantic variables

All semantic variables currently have only the `Light` mode and are aliases to primitives.

| Variable | Alias target | Variable key |
|---|---|---|
| `text/primary` | `neutral/ink` | `06a5b02448d17e594c340c9e3ed2db5b6ce62c6b` |
| `text/secondary` | `neutral/muted` | `ff0ea662143dc1c531e3a5b706dcfae4c0232fe3` |
| `surface/primary` | `surface/white` | `e15a9ac7203f5e7cbf503a7ba613469166fb4315` |
| `brand/primary` | `brand/purple` | `67b142070b51b1341e708d5ec2732ae14413af3b` |

## Documented visual samples that are not verified variables

The Design System page visually documents:
- spacing samples: 8, 16, 24, 32, 48 px;
- radius samples: 8, 12, 16, 24 px;
- typography samples: 48, 28, 20, 14, 11 px.

Only `spacing/16` and `radius/16` are verified numeric variables. The other displayed values are visual documentation, not variable keys.

## Semantic gaps

No semantic variable was found for:
- page background (`surface/page`);
- card background (`surface/card`);
- border;
- accent hover / pressed;
- success / warning / error;
- disabled text or disabled surface;
- overlay;
- focus ring.

Do not silently map these roles to an unrelated variable. If a requested screen needs one, explain the missing semantic role and recommend a token addition.

## Typography and styles

- Font family named in the visual system: Inter.
- Visual samples: heading 48 px, subheading 28 px, title 20 px, body 14 px, caption 11 px.
- The Figma local-style audit returned **zero local text styles** and **zero local paint styles**.
- Therefore these sizes are guidance from the design-system presentation, not reusable text-style keys.
- No effect styles were verified.

## Theme status

- Semantic collection has one mode: `Light`.
- No `Dark` mode was found.
- Do not claim the product supports dark mode until the Figma collection and components are updated and tested.
