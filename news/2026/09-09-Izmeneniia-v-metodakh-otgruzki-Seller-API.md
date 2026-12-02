---
date: 2026-09-09
url: https://dev.ozon.ru/news/789-Izmeneniia-v-metodakh-otgruzki-Seller-API/
ozon_news_id: 789
title: Изменения в методах отгрузки Seller API
endpoints: [/v2/posting/fbs/act/create, /v1/carriage/create, /v1/carriage/approve]
---

# Изменения в методах отгрузки Seller API
Информируем вас о необходимости обновления интеграции Seller API для работы с отгрузками по схеме FBS.

Если в вашей системе используется метод /v2/posting/fbs/act/create, вам необходимо мигрировать на актуальные методы:

/v1/carriage/create — для создания отгрузки;
/v1/carriage/approve — для её подтверждения.

Пожалуйста, обновите ваши интеграции, чтобы избежать перебоев в обработке ваших отгрузок.
