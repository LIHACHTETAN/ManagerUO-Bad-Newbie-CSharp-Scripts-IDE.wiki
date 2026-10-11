[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Client & Connection

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Connection, world entry status, latency, server address and character list.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Connect | [UO.Connect](EN-API-UO-Connect) |
| Disconnect | [UO.Disconnect](EN-API-UO-Disconnect) |
| Connected | [UO.Connected](EN-API-UO-Connected) |
| Online | [UO.Online](EN-API-UO-Online) |
| Ping | [UO.GetPing](EN-API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](EN-API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](EN-API-UO-ShardName) |
| Shard Path | [UO.ShardPath](EN-API-UO-ShardPath) |
| Characters List | [UO.GetCharsListForShard](EN-API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](EN-API-UO-Resend) |
| CheckLag | [UO.CheckLag](EN-API-UO-CheckLag) |

<a id="все-команды-темы"></a>
## All theme commands

### Connection

[UO.Connect](EN-API-UO-Connect) · [UO.Disconnect](EN-API-UO-Disconnect) · [UO.Connected](EN-API-UO-Connected) · [UO.Online](EN-API-UO-Online) · [UO.IsOnline](EN-API-UO-IsOnline) · [UO.ConnectedTime](EN-API-UO-ConnectedTime) · [UO.DisconnectedTime](EN-API-UO-DisconnectedTime) · [UO.GetPing](EN-API-UO-GetPing) · [UO.CheckLag](EN-API-UO-CheckLag) · [UO.GameServerIPString](EN-API-UO-GameServerIPString) · [UO.ShardName](EN-API-UO-ShardName) · [UO.ShardPath](EN-API-UO-ShardPath) · [UO.GetCharsListForShard](EN-API-UO-GetCharsListForShard) · [UO.Resend](EN-API-UO-Resend) · [UO.CloseUO](EN-API-UO-CloseUO)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.Connected

[Parameters, result and all scenarios](EN-API-UO-Connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Parameters, result and all scenarios](EN-API-UO-GameServerIPString)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```
