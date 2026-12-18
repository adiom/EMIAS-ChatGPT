# OpenAI: четыре разных поверхности
См. реестр 01, H1–H6. Состояние 18.12.2026.

| Технология | Что делает | Чего не доказывает |
|---|---|---|
| Health | подключает поддерживаемые источники, сам синхронизирует данные, использует в персональном контексте | произвольный API импорта Encounter / DocumentReference |
| Apps SDK / Plugins | интерфейс и tools в разговоре через MCP, авторизация в собственном сервисе | попадание в медицинское хранилище Health |
| Connectors / custom MCP | получение внешнего контекста по вызову | Health sync, OH/PHI compliance |
| OpenAI API / Healthcare | отдельные договорные/enterprise продукты и API для приложений | доступ к Health пользователя или импорт туда |

## A — настоящий Health
[Health in ChatGPT](https://help.openai.com/en/articles/20001036-health-in-chatgpt): поддерживаемые американские patient portals, One Medical, лаборатории, Apple Health и Android Health Connect. Справка указывает доступность для подходящих аккаунтов в США, включая Android, web, desktop, iOS. Возможность подключения может зависеть от аккаунта и организации. РФ/ЕМИАС в перечне не указаны. Механизм интеграции с US-провайдерами объясняется в [анонсе](https://openai.com/index/introducing-chatgpt-health/) через b.well; health apps проходят особую проверку. Справка новее анонса: не переносить старые обещания изоляции на произвольный MCP/обычные разговоры. Не найден ни SDK регистрации произвольной ЭМК, ни endpoint записи осмотров, ни публичная программа самостоятельного подключения российского провайдера.

**Блокирующее действие:** запросить у OpenAI официальный путь onboarding поставщика, допустимые регионы/категории, модель данных, договоры, security review. У ЕМИАС запросить официальное разрешение/интерфейс. Без письменного подтверждения не создавать «нативный Health connector». Даже наличие FHIR у Health Connect/Apple Health не доказывает импорт клинических документов в Health; не превращать осмотры в фиктивные фитнес-метрики.

## B — обычный plugin
[Apps SDK](https://developers.openai.com/apps-sdk/): связанные проверенные старые URL ведут на документацию Plugins. [MCP server](https://developers.openai.com/plugins/build/mcp-server) описывает инструменты, JSON Schema, транспорт и опциональный UI. [Connect and test](https://developers.openai.com/plugins/deploy/connect-chatgpt) описывает custom MCP через HTTPS streamable HTTP или Secure MCP Tunnel для частного сервера; доступ зависит от политики аккаунта/рабочего пространства. Это техническая возможность для синтетических записей, а не разрешение на реальную медкарту.

### Критическое отличие технической возможности от разрешённости
[Plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines):
- §3.5(a-c): требуется законное разрешение стороннего сервиса и соблюдение его условий; неофициальные коннекторы не проходят approval; нельзя обходить ограничения.
- §4.2(b): запрещена обработка Restricted Data, включая PHI и секреты аутентификации. §4.2(c) допускает некоторые регулируемые чувствительные данные при строгой необходимости, законном согласии и раскрытии, но не отменяет запрет PHI.
- §1.4: demo account с синтетическими sample data без недоступного MFA; не предоставлять настоящую ЭМК reviewers.
- §4.1: политика конфиденциальности. Проверка разработчика, support contact, review.
Следствие: нельзя публиковать неофициальный EMIAS connector с именованными осмотрами и считать пользовательское согласие достаточным. Не установлено, что частный custom MCP освобождён от требований и допустим для реальных осмотров. До разрешения OpenAI/ЕМИАС и юридической проверки — только синтетика. Не маскировать коннектор под другие данные, не обещать HIPAA по факту наличия OAuth.

## Два разных доверительных контура
1. ChatGPT → собственный MCP: OAuth 2.1, authorization code + PKCE S256, state, resource/audience binding; discovery protected-resource metadata + AS metadata; CIMD, DCR или заранее зарегистрированный client (по актуальному [auth guide](https://developers.openai.com/plugins/build/auth) и [MCP spec](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)). Проверять issuer, audience, expiry, scope и subject на каждом вызове.
2. Пользователь → ЕМИАС: собственный штатный вход/разрешённое делегирование. OpenAI OAuth не авторизует доступ к ЕМИАС. Отсутствует подтверждённая регистрация OAuth client для ЭМК. Не передавать upstream токены в MCP, не выдавать credential-passthrough.

## Конфиденциальность
Обычный plugin может передать structuredContent/text модели в контексте разговора. Поля UI, исключённые из model content, не превращаются в защищённое хранилище. Не считать данные невидимыми для платформы и не обещать удаление из уже сформированных разговоров после disconnect. Сверить актуальные настройки ChatGPT, privacy policy, сроки хранения и legal basis до живого теста.
[OpenAI for Healthcare](https://openai.com/index/openai-for-healthcare/) и [ChatGPT for Healthcare](https://help.openai.com/en/articles/20001046-chatgpt-for-healthcare) — отдельная организационная конфигурация. [BAA API](https://help.openai.com/en/articles/8660679-getting-a-business-associate-agreement-for-the-openai-api) — для PHI в API, доступность/eligible endpoints и управление организацией. [Data controls](https://developers.openai.com/api/docs/guides/your-data) описывает default abuse-monitoring retention до 30 дней и особые режимы; настройки API не переносятся на consumer ChatGPT. BAA не является разрешением на импорт Health и не отменяет РФ закон.

## Альтернативы
1. Наиболее близкая **доступная сейчас**: скачать выбранный протокол штатно, проверить локально, самостоятельно приложить в подходящий приватный разговор/Health, если его текущий интерфейс и условия это допускают. Это файл для контекста, не подключённый медицинский источник; не обещать автоматическую долговременную синхронизацию. Сначала проверить политику, регион и допустимость передачи, исключить данные третьих лиц.
2. Локальный менеджер выгрузок/нормализации (без передачи на сервер) + synthetic MCP proof of concept. После разрешений — собственный private connector, ручные запросы и явно выбранный диапазон.
3. Официальное партнёрство — только путь к A. Перспективнее B при требовании настоящей Health-синхронизации, но сроки и условия неизвестны.
