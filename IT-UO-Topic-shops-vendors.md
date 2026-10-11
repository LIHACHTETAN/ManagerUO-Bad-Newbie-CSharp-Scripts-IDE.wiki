[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Negozi e venditori

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Acquisto, vendita, elenchi di negozi, ritardi e prezzi commerciali personali. AllPrice e MassPriceMove utilizzano type dell'elemento dove specificato nelle loro opzioni.

## Comprare e vendere: procedura

[Apri catalogo completo ed esempi](IT-Shop-Lists)

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Buy | [UO.Buy](IT-API-UO-Buy) |
| Sell | [UO.Sell](IT-API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](IT-API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](IT-API-UO-AutoSell) |
| Shop List | [UO.GetShopList](IT-API-UO-GetShopList) · [UO.ClearShopList](IT-API-UO-ClearShopList) · [UO.Shop](IT-API-UO-Shop) |
| Prices | [UO.GetPrice](IT-API-UO-GetPrice) · [UO.AllPrice](IT-API-UO-AllPrice) · [UO.MassPriceMove](IT-API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](IT-API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](IT-API-UO-SendShopReply) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Comprare/Vendere

[UO.Buy](IT-API-UO-Buy) · [UO.Sell](IT-API-UO-Sell) · [UO.AutoBuy](IT-API-UO-AutoBuy) · [UO.AutoBuyEx](IT-API-UO-AutoBuyEx) · [UO.AutoSell](IT-API-UO-AutoSell) · [UO.Shop](IT-API-UO-Shop) · [UO.GetShopList](IT-API-UO-GetShopList) · [UO.ClearShopList](IT-API-UO-ClearShopList) · [UO.VendorMenu](IT-API-UO-VendorMenu) · [UO.SendShopReply](IT-API-UO-SendShopReply)

### Prezzi

[UO.GetPrice](IT-API-UO-GetPrice) · [UO.AllPrice](IT-API-UO-AllPrice) · [UO.MassPriceMove](IT-API-UO-MassPriceMove)

### Ritardi

[UO.GetAutoBuyDelay](IT-API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](IT-API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](IT-API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](IT-API-UO-SetAutoSellDelay)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.AllPrice

[Parametri, risultato e tutti gli scenari](IT-API-UO-AllPrice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Parametri, risultato e tutti gli scenari](IT-API-UO-MassPriceMove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```
