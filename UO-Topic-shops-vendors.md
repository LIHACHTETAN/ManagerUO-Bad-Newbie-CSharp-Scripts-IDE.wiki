[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Магазини та продавці

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Купівля, продаж, списки магазину, затримки та ціни особистого продавця. AllPrice та MassPriceMove використовують type предмета там, де це зазначено в їх параметрах.

## Купівля та продаж: порядок дій

[Відкрити повний каталог та приклади](Shop-Lists)

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Buy | [UO.Buy](API-UO-Buy) |
| Sell | [UO.Sell](API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](API-UO-AutoSell) |
| Shop List | [UO.GetShopList](API-UO-GetShopList) · [UO.ClearShopList](API-UO-ClearShopList) · [UO.Shop](API-UO-Shop) |
| Prices | [UO.GetPrice](API-UO-GetPrice) · [UO.AllPrice](API-UO-AllPrice) · [UO.MassPriceMove](API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](API-UO-SendShopReply) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Купівля / Продаж

[UO.Buy](API-UO-Buy) · [UO.Sell](API-UO-Sell) · [UO.AutoBuy](API-UO-AutoBuy) · [UO.AutoBuyEx](API-UO-AutoBuyEx) · [UO.AutoSell](API-UO-AutoSell) · [UO.Shop](API-UO-Shop) · [UO.GetShopList](API-UO-GetShopList) · [UO.ClearShopList](API-UO-ClearShopList) · [UO.VendorMenu](API-UO-VendorMenu) · [UO.SendShopReply](API-UO-SendShopReply)

### Ціни

[UO.GetPrice](API-UO-GetPrice) · [UO.AllPrice](API-UO-AllPrice) · [UO.MassPriceMove](API-UO-MassPriceMove)

### Затримки

[UO.GetAutoBuyDelay](API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](API-UO-SetAutoSellDelay)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.AllPrice

[Параметри, результат та всі сценарії](API-UO-AllPrice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Параметри, результат та всі сценарії](API-UO-MassPriceMove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```
