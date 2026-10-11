[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Shops & Vendors

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Buying, selling, store listings, delays and personal merchant prices. AllPrice and MassPriceMove use the item type where specified in their parameters.

## Buying and selling: procedure

[Open full catalog and examples](EN-Shop-Lists)

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Buy | [UO.Buy](EN-API-UO-Buy) |
| Sell | [UO.Sell](EN-API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](EN-API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](EN-API-UO-AutoSell) |
| Shop List | [UO.GetShopList](EN-API-UO-GetShopList) · [UO.ClearShopList](EN-API-UO-ClearShopList) · [UO.Shop](EN-API-UO-Shop) |
| Prices | [UO.GetPrice](EN-API-UO-GetPrice) · [UO.AllPrice](EN-API-UO-AllPrice) · [UO.MassPriceMove](EN-API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](EN-API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](EN-API-UO-SendShopReply) |

<a id="все-команды-темы"></a>
## All theme commands

### Buying / Selling

[UO.Buy](EN-API-UO-Buy) · [UO.Sell](EN-API-UO-Sell) · [UO.AutoBuy](EN-API-UO-AutoBuy) · [UO.AutoBuyEx](EN-API-UO-AutoBuyEx) · [UO.AutoSell](EN-API-UO-AutoSell) · [UO.Shop](EN-API-UO-Shop) · [UO.GetShopList](EN-API-UO-GetShopList) · [UO.ClearShopList](EN-API-UO-ClearShopList) · [UO.VendorMenu](EN-API-UO-VendorMenu) · [UO.SendShopReply](EN-API-UO-SendShopReply)

### Prices

[UO.GetPrice](EN-API-UO-GetPrice) · [UO.AllPrice](EN-API-UO-AllPrice) · [UO.MassPriceMove](EN-API-UO-MassPriceMove)

### Delays

[UO.GetAutoBuyDelay](EN-API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](EN-API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](EN-API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](EN-API-UO-SetAutoSellDelay)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.AllPrice

[Parameters, result and all scenarios](EN-API-UO-AllPrice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Parameters, result and all scenarios](EN-API-UO-MassPriceMove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```
