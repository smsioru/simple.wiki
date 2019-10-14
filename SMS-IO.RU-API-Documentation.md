Все методы требуют авторизации.
В качестве авторизации используется токен в заголовке Authorization.

Пример: `Authorization: Token abcdefg012345`

# Отправка сообщения
URL: `https://api.sms-io.ru/sms-api/v1/message/`

METHOD: `POST`

REQUEST BODY:

```json
{
    "external_id": "string",
    "to_number": "string",
    "text": "string"
}
```

RESPONSE BODY:

```json
{
    "created_at": "string",
    "external_id": "string",
    "message_id": "string",
    "status": "string",
    "text": "string",
    "to_number": "string",
    "project_alias": "string"
}
```

## Пример (с использованием [httpie](https://httpie.org))

Запрос:
```bash
http POST https://api.sms-io.ru/sms-api/v1/message/ \
    Authorization:"Token __YOUR_TOKEN_HERE__" \
    external_id="testSendMessage" \
    to_number="+79876543210" \
    text="some text"
```

Ответ:
```bash
{
    "created_at": "2019-10-13T14:13:10.403770Z",
    "external_id": "testSendMessage",
    "message_id": "86e7edd8-e85a-4134-9053-a0e337b411fd",
    "status": "Ready",
    "text": "some text",
    "to_number": "+79876543210",
    "project_alias": "default"
}
```


# Чтение статуса сообщения
URL:


# Прочитать список сообщений
URL:


# Примечание
Описание нашего API доступнов в OpenAPI спецификации.
