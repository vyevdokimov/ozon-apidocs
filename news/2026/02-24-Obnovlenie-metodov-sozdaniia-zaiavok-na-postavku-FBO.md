---
date: 2026-02-24
url: https://dev.ozon.ru/news/653-Obnovlenie-metodov-sozdaniia-zaiavok-na-postavku-FBO/
ozon_news_id: 653
title: Обновление методов создания заявок на поставку FBO
endpoints: [/v1/draft/crossdock/create, /v1/draft/direct/create, /v1/draft/multi-cluster/create, /v2/draft/create/info, /v2/draft/timeslot/info, /v2/draft/supply/create, /v2/draft/supply/create/status]
---

# Обновление методов создания заявок на поставку FBO
Обратите внимание: 16 марта будут отключены старые версии методов для создания заявок на поставку FBO. Перенастройте вашу интеграцию.

Необходимо перейти на использование новых методов для работы с черновиками заявок на поставку.

/v1/draft/create -> /v1/draft/crossdock/create, /v1/draft/direct/create, /v1/draft/multi-cluster/create
/v1/draft/create/info -> /v2/draft/create/info
/v1/draft/timeslot/info -> /v2/draft/timeslot/info
/v1/draft/supply/create -> /v2/draft/supply/create
/v1/draft/supply/create/status -> /v2/draft/supply/create/status

Подробное описание порядка работы с новыми методами доступно в документации: Процесс создания заявок на поставку товаров FBO
