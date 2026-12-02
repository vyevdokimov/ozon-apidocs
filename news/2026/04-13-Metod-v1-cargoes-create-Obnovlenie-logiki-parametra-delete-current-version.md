---
date: 2026-04-13
url: https://dev.ozon.ru/news/693-Metod-v1-cargoes-create-Obnovlenie-logiki-parametra-delete-current-version/
ozon_news_id: 693
title: Метод /v1/cargoes/create: Обновление логики параметра delete_current_version
endpoints: [/v1/cargoes/create]
---

# Метод /v1/cargoes/create: Обновление логики параметра delete_current_version
Наводим порядок в работе с грузоместами в поставках.

Ранее параметр delete_current_version в методе /v1/cargoes/create не учитывался — при любом запросе все существующие ГМ в поставке перезаписывались новыми данными.

Теперь логика работает корректно:

false — новые грузоместа будут добавлены к уже существующим в поставке;
true — все текущие ГМ будут удалены и заменены на переданные в запросе.

Используйте это обновление, чтобы гибко управлять составом ваших поставок через API.
