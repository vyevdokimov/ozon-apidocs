---
date: 2026-09-18
url: https://dev.ozon.ru/news/800-Podderzhka-novoi-etiketki-scanit-i-migratsiia-metodov-v-Seller-API/
ozon_news_id: 800
title: Поддержка новой этикетки scanit и миграция методов в Seller API
endpoints: [/v1/posting/fbs/package-label/get, /v2/posting/fbs/package-label/create, /v2/posting/fbs/package-label, /v1/posting/fbs/package-label/create, /v3/posting/fbs/get, /v4/posting/fbs/list, /v4/posting/fbs/unfulfilled/list, /v2/posting/fbs/act/get-postings, /v2/posting/fbs/get-by-barcode, /v3/posting/fbs/package-label/create, /v2/posting/fbs/package-label/get]
---

# Поддержка новой этикетки scanit и миграция методов в Seller API
В Seller API появится поддержка работы с новой этикеткой scanit. Ниже приведены подробности изменений в эндпоинтах и график отключения устаревших методов.

Отключение устаревших методов

Обратите внимание: 2 ноября 2026 года будут полностью отключены следующие устаревшие методы:

/v1/posting/fbs/package-label/get
/v2/posting/fbs/package-label/create
/v2/posting/fbs/package-label
/v1/posting/fbs/package-label/create

Важно: начиная с 5 октября данные методы переходят на выдачу новых этикеток для FBS-постингов.

Необходимо своевременно обновить интеграцию и перейти на использование актуальных методов.

Новый параметр scanit в существующих методах

Параметр scanit (штрихкод с этикетки) добавлен в следующие методы:

/v3/posting/fbs/get
/v4/posting/fbs/list
/v4/posting/fbs/unfulfilled/list
/v2/posting/fbs/act/get-postings
/v2/posting/fbs/get-by-barcode (теперь также принимает scanit в запросе)
Новые эндпоинты для работы с этикетками

Для генерации новых этикеток добавлены эндпоинты:

/v3/posting/fbs/package-label/create — создание задания на генерацию этикеток. (создает старую или новую этикетку в зависимости от отправления);
/v2/posting/fbs/package-label/get — получение PDF-файла с новыми этикетками.

Подробнее в Базе Знаний

Документация доступна по ссылке
