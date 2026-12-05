---
spec: seller
path: /v3/product/import
method: POST
operation_id: ProductAPI_ImportProductsV3
tags: [ProductAPI]
deprecated: false
---

# POST /v3/product/import

**operationId:** `ProductAPI_ImportProductsV3`  
**Теги:** ProductAPI  
**Статус:** актуален

**Создать или обновить товар**

Метод для создания товаров и обновления информации о них. В сутки можно создать или обновить определённое количество товаров. Чтобы узнать лимит, используйте [/v4/product/info/limit](#operation/ProductAPI_GetUploadQuota). Если количество загрузок и обновлений товаров превысит лимит, появится ошибка `item_limit_exceeded`. У метода есть лимит на количество операций c товарами в минуту. Если вы превысите лимит, вернётся ошибка `429` с описанием в поле `message` и заголовками: - `Item-Retry-After` — время в минутах до обновления лимита. Для суточного лимита — время до 03:00 по московскому времени…

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Схема: `v3ImportProductsRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| items | array<v3ImportProductsRequestItem> |  | Массив данных. |
| items[].attributes | array<v3ImportProductsRequestAttribute> |  | Массив с характеристиками товара. Характеристики отличаются для разных категорий — их можно посмотреть в [Базе знаний продавца](https://seller-edu.ozon.ru/) или через API. |
| items[].attributes[].complex_id | integer (int64) |  | Идентификатор характеристики, которая поддерживает вложенные свойства. Например, у характеристики «Процессор» есть вложенные характеристики «Производитель», «L2 Cache» и другие. У каждой из вложенных характеристик может быть несколько вариантов значений. |
| items[].attributes[].id | integer (int64) |  | Идентификатор характеристики. |
| items[].attributes[].values | array<v3ImportProductsRequestDictionaryValue> |  | Массив вложенных значений характеристики. |
| items[].barcode | string |  | Штрихкод товара. |
| items[].color_image | string |  | Маркетинговый цвет. Формат: адрес ссылки на изображение в общедоступном облачном хранилище. Формат изображения по ссылке — JPG. |
| items[].complex_attributes | array<v3ImportProductsRequestComplexAttribute> |  | Массив характеристик, у которых есть вложенные атрибуты. |
| items[].complex_attributes[].attributes | array<v3ImportProductsRequestAttribute> |  |  |
| items[].currency_code | string |  | Валюта ваших цен. Переданное значение должно совпадать с валютой, которая установлена в настройках личного кабинета. По умолчанию передаётся `RUB` — российский рубль. Например, если у вас установлена валюта взаиморасчётов юань, передавайте значение `CNY`, иначе вернётся ошибка. Возможные значения: - `RUB` — российский рубль, - `BYN` — белорусский рубль, - `KZT` — тенге, - `EUR` — евро, - `USD` — доллар США, - `CNY` — юань. |
| items[].depth | integer (int32) |  | Глубина упаковки. |
| items[].description_category_id | integer (int64) | да | Идентификатор категории. Можно получить с помощью метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). Чтобы изменить категорию, используйте параметр `new_description_category_id`. |
| items[].new_description_category_id | integer (int64) |  | Новый идентификатор категории. Укажите его, если нужно изменить текущую категорию товара. |
| items[].dimension_unit | string |  | Единица измерения габаритов: - `mm` — миллиметры, - `cm` — сантиметры, - `in` — дюймы. |
| items[].geo_names | array<string> |  | Геоограничения — при необходимости заполните параметр в личном кабинете при создании или редактировании товара. Необязательный параметр. |
| items[].height | integer (int32) |  | Высота упаковки. |
| items[].images | array<string> |  | Массив изображений. Изображения показываются на сайте в таком же порядке, как в массиве. Если не передать значение `primary_image`, первое изображение в массиве будет главным для товара. Если вы передали значение `primary_image`, передайте до 49 изображений. Если параметр `primary_image` пустой, передайте до 50 изображений. Формат: адрес ссылки на изображение в общедоступном облачном хранилище. Формат изображения по ссылке — JPG или PNG. |
| items[].name | string |  | Название товара. До 500 символов. [Правила для названия товара](https://seller-edu.ozon.ru/work-with-goods/trebovaniya-k-kartochkam-tovarov/product-information/nazvanie-tovara) |
| items[].offer_id | string | да | Идентификатор товара в системе продавца — артикул. Максимальная длина строки — 50 символов. |
| items[].old_price | string |  | Цена, которую покупатели видят зачёркнутой. Должна быть больше `price`. |
| items[].pdf_list | array<ImportProductsRequestPdfList> |  | Список PDF-файлов. |
| items[].pdf_list[].index | integer (int64) |  | Индекс документа в хранилище, который задаёт порядок. |
| items[].pdf_list[].name | string |  | Название файла. |
| items[].pdf_list[].src_url | string |  | Адрес файла. |
| items[].price | string | да | Предельная цена товара без акций. Выше этого значения цену для покупателя не поднимем. |
| items[].primary_image | string |  | Ссылка на главное изображение товара. |
| items[].promotions | array<ImportProductRequestPromotion> |  | Акции. |
| items[].promotions[].operation | string |  | Атрибут для действий с акцией: - `ENABLE` — включить, - `DISABLE` — выключить, - `UNKNOWN` — ничего не менять, передаётся по умолчанию. |
| items[].promotions[].type | string |  | Тип акции: - `REVIEWS_PROMO` — акция «Ускоренный сбор отзывов». |
| items[].service_type | object (v3ServiceType) |  |  |
| items[].type_id | integer (int64) | да | Идентификатор типа товара. Значения можно получить из такого же параметра `type_id` в ответе метода [/v1/description-category/tree](#operation/DescriptionCategoryAPI_GetTree). При заполнении этого параметра можно не указывать в `attibutes ` атрибут с параметром `id:8229`, `type_id` будет использоваться в приоритете. |
| items[].vat | string |  | Ставка НДС для товара: - `0` — не облагается НДС, - `0.05` — 5%, - `0.07` — 7%, - `0.1` — 10%, - `0.2` — 20%, - `0.22` — 22%. Передавайте значение ставки, актуальное на данный момент. |
| items[].weight | integer (int32) |  | Вес товара в упаковке. Предельное значение — 1000 килограммов или конвертированная величина в других единицах измерения. |
| items[].weight_unit | string |  | Единица измерения веса: - `g` — граммы, - `kg` — килограммы, - `lb` — фунты. |
| items[].width | integer (int32) |  | Ширина упаковки. |

## Ответы

### 200 — Создан новый товар / Информация о товаре обновлена

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| result.task_id | integer (int64) |  | Номер задания на загрузку товаров. Проверьте статус создания или обновления товара методом [/v1/product/import/info](#operation/ProductAPI_GetImportProductsInfo). |

### 400 — Неверный параметр

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 403 — Доступ запрещён

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 404 — Ответ не найден

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 409 — Конфликт запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 429 — Слишком много запросов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |

### 500 — Внутренняя ошибка сервера

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
