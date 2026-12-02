---
date: 2026-09-11
url: https://dev.ozon.ru/news/792-Izmeneniia-v-metodakh-analitiki-po-stokam-v-Seller-API/
ozon_news_id: 792
title: Изменения в методах аналитики по стокам в Seller API
endpoints: [/v1/analytics/stocks]
---

# Изменения в методах аналитики по стокам в Seller API
В метод /v1/analytics/stocks добавили новые поля, которые отображают статусы товаров в остатках на складах в реальном времени.

Изменения:

outbound_pending_delivery – Количество товаров, доставляемых покупателям.
outbound_returns_picking – Количество товаров, готовящихся к вывозу.
outbound_returns_ready_to_ship – Количество товаров, готовых к вывозу.
outbound_returns_return_to_seller – Количество товаров, возвращающегося продавцу.
inbound_replenishment – Количество товаров, в перемещении.
stock_not_being_sold – Количество товара, снятого с продажи.

Документация доступна по ссылке
