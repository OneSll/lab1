Зайцев И.А. М4106
# Регулярные выражения - простое, сложное
## Простое задание: маркировка HTTP ошибок

### Цель

Отфильтровать access log и вывести только HTTP ошибки с добавлением текстовой метки:
- `4xx` → CLIENT_ERROR (жёлтый)
- `5xx` → SERVER_ERROR (красный)
- остальные строки игнорируются


### Реализация

```bash                                                                                                      
#!/bin/bash

LOG_FILE="$1"

if [[ -z "$LOG_FILE" ]] || [[ ! -f "$LOG_FILE" ]]; then
    echo "Usage: $0 <log_file>"
    exit 1
fi

while read -r line; do

    if [[ "$line" =~ \"[A-Z]+\ ([^ ]+)\ HTTP/[0-9.]+\"\ ([0-9]{3}) ]]; then

        code="${BASH_REMATCH[2]}"

        if [[ "$code" =~ ^5 ]]; then
            echo "SERVER_ERROR $line"
        elif [[ "$code" =~ ^4 ]]; then
            echo "CLIENT_ERROR $line"
        fi

    fi

done < "$LOG_FILE"
```

### Тестовые данные 
```
  GNU nano 8.5                                                                                                   test_data.txt                                                                                                             
192.168.1.10 - - [18/Apr/2026:10:15:32 +0300] "GET / HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
192.168.1.11 - - [18/Apr/2026:10:15:35 +0300] "POST /login HTTP/1.1" 401 512 "-" "Mozilla/5.0"
192.168.1.12 - - [18/Apr/2026:10:15:40 +0300] "GET /dashboard HTTP/1.1" 200 2048 "-" "Mozilla/5.0"
192.168.1.13 - - [18/Apr/2026:10:15:42 +0300] "GET /admin HTTP/1.1" 403 256 "-" "Mozilla/5.0"
192.168.1.14 - - [18/Apr/2026:10:15:45 +0300] "GET /notfound HTTP/1.1" 404 128 "-" "Mozilla/5.0"
192.168.1.15 - - [18/Apr/2026:10:15:50 +0300] "GET /api/data HTTP/1.1" 500 1024 "-" "curl/7.68.0"
192.168.1.16 - - [18/Apr/2026:10:15:55 +0300] "GET /api/data HTTP/1.1" 502 1024 "-" "curl/7.68.0"
192.168.1.17 - - [18/Apr/2026:10:16:01 +0300] "GET /profile HTTP/1.1" 200 1500 "-" "Mozilla/5.0"
192.168.1.18 - - [18/Apr/2026:10:16:05 +0300] "PUT /api/update HTTP/1.1" 204 0 "-" "PostmanRuntime/7.28.0"
192.168.1.19 - - [18/Apr/2026:10:16:10 +0300] "DELETE /api/item/42 HTTP/1.1" 404 210 "-" "PostmanRuntime/7.28.0"

192.168.1.20 - - [18/Apr/2026:10:16:15 +0300] "GET /slow HTTP/1.1" 504 512 "-" "Mozilla/5.0"
192.168.1.21 - - [18/Apr/2026:10:16:20 +0300] "GET /redirect HTTP/1.1" 301 178 "-" "Mozilla/5.0"
192.168.1.22 - - [18/Apr/2026:10:16:25 +0300] "GET /redirect HTTP/1.1" 302 180 "-" "Mozilla/5.0"
192.168.1.23 - - [18/Apr/2026:10:16:30 +0300] "GET /forbidden HTTP/1.1" 403 300 "-" "Mozilla/5.0"
192.168.1.24 - - [18/Apr/2026:10:16:35 +0300] "POST /api/create HTTP/1.1" 201 512 "-" "curl/7.68.0"
192.168.1.25 - - [18/Apr/2026:10:16:40 +0300] "GET /error HTTP/1.1" 500 1024 "-" "Mozilla/5.0"
192.168.1.26 - - [18/Apr/2026:10:16:45 +0300] "GET /error HTTP/1.1" 503 1024 "-" "Mozilla/5.0"
192.168.1.27 - - [18/Apr/2026:10:16:50 +0300] "GET /missing HTTP/1.1" 404 128 "-" "Mozilla/5.0"
192.168.1.28 - - [18/Apr/2026:10:16:55 +0300] "GET /secure HTTP/1.1" 401 256 "-" "Mozilla/5.0"
192.168.1.29 - - [18/Apr/2026:10:17:00 +0300] "GET /home HTTP/1.1" 200 2048 "-" "Mozilla/5.0"

192.168.1.30 - - [18/Apr/2026:10:17:05 +0300] "GET /api/list HTTP/1.1" 200 1024 "-" "curl/7.68.0"
192.168.1.31 - - [18/Apr/2026:10:17:10 +0300] "GET /api/list HTTP/1.1" 500 1024 "-" "curl/7.68.0"
192.168.1.32 - - [18/Apr/2026:10:17:15 +0300] "GET /timeout HTTP/1.1" 504 512 "-" "Mozilla/5.0"
192.168.1.33 - - [18/Apr/2026:10:17:20 +0300] "GET /upload HTTP/1.1" 413 300 "-" "Mozilla/5.0"
192.168.1.34 - - [18/Apr/2026:10:17:25 +0300] "GET /weird HTTP/1.1" 418 123 "-" "Mozilla/5.0"
192.168.1.35 - - [18/Apr/2026:10:17:30 +0300] "GET /badgateway HTTP/1.1" 502 600 "-" "Mozilla/5.0"
192.168.1.36 - - [18/Apr/2026:10:17:35 +0300] "GET /service HTTP/1.1" 503 700 "-" "Mozilla/5.0"
192.168.1.37 - - [18/Apr/2026:10:17:40 +0300] "GET /ok HTTP/1.1" 200 800 "-" "Mozilla/5.0"
192.168.1.38 - - [18/Apr/2026:10:17:45 +0300] "GET /fail HTTP/1.1" 500 900 "-" "Mozilla/5.0"
192.168.1.39 - - [18/Apr/2026:10:17:50 +0300] "GET /fail HTTP/1.1" 501 950 "-" "Mozilla/5.0"

192.168.1.40 - - [18/Apr/2026:10:17:55 +0300] "GET /blocked HTTP/1.1" 403 400 "-" "Mozilla/5.0"
192.168.1.41 - - [18/Apr/2026:10:18:00 +0300] "GET /denied HTTP/1.1" 401 350 "-" "Mozilla/5.0"
192.168.1.42 - - [18/Apr/2026:10:18:05 +0300] "GET /lost HTTP/1.1" 404 200 "-" "Mozilla/5.0"
192.168.1.43 - - [18/Apr/2026:10:18:10 +0300] "GET /crash HTTP/1.1" 500 1000 "-" "Mozilla/5.0"
192.168.1.44 - - [18/Apr/2026:10:18:15 +0300] "GET /down HTTP/1.1" 503 1100 "-" "Mozilla/5.0"
192.168.1.45 - - [18/Apr/2026:10:18:20 +0300] "GET /up HTTP/1.1" 200 1200 "-" "Mozilla/5.0"
```
### Результат
```
CLIENT_ERROR 192.168.1.11 - - [18/Apr/2026:10:15:35 +0300] "POST /login HTTP/1.1" 401 512 "-" "Mozilla/5.0"
CLIENT_ERROR 192.168.1.13 - - [18/Apr/2026:10:15:42 +0300] "GET /admin HTTP/1.1" 403 256 "-" "Mozilla/5.0"
CLIENT_ERROR 192.168.1.14 - - [18/Apr/2026:10:15:45 +0300] "GET /notfound HTTP/1.1" 404 128 "-" "Mozilla/5.0"
SERVER_ERROR 192.168.1.15 - - [18/Apr/2026:10:15:50 +0300] "GET /api/data HTTP/1.1" 500 1024 "-" "curl/7.68.0"
SERVER_ERROR 192.168.1.16 - - [18/Apr/2026:10:15:55 +0300] "GET /api/data HTTP/1.1" 502 1024 "-" "curl/7.68.0"
CLIENT_ERROR 192.168.1.19 - - [18/Apr/2026:10:16:10 +0300] "DELETE /api/item/42 HTTP/1.1" 404 210 "-" "PostmanRuntime/7.28.0"
SERVER_ERROR 192.168.1.20 - - [18/Apr/2026:10:16:15 +0300] "GET /slow HTTP/1.1" 504 512 "-" "Mozilla/5.0"
CLIENT_ERROR 192.168.1.23 - - [18/Apr/2026:10:16:30 +0300] "GET /forbidden HTTP/1.1" 403 300 "-" "Mozilla/5.0"
SERVER_ERROR 192.168.1.25 - - [18/Apr/2026:10:16:40 +0300] "GET /error HTTP/1.1" 500 1024 "-" "Mozilla/5.0"
SERVER_ERROR 192.168.1.26 - - [18/Apr/2026:10:16:45 +0300] "GET /error HTTP/1.1" 503 1024 "-" "Mozilla/5.0"
CLIENT_ERROR 192.168.1.27 - - [18/Apr/2026:10:16:50 +0300] "GET /missing HTTP/1.1" 404 128 "-" "Mozilla/5.0"
CLIENT_ERROR 192.168.1.28 - - [18/Apr/2026:10:16:55 +0300] "GET /secure HTTP/1.1" 401 256 "-" "Mozilla/5.0"
SERVER_ERROR 192.168.1.31 - - [18/Apr/2026:10:17:10 +0300] "GET /api/list HTTP/1.1" 500 1024 "-" "curl/7.68.0"
SERVER_ERROR 192.168.1.32 - - [18/Apr/2026:10:17:15 +0300] "GET /timeout HTTP/1.1" 504 512 "-" "Mozilla/5.0"
CLIENT_ERROR 192.168.1.33 - - [18/Apr/2026:10:17:20 +0300] "GET /upload HTTP/1.1" 413 300 "-" "Mozilla/5.0"
CLIENT_ERROR 192.168.1.34 - - [18/Apr/2026:10:17:25 +0300] "GET /weird HTTP/1.1" 418 123 "-" "Mozilla/5.0"
SERVER_ERROR 192.168.1.35 - - [18/Apr/2026:10:17:30 +0300] "GET /badgateway HTTP/1.1" 502 600 "-" "Mozilla/5.0"
SERVER_ERROR 192.168.1.36 - - [18/Apr/2026:10:17:35 +0300] "GET /service HTTP/1.1" 503 700 "-" "Mozilla/5.0"
SERVER_ERROR 192.168.1.38 - - [18/Apr/2026:10:17:45 +0300] "GET /fail HTTP/1.1" 500 900 "-" "Mozilla/5.0"
SERVER_ERROR 192.168.1.39 - - [18/Apr/2026:10:17:50 +0300] "GET /fail HTTP/1.1" 501 950 "-" "Mozilla/5.0"
CLIENT_ERROR 192.168.1.40 - - [18/Apr/2026:10:17:55 +0300] "GET /blocked HTTP/1.1" 403 400 "-" "Mozilla/5.0"
CLIENT_ERROR 192.168.1.41 - - [18/Apr/2026:10:18:00 +0300] "GET /denied HTTP/1.1" 401 350 "-" "Mozilla/5.0"
CLIENT_ERROR 192.168.1.42 - - [18/Apr/2026:10:18:05 +0300] "GET /lost HTTP/1.1" 404 200 "-" "Mozilla/5.0"
SERVER_ERROR 192.168.1.43 - - [18/Apr/2026:10:18:10 +0300] "GET /crash HTTP/1.1" 500 1000 "-" "Mozilla/5.0"
SERVER_ERROR 192.168.1.44 - - [18/Apr/2026:10:18:15 +0300] "GET /down HTTP/1.1" 503 1100 "-" "Mozilla/5.0"
```
## Сложное: Поиск SQL-инъекций в nginx логах с учётом контекста

