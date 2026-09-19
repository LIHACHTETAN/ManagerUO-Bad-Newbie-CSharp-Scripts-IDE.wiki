# Trade

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Окно защищённого обмена между игроками: участник, контейнер, состояние, подтверждение и отмена.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| IsTrade | [UO.IsTrade](API-UO-IsTrade) |
| Trade Opponent | [UO.GetTradeOpponent](API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](API-UO-GetTradeOpponentName) |
| Trade Container | [UO.GetTradeContainer](API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](API-UO-CancelTrade) |


<a id="все-команды-темы"></a>
## Все команды темы


### Secure Trade


[UO.IsTrade](API-UO-IsTrade) · [UO.TradeCount](API-UO-TradeCount) · [UO.TradeCheck](API-UO-TradeCheck) · [UO.TradeContainer](API-UO-TradeContainer) · [UO.GetTradeContainer](API-UO-GetTradeContainer) · [UO.TradeOpponent](API-UO-TradeOpponent) · [UO.GetTradeOpponent](API-UO-GetTradeOpponent) · [UO.TradeName](API-UO-TradeName) · [UO.GetTradeOpponentName](API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](API-UO-ConfirmTrade) · [UO.CancelTrade](API-UO-CancelTrade)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.GetTradeContainer

[Полная карточка: параметры, возврат и разбор](API-UO-GetTradeContainer)

```vb
SUB Main()
    # Вызов сделан один раз, результат сохранён в value/result. 0 — первый индекс, 1 — первый номер
    # (см. синтаксис этой команды). HEX показывает числовой serial; CStr — число или строку.

    VAR value = UO.GetTradeContainer(1, 1)
    UO.Print(HEX(value))
END SUB
```

### UO.ConfirmTrade

[Полная карточка: параметры, возврат и разбор](API-UO-ConfirmTrade)

```vb
SUB Main()
    # Вызов сделан один раз, результат сохранён в value/result. 0 — первый индекс, 1 — первый номер
    # (см. синтаксис этой команды). HEX показывает числовой serial; CStr — число или строку.

    VAR result = UO.ConfirmTrade(1)
    IF result = TRUE THEN
        UO.Print("Local request processed")
    END IF
END SUB
```
