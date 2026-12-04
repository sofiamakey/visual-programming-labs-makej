# Лабораторная работа №4. n8n

**Дисциплина:** Визуальное программирование  
**Студент:** Makey  
**Группа:** ИИ-241

## 1. Цель работы

Изучить платформу визуальной автоматизации n8n, освоить создание workflow, обработку данных с помощью JavaScript, условное ветвление, HTTP-запросы, запуск по расписанию и взаимодействие с Redis.

## 2. Установка и настройка

Для выполнения лабораторной работы использовались Docker Desktop, n8n и Redis 7.

n8n доступен по адресу http://localhost:5678.

Redis использует порт 6379.

Для воспроизведения окружения подготовлен файл `compose.yaml`.

![Версия n8n](../screenshots/01-version.png)

![Список workflow](../screenshots/02-workflows-list.png)

## 3. Выполнение основных заданий

### 3.1. Manual Trigger, Set и Code

Создан workflow, состоящий из трёх нод:

Manual Trigger → Edit Fields → Code.

Выполнена передача и обработка данных.

**Результат:** успешное выполнение workflow.

![Manual Set](../screenshots/03-manual-set.png)

![Выходные данные](../screenshots/04-manual-set-output.png)

### 3.2. Code node

Выполнена обработка данных с использованием JavaScript.

![Code](../screenshots/05-code.png)

![Результат Code](../screenshots/06-code-output.png)

### 3.3. IF node

Реализовано условное ветвление на True и False.

При тестовом запуске условие выполнено, данные переданы в ветку True.

![IF](../screenshots/07-if.png)

### 3.4. Set node

Реализовано формирование структуры данных с полями topic, timestamp и payload.

![Set](../screenshots/08-set.png)

![Результат Set](../screenshots/09-set-output.png)

### 3.5. HTTP Request

Выполнен GET-запрос к публичному API:

`https://catfact.ninja/fact`

Полученный JSON обработан с помощью ноды Code.

**Результат:** запрос выполнен успешно.

![HTTP Request](../screenshots/10-http.png)

![Ответ API](../screenshots/11-http-output.png)

### 3.6. Schedule Trigger

Настроен workflow для автоматического выполнения по расписанию.

Проверены ручной и автоматический запуск.

![Schedule Trigger](../screenshots/12-schedule.png)

![Выходные данные](../screenshots/13-schedule-output.png)

Автоматическое выполнение зарегистрировано 5 декабря в 02:34:43.

Статус: Success.

![Автоматическое выполнение](../screenshots/19-schedule-execution.png)

## 4. Работа с Redis

### 4.1. Подключение

Настроено подключение n8n к Redis.

![Redis credentials](../screenshots/14-redis-credentials.png)

### 4.2. Создание и чтение ключа

Использованы операции Set и Get.

- Ключ: `makey`
- Значение: `Makey II-241`
- Тип данных: String

Workflow выполнен успешно.

![Redis Set Get](../screenshots/15-redis-set-get.png)

![Полученное значение](../screenshots/16-redis-get-output.png)

### 4.3. Удаление ключа

Использована операция Delete.

Для дополнительной проверки отсутствия ключа применяется команда:

`docker exec redis redis-cli EXISTS makey`

Ожидаемый результат после удаления — 0.

![Redis Delete](../screenshots/17-redis-delete.png)

![Проверка ключа](../screenshots/18-redis-exists.png)

Дополнительная документация: [Работа с Redis](redis.md).

## 5. Экспорт workflow

| Файл | Назначение |
|---|---|
| [flow-01-manual-set.json](../flows/flow-01-manual-set.json) | Ручной запуск и обработка данных |
| [flow-02-code.json](../flows/flow-02-code.json) | JavaScript |
| [flow-03-if.json](../flows/flow-03-if.json) | Условное ветвление |
| [flow-04-set.json](../flows/flow-04-set.json) | Формирование данных |
| [flow-05-http.json](../flows/flow-05-http.json) | HTTP-запрос |
| [flow-06-schedule.json](../flows/flow-06-schedule.json) | Запуск по расписанию |
| [flow-09-redis.json](../flows/flow-09-redis.json) | Запись и чтение ключа |
| [flow-10-redis.json](../flows/flow-10-redis.json) | Удаление ключа |

## 6. Результаты тестирования

В ходе выполнения лабораторной работы проверены основные workflow.

Автоматический запуск по расписанию выполнен успешно. На момент проверки количество ошибок автоматического выполнения составило 0.

![История выполнения](../screenshots/20-executions-overview.png)

## 7. Использование искусственного интеллекта

ChatGPT использовался для подготовки JSON-файлов workflow, настройки Docker и Redis, составления инструкций, отладки и оформления документации.

Проверка workflow и получение скриншотов осуществлялись в локальном экземпляре n8n.

## 8. Вывод

В ходе лабораторной работы освоены основные возможности платформы n8n. Изучены ручной и автоматический запуск workflow, обработка данных с помощью JavaScript, условное ветвление, выполнение HTTP-запросов и взаимодействие с Redis.

Получены практические навыки визуального программирования и автоматизации обработки данных.