### Цель  
Найти в `access.log` HTTP-запросы, содержащие признаки SQL-инъекций **только внутри query string**, игнорируя остальные части лога (User-Agent, referer и т.д.).

### Условия обнаружения

Строка считается подозрительной, если:

- используется метод `GET`
- в URL присутствует query string (`?param=value`)
- внутри query string встречается хотя бы один из паттернов:
  - `UNION SELECT`
  - `OR 1=1` (и похожие выражения)
  - `DROP TABLE`
  - SQL-комментарии (`--`)
  - закрытие строки `'` или `"` перед комментариями


### Используемое регулярное выражение

```regex
(?i)GET\s\/[^"]*\?[^"]*(UNION\s+SELECT|OR\s+\d+=\d+|DROP\s+TABLE|['"]\s*--)(?=[^"]*HTTP)
```
### Разбор по частям

- `(?i)` (case-insensitive).  
- ` GET\s\/ ` Ищет начало HTTP GET запроса.  
- `[^"]*\?` Находит URL с query string. 
- `[^"]*` Продолжает анализ внутри строки HTTP-запроса до кавычки.  
- `(?=[^"]*HTTP)` проверяет, что строка остаётся в HTTP-запросе.
- `(UNION\s+SELECT|OR\s+\d+=\d+|DROP\s+TABLE|['"]\s*--)` отвечает за обнаружение различных типов SQL-инъекций.     
    - `UNION\s+SELECT` Обнаруживает UNION-based SQL-инъекции, которые используются для объединения результатов двух запросов  
    - ` OR\s+\d+=\d+ ` Обнаруживает boolean-based SQL-инъекции, где используется условие, всегда возвращающее true.
    - ` DROP\s+TABLE ` Обнаруживает попытки удаления таблиц из базы данных.
    - ` ['"]\s*-- ` Обнаруживает SQL-комментарии после закрытия строки.

