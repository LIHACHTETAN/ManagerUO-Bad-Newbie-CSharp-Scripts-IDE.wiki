[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Клієнт і підключення

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

З'єднання, стан входу у світ, затримка, адреса сервера та список персонажів.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Connect | [UO.Connect](API-UO-Connect) |
| Disconnect | [UO.Disconnect](API-UO-Disconnect) |
| Connected | [UO.Connected](API-UO-Connected) |
| Online | [UO.Online](API-UO-Online) |
| Ping | [UO.GetPing](API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](API-UO-ShardName) |
| Shard Path | [UO.ShardPath](API-UO-ShardPath) |
| Список символів | [UO.GetCharsListForShard](API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](API-UO-Resend) |
| CheckLag | [UO.CheckLag](API-UO-CheckLag) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Підключення

[UO.Connect](API-UO-Connect) · [UO.Disconnect](API-UO-Disconnect) · [UO.Connected](API-UO-Connected) · [UO.Online](API-UO-Online) · [UO.IsOnline](API-UO-IsOnline) · [UO.ConnectedTime](API-UO-ConnectedTime) · [UO.DisconnectedTime](API-UO-DisconnectedTime) · [UO.GetPing](API-UO-GetPing) · [UO.CheckLag](API-UO-CheckLag) · [UO.GameServerIPString](API-UO-GameServerIPString) · [UO.ShardName](API-UO-ShardName) · [UO.ShardPath](API-UO-ShardPath) · [UO.GetCharsListForShard](API-UO-GetCharsListForShard) · [UO.Resend](API-UO-Resend) · [UO.CloseUO](API-UO-CloseUO)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.Connected

[Параметри, результат та всі сценарії](API-UO-Connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Параметри, результат та всі сценарії](API-UO-GameServerIPString)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```
