# Домашнее задание: триггеры и cron в PostgreSQL

## 1. Подготовка базы данных

В работе используется музыкальная база данных, состоящая из таблиц `artist`, `album`, `users`, `track`, `playlist` и `playlist_track`.

Сначала приведём базу к нормализованной структуре, описанной в предыдущей работе.

Если нормализация уже выполнена, этот блок повторно запускать не нужно.

```sql
-- Добавляем исполнителя в таблицу альбомов
ALTER TABLE album
ADD COLUMN IF NOT EXISTS artist_id INT REFERENCES artist(id);

-- Переносим связи с исполнителями из треков в альбомы
UPDATE album a
SET artist_id = t.artist_id
FROM track t
WHERE t.album_id = a.id
AND a.artist_id IS NULL;

-- Создаём таблицу связи плейлистов и треков
CREATE TABLE IF NOT EXISTS playlist_track (
    playlist_id INT REFERENCES playlist(id),
    track_id INT REFERENCES track(id),
    PRIMARY KEY (playlist_id, track_id)
);

-- Переносим существующие связи
INSERT INTO playlist_track (playlist_id, track_id)
SELECT id, track_id
FROM playlist
WHERE track_id IS NOT NULL
ON CONFLICT DO NOTHING;

-- Удаляем старые столбцы
ALTER TABLE playlist DROP COLUMN IF EXISTS track_id;
ALTER TABLE track DROP COLUMN IF EXISTS artist_id;
```

## 2. Создание таблицы для записи событий триггеров

Создадим отдельную таблицу `music_audit`, в которой будут сохраняться действия с данными.

```sql
CREATE TABLE IF NOT EXISTS music_audit (
    id SERIAL PRIMARY KEY,
    table_name VARCHAR(100),
    action VARCHAR(100),
    old_data JSONB,
    new_data JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 3. Создание 12 триггеров

### 3.1. Триггеры с использованием NEW

`NEW` содержит новую строку, которая добавляется или изменяется.

**Триггер №1.** При добавлении трека удаляем лишние пробелы в его названии.

```sql
CREATE OR REPLACE FUNCTION track_new_insert()
RETURNS TRIGGER AS $$
BEGIN
    NEW.title = TRIM(NEW.title);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_01_new_insert
BEFORE INSERT ON track
FOR EACH ROW
EXECUTE FUNCTION track_new_insert();
```

**Триггер №2.** При изменении трека также удаляем лишние пробелы в названии.

```sql
CREATE OR REPLACE FUNCTION track_new_update()
RETURNS TRIGGER AS $$
BEGIN
    NEW.title = TRIM(NEW.title);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_02_new_update
BEFORE UPDATE ON track
FOR EACH ROW
EXECUTE FUNCTION track_new_update();
```

### 3.2. Триггеры с использованием OLD

`OLD` содержит старую версию строки до изменения или удаления.

**Триггер №3.** Сохраняем старые и новые данные трека при его изменении.

```sql
CREATE OR REPLACE FUNCTION track_old_update()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO music_audit (
        table_name,
        action,
        old_data,
        new_data
    )
    VALUES (
        'track',
        'UPDATE',
        TO_JSONB(OLD),
        TO_JSONB(NEW)
    );

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_03_old_update
AFTER UPDATE ON track
FOR EACH ROW
EXECUTE FUNCTION track_old_update();
```

**Триггер №4.** Сохраняем данные трека перед тем, как он будет удалён из таблицы.

```sql
CREATE OR REPLACE FUNCTION track_old_delete()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO music_audit (
        table_name,
        action,
        old_data
    )
    VALUES (
        'track',
        'DELETE',
        TO_JSONB(OLD)
    );

    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_04_old_delete
AFTER DELETE ON track
FOR EACH ROW
EXECUTE FUNCTION track_old_delete();
```

### 3.3. Триггеры BEFORE

`BEFORE` означает, что функция выполняется до основного действия с таблицей.

**Триггер №5.** Проверяем, чтобы продолжительность нового трека была положительной.

```sql
CREATE OR REPLACE FUNCTION check_track_insert()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.duration <= 0 THEN
        RAISE EXCEPTION 'Продолжительность трека должна быть положительной';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_05_before_insert
BEFORE INSERT ON track
FOR EACH ROW
EXECUTE FUNCTION check_track_insert();
```

**Триггер №6.** Проверяем продолжительность трека перед обновлением.

```sql
CREATE OR REPLACE FUNCTION check_track_update()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.duration <= 0 THEN
        RAISE EXCEPTION 'Продолжительность трека должна быть положительной';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_06_before_update
