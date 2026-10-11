[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Boutiques et vendeurs

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Achats, ventes, listes de magasins, retards et prix marchands personnels. AllPrice et MassPriceMove utilisent le type d'élément spécifié dans leurs paramètres.

## Achat et vente : procédure

[Ouvrir le catalogue complet et les exemples](FR-Shop-Lists)

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Buy | [UO.Buy](FR-API-UO-Buy) |
| Sell | [UO.Sell](FR-API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](FR-API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](FR-API-UO-AutoSell) |
| Shop List | [UO.GetShopList](FR-API-UO-GetShopList) · [UO.ClearShopList](FR-API-UO-ClearShopList) · [UO.Shop](FR-API-UO-Shop) |
| Prices | [UO.GetPrice](FR-API-UO-GetPrice) · [UO.AllPrice](FR-API-UO-AllPrice) · [UO.MassPriceMove](FR-API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](FR-API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](FR-API-UO-SendShopReply) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Acheter / Vendre

[UO.Buy](FR-API-UO-Buy) · [UO.Sell](FR-API-UO-Sell) · [UO.AutoBuy](FR-API-UO-AutoBuy) · [UO.AutoBuyEx](FR-API-UO-AutoBuyEx) · [UO.AutoSell](FR-API-UO-AutoSell) · [UO.Shop](FR-API-UO-Shop) · [UO.GetShopList](FR-API-UO-GetShopList) · [UO.ClearShopList](FR-API-UO-ClearShopList) · [UO.VendorMenu](FR-API-UO-VendorMenu) · [UO.SendShopReply](FR-API-UO-SendShopReply)

### Tarifs

[UO.GetPrice](FR-API-UO-GetPrice) · [UO.AllPrice](FR-API-UO-AllPrice) · [UO.MassPriceMove](FR-API-UO-MassPriceMove)

### Retards

[UO.GetAutoBuyDelay](FR-API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](FR-API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](FR-API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](FR-API-UO-SetAutoSellDelay)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.AllPrice

[Paramètres, résultat et tous les scénarios](FR-API-UO-AllPrice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Paramètres, résultat et tous les scénarios](FR-API-UO-MassPriceMove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```
