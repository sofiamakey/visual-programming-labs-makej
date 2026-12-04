# Порядок выполнения

1. Открыть Xano, создать бесплатный workspace `lab8-Makey-II-241-api`.
2. Создать таблицы из схемы report.md. Импортировать materials.csv и printers.csv либо внести записи вручную. Проверить типы и реальные id. CSV не является экспортом workspace.
3. Создать orders с двумя полями Table Reference. В orders.csv значения ссылок предполагают id 1–10 в порядке импорта; если id отличаются, заменить их на реальные. Deadline задан в Unix milliseconds; при необходимости преобразовать при импорте. Проверить 10 записей в каждой таблице и обе связи.
4. Создать API group с фамилией и группой. Использовать CRUD генератор, если доступен, либо создать пять эндпоинтов вручную: Query All Records, Get Record, Add Record, Edit Record, Delete Record. Для GET списка добавить необязательный text input status и условный фильтр (пустой status — все записи). Проверить ссылки при создании/изменении. Для отсутствующего id вернуть 404. При необходимости обернуть результат в JSON с полями status и data.
5. Открыть Swagger, выполнить тесты из отчёта. Использовать только учебные данные. Если CRUD открыт публично, учитывать возможность изменения данных посторонними; не размещать секреты и личные данные.
6. Согласовать ачивки. Для агрегации создать отдельный GET с подсчётом записей и суммой weight. Для пагинации добавить page, per_page, sort с ограниченными допустимыми значениями; включить paging и сортировку запроса. Проверить метаданные.
7. Сохранить реальные скриншоты в screenshots и добавить Markdown-ссылки вида `![Dashboard](../screenshots/01-dashboard.png)` в отчёт.

| Имя | Содержание |
|---|---|
| 01-dashboard.png | Workspace с фамилией |
| 02-entity-model.png | Схема из отчёта |
| 03-database.png | Список таблиц |
| 03-materials.png | 10 материалов |
| 03-printers.png | 10 принтеров |
| 03-orders.png | 10 заказов и связи |
| 04-endpoints.png | API group |
| 05-swagger.png | Swagger с фамилией |
| 06-test.png | Запрос и ответ |
| 07-aggregation.png | Агрегация, если выполнена |
| 08-pagination.png | Пагинация, если выполнена |

8. Вставить реальную ссылку Swagger в отчёт, проверить в приватном окне. При наличии экспорта workspace сохранить его в exports. Обновить статусы и выводы только после проверки.

## Git — из корня существующего репозитория

Выполнять по этапам, не добавлять чужие лабораторные через git add .

```bash
git add lab8/data lab8/README.md
git commit -m "lab8: prepare data model and seed records"
git add lab8/docs
git commit -m "lab8: document Xano model and API configuration"
git add lab8/screenshots
git commit -m "lab8: add verified Xano screenshots"
git add lab8/docs/report.md lab8/README.md lab8/exports
git commit -m "lab8: finalize report and Swagger publication"
git push
git log -4 --oneline
```
Третий коммит — после реальных скриншотов, четвёртый — после обновления отчёта. Проверить ссылки и изображения на GitHub.
