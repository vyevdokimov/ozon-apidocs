---
date: 2026-06-16
url: https://dev.ozon.ru/news/742-Vazhnoe-obnovlenie-metoda-v1-product-unarchive/
ozon_news_id: 742
title: Важное обновление метода /v1/product/unarchive
endpoints: [/v1/product/unarchive]
---

# Важное обновление метода /v1/product/unarchive
Мы внесли изменения в работу метода /v1/product/unarchive. Теперь при получении ошибки 429 Too Many Requests в заголовках ответа передаются дополнительные данные, которые помогут оптимизировать запросы:

Item-Rate-Limit-Remaining — показывает оставшийся лимит на разархивацию товаров.
Item-Retry-After — указывает время ожидания до сброса лимита.

Как избежать ошибки 429:

Если вы получили ошибку 429, ориентируйтесь на значение Item-Retry-After. Дождитесь истечения этого времени, прежде чем повторять запрос, чтобы лимиты успешно обновились.
