[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Kunde & Verbindung

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Verbindung, Welteintragsstatus, Latenz, Serveradresse und Charakterliste.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Connect | [UO.Connect](DE-API-UO-Connect) |
| Disconnect | [UO.Disconnect](DE-API-UO-Disconnect) |
| Connected | [UO.Connected](DE-API-UO-Connected) |
| Online | [UO.Online](DE-API-UO-Online) |
| Ping | [UO.GetPing](DE-API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](DE-API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](DE-API-UO-ShardName) |
| Shard Path | [UO.ShardPath](DE-API-UO-ShardPath) |
| Zeichenliste | [UO.GetCharsListForShard](DE-API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](DE-API-UO-Resend) |
| CheckLag | [UO.CheckLag](DE-API-UO-CheckLag) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Verbindung

[UO.Connect](DE-API-UO-Connect) · [UO.Disconnect](DE-API-UO-Disconnect) · [UO.Connected](DE-API-UO-Connected) · [UO.Online](DE-API-UO-Online) · [UO.IsOnline](DE-API-UO-IsOnline) · [UO.ConnectedTime](DE-API-UO-ConnectedTime) · [UO.DisconnectedTime](DE-API-UO-DisconnectedTime) · [UO.GetPing](DE-API-UO-GetPing) · [UO.CheckLag](DE-API-UO-CheckLag) · [UO.GameServerIPString](DE-API-UO-GameServerIPString) · [UO.ShardName](DE-API-UO-ShardName) · [UO.ShardPath](DE-API-UO-ShardPath) · [UO.GetCharsListForShard](DE-API-UO-GetCharsListForShard) · [UO.Resend](DE-API-UO-Resend) · [UO.CloseUO](DE-API-UO-CloseUO)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Connected

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-Connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GameServerIPString)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```
