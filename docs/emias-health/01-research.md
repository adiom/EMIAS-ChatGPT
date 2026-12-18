# EMIAS Health Connector — исследовательский отчёт
Дата среза: 18 декабря 2026 г. Статус: проект решения, разработка не начата.

## Решение
**NO-GO для публичного плагина с реальными осмотрами в текущем виде.** Не найдено публичного developer API записи медицинских ресурсов в Health. Кроме того, правила каталога OpenAI (§3.5, §4.2) препятствуют публикации неофициального коннектора и обработке PHI. **GO для исследования локального импорта собственных PDF и синтетического прототипа MCP**, после согласования. Нативный Health — отдельный партнёрский трек. Не обещать пользователю «синхронизировано с Health».

| Направление | Доказательство | Статус |
|---|---|---|
| Health принимает данные поддерживаемых провайдеров | [H1], [H2] | официально |
| Открытый write/import API Health для независимого разработчика | в проверенных [H1–H5] нет документации | не подтверждён; блокер |
| Обычный MCP отдаёт контекст модели | [H4], [H5] | официально |
| Публикация unofficial connector / PHI | [H3] §§3.5, 4.2 | запрет в каталоге |
| Протоколы приёмов в ЭМК | [E1] | официально |
| Выгрузка оригинала приёма в гостевом UI | [E4] код | реализована третьей стороной; не проверена на живом аккаунте |
| Полный текст приёма по идентификатору | [E5] описание автором | заявлено; нет доступной схемы API |
| Публичный OAuth ЕМИАС третьим сторонам | не обнаружен | блокер автоматизации |
| Временный доступ к отдельным разделам ЭМК | [E2] | официально, назначение доступа требует проверки |

## Методология
Открыты официальные страницы Health, OpenAI Plugins (старые Apps SDK URL перенаправляются), MCP, московских медучреждений и законы. По GitHub проверены деревья файлов, полный код загрузчика, guide Botkin, PDF parser, C# Client, результаты поиска issues/PR/commits и лицензии. «Официально» — опубликованное владельцем системы; «код» — поведение стороннего репозитория, не гарантия действующего API; «заявлено» — описание автора; «гипотеза» — требует проверки. Не входили в личный кабинет, не обращались к медицинской карте или токенам пользователя, не проводили живые тесты. Целевой репозиторий adiom/EMIAS-ChatGPT проверен через GitHub: пустой, веток и существующих соглашений нет. Не изменены код/зависимости.

## Существующие реализации
| Проект | Язык | Осмотры | Авторизация | MCP | Активность / лицензия |
|---|---|---|---|---|---|
| Botkin [E3] | Python, JS | guide упоминает историю, архив и PDF parser — не клиент осмотров | ручной вход, описана внутренняя JWT-сессия | заявлен для собственного архива | AGPL-3.0; 1719 commits на странице, issue #344 от 25.07.2026 |
| EMIAS MCP Гуськова [E5] | TS/Node | заявлены даты, диагнозы, рекомендации, детальные документы | не раскрыта | официальный SDK, HTTP | заявлен рабочим личным инструментом; публичный код/лицензия не установлены |
| smartmanru downloader [E4] | JS/Node/Playwright | оригиналы в разделе приёмов, всё время, пагинация | временный гостевой доступ | нет | push 20.08.2026; license null, LICENSE нет |
| rincew1nd EmiasClient [E6] | C# | не найдено чтение протоколов: запись/расписание | OMS-модели, иной интерфейс | нет | push 09.07.2021; MIT |

