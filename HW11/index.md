# HW11. Индексы

## 1. Подготовка данных

Для эксперимента была создана таблица `test_data`, содержащая 400 000 записей. Данные сгенерированы с помощью `generate_series()`.

```sql
DROP TABLE IF EXISTS test_data;

CREATE TABLE test_data (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    amount INTEGER NOT NULL,
    description TEXT
);

INSERT INTO test_data (username, amount, description)
SELECT
    'user' || LPAD(i::TEXT, 6, '0'),
    (i % 1000) + 1,
    'description for user ' || i
FROM generate_series(1, 400000) AS i;

ANALYZE test_data;
```

Проверка количества записей:

```sql
SELECT COUNT(*) FROM test_data;
```

Результат: 400 000 записей.

## 2. Запросы без индексов

Для сравнения были выбраны четыре запроса с разными условиями:

1. `>` — поиск значений больше заданного.
2. `=` — поиск точного совпадения.
3. `LIKE '%...%'` — поиск подстроки.
4. `LIKE '...%'` — поиск по началу строки.

Перед экспериментом удалим индексы, созданные для тестируемых столбцов:

```sql
DROP INDEX IF EXISTS idx_amount_btree;
DROP INDEX IF EXISTS idx_username_btree;
DROP INDEX IF EXISTS idx_description_btree;
DROP INDEX IF EXISTS idx_username_hash;
```

### Запрос 1. Условие больше (`>`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE amount > 990;
```

### Запрос 2. Точное совпадение (`=`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE username = 'user123456';
```

### Запрос 3. Поиск подстроки (`LIKE '%...%'`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE description LIKE '%12345%';
```

### Запрос 4. Поиск по началу строки (`LIKE '...%'`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE username LIKE 'user12%';
```

### Анализ результатов без индексов

Без индексов PostgreSQL обычно использует `Seq Scan` (последовательное сканирование).

Это означает, что сервер проверяет записи таблицы одну за другой, пока не найдёт подходящие значения.

В результате:
- Запросы выполняют последовательное сканирование таблицы.
- Чем больше записей содержит таблица, тем больше данных приходится проверять.
- Время выполнения зависит от количества записей и количества найденных строк.
- В `BUFFERS` отображается информация о прочитанных и закешированных блоках данных.

## 3. Использование B-tree индексов

B-tree — стандартный тип индекса PostgreSQL. Он позволяет эффективно выполнять поиск по точному совпадению, диапазону значений и префиксу строки.

Создадим индексы:

```sql
CREATE INDEX idx_amount_btree
ON test_data USING BTREE (amount);

CREATE INDEX idx_username_btree
ON test_data USING BTREE (username);

CREATE INDEX idx_description_btree
ON test_data USING BTREE (description text_pattern_ops);

ANALYZE test_data;
```

Теперь повторим четыре запроса.

### Запрос 1. Условие больше (`>`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE amount > 990;
```

B-tree может использоваться для поиска значений в заданном диапазоне. В плане выполнения может появиться `Index Scan` или `Bitmap Index Scan`.

### Запрос 2. Точное совпадение (`=`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE username = 'user123456';
```

B-tree позволяет быстро найти запись по точному значению. Вместо полного сканирования таблицы PostgreSQL может обратиться непосредственно к нужной части индекса.

### Запрос 3. Поиск подстроки (`LIKE '%...%'`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE description LIKE '%12345%';
```

Обычный B-tree не может эффективно использоваться для поиска подстроки, начинающейся с `%`.

Поэтому PostgreSQL обычно выполняет `Seq Scan`.

### Запрос 4. Поиск по началу строки (`LIKE '...%'`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE username LIKE 'user12%';
```

B-tree с операторным классом `text_pattern_ops` может использоваться для поиска по префиксу строки.

В плане выполнения может появиться `Index Scan` или `Bitmap Index Scan`.

### Анализ результатов B-tree

B-tree подходит для большинства стандартных операций поиска.

Он эффективен для:
- сравнения `>`;
- точного совпадения `=`;
- поиска по началу строки `LIKE '...%'`.

Однако обычный B-tree не подходит для поиска подстроки `LIKE '%...%'`, поскольку неизвестно начало искомой строки.

## 4. Использование Hash индекса

Hash индекс предназначен для поиска по точному совпадению (`=`). Он не поддерживает поиск по диапазону и шаблонам `LIKE`.

Создадим Hash индекс:

```sql
DROP INDEX IF EXISTS idx_username_btree;

CREATE INDEX idx_username_hash
ON test_data USING HASH (username);

ANALYZE test_data;
```

### Запрос 1. Условие больше (`>`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE amount > 990;
```

Hash индекс не поддерживает операцию `>`. Поэтому для данного запроса будет использоваться последовательное сканирование таблицы.

### Запрос 2. Точное совпадение (`=`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE username = 'user123456';
```

Hash индекс подходит для точного совпадения. PostgreSQL может использовать `Index Scan` и обратиться к нужной записи через индекс.

### Запрос 3. Поиск подстроки (`LIKE '%...%'`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE description LIKE '%12345%';
```

Hash индекс не поддерживает поиск по `LIKE`. PostgreSQL выполняет последовательное сканирование.

### Запрос 4. Поиск по началу строки (`LIKE '...%'`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE username LIKE 'user12%';
```

Hash индекс не поддерживает поиск по шаблонам `LIKE`, поэтому PostgreSQL выполняет последовательное сканирование.

### Анализ результатов Hash

Hash индекс эффективен только для поиска по точному совпадению (`=`).

Его преимущества:
- подходит для поиска конкретного значения;
- может ускорять запросы с условием равенства.

Недостатки:
- не поддерживает сравнения `>` и `<`;
- не поддерживает диапазонные запросы;
- не подходит для поиска по `LIKE`.

## 5. Сравнение B-tree и Hash

| Тип запроса | Без индекса | B-tree | Hash |
|---|---|---|---|
| `>` | Seq Scan | Поддерживается | Не поддерживается |
| `=` | Seq Scan | Поддерживается | Поддерживается |
| `LIKE '%...%'` | Seq Scan | Не поддерживается обычным B-tree | Не поддерживается |
| `LIKE '...%'` | Seq Scan | Поддерживается с `text_pattern_ops` | Не поддерживается |

Для оценки производительности использовались:

- `EXPLAIN` — показывает план выполнения запроса.
- `ANALYZE` — выполняет запрос и показывает фактическое время выполнения.
- `BUFFERS` — показывает информацию о чтении блоков из памяти и с диска.

В зависимости от селективности запроса PostgreSQL может выбрать `Seq Scan`, даже если индекс существует. Это не означает, что индекс работает неправильно: последовательное сканирование иногда оказывается дешевле.

## 6. Дополнительное задание. Составной индекс

Составной индекс включает несколько столбцов. Он может быть полезен, когда запросы используют несколько условий одновременно.

Создадим индекс по двум столбцам:

```sql
CREATE INDEX idx_amount_username
ON test_data USING BTREE (amount, username);

ANALYZE test_data;
```

Проверим запрос с двумя условиями:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM test_data
WHERE amount > 990
  AND username LIKE 'user12%';
```

Составной B-tree индекс может использоваться для поиска по первому столбцу `amount`. Второе условие также может проверяться при выполнении запроса, но эффективность зависит от порядка столбцов и условий поиска.

Составные индексы позволяют оптимизировать запросы, в которых одновременно используются несколько столбцов. При этом порядок столбцов в индексе имеет значение.
