---
date: 2026-02-18
url: https://dev.ozon.ru/news/652-Novye-limity-na-operatsii-s-tovarami-v-Seller-API/
ozon_news_id: 652
title: Новые лимиты на операции с товарами в Seller API
endpoints: [/v3/product/import, /v1/product/attributes/update, /v1/product/update/offer-id, /v1/product/pictures/import, /v1/product/import-by-sku]
---

# Новые лимиты на операции с товарами в Seller API
С 24 февраля 2026 вводится единый лимит на операции с товарами для следующих методов:

/v3/product/import
/v1/product/attributes/update
/v1/product/update/offer-id
/v1/product/pictures/import
/v1/product/import-by-sku

Лимит составит не более 30 000 операций с товарами в минуту.

При превышении лимита вернется ошибка 429 Too Many Requests со следующим текстом:

You have reached operation items limits. Retry after * seconds. Remaining ** items.

* — время в секундах, через которое можно повторить запрос.
** — количество товаров, доступных для изменения/создания.

Если количество товаров в запросе превышает доступный лимит, то запрос не будет обработан. Например, если доступный лимит составляет 500 товаров, а в запросе указано 1000, система вернет ошибку 429, и ни один из 1000 товаров не будет принят в работу.

В ближайшем будущем эти значения будут передаваться в заголовках ответов вышеуказанных методов.
