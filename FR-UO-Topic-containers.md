[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# Conteneurs

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Lisez le contenu, ouvrez et sélectionnez le conteneur de destination. Un conteneur fermé ou pas encore chargé ne fournit pas au client une liste complète des éléments.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Backpack | [UO.Backpack](FR-API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](FR-API-UO-ObjAtLayerEx) · [UO.OpenContainer](FR-API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](FR-API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](FR-API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](FR-API-UO-ContainerOf) · [UO.GetParent](FR-API-UO-GetParent) |
| IsContainer | [UO.IsContainer](FR-API-UO-IsContainer) |
| Conteneurs imbriqués | [UO.GetContent](FR-API-UO-GetContent) · [UO.FindTypeEx](FR-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](FR-API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](FR-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](FR-API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](FR-API-UO-SetCatchBag) · [UO.UnsetCatchBag](FR-API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](FR-API-UO-MoveItem) · [UO.MoveItems](FR-API-UO-MoveItems) · [UO.MassMove](FR-API-UO-MassMove) · [UO.EmptyContainer](FR-API-UO-EmptyContainer) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Backpack / Ground

[UO.Backpack](FR-API-UO-Backpack) · [UO.Ground](FR-API-UO-Ground)

### OpenContainer

[UO.OpenContainer](FR-API-UO-OpenContainer)

### LastContainer

[UO.LastContainer](FR-API-UO-LastContainer)

### ContainerOf

[UO.ContainerOf](FR-API-UO-ContainerOf) · [UO.GetParent](FR-API-UO-GetParent) · [UO.ContainerOff](FR-API-UO-ContainerOff)

### IsContainer

[UO.IsContainer](FR-API-UO-IsContainer)

### Conteneurs imbriqués

[UO.GetContent](FR-API-UO-GetContent)

### Conteneur de réception

[UO.SetReceivingContainer](FR-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](FR-API-UO-UnsetReceivingContainer)

### Sac de capture

[UO.SetCatchBag](FR-API-UO-SetCatchBag) · [UO.UnsetCatchBag](FR-API-UO-UnsetCatchBag)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.OpenContainer

[Paramètres, résultat et tous les scénarios](FR-API-UO-OpenContainer)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[Paramètres, résultat et tous les scénarios](FR-API-UO-EmptyContainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
