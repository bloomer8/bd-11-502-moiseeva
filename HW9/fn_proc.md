# HW9 — Процедуры и функции

## 1. Процедуры — 3 штуки

### 1.1. Процедура изменения длительности трека

```sql
CREATE OR REPLACE PROCEDURE update_track_duration(
    p_track_id INT,
    p_new_duration INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE track
    SET duration = p_new_duration
    WHERE id = p_track_id;
END;
$$;
```

Вызов процедуры:

```sql
CALL update_track_duration(1, 250);
```

Процедура изменяет длительность трека по его ID.

### 1.2. Процедура добавления трека в плейлист

```sql
CREATE OR REPLACE PROCEDURE add_track_to_playlist(
    p_playlist_id INT,
    p_track_id INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO playlist_track (playlist_id, track_id)
    VALUES (p_playlist_id, p_track_id);
END;
$$;
```

Вызов процедуры:

```sql
CALL add_track_to_playlist(1, 2);
```

Процедура добавляет трек в указанный плейлист.

### 1.3. Процедура изменения названия плейлиста

```sql
CREATE OR REPLACE PROCEDURE rename_playlist(
    p_playlist_id INT,
    p_new_title VARCHAR
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE playlist
    SET title = p_new_title
    WHERE id = p_playlist_id;
END;
$$;
```

Вызов процедуры:

```sql
CALL rename_playlist(1, 'My Favorite Music');
```

Процедура изменяет название плейлиста по его ID.

### Запрос для просмотра всех процедур

```sql
SELECT routine_name
FROM information_schema.routines
WHERE routine_schema = 'public'
  AND routine_type = 'PROCEDURE';
```

---

## 2. Функции — 3 штуки

### 2.1. Функция подсчёта количества треков в альбоме

```sql
CREATE OR REPLACE FUNCTION count_tracks_in_album(
    p_album_id INT
)
RETURNS INT
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN (
        SELECT COUNT(*)
        FROM track
        WHERE album_id = p_album_id
    );
END;
$$;
```

Вызов функции:

```sql
SELECT count_tracks_in_album(1);
```

Функция возвращает количество треков в альбоме.

### 2.2. Функция расчёта средней длительности треков альбома

```sql
CREATE OR REPLACE FUNCTION average_track_duration(
    p_album_id INT
)
RETURNS NUMERIC
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN (
        SELECT AVG(duration)
        FROM track
        WHERE album_id = p_album_id
    );
END;
$$;
```

Вызов функции:

```sql
SELECT average_track_duration(1);
```

Функция возвращает среднюю длительность треков альбома.

### 2.3. Функция подсчёта треков в плейлисте

```sql
CREATE OR REPLACE FUNCTION count_tracks_in_playlist(
    p_playlist_id INT
)
RETURNS INT
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN (
        SELECT COUNT(*)
        FROM playlist_track
        WHERE playlist_id = p_playlist_id
    );
END;
$$;
```

Вызов функции:

```sql
SELECT count_tracks_in_playlist(1);
```

Функция возвращает количество треков в плейлисте.

### Запрос для просмотра всех функций

```sql
SELECT routine_name
FROM information_schema.routines
WHERE routine_schema = 'public'
  AND routine_type = 'FUNCTION';
```

---

## 3. Функции с переменными — 3 штуки

### 3.1. Подсчёт общей длительности треков альбома

```sql
CREATE OR REPLACE FUNCTION total_album_duration(
    p_album_id INT
)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
    total_duration INT;
BEGIN
    SELECT SUM(duration)
    INTO total_duration
    FROM track
    WHERE album_id = p_album_id;

    RETURN COALESCE(total_duration, 0);
END;
$$;
```

Вызов функции:

```sql
SELECT total_album_duration(1);
```

Функция использует переменную `total_duration` для хранения общей длительности треков альбома.

### 3.2. Подсчёт количества альбомов исполнителя

```sql
CREATE OR REPLACE FUNCTION count_artist_albums(
    p_artist_id INT
)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
    album_count INT;
BEGIN
    SELECT COUNT(*)
    INTO album_count
    FROM album
    WHERE artist_id = p_artist_id;

    RETURN album_count;
END;
$$;
```

Вызов функции:

```sql
SELECT count_artist_albums(1);
```

Функция использует переменную `album_count` для хранения количества альбомов исполнителя.

### 3.3. Подсчёт общей длительности треков плейлиста

```sql
CREATE OR REPLACE FUNCTION total_playlist_duration(
    p_playlist_id INT
)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
    total_duration INT;
BEGIN
    SELECT SUM(t.duration)
    INTO total_duration
    FROM track t
    JOIN playlist_track pt ON pt.track_id = t.id
    WHERE pt.playlist_id = p_playlist_id;

    RETURN COALESCE(total_duration, 0);
END;
$$;
```

Вызов функции:

```sql
SELECT total_playlist_duration(1);
```

Функция использует переменную `total_duration` для хранения общей длительности всех треков плейлиста.

---

## 4. DO — 1 штука

DO-блок позволяет выполнить анонимный блок кода без создания отдельной функции.

```sql
DO $$
BEGIN
    RAISE NOTICE 'Количество треков в базе: %',
        (SELECT COUNT(*) FROM track);
END;
$$;
```

Блок выводит количество треков в базе данных.

---

## 5. IF — 1 штука

IF используется для проверки условия.

```sql
DO $$
DECLARE
    track_count INT;
BEGIN
    SELECT COUNT(*)
    INTO track_count
    FROM track;

    IF track_count > 0 THEN
        RAISE NOTICE 'В базе есть треки';
    ELSE
        RAISE NOTICE 'В базе нет треков';
    END IF;
END;
$$;
```

Если в таблице есть треки, выводится первое сообщение. Иначе выводится второе.

---

## 6. CASE — 1 штука

CASE позволяет выбрать действие в зависимости от значения.

```sql
DO $$
DECLARE
    track_duration INT := 250;
BEGIN
    CASE
        WHEN track_duration < 180 THEN
            RAISE NOTICE 'Короткий трек';
        WHEN track_duration <= 240 THEN
            RAISE NOTICE 'Трек средней длительности';
        ELSE
            RAISE NOTICE 'Длинный трек';
    END CASE;
END;
$$;
```

В зависимости от длительности трека выводится соответствующее сообщение.

---

## 7. WHILE — 1 штука

WHILE выполняет цикл, пока условие остаётся истинным.

```sql
DO $$
DECLARE
    counter INT := 1;
BEGIN
    WHILE counter <= 5 LOOP
        RAISE NOTICE 'Номер: %', counter;
        counter := counter + 1;
    END LOOP;
END;
$$;
```

Цикл выводит числа от 1 до 5.

---

## 8. EXCEPTION — 1 штука

EXCEPTION используется для обработки ошибок.

```sql
DO $$
DECLARE
    result NUMERIC;
BEGIN
    result := 10 / 0;

    RAISE NOTICE 'Результат: %', result;

EXCEPTION
    WHEN division_by_zero THEN
        RAISE NOTICE 'Ошибка: деление на ноль';
END;
$$;
```

Если возникает ошибка деления на ноль, программа перехватывает её и выводит сообщение.

---

## 9. RAISE — 1 штука

RAISE используется для вывода сообщений или создания ошибок.

```sql
DO $$
DECLARE
    track_count INT;
BEGIN
    SELECT COUNT(*)
    INTO track_count
    FROM track;

    RAISE NOTICE 'Всего треков в базе: %', track_count;
END;
$$;
```

RAISE NOTICE выводит сообщение с количеством треков в базе данных.
:::
