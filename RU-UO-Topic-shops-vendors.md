[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Магазины и продавцы

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Покупка, продажа, списки магазина, задержки и цены личного торговца. AllPrice и MassPriceMove используют type предмета там, где это указано в их параметрах.

## Покупка и продажа: порядок действий

[Открыть полный каталог и примеры](RU-Shop-Lists)

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Buy | [UO.Buy](RU-API-UO-Buy) |
| Sell | [UO.Sell](RU-API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](RU-API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](RU-API-UO-AutoSell) |
| Shop List | [UO.GetShopList](RU-API-UO-GetShopList) · [UO.ClearShopList](RU-API-UO-ClearShopList) · [UO.Shop](RU-API-UO-Shop) |
| Prices | [UO.GetPrice](RU-API-UO-GetPrice) · [UO.AllPrice](RU-API-UO-AllPrice) · [UO.MassPriceMove](RU-API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](RU-API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](RU-API-UO-SendShopReply) |

<a id="все-команды-темы"></a>
## Все команды темы

### Покупка/Продажа

[UO.Buy](RU-API-UO-Buy) · [UO.Sell](RU-API-UO-Sell) · [UO.AutoBuy](RU-API-UO-AutoBuy) · [UO.AutoBuyEx](RU-API-UO-AutoBuyEx) · [UO.AutoSell](RU-API-UO-AutoSell) · [UO.Shop](RU-API-UO-Shop) · [UO.GetShopList](RU-API-UO-GetShopList) · [UO.ClearShopList](RU-API-UO-ClearShopList) · [UO.VendorMenu](RU-API-UO-VendorMenu) · [UO.SendShopReply](RU-API-UO-SendShopReply)

### Цены

[UO.GetPrice](RU-API-UO-GetPrice) · [UO.AllPrice](RU-API-UO-AllPrice) · [UO.MassPriceMove](RU-API-UO-MassPriceMove)

### Задержки

[UO.GetAutoBuyDelay](RU-API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](RU-API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](RU-API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](RU-API-UO-SetAutoSellDelay)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.AllPrice

[Параметры, результат и все сценарии](RU-API-UO-AllPrice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Параметры, результат и все сценарии](RU-API-UO-MassPriceMove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```
