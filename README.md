# DevOps test task: nginx X-Forwarded-For chain

Тестовый стенд показывает корректную передачу `X-Forwarded-For` через несколько nginx reverse proxy.

## Что проверяется

1. Пользовательский запрос может прийти на любой nginx.
2. Запрос может пройти через один nginx или через цепочку nginx.
3. Приложение получает в `X-Forwarded-For` IP пользователя и все nginx, через которые прошел запрос.
4. Поддельный `X-Forwarded-For`, присланный пользователем, отбрасывается.

## Состав стенда

- `nginx1` — порт `8081`, IP в docker-сети `172.28.0.11`
- `nginx2` — порт `8082`, IP в docker-сети `172.28.0.12`
- `nginx3` — порт `8083`, IP в docker-сети `172.28.0.13`
- `app` — простое HTTP-приложение на Python, выводит полученный `X-Forwarded-For`

## Запуск

```bash
docker compose up --build
```

В другом терминале можно выполнять проверки через `curl`.

## Основная идея решения

Обычный вариант:

```nginx
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

для этой задачи не подходит, потому что пользователь может сам прислать заголовок `X-Forwarded-For`, и nginx добавит к нему адрес клиента.

В этом стенде nginx доверяет входящему `X-Forwarded-For` только если запрос пришел от одного из внутренних nginx:

```nginx
set_real_ip_from 172.28.0.11;
set_real_ip_from 172.28.0.12;
set_real_ip_from 172.28.0.13;

real_ip_header X-Forwarded-For;
real_ip_recursive on;
```

Если запрос пришел снаружи, цепочка начинается заново с реального IP клиента.
Если запрос пришел от доверенного nginx, к уже проверенной цепочке добавляется IP предыдущего nginx.

```nginx
map $realip_remote_addr $safe_x_forwarded_for {
    ""      "$remote_addr";
    default "$http_x_forwarded_for, $realip_remote_addr";
}

proxy_set_header X-Forwarded-For $safe_x_forwarded_for;
```

## Протокол тестирования

### 1. Прямой запрос через nginx1

```bash
curl -s http://localhost:8081/ | jq .x_forwarded_for
```

Ожидается примерно:

```text
"172.28.0.1"
```

`172.28.0.1` — docker gateway, то есть внешний клиент относительно docker-сети.

### 2. Прямой запрос через nginx2

```bash
curl -s http://localhost:8082/ | jq .x_forwarded_for
```

Ожидается:

```text
"172.28.0.1"
```

### 3. Прямой запрос через nginx3

```bash
curl -s http://localhost:8083/ | jq .x_forwarded_for
```

Ожидается:

```text
"172.28.0.1"
```

### 4. Цепочка nginx1 -> nginx2 -> приложение

```bash
curl -s http://localhost:8081/via-nginx2/ | jq .x_forwarded_for
```

Ожидается:

```text
"172.28.0.1, 172.28.0.11"
```

### 5. Цепочка nginx2 -> nginx3 -> приложение

```bash
curl -s http://localhost:8082/via-nginx3/ | jq .x_forwarded_for
```

Ожидается:

```text
"172.28.0.1, 172.28.0.12"
```

### 6. Цепочка nginx1 -> nginx2 -> nginx3 -> приложение

```bash
curl -s http://localhost:8081/via-nginx2-nginx3/ | jq .x_forwarded_for
```

Ожидается:

```text
"172.28.0.1, 172.28.0.11, 172.28.0.12"
```

### 7. Проверка защиты от поддельного X-Forwarded-For при прямом входе

```bash
curl -s -H 'X-Forwarded-For: 1.1.1.1, 2.2.2.2' http://localhost:8081/ | jq .x_forwarded_for
```

Ожидается:

```text
"172.28.0.1"
```

Поддельные адреса `1.1.1.1, 2.2.2.2` не должны попасть в приложение.

### 8. Проверка защиты от поддельного X-Forwarded-For при цепочке

```bash
curl -s -H 'X-Forwarded-For: 1.1.1.1, 2.2.2.2' http://localhost:8081/via-nginx2-nginx3/ | jq .x_forwarded_for
```

Ожидается:

```text
"172.28.0.1, 172.28.0.11, 172.28.0.12"
```

Поддельный пользовательский заголовок не проходит дальше первого nginx.

## Примечание

В реальном окружении в `set_real_ip_from` нужно указывать только IP или подсети доверенных балансировщиков/прокси.
Нельзя бездумно доверять всей внешней сети.
