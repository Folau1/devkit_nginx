# DevOps test task: nginx X-Forwarded-For chain

Тестовый стенд показывает корректную передачу заголовка `X-Forwarded-For`
через несколько nginx reverse proxy.

---

# Stack

- nginx
- docker compose
- Python HTTP server

---

# Задача

Есть несколько nginx в режиме reverse proxy (`proxy_pass`).

Запрос пользователя может:
- прийти на любой nginx
- пройти через один nginx
- пройти через цепочку nginx

Примеры:

```text
client -> nginx1 -> app
client -> nginx2 -> app
client -> nginx3 -> app

client -> nginx1 -> nginx2 -> app
client -> nginx2 -> nginx3 -> app
client -> nginx1 -> nginx2 -> nginx3 -> app
```

Приложение должно получить:
- IP пользователя
- IP всех nginx, через которые прошел запрос

При этом пользователь не должен иметь возможности подменить
`X-Forwarded-For`.

---

# Состав стенда

В стенде используется:

- nginx1
- nginx2
- nginx3
- простое HTTP приложение на Python

---

# Схема

```text
client -> nginx1 -> nginx2 -> nginx3 -> app
```

Где:
- nginx1 — edge proxy
- nginx2/nginx3 — internal proxy

---

# Project structure

```text
.
├── docker-compose.yml
├── nginx
│   ├── common.conf
│   ├── nginx1.conf
│   ├── nginx2.conf
│   └── nginx3.conf
└── app
    ├── Dockerfile
    └── app.py
```

---

# Запуск

Клонирование репозитория:

```bash
git clone https://github.com/Folau1/devkit_nginx.git
```

Переход в директорию проекта:

```bash
cd devkit_nginx
```

Запуск:

```bash
docker compose up --build
```

После запуска:

| Сервис | Порт |
|---|---|
| nginx1 | 8081 |
| nginx2 | 8082 |
| nginx3 | 8083 |

---

# Почему proxy_add_x_forwarded_for не подходит

Стандартный вариант:

```nginx
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

не подходит для данной задачи.

Если пользователь отправит свой заголовок:

```bash
curl -H "X-Forwarded-For: 8.8.8.8"
```

то фейковый IP попадет в приложение.

---

# Решение

Используется `real_ip_module`.

Nginx доверяет `X-Forwarded-For`
только от внутренних proxy.

```nginx
# доверяем только своим nginx
set_real_ip_from 172.28.0.11;
set_real_ip_from 172.28.0.12;
set_real_ip_from 172.28.0.13;

real_ip_header X-Forwarded-For;
real_ip_recursive on;
```

Если запрос пришел извне:
- пользовательский `X-Forwarded-For` игнорируется
- цепочка начинается заново с IP клиента

Если запрос пришел от доверенного nginx:
- к цепочке добавляется IP предыдущего proxy

```nginx
map $realip_remote_addr $safe_x_forwarded_for {
    ""      "$remote_addr";
    default "$http_x_forwarded_for, $realip_remote_addr";
}

proxy_set_header X-Forwarded-For $safe_x_forwarded_for;
```

---

# Протокол тестирования

## 1. Прямой запрос через nginx1

```bash
curl -s http://localhost:8081/
```

Результат:

```json
{
  "x_forwarded_for": "172.28.0.1"
}
```

---

## 2. Прямой запрос через nginx2

```bash
curl -s http://localhost:8082/
```

Результат:

```json
{
  "x_forwarded_for": "172.28.0.1"
}
```

---

## 3. Прямой запрос через nginx3

```bash
curl -s http://localhost:8083/
```

Результат:

```json
{
  "x_forwarded_for": "172.28.0.1"
}
```

---

## 4. Цепочка nginx1 -> nginx2 -> app

```bash
curl -s http://localhost:8081/via-nginx2/
```

Результат:

```json
{
  "x_forwarded_for": "172.28.0.1, 172.28.0.11"
}
```

---

## 5. Цепочка nginx2 -> nginx3 -> app

```bash
curl -s http://localhost:8082/via-nginx3/
```

Результат:

```json
{
  "x_forwarded_for": "172.28.0.1, 172.28.0.12"
}
```

---

## 6. Цепочка nginx1 -> nginx2 -> nginx3 -> app

```bash
curl -s http://localhost:8081/via-nginx2-nginx3/
```

Результат:

```json
{
  "x_forwarded_for": "172.28.0.1, 172.28.0.11, 172.28.0.12"
}
```

---

# Проверка защиты от подмены X-Forwarded-For

## 7. Поддельный X-Forwarded-For при прямом запросе

```bash
curl -s \
  -H "X-Forwarded-For: 1.1.1.1, 2.2.2.2" \
  http://localhost:8081/
```

Результат:

```json
{
  "x_forwarded_for": "172.28.0.1"
}
```

Фейковый заголовок пользователя был отброшен.

---

## 8. Поддельный X-Forwarded-For при цепочке nginx

```bash
curl -s \
  -H "X-Forwarded-For: 1.1.1.1, 2.2.2.2" \
  http://localhost:8081/via-nginx2-nginx3/
```

Результат:

```json
{
  "x_forwarded_for": "172.28.0.1, 172.28.0.11, 172.28.0.12"
}
```

Поддельный пользовательский `X-Forwarded-For`
не проходит дальше первого nginx.

---

# Итог

В результате приложение получает:
- реальный IP пользователя
- всю цепочку proxy
- защиту от подмены `X-Forwarded-For`

Решение работает:
- для одного nginx
- для цепочки reverse proxy
- без доверия пользовательскому X-Forwarded-For
