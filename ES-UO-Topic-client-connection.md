[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Cliente y conexión

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Conexión, estado de entrada mundial, latencia, dirección del servidor y lista de caracteres.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Connect | [UO.Connect](ES-API-UO-Connect) |
| Disconnect | [UO.Disconnect](ES-API-UO-Disconnect) |
| Connected | [UO.Connected](ES-API-UO-Connected) |
| Online | [UO.Online](ES-API-UO-Online) |
| Ping | [UO.GetPing](ES-API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](ES-API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](ES-API-UO-ShardName) |
| Shard Path | [UO.ShardPath](ES-API-UO-ShardPath) |
| Lista de personajes | [UO.GetCharsListForShard](ES-API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](ES-API-UO-Resend) |
| CheckLag | [UO.CheckLag](ES-API-UO-CheckLag) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Conexión

[UO.Connect](ES-API-UO-Connect) · [UO.Disconnect](ES-API-UO-Disconnect) · [UO.Connected](ES-API-UO-Connected) · [UO.Online](ES-API-UO-Online) · [UO.IsOnline](ES-API-UO-IsOnline) · [UO.ConnectedTime](ES-API-UO-ConnectedTime) · [UO.DisconnectedTime](ES-API-UO-DisconnectedTime) · [UO.GetPing](ES-API-UO-GetPing) · [UO.CheckLag](ES-API-UO-CheckLag) · [UO.GameServerIPString](ES-API-UO-GameServerIPString) · [UO.ShardName](ES-API-UO-ShardName) · [UO.ShardPath](ES-API-UO-ShardPath) · [UO.GetCharsListForShard](ES-API-UO-GetCharsListForShard) · [UO.Resend](ES-API-UO-Resend) · [UO.CloseUO](ES-API-UO-CloseUO)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.Connected

[Parámetros, resultado y todos los escenarios](ES-API-UO-Connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Parámetros, resultado y todos los escenarios](ES-API-UO-GameServerIPString)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```
