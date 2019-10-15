# Авторизация
Все методы требуют авторизации.

Для авторизации используется токен выданный при регистрации. Чтобы выполнить авторизацию токен передается в заголовке `Authorization` при выполнении запроса к API системы. Токен может быть заменен в любое время по инициативе пользователя с использованием специализированного API для работы с токенами авторизации.

Пример:
```
Authorization: Token YOUR_TOKEN_HERE
```

# Отправка сообщения
URL: `https://api.sms-io.ru/sms-api/v1/message/`

METHOD: `POST`

REQUEST BODY:

```json
{
    "external_id": "string",
    "to_number": "string",
    "text": "string",
    "project_alias": "string"
}
```

```
external_id* - Уникальный идентификатор сообщения в вашей системе
to_number* - Номер телефона получателя сообщения (на данный момент мы работаем только с получателями из России)
text* - Текст сообщения (на данный момент мы поддерживаем только отпраку сообщений до 70 символов)
project_alias - Алиас проекта с которым будет связано сообщение (необязательный параметр)
```

RESPONSE BODY:

```json
{
    "created_at": "string",
    "external_id": "string",
    "message_id": "string",
    "status": "string",
    "to_number": "string",
    "project_alias": "string"
}
```

```
created_at - Время создания сообщения
external_id - Уникальный идентификатор сообщения в вашей системе
message_id - Уникальный идентификатор сообщения в системе SMS-IO.RU
status - Статус сообщения
to_number - Номер телефона получателя сообщения
project_alias - Алиас проекта с которым связано сообщение
```

## Пример (с использованием [httpie](https://httpie.org))

Запрос:
```bash
http POST https://api.sms-io.ru/sms-api/v1/message/ \
    Authorization:"Token YOUR_TOKEN_HERE" \
    external_id="my_external_id" \
    to_number="+79876543210" \
    text="Текст сообщения"
```

Ответ:
```bash
{
    "created_at": "2019-10-13T14:13:10.403770Z",
    "external_id": "my_external_id",
    "message_id": "86e7edd8-e85a-4134-9053-a0e337b411fd",
    "status": "Ready",
    "to_number": "+79876543210",
    "project_alias": "default"
}
```

# Чтение сообщения
URL: `https://api.sms-io.ru/sms-api/v1/message/MESSAGE_ID_or_EXTERNAL_ID/`

```
MESSAGE_ID_or_EXTERNAL_ID - Идентификатор сообщения. В качестве идентификатора можно использлвать как внутренний так и внешний идентификаторы.
```

METHOD: `GET`

RESPONSE BODY:

```json
{
    "created_at": "string",
    "external_id": "string",
    "message_id": "string",
    "status": "string",
    "to_number": "string",
    "project_alias": "string"
}
```

```
created_at - Время создания сообщения
external_id - Уникальный идентификатор сообщения в вашей системе
message_id - Уникальный идентификатор сообщения в нашей системе
status - Статус сообщения
to_number - Номер телефона получателя сообщения
project_alias - Алиас проекта с которым связано сообщение
```

## Пример (с использованием [httpie](https://httpie.org))

Запрос:
```bash
http https://api.sms-io.ru/sms-api/v1/message/my_external_id/ Authorization:"Token YOUR_TOKEN_HERE"
```

или

```bash
http https://api.sms-io.ru/sms-api/v1/message/86e7edd8-e85a-4134-9053-a0e337b411fd/ Authorization:"Token YOUR_TOKEN_HERE"
```

Ответ:
```bash
{
    "created_at": "2019-10-13T14:13:10.403770Z",
    "external_id": "my_external_id",
    "message_id": "86e7edd8-e85a-4134-9053-a0e337b411fd",
    "status": "Ready",
    "to_number": "+79876543210",
    "project_alias": "default"
}
```

# Чтение списка сообщений
URL:


# Примечание
Описание нашего API доступнов в OpenAPI спецификации.
