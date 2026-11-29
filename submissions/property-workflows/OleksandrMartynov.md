# Здача WS9

## Дані

- Роль: dev
- Команда: property-workflows
- GitHub-логін: OleksandrMartynov
- Ваше репо: https://github.com/OleksandrMartynov/property-workflows
- SHA: 51a0b42e3e423bccf6e90189d85b916cf9410d4a
- Репо вимог PM: https://github.com/solomchaak/property-workflows-spec
- Прод-URL: https://property-workflows-rho.vercel.app

## PM

—

## Розробник

### D0 — умова прийняття

- `/api/health`: https://property-workflows-rho.vercel.app/api/health — `"db":"ok"`, `"sha":"51a0b42e3e423bccf6e90189d85b916cf9410d4a"`
- Зелений прогін `smoke` на `main`: https://github.com/OleksandrMartynov/property-workflows/actions/runs/42632502465
- `accounts.zip` на SHA: https://github.com/OleksandrMartynov/property-workflows/blob/51a0b42e3e423bccf6e90189d85b916cf9410d4a/accounts.zip
- Ролі тестових акаунтів: менеджер — pm-manager@example.test; адміністратор — pm-admin@example.test; підрядник — pm-vendor@example.test (паролі — лише в accounts.zip)
- Версія `next`: next@16.4.3

### Зріз 3 звичайним способом

- AC зрізу 3: AC-VENDOR-01, AC-VENDOR-02, AC-VENDOR-03, AC-VENDOR-04, AC-VENDOR-05, AC-VENDOR-06, AC-VENDOR-07, AC-VENDOR-08, AC-VENDOR-09, AC-VENDOR-10
- `/requirements-sync` — PR «Оновлення вимог» (A): https://github.com/OleksandrMartynov/property-workflows/pull/43
- Спека `add-<зріз3>` і план — PR «Специфікація» (A): https://github.com/OleksandrMartynov/property-workflows/pull/46 (спека `add-vendor`), https://github.com/OleksandrMartynov/property-workflows/pull/47 (план `impl-vendor`); дослівне «Тоді» PM у сценаріях AC-VENDOR-01…10 — https://github.com/OleksandrMartynov/property-workflows/pull/83
- Після уточнень PM (A): /requirements-sync 2026-11-09: Вимоги актуальні
- Питання PM (A): https://github.com/solomchaak/property-workflows-spec/issues/45, https://github.com/solomchaak/property-workflows-spec/issues/46
- PR задач «Реалізація» (B): https://github.com/OleksandrMartynov/property-workflows/pull/49, https://github.com/OleksandrMartynov/property-workflows/pull/50, https://github.com/OleksandrMartynov/property-workflows/pull/59, https://github.com/OleksandrMartynov/property-workflows/pull/84, https://github.com/OleksandrMartynov/property-workflows/pull/85, https://github.com/OleksandrMartynov/property-workflows/pull/86, https://github.com/OleksandrMartynov/property-workflows/pull/87
- Тести відмов здатні впасти (B): AC-VENDOR-03 → V03 KILLED; AC-VENDOR-04 → V04 KILLED; AC-VENDOR-06 → V06 KILLED; AC-VENDOR-07 → V07 KILLED; AC-VENDOR-08 → V08 KILLED і V08t (TS) KILLED; AC-VENDOR-09 → V09 KILLED — SQL-мутанти `npm run mutation:sql`, таблиця «мутант → тест, що впав» у https://github.com/OleksandrMartynov/property-workflows/pull/84
- Ворота й `db-deploy` на `main` (B): зелений quality https://github.com/OleksandrMartynov/property-workflows/actions/runs/42632411941; зелений db-deploy (CI) https://github.com/OleksandrMartynov/property-workflows/actions/runs/42632411782
- UAT — специфікації (C): https://github.com/OleksandrMartynov/property-workflows/blob/51a0b42e3e423bccf6e90189d85b916cf9410d4a/tests/e2e/vendor.spec.ts (на кожен AC-VENDOR-01…10)
- UAT — звіт на проді (C): https://github.com/OleksandrMartynov/property-workflows/blob/51a0b42e3e423bccf6e90189d85b916cf9410d4a/docs/qa/uat/2026-11-09/report.md — 13/13 PASS (AC-VENDOR-01…10 — усі PASS)
- UAT — PR зі звітом і відео (C): https://github.com/OleksandrMartynov/property-workflows/pull/88 (відео на кожен AC — вкладенням в описі)
- UAT — негативний контроль (C): https://github.com/OleksandrMartynov/property-workflows/pull/88 — `npm run uat:nc`: NC-1 → FAIL (R1), NC-2 → NEEDS-HUMAN (R3)
- QA proof pack (C): https://github.com/OleksandrMartynov/property-workflows/blob/51a0b42e3e423bccf6e90189d85b916cf9410d4a/docs/qa/proof-pack.md
- Не перевірено (C): жоден AC не лишився без доказу; застереження — AC-VENDOR-01…10 перевірено на синтетичних запусках і підрядниках `uat-*@example.test` (UAT пише в спільну базу, тож демо-акаунти PM не змінюємо), а для AC-VENDOR-02 і 04 «жодних інших даних профілю» — автоматичні перевірки, бо на кадрі не видно того, чого немає
- Відхилення від PM (C): не надходило
- Рядки `docs/conformance.md` (D): https://github.com/OleksandrMartynov/property-workflows/blob/51a0b42e3e423bccf6e90189d85b916cf9410d4a/docs/conformance.md — AC-VENDOR-01…10 «реалізовано» з кодом, тестами й `tests/e2e/vendor.spec.ts (UAT)`
- Акаунти для нових ролей зрізу 3 (D): підрядник — pm-vendor@example.test, https://github.com/OleksandrMartynov/property-workflows/pull/59
- Ретро «що взяти з фабрики» (D): https://github.com/OleksandrMartynov/property-workflows/blob/51a0b42e3e423bccf6e90189d85b916cf9410d4a/docs/qa/retro-ws9.md

