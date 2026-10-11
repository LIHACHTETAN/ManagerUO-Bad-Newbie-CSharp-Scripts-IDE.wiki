[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# 상점 및 상인

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

구매, 판매, 상점 목록, 지연 및 개인 판매자 가격. AllPrice 및 MassPriceMove는 옵션에 지정된 항목의 type를 사용합니다.

## 구매 및 판매: 절차

[전체 카탈로그 및 예시 열기](KO-Shop-Lists)

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Buy | [UO.Buy](KO-API-UO-Buy) |
| Sell | [UO.Sell](KO-API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](KO-API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](KO-API-UO-AutoSell) |
| Shop List | [UO.GetShopList](KO-API-UO-GetShopList) · [UO.ClearShopList](KO-API-UO-ClearShopList) · [UO.Shop](KO-API-UO-Shop) |
| Prices | [UO.GetPrice](KO-API-UO-GetPrice) · [UO.AllPrice](KO-API-UO-AllPrice) · [UO.MassPriceMove](KO-API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](KO-API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](KO-API-UO-SendShopReply) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 구매 / 판매

[UO.Buy](KO-API-UO-Buy) · [UO.Sell](KO-API-UO-Sell) · [UO.AutoBuy](KO-API-UO-AutoBuy) · [UO.AutoBuyEx](KO-API-UO-AutoBuyEx) · [UO.AutoSell](KO-API-UO-AutoSell) · [UO.Shop](KO-API-UO-Shop) · [UO.GetShopList](KO-API-UO-GetShopList) · [UO.ClearShopList](KO-API-UO-ClearShopList) · [UO.VendorMenu](KO-API-UO-VendorMenu) · [UO.SendShopReply](KO-API-UO-SendShopReply)

### 물가

[UO.GetPrice](KO-API-UO-GetPrice) · [UO.AllPrice](KO-API-UO-AllPrice) · [UO.MassPriceMove](KO-API-UO-MassPriceMove)

### 지연

[UO.GetAutoBuyDelay](KO-API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](KO-API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](KO-API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](KO-API-UO-SetAutoSellDelay)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.AllPrice

[매개변수, 결과 및 모든 시나리오](KO-API-UO-AllPrice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[매개변수, 결과 및 모든 시나리오](KO-API-UO-MassPriceMove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```
