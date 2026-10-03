# HTTP

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

HTTP-запросы и чтение ответа. Код состояния, заголовок и тело ответа — отдельные данные.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](API-UO-HTTP_Body) |
| Внешние сообщения | [UO.Messenger](API-UO-Messenger) — Telegram, Discord и Viber |


<a id="все-команды-темы"></a>
## Все команды темы


### HTTP Requests


[UO.HTTP_Get](API-UO-HTTP_Get) · [UO.HTTP_Post](API-UO-HTTP_Post) · [UO.HTTP_Header](API-UO-HTTP_Header) · [UO.HTTP_Body](API-UO-HTTP_Body)


<a id="examples"></a>
## Примеры по теме

### Уведомления в мессенджеры

[UO.Messenger](API-UO-Messenger) создаёт объект для текстовых сообщений Telegram, Discord и Viber. В карточке описаны подключение бота, отправка, чтение, ограничения сервисов и завершение работы. Это отдельный внешний сервис, не игровой чат.

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.HTTP_Get

[Полная карточка: параметры, возврат и разбор](API-UO-HTTP_Get)

```vb
SUB Main()
    UO.HTTP_Get('https://example.com/')
END SUB
```

### UO.HTTP_Body

[Полная карточка: параметры, возврат и разбор](API-UO-HTTP_Body)

```vb
SUB Main()
    VAR result = UO.HTTP_Body()
END SUB
```
