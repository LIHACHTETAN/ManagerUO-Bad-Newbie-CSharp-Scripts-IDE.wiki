# Client & Connection

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Соединение, состояние входа в мир, задержка, адрес сервера и список персонажей.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Connect | [UO.Connect](API-UO-Connect) |
| Disconnect | [UO.Disconnect](API-UO-Disconnect) |
| Connected | [UO.Connected](API-UO-Connected) |
| Online | [UO.Online](API-UO-Online) |
| Ping | [UO.GetPing](API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](API-UO-ShardName) |
| Shard Path | [UO.ShardPath](API-UO-ShardPath) |
| Characters List | [UO.GetCharsListForShard](API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](API-UO-Resend) |
| CheckLag | [UO.CheckLag](API-UO-CheckLag) |


<a id="все-команды-темы"></a>
## Все команды темы


### Connection


[UO.Connect](API-UO-Connect) · [UO.Disconnect](API-UO-Disconnect) · [UO.Connected](API-UO-Connected) · [UO.Online](API-UO-Online) · [UO.IsOnline](API-UO-IsOnline) · [UO.ConnectedTime](API-UO-ConnectedTime) · [UO.DisconnectedTime](API-UO-DisconnectedTime) · [UO.GetPing](API-UO-GetPing) · [UO.CheckLag](API-UO-CheckLag) · [UO.GameServerIPString](API-UO-GameServerIPString) · [UO.ShardName](API-UO-ShardName) · [UO.ShardPath](API-UO-ShardPath) · [UO.GetCharsListForShard](API-UO-GetCharsListForShard) · [UO.Resend](API-UO-Resend) · [UO.CloseUO](API-UO-CloseUO)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.Connected

[Полная карточка: параметры, возврат и разбор](API-UO-Connected)

```vb
SUB Main()
    # Пустые скобки читают self. active — число 1 или 0; текст сообщения служит примером обработки
    # ветвей.
    # 1 — клиент находится в игровом мире; 0 — вход не завершён или игровое соединение не активно.
    # Это не проверка доступа к интернету и не обещание ответа сервера на следующий пакет.

    VAR active = UO.Connected()
    IF active THEN
        UO.Print('State is active')
    ELSE
        UO.Print('State is inactive or unavailable')
    END IF
END SUB
```

### UO.GameServerIPString

[Полная карточка: параметры, возврат и разбор](API-UO-GameServerIPString)

```vb
SUB Main()
    VAR result = UO.GameServerIPString()
END SUB
```
