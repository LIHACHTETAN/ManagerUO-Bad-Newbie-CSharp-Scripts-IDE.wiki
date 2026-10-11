[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# Handel

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Fenster zum sicheren Austausch zwischen Spielern: Teilnehmer, Container, Status, Bestätigung und Stornierung.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| IsTrade | [UO.IsTrade](DE-API-UO-IsTrade) |
| Handelsgegner | [UO.GetTradeOpponent](DE-API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](DE-API-UO-GetTradeOpponentName) |
| Handelscontainer | [UO.GetTradeContainer](DE-API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](DE-API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](DE-API-UO-CancelTrade) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Sicherer Handel

[UO.IsTrade](DE-API-UO-IsTrade) · [UO.TradeCount](DE-API-UO-TradeCount) · [UO.TradeCheck](DE-API-UO-TradeCheck) · [UO.TradeContainer](DE-API-UO-TradeContainer) · [UO.GetTradeContainer](DE-API-UO-GetTradeContainer) · [UO.TradeOpponent](DE-API-UO-TradeOpponent) · [UO.GetTradeOpponent](DE-API-UO-GetTradeOpponent) · [UO.TradeName](DE-API-UO-TradeName) · [UO.GetTradeOpponentName](DE-API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](DE-API-UO-ConfirmTrade) · [UO.CancelTrade](DE-API-UO-CancelTrade)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetTradeContainer

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetTradeContainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-ConfirmTrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
