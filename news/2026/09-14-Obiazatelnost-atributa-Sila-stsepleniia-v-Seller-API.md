---
date: 2026-09-14
url: https://dev.ozon.ru/news/793-Obiazatelnost-atributa-Sila-stsepleniia-v-Seller-API/
ozon_news_id: 793
title: Обязательность атрибута «Сила сцепления» в Seller API
endpoints: [/v3/product/import, /v1/product/attributes/update, /v1/description-category/attribute]
---

# Обязательность атрибута «Сила сцепления» в Seller API
Информируем вас, что с 14 сентября 2026 года в категории 43433892 — «Магнит строительный» заполнение атрибута 9165 — «Сила сцепления» становится обязательным.

Без заполнения атрибута SKU создать не получится.

Просим вас проверить актуальные карточки товаров и при необходимости внести изменения, а также учесть изменения при импорте товара с помощью метода /v3/product/import или редактировании атрибутов методом /v1/product/attributes/update.

Чтобы проверить атрибут на обязательность, можно использовать метод /v1/description-category/attribute: в ответе для атрибута id 9165 будет заполнено is_required: true.
