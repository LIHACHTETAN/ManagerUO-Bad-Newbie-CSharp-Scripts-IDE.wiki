[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# 거래

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

플레이어 간 안전한 교환을 위한 창: 참가자, 컨테이너, 상태, 확인 및 취소.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| IsTrade | [UO.IsTrade](KO-API-UO-IsTrade) |
| 무역 반대자 | [UO.GetTradeOpponent](KO-API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](KO-API-UO-GetTradeOpponentName) |
| 무역 컨테이너 | [UO.GetTradeContainer](KO-API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](KO-API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](KO-API-UO-CancelTrade) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 안전한 거래

[UO.IsTrade](KO-API-UO-IsTrade) · [UO.TradeCount](KO-API-UO-TradeCount) · [UO.TradeCheck](KO-API-UO-TradeCheck) · [UO.TradeContainer](KO-API-UO-TradeContainer) · [UO.GetTradeContainer](KO-API-UO-GetTradeContainer) · [UO.TradeOpponent](KO-API-UO-TradeOpponent) · [UO.GetTradeOpponent](KO-API-UO-GetTradeOpponent) · [UO.TradeName](KO-API-UO-TradeName) · [UO.GetTradeOpponentName](KO-API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](KO-API-UO-ConfirmTrade) · [UO.CancelTrade](KO-API-UO-CancelTrade)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetTradeContainer

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetTradeContainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[매개변수, 결과 및 모든 시나리오](KO-API-UO-ConfirmTrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
