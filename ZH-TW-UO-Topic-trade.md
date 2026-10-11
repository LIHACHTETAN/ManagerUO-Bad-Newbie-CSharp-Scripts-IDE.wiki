[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# 貿易

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

玩家之間安全交換的視窗：參與者、容器、狀態、確認和取消。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| IsTrade | [UO.IsTrade](ZH-TW-API-UO-IsTrade) |
|貿易對手| [UO.GetTradeOpponent](ZH-TW-API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](ZH-TW-API-UO-GetTradeOpponentName) ​​|
|貿易貨櫃| [UO.GetTradeContainer](ZH-TW-API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](ZH-TW-API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](ZH-TW-API-UO-CancelTrade) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 安全貿易

[UO.IsTrade](ZH-TW-API-UO-IsTrade) · [UO.TradeCount](ZH-TW-API-UO-TradeCount) · [UO.TradeCheck](ZH-TW-API-UO-TradeCheck) · [UO.TradeContainer](ZH-TW-API-UO-TradeContainer) · [UO.GetTradeContainer](ZH-TW-API-UO-GetTradeContainer) · [UO.TradeOpponent](ZH-TW-API-UO-TradeOpponent) · [UO.GetTradeOpponent](ZH-TW-API-UO-GetTradeOpponent) · [UO.TradeName](ZH-TW-API-UO-TradeName) · [UO.GetTradeOpponentName](ZH-TW-API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](ZH-TW-API-UO-ConfirmTrade) · [UO.CancelTrade](ZH-TW-API-UO-CancelTrade)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetTradeContainer

[參數、結果及所有場景](ZH-TW-API-UO-GetTradeContainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[參數、結果及所有場景](ZH-TW-API-UO-ConfirmTrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
