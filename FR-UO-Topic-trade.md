[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# Commerce

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Fenêtre d'échange sécurisé entre joueurs : participant, conteneur, statut, confirmation et annulation.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| IsTrade | [UO.IsTrade](FR-API-UO-IsTrade) |
| Adversaire commercial | [UO.GetTradeOpponent](FR-API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](FR-API-UO-GetTradeOpponentName) |
| Conteneur commercial | [UO.GetTradeContainer](FR-API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](FR-API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](FR-API-UO-CancelTrade) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Commerce sécurisé

[UO.IsTrade](FR-API-UO-IsTrade) · [UO.TradeCount](FR-API-UO-TradeCount) · [UO.TradeCheck](FR-API-UO-TradeCheck) · [UO.TradeContainer](FR-API-UO-TradeContainer) · [UO.GetTradeContainer](FR-API-UO-GetTradeContainer) · [UO.TradeOpponent](FR-API-UO-TradeOpponent) · [UO.GetTradeOpponent](FR-API-UO-GetTradeOpponent) · [UO.TradeName](FR-API-UO-TradeName) · [UO.GetTradeOpponentName](FR-API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](FR-API-UO-ConfirmTrade) · [UO.CancelTrade](FR-API-UO-CancelTrade)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetTradeContainer

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetTradeContainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[Paramètres, résultat et tous les scénarios](FR-API-UO-ConfirmTrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
