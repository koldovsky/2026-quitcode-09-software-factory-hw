# Здача WS9

## Дані

- Роль: pm
- Команда: property-workflows
- GitHub-логін: solomchaak
- Ваше репо: https://github.com/solomchaak/property-workflows-spec
- SHA: f287b4160a281167acd17a251c86961c353f35f5
- Репо вимог PM: https://github.com/solomchaak/property-workflows-spec
- Прод-URL: —

## PM

- Сховище вимог: issues
- Зріз 3: менеджер призначає підрядника (вендора) на задачу під час запуску шаблону, а підрядник бачить і виконує лише призначені йому задачі; доступ кожної ролі перевіряється й для прямих запитів.
- Вимоги зрізу 3: https://github.com/solomchaak/property-workflows-spec/issues/39
- Питання, на які ви відповіли (A): https://github.com/solomchaak/property-workflows-spec/issues/41, https://github.com/solomchaak/property-workflows-spec/issues/42, https://github.com/solomchaak/property-workflows-spec/issues/43, https://github.com/solomchaak/property-workflows-spec/issues/44, https://github.com/solomchaak/property-workflows-spec/issues/45, https://github.com/solomchaak/property-workflows-spec/issues/46, https://github.com/solomchaak/property-workflows-spec/issues/47, https://github.com/solomchaak/property-workflows-spec/issues/48, https://github.com/solomchaak/property-workflows-spec/issues/49, https://github.com/solomchaak/property-workflows-spec/issues/50
- Зміни вимог із журналом змін (A): https://github.com/solomchaak/property-workflows-spec/issues/39#issuecomment-6763513707 (AC-VENDOR-07, AC-VENDOR-08 змінено; AC-VENDOR-11…18 додано; припущення), https://github.com/solomchaak/property-workflows-spec/issues/3#issuecomment-6763514234 (AC-TASK-19 додано, Q1 закрито). Зміни внесено 10.11, після строку 06.11; приймання WS9 йшло за AC-VENDOR-01…10 у тексті до 10.11.

### Приймання зрізу 3 (трек B)

- Таблиця приймання PM (B): заповнено: вкладка property-workflows, розробники @dmudryk, @OleksandrMartynov, @vhrytsyndyshynquitcode, @vsmrnk, @ylehenkyi-qc, @yuriivynar; AC зрізу 3: AC-VENDOR-01 … AC-VENDOR-10 (60 рядків)
- Відхилення від вимог (B): відхилень немає
- Звірка «вердикт агента ↔ запис» і «AC ↔ специфікація» (B): «Тоді» в усіх шести звітах дослівно збігається з AC-VENDOR-01…10 (звірено програмно з текстом до 10.11). Розбіжність агент ↔ запис: @vsmrnk AC-VENDOR-01 і 02 — NEEDS-HUMAN, класифіковано як ваду кадру (адреси обрізані на кадрі), у браузері 28.11 обидва за AC (запуск з vendor-v на задачах 3 і 4; у виборі виконавця лише повні email); @vhrytsyndyshynquitcode AC-VENDOR-02 — розкритого списку на кадрі немає, склад перевіряє лише тест у DOM (оцінка 2). Інші вердикти збігаються із записами. У браузері 28.11 перевірено випадкові PASS: @yuriivynar, @dmudryk, @OleksandrMartynov — AC-VENDOR-06, 08, 10 (вендор); проди @vhrytsyndyshynquitcode і @ylehenkyi-qc 28.11 відповідали `"db":"down"`.
- Підпис у репо розробників (B): https://github.com/yuriivynar/property-workflows/pull/60#issuecomment-7229534963, https://github.com/dmudryk/property-workflows/pull/43#issuecomment-7239849011, https://github.com/OleksandrMartynov/property-workflows/pull/88#issuecomment-7240196853, https://github.com/vsmrnk/property-workflows/pull/47#issuecomment-7240039308, https://github.com/vhrytsyndyshynquitcode/property-workflows/pull/47#issuecomment-7240380166, https://github.com/ylehenkyi-qc/property-workflows/pull/51#issuecomment-7240380518
- Повторні перевірки (B): «Виправлено» в issues не надходило; повторна перевірка в браузері 28.11 — @dmudryk AC-VENDOR-08 (було посилання «Back to templates», тепер «Back to runs», оцінка 2 → 3), у підписі https://github.com/dmudryk/property-workflows/pull/43#issuecomment-7239849011

### Зріз 4 для WS10 (трек C)

- Зріз 4: менеджер запуску чи адміністратор вставляє на сторінці запуску текст заявки орендаря чи кошторису підрядника, AI пропонує значення, а людина перевіряє й зберігає їх із запуском.
- Вимога зрізу 4 (C): https://github.com/solomchaak/property-workflows-spec/issues/59
- AC відмови й стану (C): AC-DOCAI-09 (відмова: текст не заявка й не кошторис), AC-DOCAI-11 (відмова: порожній текст), AC-DOCAI-12 (відмова: файл не `.txt`), AC-DOCAI-14…16 (відмова: роль без права), AC-DOCAI-03 (стан: обробка), AC-DOCAI-13 (стан: помічник недоступний), AC-DOCAI-10 (ін'єкція)
- Golden cases (C): https://github.com/solomchaak/property-workflows-spec/issues/40 — 10 кейсів, складні 3, 5, 6, 8, 10; відмова — 9; ін'єкція — 10
- Roadmap (C): https://github.com/solomchaak/property-workflows-spec/issues/1#issuecomment-7240353983

## Розробник

—

## Бонус

—
