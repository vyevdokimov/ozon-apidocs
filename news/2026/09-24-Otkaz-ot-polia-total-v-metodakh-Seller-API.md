---
date: 2026-09-24
url: https://dev.ozon.ru/news/801-Otkaz-ot-polia-total-v-metodakh-Seller-API/
ozon_news_id: 801
title: Отказ от поля total в методах Seller API
endpoints: [/v3/product/list, /v4/product/info/stocks, /v5/product/info/prices]
---

# Отказ от поля total в методах Seller API
В Seller API устаревает поле total в ответах нескольких методов. Вместо него необходимо использовать поле total_items.

Затронутые методы
/v3/product/list
/v4/product/info/stocks
/v5/product/info/prices

Изменения вступят в силу 7 декабря 2026 года. Рекомендуется обновить интеграцию до этой даты, перейдя на использование поля total_items.
