[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Cliente e connessione

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Connessione, stato di accesso al mondo, latenza, indirizzo del server ed elenco dei caratteri.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Connect | [UO.Connect](IT-API-UO-Connect) |
| Disconnect | [UO.Disconnect](IT-API-UO-Disconnect) |
| Connected | [UO.Connected](IT-API-UO-Connected) |
| Online | [UO.Online](IT-API-UO-Online) |
| Ping | [UO.GetPing](IT-API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](IT-API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](IT-API-UO-ShardName) |
| Shard Path | [UO.ShardPath](IT-API-UO-ShardPath) |
| Elenco caratteri | [UO.GetCharsListForShard](IT-API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](IT-API-UO-Resend) |
| CheckLag | [UO.CheckLag](IT-API-UO-CheckLag) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Connessione

[UO.Connect](IT-API-UO-Connect) · [UO.Disconnect](IT-API-UO-Disconnect) · [UO.Connected](IT-API-UO-Connected) · [UO.Online](IT-API-UO-Online) · [UO.IsOnline](IT-API-UO-IsOnline) · [UO.ConnectedTime](IT-API-UO-ConnectedTime) · [UO.DisconnectedTime](IT-API-UO-DisconnectedTime) · [UO.GetPing](IT-API-UO-GetPing) · [UO.CheckLag](IT-API-UO-CheckLag) · [UO.GameServerIPString](IT-API-UO-GameServerIPString) · [UO.ShardName](IT-API-UO-ShardName) · [UO.ShardPath](IT-API-UO-ShardPath) · [UO.GetCharsListForShard](IT-API-UO-GetCharsListForShard) · [UO.Resend](IT-API-UO-Resend) · [UO.CloseUO](IT-API-UO-CloseUO)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.Connected

[Parametri, risultato e tutti gli scenari](IT-API-UO-Connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Parametri, risultato e tutti gli scenari](IT-API-UO-GameServerIPString)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```
