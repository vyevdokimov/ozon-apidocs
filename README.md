# ozon-apidocs

Приватный репозиторий с актуальной документацией Ozon для внутренних задач: снапшоты OpenAPI-спецификаций Seller API и Performance API плюс новости для разработчиков.

Обновляется автоматически на VPS `capys` (контейнер `ozon-spike`, Chromium + CDP), раз в сутки в 03:30 MSK. Подробности — в `README.md` после первой обкатки (Task 8 плана в репозитории `ozon-analytics`, файл `docs/superpowers/plans/2026-12-01-ozon-apidocs-sync.md`).

Руками файлы не редактировать: `endpoints/`, `INDEX.md`, `endpoints.json`, `swagger/`, `changelog/` перезаписываются генератором.
