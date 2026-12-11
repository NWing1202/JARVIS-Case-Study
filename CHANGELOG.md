# Changelog — J.A.R.V.I.S.

Все заметные изменения проекта. Формат — упрощённый Keep a Changelog.

**Ведение (воркфлоу):** после исправлений и перед каждым пушем —
`python tests/selfcheck/sync_changelog.py` (дописывает коммиты с прошлого
маркера в `[Unreleased]`); при выпуске версии —
`python tests/selfcheck/sync_changelog.py --release 4.1.0` (переносит
`[Unreleased]` в датированный релиз). Детальный журнал работ —
[`docs/state.md`](docs/state.md) (§3.x), сводные версии — здесь.

## [4.8.1] - 2026-12-12
Честность каталога моделей и тишина в сети.

### Fixed
- **Один каталог моделей для интерфейса и сервера**: список в дропдауне и проверка выбранной модели теперь строятся одной функцией. Раньше новая бесплатная модель шлюза Kilo выбиралась в интерфейсе, но сервер отвергал её и молча отвечал дефолтной моделью.
- **Чистка мёртвых моделей**: записи Kilo, которых больше нет в свежем каталоге шлюза, убираются из списка автоматически (обновление каталога — в 00:00 и лениво при открытии списка). Закреплённые в конфигурации модели остаются видимыми серыми, чтобы выбранная модель не исчезала из шапки.
- **Честное уведомление при откате**: если выбранная модель недоступна, интерфейс получает явное сообщение и реальную модель в шапке, а не показывает отвергнутую.
- **Запуск браузера**: защищённый системный процесс больше не роняет запуск встроенного браузера (ошибка чтения списка процессов обрабатывается по-процессно).

### Changed
- **Сеть MCP-процессов выключена по умолчанию**: capability `internetClient` выдаётся только по явному тумблеру, который сохраняется между сессиями.

Гейты: unit **2827/0**, smoke и e2e ALL PASS, живой чек выбора модели PASS.

## [4.8.0] - 2026-12-11
MCP-остаток: настоящая песочница для stdio-серверов.

### Added
- **AppContainer-изоляция MCP-процессов**: stdio-серверы запускаются в Windows AppContainer поверх Job Object. Файловая система видна только по явным грантам (папка исполняемого файла, рабочая папка, существующие пути из аргументов, дополнительные пути сервера), сеть доступна только при capability `internetClient`. Временные файлы и кэши перенаправлены в папку профиля контейнера.
- Настройки песочницы: глобальные (AppContainer вкл/выкл, сеть вкл/выкл) и для каждого сервера (включено/выключено, дополнительные пути, сеть).

### Changed
- Если песочница недоступна (не Windows или сбой профиля), сервер стартует обычным процессом с предупреждением в логе.

### Security
- Незагранченные файлы недоступны MCP-процессу — проверено ядром Windows в тестах (независимая проверка токена и отказа доступа). При отказе песочницы действует прежнее поведение, поэтому остаточный риск честно остаётся там.

Гейты: MCP-набор **120/120**, полный unit **2820/0**, smoke и e2e ALL PASS.

## [4.7.0] - 2026-12-11
MCP-хвосты: удалённые серверы и ограничение их процессов.

### Added
- **HTTP/SSE-транспорт MCP-клиента**: подключение серверов по URL — Streamable HTTP (ответ JSON или потоком SSE, сессия, завершение) и legacy HTTP+SSE. В конфиге сервера появились транспорт, URL и HTTP-заголовки; значения заголовков в интерфейс не отдаются (только имена).
- **Форма MCP-сервера в настройках**: выбор транспорта, URL, строки заголовков — рядом со стандартными полями локального сервера.
- **Изоляция MCP-процессов**: локальные серверы запускаются в Windows Job Object с лимитами памяти и числа процессов и гарантированной зачисткой дерева при остановке; настройки изоляции доступны в шестерёнке.

### Changed
- Синхронный запуск хелперов агента из его рабочей области: CLI-хелпер возвращает свой вывод и код возврата (GUI-скрипты по-прежнему стартуют асинхронно); применение хелпера учитывается в счётчиках навыка.

### Security
- **Остаточный риск, честно:** Job Object ограничивает ресурсы и удерживает дерево процессов, но НЕ изолирует файловую систему и сеть — MCP-сервер по-прежнему работает с правами владельца. Полная песочница (AppContainer/отдельный пользователь) не реализована.
- Заголовки авторизации MCP хранятся только в локальном конфиге, не логируются и не возвращаются модели.

Гейты: MCP-набор **112/112**, полный unit **2812/0**, сборка фронта, smoke и e2e ALL PASS, UI-скрины проверены.

## [4.6.1] - 2026-12-06
Стабильность веб-интерфейса после перезагрузки страницы.

### Fixed
- **Пустой чат после F5**: клик по чату в истории мог открыть пустоту, потому что холодный старт браузера (`browser_watch`, до 30 с ожидания встроенного окна плюс запуск движка) занимал последовательную очередь WS-кадров и задерживал загрузку чата. Медленные кадры теперь выполняются фоном и не блокируют остальные; проверено живой пробой (карточка вложения появляется за доли секунды). unit **2785/0**, smoke и e2e ALL PASS.

## [4.6.0] - 2026-12-06
MCP в обе стороны: сервер наружу, панель управления и нативные схемы инструментов.

### Added
- **MCP-сервер наружу** (`POST /mcp`): Jarvis публикует свои инструменты под той же авторизацией, что и веб-API. Наружу отдаются безопасные инструменты; повышенные рисками - только по явному списку разрешённых. Вызов идёт через тот же агентный гейт, без рекурсии MCP и без встроенных опасных инструментов.
- **Панель MCP** в настройках: список серверов со статусами, добавление/изменение/удаление, включение, перезапуск и проверка. Ключи окружения в интерфейс не отдаются - только их имена; конфиг пишется атомарно.
- **Нативные схемы инструментов** (`mcp__<server>__<tool>`): инструменты подключённых серверов видны модели напрямую, со своими JSON-схемами. Флаг `native_tools` на сервер (по умолчанию включён), капы 50 на сервер и 100 всего.

### Changed
- **Безопасность MCP**: риск нативных инструментов фиксирован как повышенный (метаданным сервера не доверяем), аргументы принимаются только из схемы сервера, лишний аргумент запрещён, объявления снимаются при выгрузке или перезапуске сервера.
- **Панель модулей**: в списке появились MCP, Vision, документация инструментов и карта возможностей; браузер больше не заглушка.
- **Настройки**: вкладки прокручиваются по горизонтали без сжатия, тело вкладки прокручивается отдельно, модалка шире - без наслоений.

Гейты: unit **2780/0**, Jest **82/82**, сборка фронта, smoke и e2e ALL PASS, UI-скрины проверены.

## [4.5.0] - 2026-12-05
MCP-клиент: Jarvis подключает внешние MCP-серверы.

### Added
- **MCP-клиент** (`stdio`): собственный JSON-RPC-клиент плагина `mcp` без внешнего SDK; конфиг серверов хранится локально (`data/mcp_servers.json`).
- **Инструменты для модели**: `mcp_list_servers`, `mcp_list_tools` и `mcp_call`. Вызов сервера идёт карточкой подтверждения (повышенный риск), списки - без подтверждения.

### Security
- Дочерний процесс MCP-сервера получает только белый список окружения плюс явно указанные сервером переменные; окна консоли не всплывают, дерево процессов добивается при остановке.

### Changed
- **Каталог моделей**: записи шлюза, которых больше нет в живом каталоге, помечаются недоступными и не висят в выборе как живые.

Гейты: unit **2734/0**, smoke и e2e ALL PASS.

## [4.4.0] - 2026-11-28
Волна 6 «Глаза и руки», ломтик 2 «Глаза»: локальное зрение — Gemma 3 4B
через llama.cpp, по требованию, с честными предупреждениями.

### Added
- **Гемма — локальные глаза** (`vision_look`): Джарвис смотрит на экран
  / окно по названию / область экрана / картинку-файл глазами
  локальной нейросети (Gemma 3 4B, llama.cpp на видеокарте) и описывает
  словами то, чего OCR не видит. Модель не висит в памяти постоянно:
  грузится при первом взгляде (~10–30 с, в чате приходит предупреждение
  «грею Гемму»), выгружается после 10 минут простоя (настраивается).
  Если видеокарта занята (мало VRAM) — Джарвис честно спросит:
  подождать / медленный CPU-режим / отмена.
- **Авто-взгляд на скриншотах**: если на скрине почти нет текста
  (OCR вернул < 200 символов), Гемма описывает кадр в том же вызове —
  без лишних вопросов. Выключается во вкладке «Ядро».
- **Описания картинок-вложений**: прикреплённая картинка без текста
  (раньше — честный отказ) теперь описывается Геммой. Отдельный
  выключатель в «Ядре».
