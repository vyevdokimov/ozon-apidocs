---
date: 2026-09-08
url: https://dev.ozon.ru/news/787-Vazhnye-izmeneniia-v-metodakh-otchetov-Seller-API/
ozon_news_id: 787
title: Важные изменения в методах отчетов Seller API
endpoints: [/v1/report/postings/create, /v1/report/products/create, /v5/product/info/prices]
---

# Важные изменения в методах отчетов Seller API
В методах /v1/report/postings/create и /v1/report/products/create произошли изменения состава столбцов.

Общие изменения:

1. В методе /v1/report/postings/create cтолбец «Ваша цена» переименован в «Предельная цена».

2. В  методе /v1/report/products/create:

Столбец «Текущая цена с учётом скидки» заменён на «Цена на сайте» — это цена, которую покупатели видят на сайте и в приложении.
«Цена до скидки» переименована в «Зачёркнутая цена».
Столбец «Цена Premium» больше не отображается.

Чтобы посмотреть значения цен с учётом акций, воспользуйтесь методом /v5/product/info/prices.

Подробнее об изменениях можно прочитать в Базе знаний.