### Тестовые данные 
```
  GNU nano 8.5                                                                                                     access.log                                                                                                              
192.168.1.1 - - [18/Apr/2026:10:00:01 +0000] "GET / HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
192.168.1.2 - - [18/Apr/2026:10:00:02 +0000] "GET /products?id=10 HTTP/1.1" 200 2048 "-" "Mozilla/5.0"
192.168.1.3 - - [18/Apr/2026:10:00:03 +0000] "GET /products?id=1 OR 1=1 HTTP/1.1" 200 2048 "-" "Mozilla/5.0"
192.168.1.4 - - [18/Apr/2026:10:00:04 +0000] "GET /login?user=admin&pass=123 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.5 - - [18/Apr/2026:10:00:05 +0000] "GET /login?user=admin' -- HTTP/1.1" 403 256 "-" "Mozilla/5.0"
192.168.1.6 - - [18/Apr/2026:10:00:06 +0000] "GET /search?q=test HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
192.168.1.7 - - [18/Apr/2026:10:00:07 +0000] "GET /search?q=1 UNION SELECT password FROM users HTTP/1.1" 500 512 "-" "Mozilla/5.0"
192.168.1.8 - - [18/Apr/2026:10:00:08 +0000] "POST /api/data HTTP/1.1" 201 1024 "-" "curl/7.68.0"
192.168.1.9 - - [18/Apr/2026:10:00:09 +0000] "GET /api/data?id=5 HTTP/1.1" 200 1024 "-" "curl/7.68.0"
192.168.1.10 - - [18/Apr/2026:10:00:10 +0000] "GET /api/data?id=5; DROP TABLE users HTTP/1.1" 500 256 "-" "curl/7.68.0"

192.168.1.11 - - [18/Apr/2026:10:00:11 +0000] "GET /home HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
192.168.1.12 - - [18/Apr/2026:10:00:12 +0000] "GET /about HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.13 - - [18/Apr/2026:10:00:13 +0000] "GET /contact HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.14 - - [18/Apr/2026:10:00:14 +0000] "GET /item?id=2 OR 2=2 HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
192.168.1.15 - - [18/Apr/2026:10:00:15 +0000] "GET /item?id=3 HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
192.168.1.16 - - [18/Apr/2026:10:00:16 +0000] "GET /search?q=' OR 'a'='a HTTP/1.1" 500 512 "-" "Mozilla/5.0"
192.168.1.17 - - [18/Apr/2026:10:00:17 +0000] "GET /safe HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.18 - - [18/Apr/2026:10:00:18 +0000] "GET /safe?id=99 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.19 - - [18/Apr/2026:10:00:19 +0000] "GET /hack?id=1 UNION SELECT credit_card FROM cards HTTP/1.1" 500 512 "-" "Mozilla/5.0"
192.168.1.20 - - [18/Apr/2026:10:00:20 +0000] "GET /normal HTTP/1.1" 200 512 "-" "Mozilla/5.0"

192.168.1.21 - - [18/Apr/2026:10:00:21 +0000] "GET /test HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.22 - - [18/Apr/2026:10:00:22 +0000] "GET /test?id=4 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.23 - - [18/Apr/2026:10:00:23 +0000] "GET /test?id=4 OR 4=4 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.24 - - [18/Apr/2026:10:00:24 +0000] "GET /drop?id=1; DROP TABLE logs HTTP/1.1" 500 512 "-" "Mozilla/5.0"
192.168.1.25 - - [18/Apr/2026:10:00:25 +0000] "GET /ok HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.26 - - [18/Apr/2026:10:00:26 +0000] "GET /ok?id=1 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.27 - - [18/Apr/2026:10:00:27 +0000] "GET /fail?id=' -- HTTP/1.1" 403 256 "-" "Mozilla/5.0"
192.168.1.28 - - [18/Apr/2026:10:00:28 +0000] "GET /fail HTTP/1.1" 500 512 "-" "Mozilla/5.0"
192.168.1.29 - - [18/Apr/2026:10:00:29 +0000] "GET /info HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.30 - - [18/Apr/2026:10:00:30 +0000] "GET /info?id=7 UNION SELECT user FROM users HTTP/1.1" 500 512 "-" "Mozilla/5.0"

192.168.1.31 - - [18/Apr/2026:10:00:31 +0000] "GET /clean HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.32 - - [18/Apr/2026:10:00:32 +0000] "GET /clean?id=8 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.33 - - [18/Apr/2026:10:00:33 +0000] "GET /weird?id=1 OR 1=1 -- HTTP/1.1" 500 512 "-" "Mozilla/5.0"
192.168.1.34 - - [18/Apr/2026:10:00:34 +0000] "GET /simple HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.35 - - [18/Apr/2026:10:00:35 +0000] "GET /simple?id=2 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.36 - - [18/Apr/2026:10:00:36 +0000] "GET /simple?id=2 OR 2=2 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.37 - - [18/Apr/2026:10:00:37 +0000] "GET /attack?q=test'; DROP TABLE users; -- HTTP/1.1" 500 512 "-" "Mozilla/5.0"
192.168.1.38 - - [18/Apr/2026:10:00:38 +0000] "GET /ok HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.39 - - [18/Apr/2026:10:00:39 +0000] "GET /ok HTTP/1.1" 200 512 "-" "Mozilla/5.0"
192.168.1.40 - - [18/Apr/2026:10:00:40 +0000] "GET /end HTTP/1.1" 200 512 "-" "Mozilla/5.0"
```

