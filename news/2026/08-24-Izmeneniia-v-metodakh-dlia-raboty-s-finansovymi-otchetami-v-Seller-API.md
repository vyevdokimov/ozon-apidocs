---
date: 2026-08-24
url: https://dev.ozon.ru/news/783-Izmeneniia-v-metodakh-dlia-raboty-s-finansovymi-otchetami-v-Seller-API/
ozon_news_id: 783
title: Изменения в методах для работы с финансовыми отчетами в Seller API
endpoints: [/v3/finance/transaction/list, /v3/finance/transaction/totals, /v1/finance/accrual/postings, /v1/finance/accrual/types, /v1/finance/accrual/by-day]
---

# Изменения в методах для работы с финансовыми отчетами в Seller API
8 сентября 2026 года будут отключены устаревшие методы /v3/finance/transaction/list и /v3/finance/transaction/totals. Пожалуйста, перенесите ваши интеграции на актуальные методы до указанной даты.

Переключитесь на актуальные версии: /v1/finance/accrual/postings, /v1/finance/accrual/types, /v1/finance/accrual/by-day. При использовании новых методов отправляйте запросы последовательно.

Обратите внимание: данные могут не совпадать с информацией в личном кабинете.
