# ozon-apidocs

Актуальная документация Ozon для внутренних задач: снапшоты OpenAPI Seller API и
Performance API плюс новости портала для разработчиков. Обновляется автоматически
раз в сутки, руками не правится.

## Что внутри

```
swagger/<YYYY-MM-DD>/seller.json        # снапшот спеки Seller API (нормализованный JSON)
swagger/<YYYY-MM-DD>/performance.json   # снапшот Performance API
endpoints/<spec>-<tag>/<operationId>.md # один файл на эндпоинт: параметры, тело, ответы
news/<YYYY>/<MM-DD>-<slug>.md           # новость dev.ozon.ru + затронутые эндпоинты в front-matter
changelog/<YYYY-MM-DD>-<spec>.md        # структурный дифф со предыдущим снапшотом
INDEX.md                                # оглавление по группам и тегам
endpoints.json                          # машинный индекс: path, method, operationId, file, deprecated
```

Снапшот пишется только при изменении спеки — иначе репозиторий рос бы на ~4 МБ в сутки.

## Как этим пользоваться

- Нужен конкретный метод: `endpoints/seller-productapi/ProductAPI_GetProductList.md`
  (или поиск по `endpoints.json`, если имя эндпоинта неизвестно).
- Нужно понять, что изменилось: `changelog/` — там перечислены добавленные, удалённые
  и изменённые эндпоинты и схемы, а не сырой diff.
- Нужно узнать, анонсировал ли Ozon что-то: `news/` с датой и списком затронутых методов.
- Полный контекст спеки (например, для генерации кода): `swagger/` — валидный OpenAPI 3.0.

## Как обновляется

На VPS `capys` в контейнере `ozon-spike` работает headful Chromium с профилем,
в котором лежат antibot-clearance-куки Ozon (`abt_data`, `__Secure-*` на `.ozon.ru`).
Раз в сутки в 03:30 MSK systemd-таймер `ozon-docs-sync.timer` (пользователь `vlad`):

1. по CDP открывает фоновую вкладку в этом браузере и читает `docs.ozon.ru/api/.../swagger.json`
   и `dev.ozon.ru/news/`;
2. пишет снапшот, если он изменился, регенерирует `endpoints/`, `INDEX.md`, `endpoints.json`;
3. собирает `changelog/`, если есть с чем сравнивать;
4. дописывает новые новости;
5. коммитит и пушит сюда (deploy key), при изменениях шлёт уведомление в Telegram.

Логи: `journalctl --user -u ozon-docs-sync` на `capys`. Строка `docs_sync` в
`pipeline_runs` воркера отражает каждый прогон.

Код синка живёт в репозитории `ozon-analytics`, каталог `deploy/ozon-browser/docs-sync/`;
план и обоснования — `docs/superpowers/plans/2026-12-01-ozon-apidocs-sync.md`.

## Ограничения и предостережения

- **Прямой curl/fetch к `docs.ozon.ru` не работает** — отдаёт antibot-challenge.
  Работает только браузер с профилем `ozon-spike`. Не пытайтесь качать спеку с машины
  разработчика «в лоб» и не заводите второй браузер на том же профиле (SingletonLock).
- **Руками файлы не править**: `endpoints/`, `INDEX.md`, `endpoints.json`, `swagger/`,
  `changelog/` перезаписываются генератором; правки исчезнут на следующем прогоне.
- **Истории новостей на сайте нет**: `dev.ozon.ru/news/?page=2` отдаёт те же записи,
  поэтому копятся только те, что попали в окно последних при очередном прогоне.
- **Спека описывает API Ozon «как есть»**: встречаются поля без `type` (массивы,
  заданные только через `items`) и HTML в описаниях — генератор это нормализует,
  но при расхождении с реальным ответом верьте ответу.