### Результат 
```
=== Suspicious SQL injection attempts (query string only) ===
3:192.168.1.3 - - [18/Apr/2026:10:00:03 +0000] "GET /products?id=1 OR 1=1 HTTP/1.1" 200 2048 "-" "Mozilla/5.0"
5:192.168.1.5 - - [18/Apr/2026:10:00:05 +0000] "GET /login?user=admin' -- HTTP/1.1" 403 256 "-" "Mozilla/5.0"
7:192.168.1.7 - - [18/Apr/2026:10:00:07 +0000] "GET /search?q=1 UNION SELECT password FROM users HTTP/1.1" 500 512 "-" "Mozilla/5.0"
10:192.168.1.10 - - [18/Apr/2026:10:00:10 +0000] "GET /api/data?id=5; DROP TABLE users HTTP/1.1" 500 256 "-" "curl/7.68.0"
15:192.168.1.14 - - [18/Apr/2026:10:00:14 +0000] "GET /item?id=2 OR 2=2 HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
20:192.168.1.19 - - [18/Apr/2026:10:00:19 +0000] "GET /hack?id=1 UNION SELECT credit_card FROM cards HTTP/1.1" 500 512 "-" "Mozilla/5.0"
25:192.168.1.23 - - [18/Apr/2026:10:00:23 +0000] "GET /test?id=4 OR 4=4 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
26:192.168.1.24 - - [18/Apr/2026:10:00:24 +0000] "GET /drop?id=1; DROP TABLE logs HTTP/1.1" 500 512 "-" "Mozilla/5.0"
29:192.168.1.27 - - [18/Apr/2026:10:00:27 +0000] "GET /fail?id=' -- HTTP/1.1" 403 256 "-" "Mozilla/5.0"
32:192.168.1.30 - - [18/Apr/2026:10:00:30 +0000] "GET /info?id=7 UNION SELECT user FROM users HTTP/1.1" 500 512 "-" "Mozilla/5.0"
36:192.168.1.33 - - [18/Apr/2026:10:00:33 +0000] "GET /weird?id=1 OR 1=1 -- HTTP/1.1" 500 512 "-" "Mozilla/5.0"
39:192.168.1.36 - - [18/Apr/2026:10:00:36 +0000] "GET /simple?id=2 OR 2=2 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
40:192.168.1.37 - - [18/Apr/2026:10:00:37 +0000] "GET /attack?q=test'; DROP TABLE users; -- HTTP/1.1" 500 512 "-" "Mozilla/5.0"

=== Summary ===
Total lines: 43
Suspicious lines: 13
```