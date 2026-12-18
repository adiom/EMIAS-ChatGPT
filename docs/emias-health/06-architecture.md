# Архитектура — ADR 001 (proposed)
Цель MVP: осмотры, только чтение, запуск пользователем. Никакого нативного Health write. До прохождения G1/G2 (08) — только локальные файлы и синтетический MCP.

```mermaid
flowchart LR
  U[Владелец карты] --> E[Штатный UI ЕМИАС]
  E -->|выбранный экспорт| L[Локальный adapter]
  L --> P[Parser]
  P --> S[Sync / manifest]
  S --> V[Локальный vault]
  M[Mock adapter] --> P
  V -. разрешённый режим после gates .-> R[MCP server]
  O[OAuth нашего сервиса] --> R
  R --> C[ChatGPT custom plugin]
  E -. разрешённая интеграция в будущем .-> A[Official adapter]
  A -.-> P
```
В MVP local-only полноценный результат — архив/JSON/Markdown, а MCP отдаёт синтетические записи из отдельного fixture store. Реальные записи не смешиваются с демонстрационными. A (нативный Health) отдельный проект договора, без стрелки из MCP в Health.

## Компоненты
| Компонент | Ответственность / вход | Выход | Зависимости | Безопасность |
|---|---|---|---|---|
| EMIAS Adapter | local export выбор файла + mock; перспективный authorized read-only provider | список дескрипторов, original artifact | штатный UI, официальный API при наличии | не хранит пароль, без прямого сетевого adapter до разрешения |
| Auth Manager | OAuth нашего MCP, управление подключением/consent; upstream state отдельно | subject+scopes, status, expiry | OIDC/OAuth AS, OS keystore при необходимости | validate audience, state/PKCE, no credential passthrough |
| Parser | PDF/text + source metadata | VisitRecord, warnings, provenance | безопасная PDF библиотека, Zod | sandbox/no network, no LLM by default |
| Sync Engine | snapshot/filter, manifest, user initiation | delta, checkpoint, counts, status | adapter/parser/local storage | lock per user; bounded batch, cancel |
| MCP Server | requests + authenticated subject; mock | JSON tools; выбранный detail | TS MCP SDK, zod | tool scopes+rate limit; no arbitrary URLs/IDs; synthetic-only guard |
| ChatGPT App | connect/status/preview/sync via confirmed action | краткие карточки и detail, ошибки | remote MCP, optional SDK UI | никаких токенов/health secrets в widget, не обещает Health |
| Local vault | исходный PDF + normalized metadata (opt-in) | read by opaque id, export/delete | OS encryption/keychain | per-user encrypted directory, retention/cancel |

## Сценарий и состояния
connect → внешняя страница нашей OAuth авторизации; там явно выбрать режим manual export/mock/authorized future. Для ручного режима пользователь сам входит в ЕМИАС и скачивает нужные протоколы; приложение не имитирует ЕМИАС login. В будущем после согласования доступ может делегироваться штатным путем у провайдера; в исследовании не найден внешний OAuth client. После установки grant: disconnected → pending_consent → ready → syncing → ready/partial/reauth_required/error. Auth reauth возвращает пользователя на внешний разрешённый flow, не собирает секреты в чат. disconnect отменяет задания, отзывает grant нашего сервиса; для upstream поддерживаемый revoke либо инструкция отзыва на официальном сайте.

## Алгоритм синхронизации
1. Пользователь выбирает диапазон и подтверждает source/target. Создать sync ID и lock per-account; никаких cron. В manual mode выбор файлов — snapshot только выбранных записей, не всего архива.
2. Walk complete source snapshot по подтверждённому cursor/pages либо локальным файлам; ограничить memory, concurrency 1–2 (proposal), backoff+jitter по Retry-After, ограниченный максимум попыток. Для длинного интервала разбить запрос; сохранять checkpoint и scope. Не повторять auth failures бесконечно.
3. Если provider гарантирует стабильный visit/document ID, ключ = tenant+source+ID; документ соотнести с visit только по источнику. Без IDs — локальный opaque UUID и байтовый SHA-256 per-user; identical bytes дедуп, но возможны разные медицинские записи с одинаковым содержанием. Не считать дату+врач уникальной. Для разной версии PDF использовать semantic fingerprint по исходным секциям (не вместо оригинала); потенциальный конфликт предложить пользователю сопоставить. Сохранять отдельные revisions; PDF метаданные могут менять байты без изменения текста.
4. Delta: new / unchanged / changed / ambiguous / unavailable. Если есть подтверждённые updatedAt или cursor delta, использовать с overlap+dedup. Пока нет — повторный bounded snapshot, сравнение IDs/versions/hashes. Старый документ не перезаписывать silently; помечать superseded. Удаление подтверждать только authoritative tombstone или завершённым эквивалентным полным snapshot; при partial или manual selection не делать вывод об удалении. Missing → unavailable/needs_review.
5. Commit atomic manifest после batches; lastAttemptAt, lastSuccessAt, range, counts, completeness, errors, observedAt. Успех только полного согласованного snapshot; частичный результат отдельно. При 401 сохранить checkpoint, остановиться, запросить повторный вход. При disconnect отменять и удалять credentials; пользователь выбирает локальный архив.
6. Read list/detail использует уже импортированный выбранный snapshot, НЕ sync автоматически. В stateless режиме первый sync возвращает результат/manifest на стороне пользователя, при завершении сессии доступ исчезает. Не выдавать его за устойчивый импорт.

