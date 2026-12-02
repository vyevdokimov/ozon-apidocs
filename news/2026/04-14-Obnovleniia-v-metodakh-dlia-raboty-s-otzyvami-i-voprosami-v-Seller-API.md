---
date: 2026-04-14
url: https://dev.ozon.ru/news/695-Obnovleniia-v-metodakh-dlia-raboty-s-otzyvami-i-voprosami-v-Seller-API/
ozon_news_id: 695
title: Обновления в методах для работы с отзывами и вопросами в Seller API
endpoints: [/v2/review/change-status, /v2/review/comment/delete, /v2/review/count, /v2/review/info, /v2/review/list, /v1/review/comment/list, /v1/question/list, /v1/question/answer/list]
---

# Обновления в методах для работы с отзывами и вопросами в Seller API
Методы для работы с отзывами

Мы обновили функционал работы с отзывами, внедрив новую статусную модель и расширив возможности существующих инструментов.

Список новых методов:

/v2/review/change-status
/v2/review/comment/delete
/v2/review/count
/v2/review/info
/v2/review/list

Основные улучшения:

Переход на новую статусную модель отзывов.
Доступ ко всем комментариям, включая те, что проходят модерацию или были отклонены.
Расширенная фильтрация в методах /v2/review/list и /v1/review/comment/list.
Добавление новых параметров в ответы методов /v2/review/info, /v2/review/list и /v2/review/count.
Методы для работы с вопросами

Обновления в методах для работы с вопросами и ответами:

Добавление параметров сортировки и лимитов в запрос метода /v1/question/list, а также признака has_next в ответ.
Доступ к ответам на модерации или отклоненным в методе /v1/question/answer/list, а также получение статуса по всем записям.

Делитесь обратной связью о работе методов в топике по ссылке.
