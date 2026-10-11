[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Client et connexion

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Connexion, statut d'entrée dans le monde, latence, adresse du serveur et liste des personnages.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Connect | [UO.Connect](FR-API-UO-Connect) |
| Disconnect | [UO.Disconnect](FR-API-UO-Disconnect) |
| Connected | [UO.Connected](FR-API-UO-Connected) |
| Online | [UO.Online](FR-API-UO-Online) |
| Ping | [UO.GetPing](FR-API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](FR-API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](FR-API-UO-ShardName) |
| Shard Path | [UO.ShardPath](FR-API-UO-ShardPath) |
| Liste des personnages | [UO.GetCharsListForShard](FR-API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](FR-API-UO-Resend) |
| CheckLag | [UO.CheckLag](FR-API-UO-CheckLag) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Connexion

[UO.Connect](FR-API-UO-Connect) · [UO.Disconnect](FR-API-UO-Disconnect) · [UO.Connected](FR-API-UO-Connected) · [UO.Online](FR-API-UO-Online) · [UO.IsOnline](FR-API-UO-IsOnline) · [UO.ConnectedTime](FR-API-UO-ConnectedTime) · [UO.DisconnectedTime](FR-API-UO-DisconnectedTime) · [UO.GetPing](FR-API-UO-GetPing) · [UO.CheckLag](FR-API-UO-CheckLag) · [UO.GameServerIPString](FR-API-UO-GameServerIPString) · [UO.ShardName](FR-API-UO-ShardName) · [UO.ShardPath](FR-API-UO-ShardPath) · [UO.GetCharsListForShard](FR-API-UO-GetCharsListForShard) · [UO.Resend](FR-API-UO-Resend) · [UO.CloseUO](FR-API-UO-CloseUO)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.Connected

[Paramètres, résultat et tous les scénarios](FR-API-UO-Connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Paramètres, résultat et tous les scénarios](FR-API-UO-GameServerIPString)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```