## JSON Schema контракты MCP (проект, не реализация)
Схемы ниже описывают предполагаемый собственный API; имена/лимиты не EMIAS. JSON Schema 2020-12; реализация MCP SDK адаптирует references согласно поддерживаемой версии. Для общих definitions используем локальный #/$defs. Все inputs additionalProperties false. Ответ union success конкретного tool или Error — транспортное 401/403 по OAuth спецификации для auth challenge, application error с isError для предметных ошибок.
```json
{
 "$defs":{
  "Empty":{"type":"object","additionalProperties":false},
  "Date":{"type":"string","format":"date"},
  "Id":{"type":"string","minLength":1,"maxLength":128},
  "Cursor":{"type":"string","minLength":1,"maxLength":512},
  "Range":{"type":"object","properties":{"from":{"$ref":"#/$defs/Date"},"to":{"$ref":"#/$defs/Date"}},"additionalProperties":false},
  "Connection":{"type":"object","required":["state","mode"],"properties":{"state":{"enum":["disconnected","pending_consent","ready","reauth_required"]},"mode":{"enum":["mock","manual_export","authorized_provider"]},"expiresAt":{"type":["string","null"],"format":"date-time"},"nextAction":{"enum":["none","connect","select_files","reauth"]}},"additionalProperties":false},
  "Summary":{"type":"object","required":["id","date","documentCount"],"properties":{"id":{"$ref":"#/$defs/Id"},"date":{"type":["string","null"],"format":"date"},"title":{"type":["string","null"]},"institution":{"type":["string","null"]},"specialty":{"type":["string","null"]},"documentCount":{"type":"integer","minimum":0},"revision":{"type":"string"}},"additionalProperties":false},
  "Detail":{"type":"object","required":["summary","originalText","completeness"],"properties":{"summary":{"$ref":"#/$defs/Summary"},"originalText":{"type":"string"},"sections":{"type":"array","items":{"type":"object","required":["heading","text"],"properties":{"heading":{"type":"string"},"text":{"type":"string"},"page":{"type":"integer","minimum":1}},"additionalProperties":false}},"completeness":{"enum":["complete","partial","unreadable"]},"nextCursor":{"type":["string","null"]},"warnings":{"type":"array","items":{"type":"string"}},"documentRefs":{"type":"array","items":{"$ref":"#/$defs/Id"}}},"additionalProperties":false},
  "List":{"type":"object","required":["items","nextCursor","completeness"],"properties":{"items":{"type":"array","maxItems":50,"items":{"$ref":"#/$defs/Summary"}},"nextCursor":{"type":["string","null"]},"completeness":{"enum":["complete","partial","unknown"]}},"additionalProperties":false},
  "SyncStatus":{"type":"object","required":["state","lastSuccessAt"],"properties":{"state":{"enum":["never","running","complete","partial","failed","cancelled","reauth_required"]},"syncId":{"type":["string","null"]},"lastAttemptAt":{"type":["string","null"],"format":"date-time"},"lastSuccessAt":{"type":["string","null"],"format":"date-time"},"range":{"$ref":"#/$defs/Range"},"counts":{"type":"object","properties":{"new":{"type":"integer","minimum":0},"changed":{"type":"integer","minimum":0},"unchanged":{"type":"integer","minimum":0},"ambiguous":{"type":"integer","minimum":0},"unavailable":{"type":"integer","minimum":0},"failed":{"type":"integer","minimum":0}},"additionalProperties":false}},"additionalProperties":false},
  "Error":{"type":"object","required":["error"],"properties":{"error":{"type":"object","required":["code","message","retryable"],"properties":{"code":{"enum":["NOT_CONNECTED","REAUTH_REQUIRED","FORBIDDEN","CONSENT_REQUIRED","INVALID_RANGE","INVALID_CURSOR","NOT_FOUND","RATE_LIMIT","SOURCE_UNAVAILABLE","DOCUMENT_UNREADABLE","PARTIAL_SYNC","SYNC_BUSY","POLICY_BLOCKED","INTERNAL"]},"message":{"type":"string"},"retryable":{"type":"boolean"},"retryAfterSeconds":{"type":"integer","minimum":0}},"additionalProperties":false}},"additionalProperties":false}
 },
 "tools":[
  {"name":"connect_emias","inputSchema":{"$ref":"#/$defs/Empty"},"outputSchema":{"oneOf":[{"$ref":"#/$defs/Connection"},{"$ref":"#/$defs/Error"}]}},
  {"name":"disconnect_emias","inputSchema":{"type":"object","properties":{"deleteLocalArchive":{"type":"boolean","default":false}},"additionalProperties":false},"outputSchema":{"oneOf":[{"$ref":"#/$defs/Connection"},{"$ref":"#/$defs/Error"}]}},
  {"name":"get_emias_connection_status","inputSchema":{"$ref":"#/$defs/Empty"},"outputSchema":{"oneOf":[{"$ref":"#/$defs/Connection"},{"$ref":"#/$defs/Error"}]}},
  {"name":"get_medical_visits","inputSchema":{"type":"object","properties":{"from":{"$ref":"#/$defs/Date"},"to":{"$ref":"#/$defs/Date"},"limit":{"type":"integer","minimum":1,"maximum":50,"default":20},"cursor":{"$ref":"#/$defs/Cursor"}},"additionalProperties":false},"outputSchema":{"oneOf":[{"$ref":"#/$defs/List"},{"$ref":"#/$defs/Error"}]}},
  {"name":"get_medical_visit","inputSchema":{"type":"object","required":["id"],"properties":{"id":{"$ref":"#/$defs/Id"},"cursor":{"$ref":"#/$defs/Cursor"}},"additionalProperties":false},"outputSchema":{"oneOf":[{"$ref":"#/$defs/Detail"},{"$ref":"#/$defs/Error"}]}},
  {"name":"sync_medical_visits","inputSchema":{"type":"object","required":["range","idempotencyKey"],"properties":{"range":{"$ref":"#/$defs/Range"},"idempotencyKey":{"$ref":"#/$defs/Id"}},"additionalProperties":false},"outputSchema":{"oneOf":[{"$ref":"#/$defs/SyncStatus"},{"$ref":"#/$defs/Error"}]}},
  {"name":"get_last_sync_status","inputSchema":{"$ref":"#/$defs/Empty"},"outputSchema":{"oneOf":[{"$ref":"#/$defs/SyncStatus"},{"$ref":"#/$defs/Error"}]}}
 ]
}
```
Range inclusive clinical dates; validate from<=to; initial UX explicitly selects range/all rather than silent unlimited. Cursor bound to principal/query/snapshot/TTL, no raw source credential. Empty result valid. Detail chunk cursor references snapshot+doc; preserve full text across pages (no silent truncation). No source URLs to confidential PDFs. Output Detail is transport view; canonical model 04 remains lossless.
- connect (state writes): tool only provides status/handoff, OAuth UI handles auth, no username/password inputs. P0 optional if synthetic test only.
- disconnect (destructive if deleting archive), sync (mutation of local index) require explicit confirmation on trusted UI/backend. Model boolean cannot substitute consent. Scope connection:manage / visits:sync.
- status/list/detail read-only; scope visits:read; no automatic sync by list. status may use connection:read.
- Annotations readOnlyHint for read-only; destructiveHint where delete; idempotentHint only after proven key semantics. MCP annotations aid UI, not access control. No tools for write medical record, booking or diagnosis.

## Минимальный стек (после согласования)
Node.js LTS, TypeScript strict, npm official SDK @modelcontextprotocol/sdk+Zod, built-in fetch and filesystem/crypto for local stage, PDF text extraction library reviewed separately, Vitest or node:test, MCP Inspector. Optional local REST endpoints only if necessary for OAuth/callback/consent; no separate microservices. HTTPS streamable HTTP/Secure MCP Tunnel for synthetic dev test if account permits. Prefer established OAuth AS to writing security-critical auth server. local manifest JSON atomic rename or SQLite only when size/concurrency warrant. PostgreSQL not necessary; no managed cloud medical DB. One small process/container after permission; avoid Vercel/Neon for health records until residency/retention assessment. Prototype costs: local zero incremental infrastructure; hosted monthly cost TBD, depends on required legal hosting and auth. Separate infra budget from development days.
