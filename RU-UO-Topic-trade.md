[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# Торговля

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Окно защищённого обмена между игроками: участник, контейнер, состояние, подтверждение и отмена.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| IsTrade | [UO.IsTrade](RU-API-UO-IsTrade) |
| Торговый оппонент | [UO.GetTradeOpponent](RU-API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](RU-API-UO-GetTradeOpponentName) |
| Торговый контейнер | [UO.GetTradeContainer](RU-API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](RU-API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](RU-API-UO-CancelTrade) |

<a id="все-команды-темы"></a>
## Все команды темы

### Безопасная торговля

[UO.IsTrade](RU-API-UO-IsTrade) · [UO.TradeCount](RU-API-UO-TradeCount) · [UO.TradeCheck](RU-API-UO-TradeCheck) · [UO.TradeContainer](RU-API-UO-TradeContainer) · [UO.GetTradeContainer](RU-API-UO-GetTradeContainer) · [UO.TradeOpponent](RU-API-UO-TradeOpponent) · [UO.GetTradeOpponent](RU-API-UO-GetTradeOpponent) · [UO.TradeName](RU-API-UO-TradeName) · [UO.GetTradeOpponentName](RU-API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](RU-API-UO-ConfirmTrade) · [UO.CancelTrade](RU-API-UO-CancelTrade)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetTradeContainer

[Параметры, результат и все сценарии](RU-API-UO-GetTradeContainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[Параметры, результат и все сценарии](RU-API-UO-ConfirmTrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
