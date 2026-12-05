# EDUPULSE screen inventory

Product page: `01 — Product Screens`, page node `0:1`.

All 12 audited product screens are desktop frames at 1440 × 960.

| Node ID | Screen |
|---|---|
| `4:15` | 01 — Главная страница |
| `4:64` | 02 — Регистрация |
| `4:93` | 03 — Вход |
| `4:120` | 04 — Кабинет студента |
| `4:200` | 05 — Каталог курсов |
| `4:294` | 06 — Страница курса |
| `4:362` | 07 — Просмотр урока |
| `4:437` | 08 — Проверка знаний |
| `4:506` | 09 — Прогресс обучения |
| `4:628` | 10 — Сертификаты |
| `4:719` | 11 — Сообщество |
| `4:838` | 12 — Профиль студента |

## Repeated patterns observed

- Brand mark and EDUPULSE wordmark.
- Desktop top header.
- Student sidebar navigation.
- Course cards.
- Statistic cards.
- Search field.
- Form fields on login and registration.
- Progress bars and weekly-goal presentation.
- Course/lesson/assessment navigation patterns.

Only `Button / Primary`, `Card / Course`, and `Card / Stat` were verified as main components. Other patterns are visible in screen structures but are not verified library components.

## Existing user journey

Landing → registration/login → student dashboard → course catalog → course detail → lesson player → knowledge check → progress/certificate.

Community and profile are supporting destinations.

## Notes for extending screens

- Reuse the existing header/sidebar patterns only after inspecting the exact target screen and deciding whether to preserve or componentize them.
- Do not assume all 12 screens have the same navigation state or content width.
- Keep dashboard cards focused on actionable learning status.
- Keep course detail focused on course value, contents, prerequisites, and enrollment action.
- Keep the lesson player focused on the learning material and the next lesson action.
- Keep quizzes focused on one question/task at a time unless the existing screen explicitly establishes another pattern.
- Keep certificates readable and export/share actions clearly secondary to the achievement itself.
