[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Tiendas y vendedores

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Compra, venta, listados de tiendas, retrasos y precios comerciales personales. AllPrice y MassPriceMove usan el type del elemento donde se especifica en sus opciones.

## Compra y venta: procedimiento

[Abrir catálogo completo y ejemplos](ES-Shop-Lists)

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Buy | [UO.Buy](ES-API-UO-Buy) |
| Sell | [UO.Sell](ES-API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](ES-API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](ES-API-UO-AutoSell) |
| Shop List | [UO.GetShopList](ES-API-UO-GetShopList) · [UO.ClearShopList](ES-API-UO-ClearShopList) · [UO.Shop](ES-API-UO-Shop) |
| Prices | [UO.GetPrice](ES-API-UO-GetPrice) · [UO.AllPrice](ES-API-UO-AllPrice) · [UO.MassPriceMove](ES-API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](ES-API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](ES-API-UO-SendShopReply) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Compra/Venta

[UO.Buy](ES-API-UO-Buy) · [UO.Sell](ES-API-UO-Sell) · [UO.AutoBuy](ES-API-UO-AutoBuy) · [UO.AutoBuyEx](ES-API-UO-AutoBuyEx) · [UO.AutoSell](ES-API-UO-AutoSell) · [UO.Shop](ES-API-UO-Shop) · [UO.GetShopList](ES-API-UO-GetShopList) · [UO.ClearShopList](ES-API-UO-ClearShopList) · [UO.VendorMenu](ES-API-UO-VendorMenu) · [UO.SendShopReply](ES-API-UO-SendShopReply)

### Precios

[UO.GetPrice](ES-API-UO-GetPrice) · [UO.AllPrice](ES-API-UO-AllPrice) · [UO.MassPriceMove](ES-API-UO-MassPriceMove)

### Retrasos

[UO.GetAutoBuyDelay](ES-API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](ES-API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](ES-API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](ES-API-UO-SetAutoSellDelay)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.AllPrice

[Parámetros, resultado y todos los escenarios](ES-API-UO-AllPrice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Parámetros, resultado y todos los escenarios](ES-API-UO-MassPriceMove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```
