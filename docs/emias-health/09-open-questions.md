# Открытые вопросы и риски
18.12.2026. Каждый блокер снимается конкретным доказательством, не догадкой.

| ID | Приоритет | Неизвестное | Как проверить / критерий | Ответственный |
|---|---|---|---|---|
| Q01 | Blocker | Native Health ingestion API для независимого разработчика | OpenAI support/partnership: документированный registration + import + scopes + eligibility | владелец проекта/OpenAI |
| Q02 | Blocker | Допустимость ЕМИАС в Health в РФ и других регионах | ответ OpenAI/b.well, обновлённый список поддерживаемых провайдеров | OpenAI |
| Q03 | Blocker | PHI и unofficial connector policy для custom private MCP | письменное подтверждение конкретной разрешённой поверхности; без ответа synthetic only | OpenAI |
| Q04 | Blocker | Официальный API ЕМИАС и сторонняя регистрация OAuth client | документация ДИТ/ЕМИАС, соглашение, sandbox read-only scopes | ДИТ/ЕМИАС |
| Q05 | Blocker | Временное делегирование для software agent, а не только врача | письменное разрешение/ToS, ограничение раздела, TTL/revoke, без захвата credentials | ДИТ/ЕМИАС |
| Q06 | Blocker | РФ special category, врачебная тайна, трансграничная передача и hosting | legal memo, roles, согласие, notification/data map, region | юрист |
| Q07 | High | Список приёмов: HTTP endpoint, method, schema | официальный API spec и sandbox; не выводить из DOM selector | provider |
| Q08 | High | Полный текст: JSON/HTML/PDF, signed/original vs print | один штатный локальный экспорт собственной карты с согласия, compare UI; API отдельно | пользователь |
| Q09 | High | source visit/document ID stable и связь 1:N | подтверждённый spec+synthetic fixtures; иначе opaque ID/manual review | provider |
| Q10 | High | updatedAt, version, ETag, tombstones | spec + mock contract/approved sandbox | provider |
| Q11 | High | pagination, period filters, historical truncation, limits | spec, complete scan with counts; mark partial on mismatch | provider |
| Q12 | High | auth lifecycle и refresh/expiry/revoke | official flow/sandbox, no token capture | provider |
| Q13 | Medium | Наличие каждого поля (см. 04) | локальная проверка нескольких типов протоколов только с согласием; sanitized schema | разработчик |
| Q14 | Medium | OCR качество, PDF signatures, PDF/A, scanned pages | synthetic PDF fixtures + local visual check; no hidden normalization | разработчик |
| Q15 | High | лицензия smartmanru и Гуськова | запрос author license/permission, без ответа clean-room design only | авторы |
| Q16 | Medium | AGPL Botkin применимость | проверка лицензии и способа переиспользования | юрист/разработчик |
| Q17 | High | Retention модели/ChatGPT и пользовательский экспорт | official policy + support; документировать disconnect != chat deletion | OpenAI |
| Q18 | Medium | Custom MCP availability на аккаунте | проверить с synthetic dataset при согласовании | пользователь |
| Q19 | Medium | Согласие на локальное хранение и отдельную передачу | UX test, default no long-term storage | разработчик |
| Q20 | High | Региональные условия доступа ChatGPT/API и provider ToS | проверка официальных условий; не обходить гео/правовые ограничения | владелец |

## Запросы к сторонам (черновики, НЕ отправлены)
OpenAI: «Разрабатываем инструмент просмотра собственных протоколов врача из московской ЭМК. Есть ли официальный канал интеграции в Health, какие регионы и организации допустимы? Отдельно: допускается ли частный MCP с персональными медицинскими записями при надлежащем согласии, и как соотносятся §3.5 и §4.2 Plugin guidelines? Какие требования к security review, хранению и получателям?». Без личных медицинских сведений.
ЕМИАС/ДИТ: «Есть ли официальный, read-only API предоставления пациентом доступа к своим протоколам осмотров? Какие registration, scopes, consent, sandbox, документация и лимиты? Разрешено ли использование временного гостевого доступа программным приложением, только для собственной карты и только осмотров? Каков механизм отзыва?».
Автор Гуськова/smartmanru: «Есть ли открытая лицензия, документация схемы осмотров и разрешённой авторизации, test fixtures без персональных данных?». Не запрашивать токены или документы пациента.

## Решение до ответов
Не скрывать блокеры. Нативное Health — неподтверждённое направление, обычный плагин с реальной ЭМК не одобрен. Начальный подход local-only, synthetic MCP. Никакого автоматического импорта данных пользователя в Health не обещать. Если проект требует именно полного автоматического нативного Health и партнёрского доступа не будет — остановить соответствующую ветку проекта.
