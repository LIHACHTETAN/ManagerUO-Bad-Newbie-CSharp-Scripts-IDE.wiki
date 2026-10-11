[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# 商店和供應商

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

購買、銷售、商店清單、延遲和個人商家價格。 AllPrice 和 MassPriceMove 使用其選項中指定的項目的 type。

## 買賣：程序

[開啟完整目錄和範例](ZH-TW-Shop-Lists)

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Buy | [UO.Buy](ZH-TW-API-UO-Buy) |
| Sell | [UO.Sell](ZH-TW-API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](ZH-TW-API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](ZH-TW-API-UO-AutoSell) |
| Shop List | [UO.GetShopList](ZH-TW-API-UO-GetShopList) · [UO.ClearShopList](ZH-TW-API-UO-ClearShopList) · [UO.Shop](ZH-TW-API-UO-Shop) |
| Prices | [UO.GetPrice](ZH-TW-API-UO-GetPrice) · [UO.AllPrice](ZH-TW-API-UO-AllPrice) · [UO.MassPriceMove](ZH-TW-API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](ZH-TW-API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](ZH-TW-API-UO-SendShopReply) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 買/賣

[UO.Buy](ZH-TW-API-UO-Buy) · [UO.Sell](ZH-TW-API-UO-Sell) · [UO.AutoBuy](ZH-TW-API-UO-AutoBuy) · [UO.AutoBuyEx](ZH-TW-API-UO-AutoBuyEx) · [UO.AutoSell](ZH-TW-API-UO-AutoSell) · [UO.Shop](ZH-TW-API-UO-Shop) · [UO.GetShopList](ZH-TW-API-UO-GetShopList) · [UO.ClearShopList](ZH-TW-API-UO-ClearShopList) · [UO.VendorMenu](ZH-TW-API-UO-VendorMenu) · [UO.SendShopReply](ZH-TW-API-UO-SendShopReply)

### 價格

[UO.GetPrice](ZH-TW-API-UO-GetPrice) · [UO.AllPrice](ZH-TW-API-UO-AllPrice) · [UO.MassPriceMove](ZH-TW-API-UO-MassPriceMove)

### 延誤

[UO.GetAutoBuyDelay](ZH-TW-API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](ZH-TW-API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](ZH-TW-API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](ZH-TW-API-UO-SetAutoSellDelay)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.AllPrice

[參數、結果及所有場景](ZH-TW-API-UO-AllPrice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[參數、結果及所有場景](ZH-TW-API-UO-MassPriceMove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```
