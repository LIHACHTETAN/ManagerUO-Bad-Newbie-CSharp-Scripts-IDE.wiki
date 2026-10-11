[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Geschäfte und Händler

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Kauf, Verkauf, Store-Einträge, Verzögerungen und persönliche Händlerpreise. AllPrice und MassPriceMove verwenden das type des Elements, sofern in ihren Optionen angegeben.

## Kauf und Verkauf: Ablauf

[Vollständigen Katalog und Beispiele öffnen](DE-Shop-Lists)

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Buy | [UO.Buy](DE-API-UO-Buy) |
| Sell | [UO.Sell](DE-API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](DE-API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](DE-API-UO-AutoSell) |
| Shop List | [UO.GetShopList](DE-API-UO-GetShopList) · [UO.ClearShopList](DE-API-UO-ClearShopList) · [UO.Shop](DE-API-UO-Shop) |
| Prices | [UO.GetPrice](DE-API-UO-GetPrice) · [UO.AllPrice](DE-API-UO-AllPrice) · [UO.MassPriceMove](DE-API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](DE-API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](DE-API-UO-SendShopReply) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Kaufen / Verkaufen

[UO.Buy](DE-API-UO-Buy) · [UO.Sell](DE-API-UO-Sell) · [UO.AutoBuy](DE-API-UO-AutoBuy) · [UO.AutoBuyEx](DE-API-UO-AutoBuyEx) · [UO.AutoSell](DE-API-UO-AutoSell) · [UO.Shop](DE-API-UO-Shop) · [UO.GetShopList](DE-API-UO-GetShopList) · [UO.ClearShopList](DE-API-UO-ClearShopList) · [UO.VendorMenu](DE-API-UO-VendorMenu) · [UO.SendShopReply](DE-API-UO-SendShopReply)

### Preise

[UO.GetPrice](DE-API-UO-GetPrice) · [UO.AllPrice](DE-API-UO-AllPrice) · [UO.MassPriceMove](DE-API-UO-MassPriceMove)

### Verzögerungen

[UO.GetAutoBuyDelay](DE-API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](DE-API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](DE-API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](DE-API-UO-SetAutoSellDelay)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.AllPrice

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-AllPrice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-MassPriceMove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```
