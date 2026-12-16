---
spec: seller
path: /v1/cargoes/rules/get
method: POST
operation_id: CargoesAPI_CargoesRulesGet
tags: [FboSupplyRequest]
deprecated: false
---

# POST /v1/cargoes/rules/get

**operationId:** `CargoesAPI_CargoesRulesGet`  
**Теги:** FboSupplyRequest  
**Статус:** актуален

**Чек-лист по установке грузомест FBO**

Метод для получения чек-листа с правилами по установке грузомест.

## Параметры

Параметров нет.

## Тело запроса

Схема: `v1CargoesRulesGetRequest`

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_ids | array<string> | да | Список идентификаторов поставок в заявке. Максимум 100 идентификаторов. |

## Ответы

### 200 — Чек-лист по установке грузомест

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| supply_check_lists | array<CargoesRulesGetResponseSupplyCheck> |  | Список чек-листов с правилами заполнения грузомест по поставкам. |
| supply_check_lists[].cargoes_presents_rule.cargo_count_per_type | array<CargoesPresentRuleCargoCountPerType> |  | Количество грузомест каждого типа. |
| supply_check_lists[].cargoes_presents_rule.count | integer (int32) |  | Общее количество грузомест. |
| supply_check_lists[].cargoes_presents_rule.satisfied | boolean |  | `true`, если грузоместа указаны. |
| supply_check_lists[].edit_deadline_expire_rule.is_applicable | boolean |  | `true`, если правило применимо к текущей поставке. |
| supply_check_lists[].edit_deadline_expire_rule.is_required | boolean |  | `true`, если правило обязательно для текущей поставки. |
| supply_check_lists[].edit_deadline_expire_rule.satisfied | boolean |  | `true`, если крайний срок для редактирования уже наступил. |
| supply_check_lists[].expire_dates_presented_rule.count_sku_with_expiration | integer (int32) |  | Количество SKU с корректным сроком годности. |
| supply_check_lists[].expire_dates_presented_rule.count_sku_with_expiration_filled | integer (int32) |  | Количество SKU, для которых обязателен срок годности. |
| supply_check_lists[].expire_dates_presented_rule.is_applicable | boolean |  | `true`, если правило применимо к текущей поставке. |
| supply_check_lists[].expire_dates_presented_rule.is_required | boolean |  | `true`, если правило обязательно для текущей поставки. |
| supply_check_lists[].expire_dates_presented_rule.satisfied | boolean |  | `true`, если сроки годности указаны корректно. |
| supply_check_lists[].is_valid_distribution_rule.count_distributed_sku | integer (int32) |  | Количество SKU, которые совпадают с поставкой. |
| supply_check_lists[].is_valid_distribution_rule.count_sku_total | integer (int32) |  | Общее количество SKU. |
| supply_check_lists[].is_valid_distribution_rule.is_applicable | boolean |  | `true`, если правило применимо к текущей поставке. |
| supply_check_lists[].is_valid_distribution_rule.percents_int | integer (int32) |  | Процент совпадения состава грузомест с составом поставки. |
| supply_check_lists[].is_valid_distribution_rule.satisfied | boolean |  | `true`, если состав грузомест совпадает с составом поставки. |
| supply_check_lists[].package_units_with_distribution_rule.count_all | integer (int32) |  | Общее количество грузомест. |
| supply_check_lists[].package_units_with_distribution_rule.count_with_distribution | integer (int32) |  | Количество заполненных грузомест. |
| supply_check_lists[].package_units_with_distribution_rule.is_applicable | boolean |  | `true`, если правило применимо к текущей поставке. |
| supply_check_lists[].package_units_with_distribution_rule.is_required | boolean |  | `true`, если правило обязательно для текущей поставки. |
| supply_check_lists[].package_units_with_distribution_rule.satisfied | boolean |  | `true`, если указаны составы для всех грузомест. |
| supply_check_lists[].placement_zones_rule.count_cargoes_all | integer (int32) |  | Количество грузомест. |
| supply_check_lists[].placement_zones_rule.count_cargoes_with_mono_placement_zone | integer (int32) |  | Количество грузомест с распределением по зонам размещения. |
| supply_check_lists[].placement_zones_rule.is_applicable | boolean |  | `true`, если правило применимо к текущей поставке. |
| supply_check_lists[].placement_zones_rule.satisfied | boolean |  | `true`, если товары во всех грузоместах распределены по зонам размещения. |
| supply_check_lists[].supply_id | integer (int64) |  | Идентификатор поставки. |

### default — Ошибка

| Поле | Тип | Обяз. | Описание |
|---|---|---|---|
| code | integer (int32) |  | Код ошибки. |
| details | array<protobufAny> |  | Дополнительная информация об ошибке. |
| details[].typeUrl | string |  | Тип протокола передачи данных. |
| details[].value | string (byte) |  | Значение ошибки. |
| message | string |  | Описание ошибки. |
