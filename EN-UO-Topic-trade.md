[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# Trade

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Window for secure exchange between players: participant, container, status, confirmation and cancellation.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| IsTrade | [UO.IsTrade](EN-API-UO-IsTrade) |
| Trade Opponent | [UO.GetTradeOpponent](EN-API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](EN-API-UO-GetTradeOpponentName) |
| Trade Container | [UO.GetTradeContainer](EN-API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](EN-API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](EN-API-UO-CancelTrade) |

<a id="все-команды-темы"></a>
## All theme commands

### Secure Trade

[UO.IsTrade](EN-API-UO-IsTrade) · [UO.TradeCount](EN-API-UO-TradeCount) · [UO.TradeCheck](EN-API-UO-TradeCheck) · [UO.TradeContainer](EN-API-UO-TradeContainer) · [UO.GetTradeContainer](EN-API-UO-GetTradeContainer) · [UO.TradeOpponent](EN-API-UO-TradeOpponent) · [UO.GetTradeOpponent](EN-API-UO-GetTradeOpponent) · [UO.TradeName](EN-API-UO-TradeName) · [UO.GetTradeOpponentName](EN-API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](EN-API-UO-ConfirmTrade) · [UO.CancelTrade](EN-API-UO-CancelTrade)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetTradeContainer

[Parameters, result and all scenarios](EN-API-UO-GetTradeContainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[Parameters, result and all scenarios](EN-API-UO-ConfirmTrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
