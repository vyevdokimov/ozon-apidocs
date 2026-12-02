---
date: 2026-02-17
url: https://dev.ozon.ru/news/651-Vvedenie-PIN-kodov-dlia-realFBS-otpravlenii-v-Seller-API/
ozon_news_id: 651
title: Введение ПИН-кодов для realFBS-отправлений в Seller API
endpoints: [/v3/posting/fbs/get]
---

# Введение ПИН-кодов для realFBS-отправлений в Seller API
В ответ метода /v3/posting/fbs/get добавлено новое поле adressee.pin.

Начиная с 30 марта это поле будет возвращать пин-код для телефона получателя для отправлений realFBS, использующих следующие службы доставки:

3pl_tracking — внешняя служба доставки с регистрацией заказа продавцом.
non_integrated — доставка силами продавца.

Этот пин-код необходимо вводить после звонка на подменный контактный номер получателя (поле adressee.phone).