BEFORE UPDATE ON track
FOR EACH ROW
EXECUTE FUNCTION check_track_update();
```

### 3.4. Триггеры AFTER

`AFTER` означает, что функция выполняется после успешного действия с таблицей.

**Триггер №7.** Записываем информацию о новом исполнителе в журнал.

```sql
CREATE OR REPLACE FUNCTION artist_after_insert()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO music_audit (
        table_name,
        action,
        new_data
    )
    VALUES (
        'artist',
        'INSERT',
        TO_JSONB(NEW)
    );

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_07_after_artist_insert
AFTER INSERT ON artist
FOR EACH ROW
EXECUTE FUNCTION artist_after_insert();
```

**Триггер №8.** Записываем информацию о новом альбоме в журнал.

```sql
CREATE OR REPLACE FUNCTION album_after_insert()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO music_audit (
        table_name,
        action,
        new_data
    )
    VALUES (
        'album',
        'INSERT',
        TO_JSONB(NEW)
    );

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_08_after_album_insert
AFTER INSERT ON album
FOR EACH ROW
EXECUTE FUNCTION album_after_insert();
```

### 3.5. Триггеры уровня строки (ROW LEVEL)

`FOR EACH ROW` означает, что триггер срабатывает отдельно для каждой затронутой строки.

**Триггер №9.** Записываем изменения каждого трека в журнал.

```sql
CREATE OR REPLACE FUNCTION track_row_update()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO music_audit (
        table_name,
        action,
        old_data,
        new_data
    )
    VALUES (
        'track',
        'ROW UPDATE',
        TO_JSONB(OLD),
        TO_JSONB(NEW)
    );

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_09_row_track_update
AFTER UPDATE ON track
FOR EACH ROW
EXECUTE FUNCTION track_row_update();
```

**Триггер №10.** Записываем каждое добавление трека в плейлист.

```sql
CREATE OR REPLACE FUNCTION playlist_track_row_insert()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO music_audit (
        table_name,
        action,
        new_data
    )
    VALUES (
        'playlist_track',
        'ROW INSERT',
        TO_JSONB(NEW)
    );

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_10_row_playlist_insert
AFTER INSERT ON playlist_track
FOR EACH ROW
EXECUTE FUNCTION playlist_track_row_insert();
```

### 3.6. Триггеры уровня оператора (STATEMENT LEVEL)

`FOR EACH STATEMENT` означает, что триггер срабатывает один раз на весь SQL-запрос, а не отдельно для каждой строки.

**Триггер №11.** Записываем факт обновления таблицы треков.

```sql
CREATE OR REPLACE FUNCTION track_statement_update()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO music_audit (
        table_name,
        action
    )
    VALUES (
        'track',
        'STATEMENT UPDATE'
    );

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_11_statement_track_update
AFTER UPDATE ON track
FOR EACH STATEMENT
EXECUTE FUNCTION track_statement_update();
```

**Триггер №12.** Записываем факт удаления связей между плейлистами и треками.

```sql
CREATE OR REPLACE FUNCTION playlist_track_statement_delete()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO music_audit (
        table_name,
        action
    )
    VALUES (
        'playlist_track',
        'STATEMENT DELETE'
    );

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_12_statement_playlist_delete
AFTER DELETE ON playlist_track
FOR EACH STATEMENT
EXECUTE FUNCTION playlist_track_statement_delete();
```

## 4. Проверка работы триггеров

Выполним несколько запросов для проверки.

```sql
-- Проверяем NEW и BEFORE
INSERT INTO track (title, duration, album_id, genre)
VALUES ('   Test track   ', 180, 1, 'Pop');

-- Проверяем OLD и AFTER UPDATE
UPDATE track
SET title = 'Updated track'
WHERE id = 1;

-- Проверяем AFTER INSERT
INSERT INTO artist (name)
VALUES ('Test Artist');

-- Проверяем AFTER INSERT для альбома
INSERT INTO album (title, year, artist_id)
VALUES ('Test Album', '2025', 1);

-- Проверяем ROW LEVEL
UPDATE track
SET duration = 210
WHERE id IN (1, 2);

-- Проверяем STATEMENT LEVEL
UPDATE track
SET genre = 'Pop'
WHERE duration > 0;

-- Смотрим журнал событий
SELECT *
FROM music_audit
ORDER BY id;
```

Для проверки ограничений продолжительности можно выполнить отдельный запрос:

```sql
INSERT INTO track (title, duration, album_id)
VALUES ('Incorrect track', -10, 1);
```

Ожидаемый результат: PostgreSQL выдаст ошибку, потому что продолжительность не может быть отрицательной или равной нулю.

## 5. Отображение списка триггеров

Для просмотра всех триггеров в текущей базе данных используем системные таблицы PostgreSQL.

```sql
SELECT
    trigger_name,
    event_object_table AS table_name,
    action_timing,
    event_manipulation,
    action_orientation
