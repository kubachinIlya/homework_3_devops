# HW3 — Hadoop, ClickHouse, Redis (трек DevOps)

Домашняя работа №3 курса «Разработка высоконагруженных систем» (ИТМО, осень 2026).
Дедлайн: **2026-12-12 23:59 UTC+3**.

Три независимые части, каждая — свой класс систем:

| Часть | Система | Что показывает работа |
|---|---|---|
| 1 | HDFS + MapReduce | блочное хранение с репликацией, batch-вычисления, отказоустойчивость |
| 2 | ClickHouse | колоночная аналитика на больших объёмах, роли и лимиты |
| 3 | Redis | in-memory структуры данных, персистентность и политика вытеснения |

`docker compose up` поднимает всё; в этом README — как запустить, что проверять и какие
выводы получены. Задачи и статусы живут в Obsidian, здесь только код и результат.

---

## Структура репозитория

```
homework_3_devops/
├── docker-compose.yml          # единая точка входа (профили: part1 / part2 / part3)
├── README.md
│
├── part1-hdfs/
│   ├── conf/                   # hdfs-site.xml, core-site.xml (репликация, размер блока)
│   ├── data/                   # сгенерированный CSV (в git не попадает)
│   ├── scripts/                # генератор событий, init-сервис загрузки, fsck-прогоны
│   ├── mr/                     # MapReduce-задача: mapper/reducer + запуск
│   └── screenshots/
│
├── part2-clickhouse/
│   ├── initdb/                 # 01_schema.sql, 02_users.sql, 03_seed.sql (порядок по префиксу)
│   ├── scripts/                # запросы, замеры
│   └── screenshots/
│
├── part3-redis/
│   ├── conf/redis.conf         # appendonly, maxmemory, maxmemory-policy
│   ├── scripts/                # сценарий нагрузки
│   └── screenshots/
│
└── docs/
    ├── img/                    # картинки для README
    └── experiments.md          # журнал экспериментов: гипотеза → замер → вывод
```

---

## Запуск

```bash
docker compose up -d                    # всё сразу
docker compose --profile part2 up -d    # только одна часть
```

Требования к машине (RAM, диск), версии образов и точные команды проверки —
в разделах ниже, по частям.

---

## Часть 1. HDFS + MapReduce

**Кластер:** 1 NameNode + 3 DataNode, образ `apache/hadoop`.
`dfs.replication=3`, `dfs.blocksize` 16–32 МБ — чтобы файл на 200 МБ реально разбился
на десятки блоков.

**Данные:** CSV ≥ 200 МБ, колонки `event_id, user_id, type, produced_at, amount`.
Генерация и загрузка в HDFS — init-сервисом, без ручных шагов.

**Задача MapReduce:** число событий по `type` + сумма `amount`. Битые строки не ломают
job, а считаются в Counter.

Проверка:

```bash
docker compose exec namenode hdfs dfs -ls /data
docker compose exec namenode hdfs fsck /data/events.csv -files -blocks -locations
```

Скриншоты: `fsck` с блоками и репликами · вывод job с Counter'ами · состояние
`under-replicated blocks` после остановки DataNode.

Выводы: см. `## Эксперименты`, пп. 1–2.

---

## Часть 2. ClickHouse

**Compose:** фиксированная версия образа (не `latest`), named volume на
`/var/lib/clickhouse`, порты 8123 (HTTP) и 9000 (native).

**Init:** SQL монтируется в `/docker-entrypoint-initdb.d`, порядок задан префиксами
`01_`, `02_`, `03_`.

**Схема `events`:** `event_time DateTime`, `event_type LowCardinality(String)` (5–6
значений), `user_id UInt64`, `country LowCardinality(String)`, `amount Decimal(12,2)`;
свой `PARTITION BY` и `ORDER BY`.

**Пользователь `analyst_ro`:** sha256-пароль, `readonly=1`, `max_memory_usage=2GB`,
`max_execution_time=30`, квота ≤ 100 запросов/час. У `default` пароль не пустой.

**Данные:** ≥ 10 000 000 строк через `INSERT … SELECT … FROM numbers(10000000)`:
3 месяца, `user_id` 1..100 000, веса `rand()`, `amount` логнормальный (для view/click = 0).

Проверка:

```bash
curl 'http://localhost:8123/?query=SELECT%20count()%20FROM%20events'
docker compose exec clickhouse clickhouse-client
```

Скриншоты: три запроса с результатами · `SHOW CREATE TABLE events` · отказ `analyst_ro`
в записи.

---

## Часть 3. Redis

**Конфиг:** `appendonly yes`, `maxmemory`, `maxmemory-policy` — с обоснованием выбора
(см. `## Решения`).

**Сценарий** (один на выбор): rate limiter (`INCR`+`EXPIRE`) · лидерборд
(`ZADD`/`ZREVRANGE`) · блокировка (`SET NX PX`).

**Нагрузка:** скрипт на несколько тысяч операций.

Скриншоты: сценарий в работе · `INFO memory` / `INFO persistence` · срабатывание
политики вытеснения.

---

## Решения (почему именно так)

Обоснования, которые требует задание. Заполняется по ходу работы.

| Решение | Выбранный вариант | Почему |
|---|---|---|
| `dfs.blocksize` | — | — |
| `PARTITION BY` | — | — |
| `ORDER BY` | — | — |
| `maxmemory-policy` | — | — |
| Сценарий Redis | — | — |

---

## Эксперименты

Формат: гипотеза → что запустили → цифры → вывод. Развёрнуто — `docs/experiments.md`.

**1. Combiner.**
Гипотеза: …
Замер: `Map output records` и `Reduce input records` с combiner и без.
Вывод: …

**2. Отказ DataNode.**
Гипотеза: …
Факт: чтение/запись, `under-replicated blocks`, восстановление после возврата узла.
Вывод: …
