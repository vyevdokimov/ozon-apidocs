---
spec: seller
path: /v1/roles
method: POST
operation_id: AccessAPI_RolesByToken
tags: [APIkey]
deprecated: false
---

# POST /v1/roles

**operationId:** `AccessAPI_RolesByToken`  
**Теги:** APIkey  
**Статус:** актуален

**Получить список ролей и методов по API-ключу**

Метод для получения информации о ролях и методах, привязанных к API-ключу.

## Параметры

| Имя | В | Тип | Обяз. | Описание |
|---|---|---|---|---|
| Client-Id | header | string | да | Идентификатор клиента. |
| Api-Key | header | string | да | API-ключ. |

## Тело запроса

Тело не передаётся.

## Ответы

### 200 — Список ролей и методов

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| expires_at | string (date-time) |  | Дата истечения срока действия ключа. |
| roles | array<RolesByTokenResponseRoles> |  | Информация о доступных ролях и методах. |
| roles[].name | string |  | Название роли. |
| roles[].methods | array<string> |  | Методы, доступные для роли. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
