---
date: 2026-03-26
url: https://dev.ozon.ru/news/688-Izmeneniia-v-metodakh-dlia-raboty-so-skladami-i-ostatkami-FBS-i-rFBS/
ozon_news_id: 688
title: Изменения в методах для работы со складами и остатками FBS и rFBS
endpoints: [/v1/product/info/stocks-by-warehouse/fbs, /v2/product/info/stocks-by-warehouse/fbs, /v1/warehouse/list, /v2/warehouse/list, /v1/delivery-method/list, /v2/delivery-method/list]
---

# Изменения в методах для работы со складами и остатками FBS и rFBS
7 апреля 2026 года отключим устаревшие методы Seller API для работы со складами и остатками FBS и rFBS — их заменят новые версии. Для корректной работы интеграции вам нужно обновить настройки.

Ниже приведен перечень методов, требующих обновления в ваших интеграциях:

/v1/product/info/stocks-by-warehouse/fbs → /v2/product/info/stocks-by-warehouse/fbs
/v1/warehouse/list → /v2/warehouse/list
/v1/delivery-method/list → /v2/delivery-method/list
