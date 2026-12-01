---
spec: performance
path: /api/client/organisation/vendor_tag
method: GET
operation_id: GetVendorTag
tags: [Vendor]
deprecated: false
---

# GET /api/client/organisation/vendor_tag

**operationId:** `GetVendorTag`  
**Теги:** Vendor  
**Статус:** актуален

**Метка организации для внешних рекламных кампаний**

Метод возвращает [префикс для метки UTM_CAMPAIGN](https://docs.ozon.ru/performance/analytics/#как-создать-ссылку-с-utm-метками) по идентификатору организации. [Подробнее о ссылках для внешних рекламных кампаний](https://docs.ozon.ru/performance/analytics/)

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| orgId | query | string (uint64) | да | Идентификатор организации. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Метка организации

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| tag | string |  | Префикс организации для UTM-метки. |

### default — Ошибка запроса

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| error | string |  | Описание ошибки. |
