[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# ショップとベンダー

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

購入、販売、ストアの掲載、遅延、個人販売者の価格。 AllPrice と MassPriceMove は、オプションで指定されている項目の type を使用します。

## 売買：手順

[完全なカタログとサンプルを開く](JA-Shop-Lists)

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Buy | [UO.Buy](JA-API-UO-Buy) |
| Sell | [UO.Sell](JA-API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](JA-API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](JA-API-UO-AutoSell) |
| Shop List | [UO.GetShopList](JA-API-UO-GetShopList) · [UO.ClearShopList](JA-API-UO-ClearShopList) · [UO.Shop](JA-API-UO-Shop) |
| Prices | [UO.GetPrice](JA-API-UO-GetPrice) · [UO.AllPrice](JA-API-UO-AllPrice) · [UO.MassPriceMove](JA-API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](JA-API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](JA-API-UO-SendShopReply) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 買う/売る

[UO.Buy](JA-API-UO-Buy) · [UO.Sell](JA-API-UO-Sell) · [UO.AutoBuy](JA-API-UO-AutoBuy) · [UO.AutoBuyEx](JA-API-UO-AutoBuyEx) · [UO.AutoSell](JA-API-UO-AutoSell) · [UO.Shop](JA-API-UO-Shop) · [UO.GetShopList](JA-API-UO-GetShopList) · [UO.ClearShopList](JA-API-UO-ClearShopList) · [UO.VendorMenu](JA-API-UO-VendorMenu) · [UO.SendShopReply](JA-API-UO-SendShopReply)

### 価格

[UO.GetPrice](JA-API-UO-GetPrice) · [UO.AllPrice](JA-API-UO-AllPrice) · [UO.MassPriceMove](JA-API-UO-MassPriceMove)

### 遅延

[UO.GetAutoBuyDelay](JA-API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](JA-API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](JA-API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](JA-API-UO-SetAutoSellDelay)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.AllPrice

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-AllPrice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-MassPriceMove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```
