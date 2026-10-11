[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# Торгівля

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Вікно захищеного обміну між гравцями: учасник, контейнер, стан, підтвердження та скасування.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| IsTrade | [UO.IsTrade](API-UO-IsTrade) |
| Противник торгівлі | [UO.GetTradeOpponent](API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](API-UO-GetTradeOpponentName) |
| Торговий контейнер | [UO.GetTradeContainer](API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](API-UO-CancelTrade) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Безпечна торгівля

[UO.IsTrade](API-UO-IsTrade) · [UO.TradeCount](API-UO-TradeCount) · [UO.TradeCheck](API-UO-TradeCheck) · [UO.TradeContainer](API-UO-TradeContainer) · [UO.GetTradeContainer](API-UO-GetTradeContainer) · [UO.TradeOpponent](API-UO-TradeOpponent) · [UO.GetTradeOpponent](API-UO-GetTradeOpponent) · [UO.TradeName](API-UO-TradeName) · [UO.GetTradeOpponentName](API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](API-UO-ConfirmTrade) · [UO.CancelTrade](API-UO-CancelTrade)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.GetTradeContainer

[Параметри, результат та всі сценарії](API-UO-GetTradeContainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[Параметри, результат та всі сценарії](API-UO-ConfirmTrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