## Бонус

### Фабрика в двійнику (розробник)

- Репо двійника: https://github.com/OleksandrMartynov/property-workflows-factory
- SHA двійника: 02367c24ebd1eb92e94b5cf5312c4b5bbfed7ca9
- Прод двійника: https://2026-quitcode-09-software-factory-h.vercel.app — https://2026-quitcode-09-software-factory-h.vercel.app/api/health (`"sha":"02367c24ebd1eb92e94b5cf5312c4b5bbfed7ca9"`, `"db":"ok"`)
- Тег `ws9-base` в основному репо: https://github.com/OleksandrMartynov/property-workflows/tree/ws9-base
- Фабрика й імпортер: курс-редакція `koldovsky/2026-quitcode-09-factory` (`1280bc6`), fork https://github.com/OleksandrMartynov/2026-quitcode-09-factory, адаптер імпортера https://github.com/OleksandrMartynov/2026-quitcode-09-factory/commit/c35fc80076e3f2adff2edc6373adf602be877619 (гілка `team/property-workflows`: префікс заголовка «Requirement:» + тест на знімку вимоги PM)
- Формат вимог PM: issues «Вимога» в репо PM, після `/requirements-sync` — `requirements/39-assign-a-vendor-own-tasks.md`, рядки `- AC-VENDOR-NN: Given … When … Then …` (`--format lines`, парсер без змін)
- Червоні тести (`tests-first`): https://github.com/OleksandrMartynov/property-workflows-factory/tree/ws9-red (AC-VENDOR-01, 02, 09); далі по задачі: https://github.com/OleksandrMartynov/property-workflows-factory/tree/ws9-red-vendor-tasks і https://github.com/OleksandrMartynov/property-workflows-factory/tree/ws9-red-vendor-tasks-2 (AC-VENDOR-04, 05, 07), https://github.com/OleksandrMartynov/property-workflows-factory/tree/ws9-red-vendor-runs (AC-VENDOR-03, 06, 10), https://github.com/OleksandrMartynov/property-workflows-factory/tree/ws9-red-vendor-templates (AC-VENDOR-08), https://github.com/OleksandrMartynov/property-workflows-factory/tree/ws9-red-vendor-picker-email (AC-VENDOR-02 — вада з UAT), https://github.com/OleksandrMartynov/property-workflows-factory/tree/ws9-red-vendor-last-required (AC-VENDOR-05 — вада з e2e/UAT)
- Приховані сценарії: 6 наборів, 46 сценаріїв, усі запечатані (`*.json.enc` лише в теці контролю): vendor-db 11 (AC-VENDOR-01 — 3, 02 — 4, 09 — 4), vendor-tasks 12 (04, 05, 07 — по 4), vendor-runs 11 (03 — 4, 06 — 4, 10 — 3), vendor-templates 5 (08), vendor-picker-email 3 (02), vendor-last-required 4 (05); кожен набір додатково прогнано на реалізації основного репо — зелені
- AC, які доводить лише UAT: немає (кожен AC має Vitest/PGlite-тест у задачі фабрики; UAT — на кожен AC)
- Прогони фабрики: run-20261109170435-f64016 — needs-human (CLI без входу, $0); run-20261109171206-969078 — released; run-20261109173709-7b2fe3 — needs-human (mutation, 3/3); run-20261109175104-a3083c — released; run-20261109181518-708621 — released; run-20261109185757-05d653 — released; run-20261109191512-de86a1 — released; run-20261109193717-11437f — released
- Пакети доказів: `575a832a41d58d1e4a189983ef9e6a4ea9841efd5bcbf0bc714c0b48e0329ad1` (vendor-db), `fdbe029adac41120f397706d7de1876683a129e5cf470c78eb8ec176734b0eda` (vendor-tasks), `9de95fb4ec4e145c7317f6050c080837c44be3394b80f43f8b6c35ecd68097f2` (vendor-runs), `8ea42bfebc0555666e59da90010b3c227f8631efe1bc50ba7e09aa06f4ee6713` (vendor-templates), `e506ad78b0087f8658745baa971693c6afe6b8e2702d691c9e8d4a29da980a67` (vendor-picker-email), `66172268a763772f1eacba64740d926de74112e621e4a652a4b5331fe0819194` (vendor-last-required) — описи PR і https://github.com/OleksandrMartynov/property-workflows-factory/tree/02367c24ebd1eb92e94b5cf5312c4b5bbfed7ca9/docs/factory
- PR фабрики з автозлиттям: https://github.com/OleksandrMartynov/property-workflows-factory/pull/3, https://github.com/OleksandrMartynov/property-workflows-factory/pull/4, https://github.com/OleksandrMartynov/property-workflows-factory/pull/5, https://github.com/OleksandrMartynov/property-workflows-factory/pull/6, https://github.com/OleksandrMartynov/property-workflows-factory/pull/7, https://github.com/OleksandrMartynov/property-workflows-factory/pull/8 — злиті GitHub після `spec`, `app`, `conformance`, `db-check`; db-deploy двійника https://github.com/OleksandrMartynov/property-workflows-factory/actions/runs/42663777423, https://github.com/OleksandrMartynov/property-workflows-factory/actions/runs/42670135006, https://github.com/OleksandrMartynov/property-workflows-factory/actions/runs/42675928949, https://github.com/OleksandrMartynov/property-workflows-factory/actions/runs/42679436752, https://github.com/OleksandrMartynov/property-workflows-factory/actions/runs/42682526156, https://github.com/OleksandrMartynov/property-workflows-factory/actions/runs/42686021777
- UAT на проді двійника: https://github.com/OleksandrMartynov/property-workflows-factory/blob/02367c24ebd1eb92e94b5cf5312c4b5bbfed7ca9/docs/qa/uat/2026-11-09/report.md — AC-VENDOR-01…10 PASS (фінальний прогін на a56e1dd); історія прогонів 1–4 (NEEDS-HUMAN AC-VENDOR-02, FAIL AC-VENDOR-05, FAIL AC-VENDOR-09 — тест) — https://github.com/OleksandrMartynov/property-workflows-factory/tree/02367c24ebd1eb92e94b5cf5312c4b5bbfed7ca9/docs/qa/uat/2026-11-09-history
- Звіт порівняння: https://github.com/OleksandrMartynov/property-workflows-factory/blob/02367c24ebd1eb92e94b5cf5312c4b5bbfed7ca9/docs/qa/factory-comparison.md
- Втручання людини й ліміти: approve config ×2, approve intent ×6, approve plan ×4, resume ×5, answer 0; ручні коміти — 7 «тести спершу» + 1 доданий тест після FAIL mutation, контракт і nonFunctionals кожної задачі, обгортка агента для macOS (вхід CLI через Keychain), перезапуск CI на https://github.com/OleksandrMartynov/property-workflows-factory/pull/5 (GitHub не створив jobs), `template:ac` на проді двійника, людські PR https://github.com/OleksandrMartynov/property-workflows-factory/pull/1, https://github.com/OleksandrMartynov/property-workflows-factory/pull/2, https://github.com/OleksandrMartynov/property-workflows-factory/pull/9; вартість фабрики $3.09 за 8 прогонів, лімітів вистачило

