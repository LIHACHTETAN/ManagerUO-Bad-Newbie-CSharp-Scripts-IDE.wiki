[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# 貿易

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

プレイヤー間の安全な交換のためのウィンドウ: 参加者、コンテナ、ステータス、確認、キャンセル。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| IsTrade | [UO.IsTrade](JA-API-UO-IsTrade) |
|取引相手 | [UO.GetTradeOpponent](JA-API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](JA-API-UO-GetTradeOpponentName) ​​|
|貿易コンテナ | [UO.GetTradeContainer](JA-API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](JA-API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](JA-API-UO-CancelTrade) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 安全な取引

[UO.IsTrade](JA-API-UO-IsTrade) · [UO.TradeCount](JA-API-UO-TradeCount) · [UO.TradeCheck](JA-API-UO-TradeCheck) · [UO.TradeContainer](JA-API-UO-TradeContainer) · [UO.GetTradeContainer](JA-API-UO-GetTradeContainer) · [UO.TradeOpponent](JA-API-UO-TradeOpponent) · [UO.GetTradeOpponent](JA-API-UO-GetTradeOpponent) · [UO.TradeName](JA-API-UO-TradeName) · [UO.GetTradeOpponentName](JA-API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](JA-API-UO-ConfirmTrade) · [UO.CancelTrade](JA-API-UO-CancelTrade)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetTradeContainer

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetTradeContainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-ConfirmTrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