### Рекомендации по переиспользованию
- Botkin: изучить организацию архива и формат записей; AGPL требует анализа обязательств, включая предоставление исходников сетевым пользователям модифицированной программы. Не копировать код в закрытый проект без проверки. Parser анализов отправляет текст в API, ориентирован на числовые показатели и локальные пути, не на точные протоколы осмотров; не включать в MVP. Guide не является поддерживаемым API SDK, содержит чувствительные примеры, не переносить их.
- Гуськов: запросить документацию/лицензию и совместимость multi-user, спросить про официальный способ авторизации; файловый кэш и одиночный сервер не подходят как есть. Никаких предположений о его внутренних endpoint.
- Downloader: наиболее близкое доказательство оригинальной выгрузки приёмов. Изучить поведение, но отсутствие лицензии не даёт разрешения копировать/распространять. Запросить разрешение или независимая реализация после одобрения доступа. Не перенимать хранение секретов в .env, снимки экрана, логирование названий, эвристики записи по позиции строки. Код не публикуется в каталог без согласования.
- EmiasClient: MIT, но задача записи к врачу не равна истории осмотров. Исключить.
- Поиск GitHub по emias дал множество slot/schedule-ботов; поиск кода Botkin по emias пуст, но дерево файлов выявило guide и parser. Искали issues/PR/commits по emias: issue [#344](https://github.com/botkin-health/Botkin/issues/344) относится к форматированию markdown, не к API; PR поиск пуст; [коммит 1dc8326](https://github.com/botkin-health/Botkin/commit/1dc83262ab35b3462e3acd42ca44c2774bd9003f) касается извлечения показателей из PDF, не осмотров. Отсутствие результата поиска не означает отсутствия иных реализаций.

## Реестр источников
- H1 [Health in ChatGPT](https://help.openai.com/en/articles/20001036-health-in-chatgpt), актуальная справка; поддерживаемые источники и регион США.
- H2 [Introducing ChatGPT Health](https://openai.com/index/introducing-chatgpt-health/), 07.01.2026, обновление 23.07.2026; b.well и дополнительный security review. Старые описания изоляции сверять с H1.
- H3 [Plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines), §§3.5, 4.2, 1.4.
- H4 [Build MCP server](https://developers.openai.com/plugins/build/mcp-server), [Connect and test](https://developers.openai.com/plugins/deploy/connect-chatgpt).
- H5 [Authentication](https://developers.openai.com/plugins/build/auth), [MCP 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization).
- H6 [OpenAI for Healthcare](https://openai.com/index/openai-for-healthcare/), [BAA](https://help.openai.com/en/articles/8660679-getting-a-business-associate-agreement-for-the-openai-api), [Data controls](https://developers.openai.com/api/docs/guides/your-data).
- E1 [Новости городской поликлиники: протоколы и скачивание](https://gp46.mos.ru/eip-news/gp46_26), [ЭМК EDS: протоколы с 2017 года](https://eds.msk.ru/electronic-medical-record.html) — не обещание полноты для любого пациента.
- E2 [Городская поликлиника: временный доступ](https://gp166.mos.ru/news/Moskvichimogutpredostavitvrachamizchastnykhidrugikhklinikvremennyydostupkelektronnoymedkarte/), [описание выбора разделов и срока](https://gp166.mos.ru/news/Moskvichiboleetysyachirazpodelilissvrachamifederalnykhichastnykhklinikinformatsieyizsvoikhelektronny/).
- E3 [Botkin](https://github.com/botkin-health/Botkin), [guide](https://github.com/botkin-health/Botkin/blob/main/docs/emias_extraction_guide.md), [parser](https://github.com/botkin-health/Botkin/blob/main/scripts/import/parse_lab_pdfs.py), [LICENSE](https://github.com/botkin-health/Botkin/blob/main/LICENSE); дерево main 811744bd66c367ad22c5a41d33ffa76280141ca2.
- E4 [downloader](https://github.com/smartmanru/emias-medical-record-downloader), [код](https://github.com/smartmanru/emias-medical-record-downloader/blob/main/emias-download.mjs), дерево 93553ba3ddaa5f3afeed97eea5f7f9648116cc4d.
- E5 [EMIAS MCP](https://guskov.tech/projects/emias-mcp), карточка личного проекта без обнаруженного публичного репозитория.
- E6 [EmiasClient](https://github.com/rincew1nd/EmiasClient), [Client.cs](https://github.com/rincew1nd/EmiasClient/blob/master/EmiasClient.API/Client.cs).
- L1 [152-ФЗ](https://mintrud.gov.ru/docs/laws/130), [ст. 10](https://www.consultant.ru/document/cons_doc_LAW_61801/26edb2934b899bf9c74c3a8f7e574651c6565e6d/), [ст. 12](https://www.consultant.ru/document/cons_doc_LAW_61801/e4ebbe1780de623c7cf32a59ca82a7bb523a25dd/), [ст.18](https://www.consultant.ru/document/cons_doc_LAW_61801/cbf4e15b7c330f9372e876cdf2bc928bad7950ef/), [письмо Минцифры](https://www.consultant.ru/document/cons_doc_LAW_511584/).
- L2 [323-ФЗ](https://minzdrav.gov.ru/documents/7025-federalnyy-%C2%ADzakon-323-), [ст.13](https://www.consultant.ru/document/cons_doc_LAW_121895/9f906d460f9454a8a0d290738d9fc2798c1e865a/).