### PM

—

## Після відгуку викладача (2026-11-29)

Стан нижче звірено з релізом [v1.0.1](https://github.com/OleksandrMartynov/property-workflows/releases/tag/v1.0.1): коміт `main` `808569f7215d494bcee931ce64f02e8f51a8f8a2`, він же на проді (`/api/health` повертає цей SHA, `"db":"ok"`, перевірено 2026-11-29). Посилання на файли ведуть на цей коміт.

| Порада з відгуку | Статус | Що зроблено / доказ |
|---|---|---|
| 1. Довести уточнення PM від 10.11 у базі й на екранах підрядника (AC-VENDOR-16, 15, 13, 11) | частково | Код і тести злито в https://github.com/OleksandrMartynov/property-workflows/pull/129. Він замінив закритий https://github.com/OleksandrMartynov/property-workflows/pull/91. Навігацію й сторінки зроблено в тому самому PR, окремого малого PR немає. Міграцію на прод застосовано: `db-deploy` https://github.com/OleksandrMartynov/property-workflows/actions/runs/46247480638. **База:** нова `private.complete_task`. Для підрядника вона спершу кидає `RUN_NOT_FOUND` («Run not found»), потім `NOT_ALLOWED` з текстом PM ([L37-L46](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/supabase/migrations/20261128193951_vendor_clarify.sql#L37-L46)). `RUN_COMPLETED` — лише коли запуск не «in progress» і це не дозволений виняток: у запуску «completed» можна позначити необов'язкову задачу, а обов'язкову ні; у запуску «in progress» позначка працює як раніше ([L59-L63](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/supabase/migrations/20261128193951_vendor_clarify.sql#L59-L63)). **Екрани:** у `navFor` підрядник має «Runs» і «Profile» ([L33-L36](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/src/components/ui/app-shell.tsx#L33-L36)), є сторінка `/profile`, а на сторінці запуску підрядника, як вимагає AC-VENDOR-11, немає статусу запуску — лише назва випадку й «Your tasks: N of K done». **Тести з AC ID:** [база AC-VENDOR-07, 15, 16](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/db/vendor-clarify-db.test.ts#L49-L89), [навігація AC-VENDOR-13](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/vendor/vendor-nav.test.tsx#L18-L38), [сторінки AC-VENDOR-11…14](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/vendor/vendor-pages.test.tsx#L180-L230). Мутанти V07, V07m, V15, V16, T19: 5 з 5 вбито. Рядки матриці: [`docs/conformance.md`](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/conformance.md?plain=1#L110-L121). UAT-специфікації [`tests/e2e/vendor-clarify.spec.ts`](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/e2e/vendor-clarify.spec.ts) зелені в `e2e` на релізі. Лишилося: UAT на проді, звіт і proof pack ([задача 3.1](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/openspec/changes/impl-clarify-vendor/tasks.md?plain=1#L30-L34)). |
| 2. Записи UAT і негативний контроль — у `manifest.json`, а не лише в PR | не виправлено (чекає на автора) | У закоміченому manifest досі шляхи `test-results/…` і `"negativeControls": []` ([L11](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/qa/uat/2026-11-09/manifest.json#L11), [L538](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/qa/uat/2026-11-09/manifest.json#L538)). Заплановано на наступний прогін UAT на проді (задача 3.1): посилання на відео й `negativeControls` у manifest, як записано в описі https://github.com/OleksandrMartynov/property-workflows/pull/129. |
| 3. Повернути зелений `e2e` на `main`: кеш Playwright і повтор встановлення | виправлено | Збій мережі в прогоні https://github.com/OleksandrMartynov/property-workflows/actions/runs/43034369502 був разовим. Наступний `e2e` на `main` зелений (https://github.com/OleksandrMartynov/property-workflows/actions/runs/43752398833), з того часу на `main` зелені всі прогони. На релізі 30 passed, 0 skipped: https://github.com/OleksandrMartynov/property-workflows/actions/runs/46252426583. Кеш `~/.cache/ms-playwright` (ключ — версія `@playwright/test`) додано в https://github.com/OleksandrMartynov/property-workflows/pull/134. До трьох спроб встановлення з паузою 20 с — в https://github.com/OleksandrMartynov/property-workflows/pull/136: [e2e.yml](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/.github/workflows/e2e.yml). |
| Дрібне: UAT запускати без незакомічених змін | не виправлено (чекає на автора) | Звіт наступного прогону UAT (17.11) знову має позначку «+ незакомічені зміни» ([L4](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/qa/uat/2026-11-17/report.md?plain=1#L4)). Прогін задачі 3.1 треба робити з чистого дерева. |
| Дрібне: в UAT AC-VENDOR-09 додати незалежне твердження (запуску «Apartment 16, move-in» немає, кількість запусків «Tenant move-in» та сама) | виправлено | Твердження зроблено з боку бази сервісним ключем, а не сесією менеджера: так незалежність навіть більша ([L29-L37](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/e2e/vendor.spec.ts#L29-L37), [L386-L419](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/e2e/vendor.spec.ts#L386-L419)). Злито в https://github.com/OleksandrMartynov/property-workflows/pull/129, зелене в `e2e` на релізі. На проді ще не проганялося, буде разом із задачею 3.1. |
| Дрібне: окремий мутант для правила AC-VENDOR-06 і тест AC-06, який його ловить | виправлено | У [`scripts/mutants.mjs`](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/scripts/mutants.mjs#L114-L127) мутант V06 тепер віднесено до AC-VENDOR-04, а для AC-VENDOR-06 додано новий V06b (`left join` у `vendor_runs`). Злито в https://github.com/OleksandrMartynov/property-workflows/pull/129. На релізі `node scripts/mutation-check.mjs --only V06,V06b` дає 2 з 2 KILLED. V06b ловить тест [«AC-VENDOR-06: запуск без задач V — 0 рядків»](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/db/vendor-db.test.ts#L114-L118). |

**Ще не зроблено**

- UAT на проді для AC-VENDOR-07, 08, 11…18 і AC-TASK-19 зі звітом, proof pack і рядками UAT у матриці (задача 3.1 `impl-clarify-vendor`). Специфікації готові й зелені в CI. Прогін на проді пише в спільну базу, тому його запускає автор сам.
- `manifest.json` з посиланнями на відео і `negativeControls`. Робиться разом із прогоном 3.1.
- UAT з чистого робочого дерева. Це правило для прогону 3.1.
