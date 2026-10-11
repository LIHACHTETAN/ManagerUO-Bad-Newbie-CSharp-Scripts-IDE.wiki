[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Клиент и подключение

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Соединение, состояние входа в мир, задержка, адрес сервера и список персонажей.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Connect | [UO.Connect](RU-API-UO-Connect) |
| Disconnect | [UO.Disconnect](RU-API-UO-Disconnect) |
| Connected | [UO.Connected](RU-API-UO-Connected) |
| Online | [UO.Online](RU-API-UO-Online) |
| Ping | [UO.GetPing](RU-API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](RU-API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](RU-API-UO-ShardName) |
| Shard Path | [UO.ShardPath](RU-API-UO-ShardPath) |
| Список персонажей | [UO.GetCharsListForShard](RU-API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](RU-API-UO-Resend) |
| CheckLag | [UO.CheckLag](RU-API-UO-CheckLag) |

<a id="все-команды-темы"></a>
## Все команды темы

### Связь

[UO.Connect](RU-API-UO-Connect) · [UO.Disconnect](RU-API-UO-Disconnect) · [UO.Connected](RU-API-UO-Connected) · [UO.Online](RU-API-UO-Online) · [UO.IsOnline](RU-API-UO-IsOnline) · [UO.ConnectedTime](RU-API-UO-ConnectedTime) · [UO.DisconnectedTime](RU-API-UO-DisconnectedTime) · [UO.GetPing](RU-API-UO-GetPing) · [UO.CheckLag](RU-API-UO-CheckLag) · [UO.GameServerIPString](RU-API-UO-GameServerIPString) · [UO.ShardName](RU-API-UO-ShardName) · [UO.ShardPath](RU-API-UO-ShardPath) · [UO.GetCharsListForShard](RU-API-UO-GetCharsListForShard) · [UO.Resend](RU-API-UO-Resend) · [UO.CloseUO](RU-API-UO-CloseUO)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.Connected

[Параметры, результат и все сценарии](RU-API-UO-Connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Параметры, результат и все сценарии](RU-API-UO-GameServerIPString)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```