- **Кроп скриншотов**: `take_screenshot` и `vision_look` умеют снять
  только конкретное окно (по подстроке заголовка) или область экрана
  [x,y,ширина,высота] — OCR и взгляд идут по вырезке, точнее.
- **Настройки Геммы во вкладке «Ядро»**: мастер-выключатель,
  авто-взгляд, описания вложений, минуты до выгрузки.

### Fixed
- **Урок тестов**: полный прогон юнит-тестов мог родить НАСТОЯЩИЙ
  llama-server на машине (тесты звали реальный менеджер через флаги по
  умолчанию) — тесты OCR-слоя выключают Гемму явно, менеджер проверяет
  ровно тот бинарник, который собирается запустить.

### Коммиты с прошлого маркера

- v4.2.0: release - changelog (wave 6 slice 1 + UI elasticity + window resize) (`61a71c2`)
- wave 6 slice 2 'Eyes' (owner grill В1-В7 07.11): Gemma 3 4B via llama.cpp llama-server on demand - core/vision.py manager (piper pattern: Popen+lock+timer, port 8788, health gate, VRAM check 4.5GB via nvidia-smi with honest need_room, idle unload via core_settings vision_idle_unload_min, PID-file orphan guard, startup log tail in errors); plugin vision v1.0.0 with tool vision_look (ELEVATED, sources: screen / window by title substring via EnumWindows / bbox [x,y,w,h] / file in allowed roots with the SAME sensitive denylist as fs_api - denylist moved to files_plugin.is_sensitive_name as single source); screen plugin 1.1.0: take_screenshot gained window_title/bbox crops AND auto-look (OCR<200 chars + flags -> Gemma look INSIDE the approved tool call, В5 no extra card, honest vision_* fields); attachments: empty OCR now triggers Gemma description instead of refusal (В3 flag vision_describe_attachments, def true); core_settings: 4 keys (vision_enabled/vision_auto_look/vision_describe_attachments/vision_idle_unload_min, bool type added to _coerce) + rows in 'Ядро' tab; vision_status frames mid-tool via new dispatch on_tool_event callback (same pattern as on_confirm, only for WS path, REST unchanged) -> front renders as plaque in activity bar (TTL 30s warming / 8s terminal, PLUGIN_META.vision Eye icon). Owner decisions В1 (VRAM question by words in chat) В2 (strict -ngl 0 CPU mode) В6 (chat line only). Tests: offline stand with fake llama-server (HTTP stub) + mocked nvidia-smi: manager 14 (cold/reuse/need_room/cpu/failed/idle+busy-guard/pid/stale-kill/events), plugin 10, autolook 9, attachments 7; old document-extract tests pinned vision OFF after full-suite run spawned REAL llama-server on 8788 (caught live, killed, spawn guard via cmd[0] check added); run_stream fakes in 6 test files gained on_tool_event kwarg. unit 2363/0, Jest 63/63, smoke ALL PASS, e2e ALL PASS. Server restarted: vision v1.0.0 loaded, live log evidence 'llama-server готов (gpu) за 9.4 с' + attachment described (272 chars). Full-path probe (tests/dev/probe_vision_live.py) blocked on VPN drop - rerun when owner restores VPN. (`540033f`)
- wave 6: orphan llama-server fix (owner question 'does tray close child processes?' - honest answer was NO, owner approved both layers): (1) Windows Job Object with KILL_ON_JOB_CLOSE in core/vision.py._attach_job - job handle lives in the SERVER process so the kernel kills llama-server on ANY server death (tray exit/taskkill/crash/BSOD); terminate+CloseHandle in _terminate_locked (close also kills survivors - belt); honest degradation to idle-timer+PID-stale guard if job API unavailable; (2) graceful vision.shutdown() wired into FastAPI shutdown event in server.py. REAL ctypes lesson from live log 00:04 'Job Object недоступен': windll functions default restype c_int (32-bit signed) truncates kernel HANDLEs - explicit restype/argtypes (wintypes.HANDLE) are MANDATORY for every HANDLE-returning function; in tests the handle happened to fit 31 bits and masked the bug. Tests +6: real behavioral KILL_ON_JOB_CLOSE (child spawned, assigned, job closed -> child killed by kernel), reverse branch (terminate then close), wiring (attach on start / close on shutdown), job-unavailable degrade path, PID-stale guard as layer 2, server-shutdown hook via TestClient. unit 2369/0, smoke ALL PASS, server restarted (PID 18780) - owner's window reconnected itself. NB: owner was LIVE-testing vision at 00:00-00:04 (real 213-token generation in log); my test runs/taskkills hit their llama-server mid-test twice - idle-warmup recovers on next look. (`2b32356`)
- wave 6 vision fixpack from owner chat 'что у меня на экране' (07.11): (1) BUG - vision_look deleted the crop file BEFORE OCR, so ocr_text always came EMPTY for screen sources ('description + OCR pair' promise broken - main model could not cross-check Gemma's image against real text; OCR now runs first, file deleted after both); (2) vision_look + take_screenshot added to _READ_ONLY_TOOLS (screen reads - VERIFY INCONCLUSIVE noise removed, same class as web_fetch 04.10); (3) prompt rule 'ЭКРАН И КАРТИНКИ' - the model HALLUCINATED a screen description without taking a shot and confessed in-chat ('нарисовал содержимое экрана, не сделав снимка') + never offered vision_look spontaneously: rule says NEVER describe screen/picture from memory, take_screenshot = shot+text, vision_look = image description (Gemma sees pictures, main model does not), offer vision_look when asked 'what is on my screen', prefer window_title/bbox crops; (4) take_screenshot tool description now points to vision_look for image descriptions. Tests: screen-source pair test (description + non-empty ocr_text), prompt-rule presence test, read-only set test. unit 2372/0, smoke ALL PASS, server restarted PID 876, owner window reconnected. (`71655f4`)
- wave 6: model dropdown portal fix + half-frame Gemma looks (variant A, owner approved 08.11): (1) REGRESSION from v4.2.0 elasticity fix - model dropdown in statusbar was CLIPPED invisible by .statusbar-left{overflow:hidden} (nodes existed in DOM, nothing on screen - caught by looking at my own screenshot after counting nodes instead of visibility, 23.1 lesson); dropdown now renders via createPortal to document.body with fixed position from badge rect, smart direction (down, or up near screen bottom), clamped to window edges; outside-click closer ignores portal menu so item clicks select properly; (2) vision_look on full screen WIDER than 1600px now SPLITS the frame into left/right halves and looks TWICE ([Левая половина экрана]/[Правая половина экрана] sections in description) - double the effective pixels per mmproj pass, radical reduction of dark-theme hallucinations (owner case: Gemma saw 'Vim window' on a screen with no Vim); OCR stays single full-frame pass; window_title/bbox crops never split; halves count in result; tool description updated. Tests: wide->split (2 calls, sections, files cleaned, gen_s summed), narrow->single, window-crop->no split, + pair/readonly from previous pack. unit 2375/0, smoke ALL PASS, server restarted PID 6152, owner window reconnects itself. NOTE for owner: window needs one more 'Restart window (new front)' to pick the dropdown+halves bundle. (`8878c8b`)
- mini-slice 'multimodal models' (owner decisions 08.11: attachments as full images + capability map & probe): core/model_vision.py - KNOWN map (dots -> vision per owner's live test), one-time probe with UNGUESSABLE two-part marker (purple square + white dot - lesson: text-only nemotron guessed 'Red' on a single-color question, 01:28), cache data/runtime/model_vision_cache.json (TTL 7d, atomic merge), network errors (VPN) do NOT poison the cache (None=unknown, retry next connect) - poisoned-by-VPN cache was caught live and fixed; probe fires on change_model (also runs at session connect) and skips on fresh cache; jarvis_core: stage_document keeps data_b64 for images, _inject_pending_document collects _turn_images (cap 3/turn) for vision-capable models, _apply_image_blocks transforms ONLY the outgoing request's last user message into text+image_url blocks (history/chat file/F5 stay text - no base64 bloat), summaries strip data_b64; ws schedule_vision_probe guard. unit 2390/0, smoke ALL PASS, server PID 19656. NOTE: dots vision=False cached from VPN-off probes - re-probes automatically at next connect with VPN (network errors no longer cache). (`1f6763f`)
- multimodal probe robustness (live lessons 01:28-01:39): (1) two-part unguessable marker (purple square + white dot) - text-only nemotron GUESSED 'Red' on a single-color question; (2) only FACTS cache vision=False: gateway 4xx rejection or answer without markers; VPN/network errors and exotic fake-provider exceptions = unknown (None), cache untouched - VPN-off probing had cached dots as blind for a week; (3) global conftest fixture redirects vision-probe cache to tmp for the whole unit suite - change_model/effort tests' fake providers were honestly caching vision=False for real catalog ids into data/runtime. unit 2391/0, smoke ALL PASS, cache verified clean after full suite. (`5d0403d`)
- fixpack from owner chat 'Тестовый набор букв' (08.11, 3 items): (1) IRON PLAN GATE - owner: 'в режиме плана дотс сделал файл - возмутительно'; root cause found in chat MODE markers: the wave 5.1 gate only FILTERED the announced tools list, but dots knew tool names from the prompt rules text and emitted write_file anyway - dispatch executed it BEFORE the gate pause; now dispatch(plan_locked=True) blocks EVERYTHING except task_plan at EXECUTION level (DENIED message tells the model to plan first), run_stream passes plan_locked=not plan_approved (flips True after owner approval); models don't listen to instructions, dispatch does; (2) need_room VRAM plaque REMOVED from chat (owner: 'висит очень долго... не вот этой хренью заниматься') - shortage reaches the owner through the tool result text (model mentions it), push_status('need_room') gone; (3) composer generating hint text REMOVED entirely (owner: 'убери вообще текст оттуда, любой') - the long placeholder wrapped the input to 2-3 lines and became a scroll box on narrow screens; streaming placeholder is now empty; (4) prompt rule: attached images are ALREADY with the model (native vision or OCR in text) - vision_look is for SCREEN and on-disk files only, not for viewing attachments; vision_look has NO image_path argument (model invented it twice - DENIED honestly, now the rule names the exact arguments). unit 2393/0, smoke ALL PASS, server restarted PID 17116. (`ed28074`)
- plan approval marker + empty composer placeholder (owner chat 02:18-02:19, deep trace): the owner pressed 'Выполнить' and the model LIED afterwards ('файл ещё не создан — план ждёт одобрения'). Log trace: the gate DID pause (02:18:41 'цикл ждёт одобрения (1 шагов)'), the owner DID approve, the loop resumed - but the post-approval model call received NO signal that the plan was approved: the model only remembered its own write_file DENIED from the turn start, kept tools untouched, and ended the turn with text 'нажмите Выполнить' (420 chars, no tool calls). Tracker honestly stayed 0/1 because nothing was ever executed. FIX: after plan approval an explicit system block is appended to raw ('[СИСТЕМА: владелец ОДОБРИЛ план... исполняй план СЕЙЧАС]') so the next iteration knows; test asserts the marker lands in the post-approval context. ALSO: composer placeholder removed ENTIRELY (owner: any text in the input bubble counts - idle 'Спросите J.A.R.V.I.S. или поручите задачу...' included); states remain visible via buttons/indicators around the field. unit 2394/0 expected, smoke after restart. (`590be31`)
- fixpack round 2 (owner 08.11, screenshots): (1) TASK RESURRECTION - owner: 'опять таск не закрыт - продолжает задачу след сообщением'; log trace 02:38: the judge said False on a SUCCESSFUL delete (сделано=4, status=open) -> open snapshot -> next turn injected 'Продолжаю задачу: удали его' and the model followed it instead of answering; FIX in _task_snapshot: tracker is the fact source - when ALL plan steps are done and no failed calls, the snapshot is FORCED closed regardless of the judge verdict on a vague goal (tests: complete tracker closes, failures keep open); (2) MULTIMODAL SELF-AWARENESS - owner: 'мультимодалку он не может свою осознать, что в промпте?'; dots' self-description 'я text-only' contradicted reality (attachments arrive as image_url blocks); new module-level _vision_self_rule(jarvis) in agent_loop: for vision-capable models the prompt rules gain 'ТЫ ВИДИШЬ КАРТИНКИ... не предлагай vision_look чтобы увидеть'; absent for text-only (nemotron); module-level NOT a method because fake test Loops don't inherit AgentLoop (caught by 33 failures, lesson logged); vision_look tool description made model-neutral (no 'в отличие от тебя'); (3) verified live in screenshots: plan gate correctly DENIED take_screenshot in plan mode and the VRAM need_room reached the owner through the model's text (В1 working as decided). unit 2398/0, smoke ALL PASS, server restarted. (`d360395`)
- screenshot pixels for vision-capable models (owner 08.11: 'скриншот - не видит пиксели на уровне модели, а пытается вызвать гемму'): take_screenshot returns OCR+path only - the model never received the frame pixels and dots (which CAN see images) had to call Gemma to know what it itself captured. FIX: in run_stream, when the active model sees images (model_vision map/probe), each successful take_screenshot result is converted to an image_url block (JPEG 1280px ~300KB, PIL lazy) and after the tool batch a user message '[Свежий скриншот экрана приложен ниже]' carries the pixels into the next model call; cap 2 per turn; DENIED results produce no block; text-only models unchanged (OCR only). Auto-look skip: screen plugin skips Gemma auto-look when the active model sees images itself (it wastes VRAM re-looking its own capture). Lesson: helper used base64 without importing it (NameError swallowed into None - silent degradation); take_screenshot is 'unknown tool' in unit env - loop stub needed in tests. unit 2402/0, smoke ALL PASS, server restarted. (`d153ea5`)
- attachments the model can see arrive as pixels, not as 'file content' (owner 08.11 chat 'Обсуждение файла image': 'зачем ты гемму запускал если сам видишь?'): log trace - pixels DID reach dots (multimodal attachments worked), yet dots called vision_look 4 times for the attached image (invented path -> 'файл не найден', then 3 Gemma attempts -> need_room); root cause in three layers: (1) the injected context framed the attachment as text ('Содержимое файла «image.png» (710 символов): <OCR>') while the image_url block was silent - the model never got told IT sees the pixels; static rule ignored, same lesson as the plan gate; (2) _extract_image called Gemma at STAGING time even for vision models (wasted VRAM, live log 03:18:35 need_room 4163) AND empty OCR + Gemma unavailable returned ok=False so the attachment was NOT staged at all - pixels lost silently on a VRAM-short machine; (3) tool description did not forbid attachments. FIX: extract_text/model_sees_images kwarg - for vision-capable models Gemma is skipped at staging and empty OCR stages a placeholder instead of refusing (pixels ARE the content); _inject_pending_document computes the pixel set BEFORE text injection and gives pixel docs a different header ('Картинка ПРИЛОЖЕНА НИЖЕ - ты видишь её пиксели напрямую; vision_look и Гемма НЕ НУЖНЫ' + OCR under a label), generic header kept for text-only models and cap-overflow; vision_look description forbids attached images explicitly. unit 2411/0, smoke ALL PASS, server restarted (owner idle since 03:36). (`519e73a`)
- vision_plugin docstring: stale 'dots-3 текст-only' framing (07.11) replaced with the model_vision reality (08.11) - no logic change (`54ebde7`)
- live Kilo model catalog (owner 08.11 scheme, 'го' + amendments): (1) midnight tick 00:00 system time (owner: 'Джарвис не весь день включен, иначе обновления просто не будет') + lazy stale-kick on /api/models open; startup needs ZERO network - list from disk cache (data/runtime/model_catalog_cache.json, TTL 24h), fetch is background + fail-open (no VPN/403 -> cache/static kept, nothing blocks); (2) gateway labels adopted: architecture.modality -> ru badges ('текст+картинки'), context_length, description; static kilo entries enriched, NEW free catalog models auto-appended (fixes the 'gateway rotated - edit code by hand' pain); paid models skipped; (3) VITRINA vs BEHAVIOR split documented: catalog 'vision' field is badge-only, behavior stays on map/probe (catalog lies about vision - nemotron-3.5-super-vl lesson). PLUS: nemotron-3.5-super-vl confirmed MULTIMODAL (owner 08.11 + live probe 'фиолетовый, белый' through the real image_url path) - the old False verdict came from the OLD single-color probe and 'fresh cache -> skip' never re-probed it; FIX: CACHE_VERSION=2 invalidates old-probe verdicts (lesson: improved methodology must invalidate cached results), cache migrated (dots+nemotron True), KNOWN_VISION += nemotron-3.5-super-vl (FULL pattern - lightning is text->text). Tests: text-only examples switched from super-vl to lightning (both were silently relying on the wrong verdict). unit 2429/0, smoke ALL PASS. (`8ba7a97`)
- is_free criteria: gateway's own isFree flag is authoritative (live lesson 05:1x: kilo-auto/efficient|balanced|frontier|small answered isFree=False from the gateway itself but the scan_kilo_diff legacy clause 'startswith kilo-auto/' marked them free -> they landed in the dropdown and would 401 on selection); dropped the clause, ':free' suffix + isFree flag only. Live catalog now: 12 free of 383, kilo-auto/free the only router. unit 2429/0 + catalog 16/0, live /api/models verified: 13 kilo entries (10 static + 3 new free auto-appended), all with modality badges data. (`351516b`)
- dropdown backend: reasoning chip + clean gateway names + model_favorites in core settings (owner decisions 08.11 poll): supported_parameters->'reasoning' bool in normalize (chip 'Рассуждение'; owner: 'с рассуждением, без обучений' - mayTrainOnYourPrompts NOT adopted); enrich_providers now overwrites decorated static display_names ('мозг/резерв/быстрая') with the clean gateway name - roles are replaced by modality badges; core_settings gains model_favorites (list of provider names, max 50, item<=160 chars, EMPTY LIST IS VALID - un-starring the last favorite must save, not error; lessons from test bugs: set_value returns a dict not the value). unit 2437/0. (`ab9e7bf`)
- dropdown UI in Kilo style (owner 08.11 screenshot + poll: full style, FREE MODELS ONLY, favorites in core, reasoning chip): search field; groups Избранное/Автоматические модели/Бесплатные модели/Другие провайдеры; row = clean name + БЕСПЛАТНО badge + star + expand chevron, meta line = Рассуждение + modality chips (Текст/Картинки/Видео/Аудио/Файлы) + ctx formatted (512K/1M); description unfolds by chevron (400 chars); paid kilo entries hidden (owner: 'только бесплатные' - they 401 anyway); favorites persist to core_settings.model_favorites via WS (survives WebView2 cleanup), optimistic UI + server validation; App fetches core_settings on every connect (not only when the gear is open). §23.1 verified live with screenshots (tests/dev/_diag_dropdown.py + interactive star/search/expand run): group appears, gold star in both sections, favorites persisted to data/core_settings.json, search filters, description unfolds. Two live UI bugs caught by §23.1 (invisible in code reading): onToggleFav/onToggleFavorite name mismatch (star click threw ReferenceError), expand called toggleExpand() WITHOUT the model name (state landed under 'undefined' key - menu looked dead). Jest 63/63, unit 2437/0, smoke ALL PASS, front rebuilt, test favorite artifact removed from owner's core_settings.json. (`aae8cd0`)
- eyes gate: vision-capable models must NOT look at the screen through Gemma (owner 08.11 chat 'Задрова на экране', 'опять двадцать пять, но уже с немотроном'): nemotron - now KNOWN to see images - read the text-only-era screen rule ('что на экране — предложи или сразу сделай vision_look') plus the self-rule line 'vision_look — для ЭКРАНА' and dutifully loaded Gemma for a screen question it could answer from its own eyes. FIX in three layers: (1) dispatch EYES-GATE right after the plan lock: vision_look(source!=file) from a vision-capable model -> DENIED before the Разрешить card and before any VRAM burn, message teaches take_screenshot (pixels come to it) ; source=file stays legal (disk images are the one thing a vision model cannot see otherwise); (2) _screen_rule(jarvis) module fn - the ЭКРАН И КАРТИНКИ rule is now split: vision models get 'Ты видишь кадры САМ: take_screenshot приносит скриншот ПИКСЕЛЯМИ + OCR, опиши своими глазами; vision_look на экран НЕ вызывай — DENIED', text-only keeps the Gemma guidance (rules follow the model, not the era); (3) self-rule text corrected - the old 'vision_look/Гемма — только для ЭКРАНА и файлов на диске' directly contradicted the new gate. Тест-грабля-3: стаб-хелпер с model='dots-3' при lightning-провайдере снова матчил карту (now derives model from provider id). unit 2442/0, smoke ALL PASS, server restarted (owner window disconnected, no active turn). (`6fc226c`)
- tray: instant start, live menu state, double-click opens the window (owner 08.11: 'запускается секунд 5', 'пкм очень лагучее, перезапуск лежит'). Measured roots, all three were lock/network stalls on the UI thread: (1) START ~5s = refresh_state(force) ran BEFORE the icon existed and fetch_health had NO TCP pre-check - urlopen to a closed loopback port waits its full timeout (measured, server down: fetch_health 1.51s vs port_open 0.20s, probe chain 4.63s); now fetch_health pre-checks port_open (0.3s cap), main() creates the icon FIRST and the status loop probes in background - lock-write measured 0.31s vs ~5s; (2) menu lag/freeze = _lock was held across ALL slow ops (restart held it through kill+wait+spawn+wait_for_ready ~30s, refresh_state through the probe ~4.6s every 3s while menu's status_text() queued on the same lock from the UI thread; pystray _handler also rebuilds the menu ON the UI thread after every click); now the lock guards dict writes only, slow ops run lockless with a brief _claim_busy guard (also fixes: enabled=not busy was evaluated ONCE at startup so items never greyed - double restart was possible), enabled flags are live callables reading _state; (3) status loop rebuilt the menu every 3s unconditionally - pystray _update_menu DestroyMenu's the CURRENT hmenu, i.e. the menu OPEN under the user's cursor; now rebuild only when status_text() actually changes (uptime minute tick, busy, alive); (4) DOUBLE LEFT CLICK -> raise/focus the Jarvis window: pystray registers the icon class with style=0 (no CS_DBLCLKS, read in 0.19.5 source) so a double click arrives as TWO WM_LBUTTONUP -> two Icon.__call__ calls; _TrayIcon subclass debounces them by GetDoubleClickTime() - single click stays a no-op as owner asked; _raise_window focuses the live window via EnumWindows+ShowWindow(SetForeground) by PID from window.lock, spawns a fresh one otherwise; 'Открыть окно' menu item now shares this (was: blind spawn that silently died on the singleton lock); (5) act_restart_window dropped the blind 1.5s sleep (kill_process already waits for real death; singleton lock checks PID identity so a dead PID doesn't block) - window restart ~1.5s sooner, busy shown in status line; act_open_web no longer runs a forced network probe on the UI thread per click. unit 2452/0 (10 new tray tests: TCP pre-check skips urlopen, claim/release busy, double vs single click debounce, raise-window branches, restart-window busy), smoke ALL PASS; live: tray restarted on new code (lock 0.31s), server back up. (`a9e2502`)
- tray: Quit now kills the WINDOW too (owner 08.11: 'убийство процессов через трей не убивает окно'). kill_all_jarvis matched the server by main.py and trays by utils.tray, but the v4.0 viewer (utils.web_window) matches neither - after 'Выход (убить все процессы)' the window stayed alive with the 'сервер не отвечает' hint page. FIX: is_our_window + find_window_processes (same cmdline-personality pattern as is_our_tray, both module and script forms), kill_all_jarvis(include_windows=False) - DEFAULT FALSE on purpose: 'Перезапустить сервер' must keep the viewer alive (it reconnects to the raised server on its own), only Quit passes include_windows=True. Menu rules docstring updated. Live context: owner exercised the full new-tray cycle at 19:02 (Запустить сервер -> chat -> Выход) - all locks clean, correct terminal state; tray+server brought back up. unit 2454/0 (+2: quit includes windows, restart leaves windows by default; is_our_window forms). (`2f0ad0a`)
- auth cookie lives a year; server restart no longer opens webui (owner 08.11: 'чтоб токен запоминался... иногда начинает просить через окно', 'убери автозапуск webui при запуске сервера'). (1) COOKIE_MAX_AGE 8h -> 365d: the 'sometimes it asks' was the H7 8-hour session expiry (re-login every day), not updates - the cookie value IS the raw token, so theft equals token theft regardless of expiry, and rotating the token in .env invalidates every cookie instantly (compare_digest mismatch); H7 stays intact (no ?token= in query, httponly+samesite=lax, external bind still refuses to start without a token). (2) restart_server drops open_web()/open_browser param: 'Перезапустить сервер' used to pop a browser tab on its own; the window/web is now opened only deliberately (double-click the tray icon, menu items, scripts/jarvis.bat web keeps its explicit open-browser purpose). Verified no other autostart paths (window spawn is tray-start only via JARVIS_AUTOSTART_WINDOW, which is NOT set in .env). Existing cookies keep their old 8h expiry - one more login, then it sticks. unit 2454/0 (restart test now asserts browser NOT opened), server restarted on the new code (health 200/3.0s, no active turn). (`2c02c7d`)
- security: the agent's own file tools could read .env; sandbox children inherited the server's secrets (owner 08.11 asked 'видит ли джарвис свой env файл?' - both holes confirmed live with a dummy-token probe file, no real secrets touched). Root cause: the wave-6 denylist (07.11) covered only the workspace viewer (fs_api) and vision_look - files_plugin never called its own is_sensitive_name, so read_file('.env') returned the file and find_files exposed secret names. FIX: _assert_not_sensitive gate lives in the four TOOL METHODS (read/write/edit/delete) - deliberately NOT in _validate_tool_path, because fs_api reuses it and its contract is PermissionError-after-validation (test_escape_and_bad_chars_rejected pins geometry-first ordering); find_files filters sensitive names from results (tokenizer* stays readable - model files, not secrets). Second hole: SandboxExecutor ran children with the FULL server environment - python -c "print(os.getenv('JARVIS_WEB_TOKEN'))" would print the token into the chat; now _child_env() passes a system-only whitelist (PATH/SYSTEMROOT/TEMP/USERPROFILE/... - no JARVIS_*, no provider keys) to all four spawn sites (trusted script, confirmable GUI, calc, main run). fs_api check comment updated (unchanged behavior). unit 2463/0 (+9: sensitive gate x7 incl. tokenizer-exception, child env x2 incl. live python run seeing None), smoke ALL PASS, probe now refused/hidden. (`39a3989`)

 -->

- docs audit wave (owner 08.11: spend the session budget on docs review, clarifications, garbage removal): CHANGELOG [Unreleased] synced (+22 commits, 540033f..39a3989 - slice 2 fixpacks, tray, cookie, security); files ModuleInfo 1.1.0 -> 1.2.0 (plugin.json said 1.2.0 since wave 5.2, module info lagged - caught by the docs-vs-code fan-out). Root junk removed (no secrets, checked by pattern scan before deletion): _dump.txt, srv.err (268 lines of old stderr), server.log (Sep 22), empty _tr.err/srv.out, 2 stale Oct-1 diag PNGs. docs/ is gitignored - the doc wave lives in the working tree: architecture.md (tray section rewritten to v4.0+ reality: icon-before-probe, TCP pre-check, lockless state ops, _claim_busy, live enabled, change-driven rebuild, double-click window raise, windows killed by Quit, no auto-webui; DS_BRIDGE_DIR corpse removed; frontend component list + runtime data table), development.md (e2e count dropped, selfcheck layer, skills_live_test, pytest command + 2463 baseline, JARVIS_WORKSPACE/AUTOSTART_WINDOW in .env block, DS_BRIDGE_DIR gone from known issues, tray/window facts), README index (baseline 2273->2463, duplicate inspect_chat row removed, plans/ and reviews/ added, window marked done, catalog auto-rotation), SECURITY.md (v4.2.0 slice, sandbox env whitelist, cookie year, unified denylist row, new section: three 08.11 findings with residual-risk note), agents/AGENTS.md (19.1 code-boundaries third echelon, files row in plugin table, cookie year in §11, sandbox §7 env note, APP_VERSION 4.2.0, baseline 2463, tail), state.md (slice header -> 08.11 v4.2.0, version 4.2.0, 2463/0, NEW §3.100 night log, duplicate '## 3.30' header demoted to §3.30a addendum), roadmap.md (4.2.0, wave-6 status block, Vision checkboxes closed, PTY slice added, gguf flagged), next-steps.md (08.11 header, new owner live-checks list, push scope, garbage item, baseline 1626->2463), api.md (models example with catalog metadata + auto-rotation mechanism, core_settings full key list + model_favorites + WS commands, cookie year, fs viewer endpoints, vision_status/checkpoint_rollback frames), plugins.md (files v1.2.0 + delete_file + denylist bullet, screen v1.1.0 + crop/auto-look + eyes gate, NEW vision section, skills v1.0.0), docs/agents/MEMORY.md - not touched (already current). (`59274de`)
- terminal: wave 6 slice 3 - real PowerShell in the workspace tab (owner types; Jarvis run_command is display-only) (`7b64c23`)
- browser: wave 6 slice 4 'Hands' - own visible Chromium, browse_* tools, view-only screencast tab (`281fbcd`)
- window: remember owner-resized geometry across restarts (owner 12.11: 'каждый раз стандартный размер открывается') (`2ddd238`)
- browser: owner revision - Chromium lives INSIDE the Browser tab (headless), like ZCode; owner URL bar (12.11) (`1d183dc`)
- browser tab fixpack (owner caught missing 23.1 live check): 4 defects + chromium Job Object (`7cc0b7c`)
- browser: interactive tab (pair browsing, viewport 1:1), black-canvas fix, taskbar-safe fullscreen (owner 12.11) (`a91b2a5`)
- browser: first tab open cold-starts Chromium onto a start page (owner 12.11: 'чтоб браузер открыт был') (`16546d7`)
- browser: smooth tab ~18fps (coalesced frames, self-acked CDP) + event loop unfrozen (handlers via to_thread) + adaptive viewport xDPR min-1024 (`9bcc3b7`)
- voice: hot word 'джарвис …' - server-side wake-word loop (v1.3.0) (`7f972d3`)
- frontend: motion pass slices 1-3 (motion tokens, message/stream polish, panel transitions) (`c4d6d04`)
- frontend: light theme 'Paper & Ink' + switch in settings gear (`93f0ff4`)
- frontend+server: light theme fixes - titlebar, browser pane, theme-aware terminal, light start page (`5a6121a`)
- voice+ui: hot word reliability & delivery, judge-phase calm UI, light harness contrast (`b90dddb`)
- frontend: light theme - collapsed harness box white like expanded (`359b939`)
- frontend: right panel collapse/expand animation + tool-row plaque entrance (`43c66ab`)
- frontend: fix empty screen when both panels closed (panel-animation regression) (`de9ae27`)
- frontend: motion slices 4-6 - dropdown/confirm-card animations, tracker check-pop, send-button done, welcome chips+glow, toasts replace alert() (`65f96ca`)

 -->

- release: bump APP_VERSION 4.3.0 (wave: browser smooth tab, hot word, light theme, motion pass) (`0f66e74`)
- agent: ask tool - model asks owner questions with clickable options (AskUserQuestion pattern) (`dc9cb89`)
- workspace: persist window state across restarts (tabs, files, chat, browser url, jarvis log) (`3b4ebc8`)
- window: remember fullscreen/maximized mode across restarts (`91ca893`)
- browser: browse_close tool + UI unload button - unload Chromium from memory (`af8a4ac`)

 -->

- browser: slice 1 'Engine' - real Edge/Chrome in new headless instead of chrome-headless-shell (`7c20787`)
- browser: slice 2 'Smoothness' - wheel fix (real cause of frozen tab) + pump interleave (`28de2f7`)
- browser: slice 3 'Full UI' - popups follow, dialogs auto-accept, downloads saved, double-click (`8bcb436`)
- browser: slices 4-5 - ARIA snapshot for the agent + trusted-browser tab session restore (`d2f627f`)
- browser: live-verification fixpack - owner-click wins over state frame, no Edge session self-restore, blank-tab hygiene, viewport 1:1, deterministic UA override + instant frame after nav (`077a203`)
- browser: real embedded Edge in the Jarvis window (OpenCode-style) - owner and agent share one native window via SetParent + CDP attach; screencast stays as web-client fallback (`3ddd696`)
- browser: app-mode embed - no Edge chrome at all, frameless child of the Jarvis window, popups stack in-pane (owner: separate window is not integration) (`d149aff`)
- browser: embed hardening - prefs before spawn (restore-dialog was embedded instead of browser), window discovery by profile pids (delegation), CDP attach retries, silent taskkill (no conhost flash), off-screen spawn (seamless) (`f7eac5b`)
- browser: embed self-correcting placement - host div as geometry truth (canvas inline-style stalled), rect authority = window client only (?host=window + pywebviewready detect), status broadcast to all sessions, DPI awareness, restore-dialog dismissal, app URL (about:blank silently ignored --app) (`5f69697`)
- browser: embed stability - single playwright per process (stop/start churn broke sync API), tool-path auto-embed (window existence), window-client priority over web clients, sessionStorage host marker, flex-column host (zero-size host was the wrong-rect root) (`9d4269f`)
- browser: embedded browser as native WebView2 in the window (OpenCode-style), not a masked foreign window (`00af5ff`)
- browser: raise embedded controller above the frontend webview (owner saw an empty panel) (`6d14079`)
- browser: inset embedded controller by 8px so frameless resize strips stay reachable (`933ac14`)
- browser: clamp controller bounds to client-inset (bottom/right resize strips were covered) (`a8d5d41`)
- browser: dragging an edge of the maximized window restores it before resizing (`37f8556`)
- browser: keep the panel-width splitter alive with the browser tab open (`7aaf471`)
- browser: hide the embedded controller when the workspace pane is hidden (`73e1dd5`)
- browser: fix ghost window processes and Func[Type] invoke failure (`497b2de`)
- browser: theme mirroring, settings z-order, dead-toolbar and move-visibility fixes (`f91d262`)
- browser: §22 review fixes - 14 findings from the embed-wave review (`81ba4a2`)
- settings: fixed-size modal (owner: it jumped when switching tabs) (`a5a60ed`)
- browser: no more double browser under the embedded controller (`90b6f43`)
- agent: unlimited turns (0 = no limit) + loop-guard 3/6 + tool_docs rule (`577a0d4`)
- files: read_file partial reads - offset/limit/tail for files of any size (`81857b4`)
- browser: logins on trusted domains (owner decision), wave phrases removed (`18b22e4`)
- tools: tool_docs self-knowledge plugin (`d713bce`)
- startup: fast session open - core cache, off-loop build, no frontend waterfall (`f95fb80`)
- search: TinyFish live probe (no integration yet - owner decision after measurements) (`e4c4784`)
- security: read_file whitelist accepts offset/limit/tail (live owner fail 27.11 - capability layer rejected new partial-read args as unknown) (`b268144`)

 -->

## [Unreleased]

<!-- changelog-sync: b268144
 -->
## [4.1.0] — 2026-11-06

Агентная волна 5 «Смелость через откат» (чекпоинты, Plan Mode → режимы
чата План/Код/Авто) + фикспаки 5.1–5.2 по живым чатам владельца + тул
удаления файлов. Волна 4.0 (Vision OCR, edit_file, Zone 5, трекер) —
см. [4.0.0].

### Added
- **Тул `files.delete_file`** (волна 5.2): «удали файл» исполняется
  честным удалением по карточке «Разрешить», а не опустошением правкой.
  Снапшот перед удалением — содержимое возвращается откатом на чипе.
- **Причины отказов безопасности — в лог**: «DENIED» больше не немой,
  видно, какой аргумент/операция не были объявлены.
- **Режимы чата «План / Код / Авто»** (волна 5.1): селектор в композере
  как в Kilo/OpenCode. «План» — агент показывает план и ждёт «▶ Выполнить»,
  до одобрения файлы и команды ему недоступны физически; «Код» — исполняет
  сразу; «Авто» — решает эвристика из «Ядра».
- **Чекпоинты воркспейса** (волна 5): перед каждой записью/правкой файла
  снимается копия прежнего состояния; на чипе файла появляется
  «↩ откатить» — файл возвращается к состоянию до ЭТОГО действия
  (созданный файл при откате удаляется). Статусы переживают F5.
- **Plan Mode** (волна 5): план из ≥3 шагов ждёт одобрения владельца —
  трекер показывает «▶ Выполнить / ✕ Отмена», агент не тратит витки и не
  трогает файлы до кнопки. Режимы off / длинные планы (дефолт) / всегда —
  во вкладке «Ядро». Отмена не «закрывает» задачу навсегда.
- **Vision V1' — экран + OCR**: плагин `screen`, тул `take_screenshot`
  (карточка «Разрешить», PNG в `data/screenshots/`, retention 7 дней) +
  OCR картинок-вложений (png/jpg/jpeg/bmp/gif/webp ≤ 8 МБ) — текст с
  картинки попадает в промпт (Windows.Media.Ocr, ru+en-US, ноль новых
  зависимостей). Честная граница: OCR видит только текст.
- **Replace-редактор `files.edit_file`** — точечная правка файлов
  (old_string ровно одно вхождение, CRLF-нормализация, дифф-превью,
  ELEVATED-карточка, зона-0).
- **Zone 5 — плагин `system`**: громкость (WASAPI), окна (список/фокус),
  процессы (топ по памяти, kill по карточке; системные и self — отказ).
  Чтение SAFE, запись — карточка.
- **Тул `task_plan`** (TodoWrite-паттерн Kilo Code/Claude Code): модель
  ведёт план подзадач человекоязыком; трекер появляется В НАЧАЛЕ задачи,
  шаги двигаются автоматически от фактов (успешный тул закрывает шаг).
- **Вкладка «Ядро» в настройках**: витки агентного цикла (3–15), бюджет
  авто-одобрений (3–100), судья цели (основная/мелкая модель), мелкая
  модель — всё применяется живо (`core/core_settings.py`).
- **Мелкая модель — дропдаун из общего каталога** (05.11): текстовый ввод
  заменён на список из `/api/models` (те же записи, что у выбора
  провайдера, — синхронизируется сам, отдельного списка нет);
  вне-каталожное значение показывается как «Своё: …».
- **Трей: «Перезапустить окно (новый фронт)»** — убить окно и поднять
  новое без рестарта сервера.
- **Итоговый чип хода** «Файлов изменено: N +A −R» (агрегат файловых
  правок за ход).
- **Превью вложений**: миниатюры картинок и первые строки текста в чипах
  композера и в карточках сообщений.
- Хронологический харнесс-бокс: рассуждение → инструмент → рассуждение
  по ходу дела (было: группировка «мысли сверху, тула снизу»).

### Changed
- **Судья цели — основная модель** (была мелкая laguna — ошибалась на
  выполненных задачах); судью можно переключить во вкладке «Ядро».
- **Витки агентного цикла: 5 → 8** (настраиваются во вкладке «Ядро»).
- Трекер задачи: компактный чек-лист вместо плашки; авто-сворачивание
  после конца хода; ✕ закрывает сквозно (задача не воскрешается из
  истории чата); снимок «открыто» создаётся только при отписке/падениях.
- Бюджет авто-одобрений — настраиваемый.
- `files` плагин 1.1.0 (+edit_file); плагинов 10 (files, screen, system —
  живые в сайдбаре, стаб vision убран).

### Fixed
- **Дифф нового файла**: write_file свежесозданного файла раньше
  показывал +0 — агрегат хода терял добавленные строки («1 +0 −9»).
- **После «Стопа» агент «терял руки»** (владелец 06.11: «нет доступа к
  файловой системе, вот скрипт»): путь отмены клал в сессию объект
  снимка задачи вместо dict — следующий ход падал и уходил в обычный
  стрим БЕЗ инструментов, и модель честно отвечала, что доступа нет.
  Теперь снимок — dict; плюс «Стоп» дописывает в файл и строки
  инструментов (раньше после F5 ход выглядел так, будто Джарвис ничем
  не пользовался — «отрисовка не работает»).
- **Модель знает, какой режим включён**: в промпт каждого хода идёт
  пометка «РЕЖИМ ЧАТА: План/Код/Авто» — в Плане честно говорит, что
  инструменты отрезаны и предложит переключиться, в Коде не прет, что
  «доступа нет», и не предлагает скрипты.
- **Имя чата налезало на кнопку «Авто:всё»** в шапке — жёсткий потолок
  ширины с многоточием, кнопки не задеваются.
- **Кнопка «Авто:всё» не переключалась**: фронт слал режим 'ask',
  которого нет на сервере (там 'off') — из «Авто:всё» нельзя было выйти;
  плюс отправка внутри апдейт-функции React рассинхроняла режим при
  быстрых кликах. Оба слоя починены — цикл
  Спрашивать→запись→команды→всё работает из любого состояния.
- **Модель «не знала» про чекпоинты**: в правила добавлено — снапшот
  ставится системой автоматически, откат делает владелец кнопкой на чипе,
  агенту обещать самостоятельный откат и называть хеш нельзя.
- **Агент мог записать файл ДО показа плана** (инструменты в одном батче
  с task_plan): в режиме «План» до одобрения доступны только тул плана.
- **Несохранённые правки во вкладке «Ядро» стирались кадром `core_settings`**
  (приходит и при переподключении WS): «Сохранить» молча увозила значения
  на момент открытия модалки. Теперь поля, тронутые владельцем, кадром не
  перетираются.
- **Каталог моделей обновлён по живому скану шлюза (05.11):** laguna-s-2.1
  и flint-v1.0 удалены провайдером (HTTP 404 и с ключом) — убраны из
  каталога; добавлен живой роутер `kilo-auto/small` (с ключом KILO_API_KEY
  — как ходит приложение — plain 1.1с, tools, чистый JSON). Пока
  `FAST_MODEL` в .env указывает на laguna, мелкий путь падает в фолбэк
  на основную цепочку. Пробы (bench_models, probe_router_models) переведены
  на keyed-режим по умолчанию — раньше били анонимно и могли врать.
- Чёрные консольные окна, кравшие фокус при каждом вызове песочницы/OCR
  (`CREATE_NO_WINDOW` на все subprocess).
- Чипы файловых тулов не рисовались в живых ходах (VERIFY-теги ломали
  JSON.parse) — парс JSON-головы.
- Дубли чипов «загружается…/ошибка» при отказе вложения; пустой файл
  отсекается на клиенте.
- Плашка «Открытая задача» висела после фактического конца хода.
- Чип вложения с длинным excerpt наезжал на правый сайдбар.
- Доверенный запуск терял аргумент-скрипт (Popen).

### Коммиты с прошлого маркера

- v4.0: custom window titlebar - frameless pywebview + js_api controls (minimize/maximize/close), drag region, window-only render (browser untouched); chip stack aligned to composer column (`e8d5776`)
- v4.0: remove duplicate floating .file-chip rule (v3.6.5 restyle loaded after flow rules and re-escaped chips to viewport left over sidebar); merged its polish into in-flow stack (`a9a9674`)
- v4.0: files tools (find_files/read_file/write_file, roots=project+profile) + trust checkbox (prefix rules in trust.db, recall before card, /trust list/forget); shell and writes never remembered (+33 -> 2196) (`10b1bc7`)
- v4.0: find_files matches directories too (trailing sep) - live owner session showed folder-search gap (`06eb9db`)
- v4.0: /trust fix (msg not data in slash scope - silent NameError), comprehensive new-features WS probe 8/8 PASS (find file+dir, read_file, write_file card, trust remember/recall/forget) (`fa2f50d`)
- v4.0: vision capability probe V1 - dots-3 ignores images (content None), free catalog VL candidates dead (super-vl None on text too, omni timeout); re-run script to re-check gateway (`b34a6ab`)
- v4.0: confirmation modes (ask/edits/commands/all button + budget 20 + audit), zone-0 self-preservation (writes only into project data/, core code refused), JARVIS_WORKSPACE extra roots; incident fixed: zone-0 test wrote x=1 into core/config.py (restored from git, tests now tmp-root only) (+38 -> 2201) (`c97e9f6`)
- v4.0: auto-approve budget returns to ask (not off - off broke the cycle button), client normalizes unknown modes (`fbb70da`)
- v4.0: workspace UI - files settings schema field (gear UI), /workspace slash (list/add/del/reload, hot-apply via plugin_settings), workspace_add/del/list/reload commands (SAFE, gate-registered); live cycle verified ADD/LIST/DEL (`90b9444`)
- v4.0: file tool rows visual - chip render for find/read/write (icon, verb, file, relative dir, +N -M diff stats like Claude Code), live labels (читаю/правлю/ищу файлы), plugin result meta (file/dir/added/removed) (`685d765`)
- v4.0: workspace picker in system settings - 'Files' tab in settings modal (areas list with delete, native folder dialog via pywebview pick_folder, browser path input), hot-apply via execute_plugin; /workspace slash + dropdown/help (`012058c`)
- v4.0: trusted script launch - owner_approved python scripts from trusted zones (sandbox/project/profile/JARVIS_WORKSPACE) run via Popen without wait (GUI survives), zone-0 core scripts refused; trust recall fail-open (+4 -> 2205) (`a6ba004`)
- v4.0: statusbar overlap fix (title ellipsis always, auto-approve button nowrap, center column minmax(0,auto)); prompt rule: sandbox-path workaround via data/sandbox copy (`7276533`)
- v4.0: workflow probe (find+read chain, mode all write+launch, calc card, honest refusal) + gateway diagnostic log line; WF3 card assertion environment-sensitive (owner's parallel session + open task carryover) (`273bf16`)
- v4.0: file tool chip fallback for old rows (derive file/dir from result path when meta fields absent) (`a9b81ff`)
- v4.0: trusted launch Popen fix - pass script itself as argv[1] ([exe_path, script] + argv[2:]); probe WF2b verified on live server (`d9b14c0`)
- v4.0: replace-editor edit_file - unique-fragment point edit (0/multi refusal with hint), CRLF normalize-to-match + preserve, diff preview (+N/-M stats in chip 'Правлю'), ELEVATED card like write_file, zone-0 wired, tmp-root tests only (+18) (`fc1dad1`)
- v4.0: Vision V1' - Windows OCR substitute for text-only model (dots-3): screenshot tool take_screenshot (plugin screen, ELEVATED card, data/screenshots 7d retention), PS 5.1 WinRT helper (ASCII-only - cyrillic in BOM-less ps1 breaks parser), image attachments OCR via document_extract (temp file, honest refusals); ru+en packs verified, probe offline PASS (+18) (`326a7d4`)
- v4.0: files-D - attachment previews: image thumb (objectURL, lives in tab) + text excerpt in composer chips, thumb on owner message cards; F5 honestly falls back to icon; objectURL hand-off on send (no revoke, card keeps it) (`c812d15`)
- v4.0: Zone 5 system plugin - volume (WASAPI IAudioEndpointVolume via raw ctypes vtables, int-address gotcha), windows (EnumWindows + focus with ALT-unlock trick), processes (psutil top-by-mem, kill blacklist smss/csrss/lsass/etc + self-refusal); reads SAFE, writes ELEVATED cards (+15) (`b2b2c42`)
- v4.0: probe fixes - files_stage field data_b64 (probe sent data), change_model session init before requires_core handlers, attachment font TrueType 64px (default PIL ~11px unreadable by OCR) (`223ce41`)
- v4.0: probes verified with VPN - workflows 5/5 (first full pass), edit_file probe 3/3 (new), screen OCR 5/5; root cause of WF3 flake: wire mode 'ask' does not exist (off/edits/commands/all - invalid mode silently keeps previous, so post-'all' sessions stayed auto-approving); set_mode now asserts expected mode; calc precondition kill; OCR assertions case-insensitive + word-overlap vs direct OCR (`3f2213e`)
- v4.0 UI fixpack (owner session screenshots): invisible consoles (CREATE_NO_WINDOW on sandbox/trusted/OCR/taskkill - black console windows stole focus); file chips parse JSON head before VERIFY tags (verification suffix broke JSON.parse - raw tool rows instead of file chips, summary +0/-0); turn summary chip 'N files changed +A -R' (>=2 file ops); task plaque close is now server-side (task_dismiss - dismissed task resurrected next turn); prompt block no longer resumes old task on unrelated message + judge prompt fairer; composer error chip replaces uploading chip + empty-file guard; sidebar: files/system/screen real (stub vision removed, icons); UI verify script with screenshots (5/5) (`1e17821`)
- v4.0 tracker+chips fix (owner round 2): open-task snapshot only on actual otpiska/tool failures (judge falsely said 'not done' on completed calc task - plaque hung after end; answers the 'tracker on every message?' question: no - judge runs once per tool-using turn, snapshot paths: judge-false/paused/limit); file chip min-width:0 + max-width:100% + excerpt ellipsis cap (long excerpt pushed chip over right sidebar); +6 unit tests, UV5 overflow check, verify 6/6 (`9236296`)
- v4.0 judge+tracker (owner): goal judge now MAIN model (dots) instead of FAST_MODEL laguna ('laguna is dumb' - falsely failed completed tasks), second-judge dropped; task tracker redesign per harness etalons (Kilo/Cline/ZCode): compact checklist - slim header row (mark/label/goal/counter/continue/dismiss) + checkbox step rows (done/failed/live) visible while streaming, auto-collapsed after end, click toggles; TDZ fix (effect before isStreaming decl = white screen, caught by screenshot rule 23.1); failed-task mark; verify 10/10 at owner viewport 1920 (1280 panel overlays chat - playwright artifact) (`c66ba23`)
- v4.0: tray menu 'Restart window (new front)' - kills window via window.lock PID (cmdline-verified identity, like web_window._pid_alive) and respawns viewer; fresh bundle picked up without server restart (no-cache index); live-tested cycle 2520->5404, tray restarted with new menu (`2a4e834`)
- v4.0: task_plan tool (TodoWrite pattern per harness etalons Kilo/Cline/CC) - model maintains plan with HUMAN step titles, whole-list replacement, live frames to UI; tracker appears at task START (was: only after end), renders plan checkboxes or tool labels (no machine JSON); dismissed goals block resurrections from chat history (dismiss {goal} -> prompt-boundary 'not continuing'); snapshot carries plan (was: rows emptied after end); harness box CHRONOLOGICAL via part stamps on tool rows (journal+turn.js) - was: thinking grouped above, tools below (owner screen); judge tests updated to single-main contract; verify 14/14 TRTRTRTRTRT (`5b60976`)
- v4.0: tracker auto-collapse at RENDER time (owner screen: 'after end still 1/4 hanging') - null=auto follows isStreaming (stream=rows open, end=collapsed), head click = manual override, new plan/task_state resets to auto; no useEffect race with task_state/task_plan frames; verify 14/14 (`e2b4a35`)
- v4.0: tracker auto-advance from tool facts (owner screen: '0/5 не двигался' - model burned iterations on work, no budget for status updates) - successful tool closes in_progress step and opens next pending, failure marks failed (task_plan frame emitted on change); task_plan validation accepts failed; max_iterations 5->8 (plan + 5-step tasks fit); prompt: statuses move themselves, update plan only on composition change; stray '})}' JSX artifact from IIFE conversion removed (rendered as text); verify 13/13 + live reactive probe (`ddc647f`)
- v4.0: core settings tab 'Ядро' in system settings gear (owner: iterations + judge + fast model + harness behavior configurable from UI) - core/core_settings.py JSON store (atomic, validated: max_iterations 3-15, auto_approve_budget 3-100, judge_model main|fast, fast_model ''=env); live apply: iterations per turn, judge per goal-check, fast_model via os.environ+provider cache reset, budget per approval; WS get_core_settings/set_core_setting; tests on single-main judge contract fixed (fakes accept **kw); verify 16/16 incl UV10 tab render+save (`d589edd`)




- changelog: sync self-reference (3dc00cf) (`2874fb6`)

- v4.0: rail toggle icon legible (16px, accent when rail active - owner circled it as 'недоразумение'); capture_case_study.py - cropped feature shots for the case study (tracker/harness/chips/attachment/core tab, retries with fresh chats) (`90059c5`)
- v4.0: rail toggle moved to bottom profile row (next to owner avatar - VS Code/Discord convention; was glued between logo and nav, owner circled it) - stale absolute rail rule (top:42px from old brand placement) removed so the toggle stays visible in rail mode; verified both states via screenshots (`8f317b9`)
- v4.0: calc UWP launch + remind approval + rail toggle flush-right (owner + Jarvis's own feedback): sandbox launches calc via explorer shell:appsFolder URI (System32 calc.exe is a UWP stub, window never opened from non-interactive context); verify aliases calc->calculator/mspaint->paint; scheduler fire passes owner_approved into SandboxExecutor (confirmed reminders were rejected by the sandbox anyway); rail profile row: toggle flush to right border, no avatar overlap; +test fake signatures (`b29b4c8`)
- v4.0: fast-model dropdown from shared catalog + gateway scan (laguna removed by provider) (`96d4129`)
- v4.0 wave 5: workspace checkpoints + Plan Mode (harness patterns 3+4 of 4 complete) (`3e04887`)
- v4.0 fixpack 5.1: chat modes Plan/Code/Auto + auto-approve cycle unstick (owner's live-chat feedback) (`60d1934`)
- v4.0 fixpack 5.2: agent keeps its tools after Stop + mode awareness + topbar overlap (`7bac99f`)
- v4.0: New chat button removed from the topbar (owner: not needed there) (`547265d`)
- v4.0: turn mode is observable end-to-end (badge on harness + log + file marker) (`f7f65f4`)
- v4.0 wave 5.2: files.delete_file + denial reasons + new-file diff stats (`364a7bc`)

 -->

## [4.1.1] — 2026-11-06

### Fixed
- Regenerate снова несёт режим чата: регенерированный ход раньше шёл как
  «Авто» с полным тулсетом — модель «продолжала кодить в Плане» (фидбек
  владельца, корень найден: путь regenerate не передавал mode).
- Строка инструмента в харнессе хранит лейбл запроса и после результата
  («ищу файлы: *.txt»): два разных вызова одного тула больше не выглядят
  двумя одинаковыми «дублями»; лейбл живёт и в истории (live = F5).
- WS-heartbeat: сервер пингует каждые 30с и сам закрывает мёртвый сокет,
  клиент отвечает pong и реконнектится при 90с тишины — ходы больше не
  теряются в «полузамёрзшем» вебсокете (кейс 04:29–04:31 «техническая
  ошибка» до перезапуска окна).

 -->

## [4.2.0] — 2026-11-07

Волна 6 «Глаза и руки», ломтик 1 «Обзорное окно» + пачка фидбек-фиксов
интерфейса владельца. Публикация промежуточная: ломтики 2–4 (Vision,
терминал, браузер) — следующие.

### Added
- **Обзорное окно** (правая колонка — вкладочная рабочая область, как
  в ZCode/OpenCode): вкладки «Контекст» (прежняя панель — без изменений),
  «Файлы», «Терминал», «Браузер» + динамические вкладки файлов. Хоткеи
  CTRL+ALT+R/T/B/P, ресайз панели за левый край (ширина запоминается),
  «недавно закрытые» с переоткрытием, закрытие вкладок крестиком и
  средней кнопкой мыши, колесо мыши листает таб-бар.
- **Дерево файлов**: одна папка-корень (выбор из разрешённых зон
  files-плагина), ленивое раскрытие, размеры файлов, «Открыть папку»
  (в окне — нативный диалог pywebview). Антиспам: максимум 500 записей
  на папку.
- **Просмотр файлов**: текст ≤2 МБ с нумерацией строк (первые 5000),
  картинки ≤20 МБ, бинарники — честное «нет превью»; кодировки
  utf-8/cp1251.
- **Read-only файловый API** `/api/fs/roots|list|read`: та же охрана
  путей, что у агентных тулов files-плагина — один замок на всех.

### Fixed
- **Выделение текста в окне** (не работало с v4.0): pywebview с дефолтным
  `text_select=False` инъектирует `body{user-select:none}` на всё окно —
  снято (`text_select=True`); Ctrl+C дополнен execCommand-фолбэком;
  подсветка выделения стала явной.
- **Окно растягивается мышью**: frameless-окно не имело ресайза вовсе
  (pywebview не реализует NCHITTEST для frameless) — края и углы дают
  родное растягивание через Win32, минимум 720×480.
- **Эластичность при растягивании окна**: ширина панели клампится к окну
  (≤45%, drawer ≤420px) при монтировании и на каждом ресайзе; статусбар
  больше не вылезает за свою колонку (раньше перехватывал клики по
  вкладкам); чат не уезжает вправо в drawer-режиме; композер не съедает
  поле ввода на узкой колонке.
- **Композер не дёргает чат**: потолок роста поля (120px) + компенсация
  скролла — читаемый текст стоит на месте при любом росте ввода.
- **Дедуп корней files-плагина**: объявленная зона = путь проекта больше
  не задваивает корень в селекте дерева.

### Security
- **Секретные файлы закрыты в просмотрщике**: `.env`, `*.key`/`*.pem`,
  token/secret-файлы не показываются в дереве и не читаются через API
  (Правило №0; раньше `.env` открывался вкладкой).

<!-- changelog-sync: 233bb91
 -->

## [4.0.0] — 31.10.2026
### Added
- Окно-приложение (pywebview): фреймлесс, микрофон-хук, синглтон-лок,
  трей-пункт, `jarvis-window.bat` (§3.78).
- Confirmable-приложения: explorer/notepad/calc/mspaint по карточке с
  живой проверкой процесса (§3.79).
- Журнал неудач (`failures.db`): дедуп 24 ч, бюджет 20/день, `/reflect`
  (§3.77).
- Этапы 2.1/2.3: авто-запуск окна, время суток в списке чатов (§3.80).
- Файлы-вложения A+B: мультифайл (≤5), чипы live+F5, paste/drag&drop.
- files-инструменты + trust-галочка (префиксные правила в trust.db,
  `/trust`).

### Fixed
- Чёрное окно WebView2 (no-cache index), оверлап статус-бара, `/trust`
  (silent NameError), чип-дубли CSS.

## [3.9.0] — 24–27.10.2026
### Added
- Проактивность 2.0: повторяющиеся напоминания, условное слежение,
  ретенция памяти 90/30 (§3.76).
- Живой таск-трекер, RAG 2b (векторный /search), WAL-сторы (§3.72).
- Multi-turn этап 1 + eval-батарея run_all, ops-бэкапы (§3.62).
- Этап H «сценарные связки», этап C (run-намеревия, `approve_action`),
  G.3 авто-цепочки навыков (§3.65–3.67).
- Журнал неудач ходов (§3.77, опубликован как `12c43ef`).

### Fixed
- Полный аудит 24.10 + ~30 фиксов (§3.61); память: субагент-экстракция,
  консолидация, эхо-фильтры (§3.71); purge индексов удалённых чатов.

## [3.8.0] — 18–23.10.2026
### Added
- Голос P1/P2/P3: быстрый STT (Whisper small/base), Silero TTS `eugene`,
  остановка TTS, live-режим (VAD → авто-отправка → очередь TTS →
  barge-in), санитизированные ошибки (§3.55–3.58).
- Пакеты планировщика 1–2: F.3 «Возможности», read-back, promises,
  сводка дня, уточнение времени, озвучка по флагу (§3.59–3.60).
- Плагинная система P1/P2: lifecycle-гигиена, «доктор» плагинов,
  learning loop навыков, настройки из UI, манифест-декларации (§3.52–3.54).

### Fixed
- Аудит 24.10 (~30 фиксов), ротация каталога Kilo — мозг `dots-3`
  (§3.44), реворк личности «дисциплина, не маска» (§3.45).

## [3.7.x] — 16–17.10.2026
- **3.7.0** — реворк личности: «ЯДРО»+«ПРАВИЛА РАБОТЫ» в живом промпте,
  runtime-блок, удаление мёртвых режимов (§3.45).
- **3.7.1** — фикс жизненного цикла `SecureWorkspace` + runtime-блок
  промпта (§3.49–3.50).
- **3.7.2** — авто-откат агентного пути: отказ до первого чанка → живой
  резерв с tools-стримом + плашка «⚠ Резерв» (§3.51).

## [3.6.x] — 05–16.10.2026
- **3.6.0/3.6.1** — Verification hardening, C2-домены, rate limit H4.
- **3.6.2** — честная верификация V2; **3.6.3** — стабилизация голоса;
  **3.6.4** — файлы в чат; **3.6.5** — экспорт чата + hotfix.
- **3.6.6** — per-task time budget; **3.6.7** — persistent task queue;
  **3.6.8** — supply chain (пины), M6 шифрование памяти/чатов.
- **3.6.15–3.6.17** — видимость отказов, «Размышление» до конца, A1–A10.
- **3.6.18** — харнесс H1–H5 (журнал хода, вы displaced, мягкий лимит) и
  редизайн фронта (12.10).
- Смысловая автотип чата (Groq/qwen), эффект «A→B→A», ротация каталога
  Kilo — мозг `dots-3` (§3.44).

## [3.5.x] — 09–10.2026
- **3.5.1/3.5.2** — security hotfixes (C6/C7); **3.5.3** — tray и web
  lifecycle hardening. Мультиоблачность, RAG-память, voice P1–P3.

> История до v3.5 — в [`docs/state.md`](docs/state.md) (§1–2) и
> [`docs/archive/`](docs/archive/).