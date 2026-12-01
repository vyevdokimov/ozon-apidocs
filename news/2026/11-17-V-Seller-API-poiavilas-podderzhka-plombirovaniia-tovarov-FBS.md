---
date: 2026-11-17
url: https://dev.ozon.ru/news/842-V-Seller-API-poiavilas-podderzhka-plombirovaniia-tovarov-FBS/
ozon_news_id: 842
title: В Seller API появилась поддержка пломбирования товаров FBS
endpoints: [/v4/posting/fbs/unfulfilled/list, /v4/posting/fbs/list, /v3/posting/fbs/get, /v5/fbs/posting/product/exemplar/validate, /v6/fbs/posting/product/exemplar/create-or-get, /v6/fbs/posting/product/exemplar/set, /v5/fbs/posting/product/exemplar/status, /v4/posting/fbs/ship, /v1/fbs/posting/product/exemplar/update, /v2/posting/fbs/get-by-barcode]
---

# В Seller API появилась поддержка пломбирования товаров FBS
С 17 ноября 2026 года в Seller API доступен новый функционал для работы с FBS-постингами. При сборке заказа на экземпляр товара добавлена возможность прикрепления номера пломбы. Пломба проверяется при выдаче и возврате товаров.

Процесс позволяет селлеру указать номер пломбы, закрепив её на отгруженном по FBS экземпляре. В дальнейшем этот номер сканируется при выдаче и возврате товара.

Документация доступна по ссылке

Порядок работы

Проверка возможности пломбирования

Чтобы проверить возможность пломбирования товара в отправлении, используется параметр sealing_allowed в методах:

GET/POST /v4/posting/fbs/unfulfilled/list
POST /v4/posting/fbs/list
POST /v3/posting/fbs/get

Если пломбирование разрешено, параметр sealing_allowed возвращает true. В массиве available_actions возвращаются доступные действия:

set_seal_number — доступно прикрепление номеров пломб.
edit_seal_number — доступно редактирование номеров пломб (после сборки).
Сборка отправления и прикрепление пломбы

Валидация пломб (опционально): Вызывается метод POST /v5/fbs/posting/product/exemplar/validate. Для каждого экземпляра указывается marks.mark_type = "seal_number" и передается значение пломбы в marks.mark.

Получение экземпляров товаров: Используется метод POST /v6/fbs/posting/product/exemplar/create-or-get.

Установка номеров пломб: Передаются данные экземпляров в метод POST /v6/fbs/posting/product/exemplar/set. В объекте каждого экземпляра заполняются поля marks.mark_type = "seal_number" и marks.mark.

Проверка статуса установки: Запрашивается статус методом POST /v5/fbs/posting/product/exemplar/status. При наличии ошибок информация о них возвращается в поле marks.error_codes.

Завершение сборки: При отсутствии ошибок отправление собирается методом POST /v4/posting/fbs/ship.

Получение идентификаторов установленных пломб

Идентификаторы пломб, прикрепеленные к экземплярам, возвращаются в ответе метода POST /v3/posting/fbs/get в параметре seal_number.

Редактирование номеров пломб

Редактирование выполняет аналогичный сценарий сборки, за исключением финального шага: после выполнения метода POST /v5/fbs/posting/product/exemplar/status вызывается метод POST /v1/fbs/posting/product/exemplar/update (вместо POST /v4/posting/fbs/ship).

Сканирование пломбы

Для получения информации об отправлении и связи exemplar_id с seal_number по отсканированной пломбе используется метод POST /v2/posting/fbs/get-by-barcode.
