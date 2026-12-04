# Работа с Redis

**Студент:** Makey, ИИ-241

## Подключение

Для выполнения лабораторной работы использовался Redis 7 в Docker.

Параметры подключения для отдельных контейнеров:

- Host: `host.docker.internal`
- Port: `6379`
- Database: `0`
- SSL: отключено

При развёртывании через Docker Compose в общей сети можно использовать имя сервиса `redis`.

## Создание и чтение ключа

Workflow: `flow-09-redis.json`.

Использованы операции Set и Get.

Ключ: `makey`.

Значение: `Makey II-241`.

Тип данных: String.

![Создание и чтение ключа](../screenshots/15-redis-set-get.png)

![Полученное значение](../screenshots/16-redis-get-output.png)

## Удаление ключа

Workflow: `flow-10-redis.json`.

Использована операция Delete с последующей проверкой отсутствия ключа.

Дополнительная проверка выполнена через PowerShell:

```powershell
docker exec redis redis-cli EXISTS makey
```

Фактический результат: `0`.

Ключ успешно удалён.

![Удаление ключа](../screenshots/17-redis-delete.png)

![Проверка отсутствия ключа](../screenshots/18-redis-exists.png)

## Вывод

В ходе работы освоены основные операции Redis и взаимодействие с хранилищем данных через n8n.