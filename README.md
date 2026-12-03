# HW3 — Hadoop, ClickHouse, Redis (трек DevOps)

Домашняя работа №3 курса «Разработка высоконагруженных систем» (ИТМО, осень 2026).
Дедлайн: **2026-12-12 23:59 UTC+3**.

Три независимые части, каждая — свой класс систем:

| Часть | Система | Что показывает работа |
|---|---|---|
| 1 | HDFS + MapReduce | блочное хранение с репликацией, batch-вычисления, отказоустойчивость |
| 2 | ClickHouse | колоночная аналитика на больших объёмах, роли и лимиты |
| 3 | Redis | in-memory структуры данных, персистентность и политика вытеснения |

Стенд целиком поднимается `docker compose up` на виртуалке (4 vCPU / 8 ГБ / 40 ГБ SSD).

## Структура репозитория

```
homework_3_devops/
├── docker-compose.yml          # одна точка входа на все три части
├── README.md
│
├── part1-hdfs/
│   ├── Dockerfile              # hadoop + python3 для Streaming
│   ├── conf/                   # конфиг HDFS (репликация, размер блока, таймауты)
│   ├── scripts/                # генератор данных, загрузка в HDFS, запуск job
│   ├── mr/                     # mapper.py, agg.py (combiner/reducer)
│   └── screenshots/
│
├── part2-clickhouse/
│   ├── initdb/                 # 01_schema.sql, 02_users.sql, 03_seed.sql
│   ├── scripts/
│   └── screenshots/
│
└── part3-redis/
    ├── conf/redis.conf
    ├── scripts/
    └── screenshots/
```

## Как запустить

Заполняется по мере готовности частей: команды, версии образов, требования к памяти,
что должно быть видно после `up`.

## Часть 1. HDFS + MapReduce

Кластер: 1 NameNode + 3 DataNode, образ `apache/hadoop`. Репликация 3, размер блока
16–32 МБ — так файл на 200+ МБ реально делится на блоки. Данные — CSV
`event_id,user_id,type,produced_at,amount`, генерируются и загружаются init-сервисами.
MapReduce (Hadoop Streaming) считает число событий и сумму `amount` по типу; битые
строки не роняют job, а попадают в Counter. Отдельный эксперимент — остановка DataNode.

Скриншоты: `fsck` с блоками и репликами · вывод job со счётчиками · `under-replicated`
после отказа DataNode.

## Часть 2. ClickHouse

Compose: фиксированная версия образа (не `latest`), named volume на
`/var/lib/clickhouse`, порты 8123 и 9000. Init: SQL в `/docker-entrypoint-initdb.d`
с префиксами `01_`, `02_`, `03_`.

Схема `events`: `event_time DateTime`, `event_type LowCardinality(String)` (5–6 значений),
`user_id UInt64`, `country LowCardinality(String)`, `amount Decimal(12,2)`; свой
`PARTITION BY` и `ORDER BY`. Пользователь `analyst_ro`: sha256-пароль, `readonly=1`,
`max_memory_usage=2GB`, `max_execution_time=30`, квота ≤ 100 запросов/час, у `default`
пароль не пустой. Данные: ≥ 10 000 000 строк через
`INSERT … SELECT … FROM numbers(10000000)`, 3 месяца, веса `rand()`, `amount`
логнормальный. Запросы: события по типу и `toStartOfHour`, топ-10 по сумме `purchase`,
`quantiles(0.5,0.9,0.99)(amount)` по странам.

Скриншоты: три запроса с результатами · `SHOW CREATE TABLE events` · отказ `analyst_ro`
в записи.

## Часть 3. Redis

`appendonly yes`, заданные `maxmemory` и `maxmemory-policy` с обоснованием выбора.
Один сценарий на выбор: rate limiter (`INCR`+`EXPIRE`), лидерборд (`ZADD`/`ZREVRANGE`),
блокировка (`SET NX PX`). Скрипт нагрузки на несколько тысяч операций.

Скриншоты: сценарий в работе · `INFO memory` / `INFO persistence` · срабатывание
политики вытеснения.

## Решения (почему именно так)

| Решение | Выбранный вариант | Почему |
|---|---|---|
| YARN или local-режим MapReduce | | |
| Конфиг HDFS: xml или env | | |
| `dfs.blocksize` | | |
| Ключ `PARTITION BY` | | |
| Ключ `ORDER BY` | | |
| `maxmemory-policy` | | |
| Сценарий Redis | | |

## Эксперименты

Формат: гипотеза → что запустили → цифры → вывод. Развёрнуто — `docs/experiments.md`.

**1. Combiner.** Гипотеза: … Замер (`Map output records` / `Reduce input records` /
`Reduce shuffle bytes`) с combiner и без. Вывод: …

**2. Отказ DataNode.** Гипотеза: … Факт: чтение, `under-replicated blocks`,
восстановление. Вывод: …