FROM information_schema.triggers
WHERE trigger_schema = 'public'
ORDER BY event_object_table, trigger_name;
```

Также можно посмотреть полный SQL-код каждого триггера:

```sql
SELECT
    t.tgname AS trigger_name,
    c.relname AS table_name,
    pg_get_triggerdef(t.oid) AS trigger_definition
FROM pg_trigger t
JOIN pg_class c ON c.oid = t.tgrelid
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE NOT t.tgisinternal
AND n.nspname = 'public'
ORDER BY c.relname, t.tgname;
```

## 6. Создание cron-задач

Для выполнения задач по расписанию используется расширение `pg_cron`.

Сначала подключаем расширение:

```sql
CREATE EXTENSION IF NOT EXISTS pg_cron;
```

Для работы `pg_cron` расширение должно быть установлено на сервере PostgreSQL и настроено в параметре `shared_preload_libraries`. Если расширение недоступно, необходимо обратиться к настройкам сервера.

### Cron-задача №1. Обновление статистики жанров каждый час

Создадим таблицу для хранения количества треков по жанрам.

```sql
CREATE TABLE IF NOT EXISTS track_genre_stats (
    genre VARCHAR(50) PRIMARY KEY,
    tracks_count INT,
    updated_at TIMESTAMP
);
```

Создадим функцию обновления статистики.

```sql
CREATE OR REPLACE FUNCTION refresh_track_genre_stats()
RETURNS VOID AS $$
BEGIN
    TRUNCATE TABLE track_genre_stats;

    INSERT INTO track_genre_stats (
        genre,
        tracks_count,
        updated_at
    )
    SELECT
        COALESCE(genre, 'Не указан'),
        COUNT(*),
        CURRENT_TIMESTAMP
    FROM track
    GROUP BY COALESCE(genre, 'Не указан');
END;
$$ LANGUAGE plpgsql;
```

Добавим задачу, которая будет выполняться каждый час.

```sql
SELECT cron.schedule(
    'refresh-track-stats',
    '0 * * * *',
    $$SELECT refresh_track_genre_stats();$$
);
```

### Cron-задача №2. Удаление старых записей журнала каждый день

Создадим задачу, которая удаляет записи журнала старше 90 дней.

```sql
SELECT cron.schedule(
    'clean-music-audit',
    '0 2 * * *',
    $$DELETE FROM music_audit
      WHERE created_at < CURRENT_TIMESTAMP - INTERVAL '90 days';$$
);
```

Задача запускается каждый день в 02:00.

### Cron-задача №3. Сохранение статистики плейлистов каждый день

Создадим таблицу для хранения истории количества треков в плейлистах.

```sql
CREATE TABLE IF NOT EXISTS playlist_stats_history (
    id SERIAL PRIMARY KEY,
    playlist_id INT,
    playlist_title VARCHAR(100),
    user_id INT,
    tracks_count INT,
    snapshot_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Создадим функцию сохранения статистики.

```sql
CREATE OR REPLACE FUNCTION save_playlist_stats()
RETURNS VOID AS $$
BEGIN
    INSERT INTO playlist_stats_history (
        playlist_id,
        playlist_title,
        user_id,
        tracks_count,
        snapshot_at
    )
    SELECT
        p.id,
        p.title,
        p.user_id,
        COUNT(pt.track_id),
        CURRENT_TIMESTAMP
    FROM playlist p
    LEFT JOIN playlist_track pt
        ON p.id = pt.playlist_id
    GROUP BY p.id, p.title, p.user_id;
END;
$$ LANGUAGE plpgsql;
```

Добавим задачу, которая будет выполняться каждый день в 03:00.

```sql
SELECT cron.schedule(
    'save-playlist-stats',
    '0 3 * * *',
    $$SELECT save_playlist_stats();$$
);
```

## 7. Просмотр списка cron-задач

Для просмотра созданных задач используем системную таблицу `cron.job`.

```sql
SELECT
    jobid,
    schedule,
    command,
    active
FROM cron.job
ORDER BY jobid;
```

## 8. Просмотр результатов выполнения cron-задач

Для просмотра истории запусков используем таблицу `cron.job_run_details`.

```sql
SELECT
    jobid,
    runid,
    status,
    return_message,
    start_time,
    end_time
FROM cron.job_run_details
ORDER BY start_time DESC;
```

Для просмотра статистики жанров:

```sql
SELECT *
FROM track_genre_stats
ORDER BY genre;
```

Для просмотра истории статистики плейлистов:

```sql
SELECT *
FROM playlist_stats_history
ORDER BY snapshot_at DESC;
```

Для просмотра журнала триггеров:

```sql
SELECT *
FROM music_audit
ORDER BY created_at DESC;
```
