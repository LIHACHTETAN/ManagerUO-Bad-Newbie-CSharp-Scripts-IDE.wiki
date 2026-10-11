[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# Containers

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Read content, open and select destination container. A closed or not yet loaded container does not provide the client with a complete list of items.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Backpack | [UO.Backpack](EN-API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](EN-API-UO-ObjAtLayerEx) · [UO.OpenContainer](EN-API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](EN-API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](EN-API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](EN-API-UO-ContainerOf) · [UO.GetParent](EN-API-UO-GetParent) |
| IsContainer | [UO.IsContainer](EN-API-UO-IsContainer) |
| Nested Containers | [UO.GetContent](EN-API-UO-GetContent) · [UO.FindTypeEx](EN-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](EN-API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](EN-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](EN-API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](EN-API-UO-SetCatchBag) · [UO.UnsetCatchBag](EN-API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](EN-API-UO-MoveItem) · [UO.MoveItems](EN-API-UO-MoveItems) · [UO.MassMove](EN-API-UO-MassMove) · [UO.EmptyContainer](EN-API-UO-EmptyContainer) |

<a id="все-команды-темы"></a>
## All theme commands

### Backpack / Ground

[UO.Backpack](EN-API-UO-Backpack) · [UO.Ground](EN-API-UO-Ground)

### OpenContainer

[UO.OpenContainer](EN-API-UO-OpenContainer)

### LastContainer

[UO.LastContainer](EN-API-UO-LastContainer)

### ContainerOf

[UO.ContainerOf](EN-API-UO-ContainerOf) · [UO.GetParent](EN-API-UO-GetParent) · [UO.ContainerOff](EN-API-UO-ContainerOff)

### IsContainer

[UO.IsContainer](EN-API-UO-IsContainer)

### Nested Containers

[UO.GetContent](EN-API-UO-GetContent)

### Receiving Container

[UO.SetReceivingContainer](EN-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](EN-API-UO-UnsetReceivingContainer)

### Catch Bag

[UO.SetCatchBag](EN-API-UO-SetCatchBag) · [UO.UnsetCatchBag](EN-API-UO-UnsetCatchBag)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.OpenContainer

[Parameters, result and all scenarios](EN-API-UO-OpenContainer)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[Parameters, result and all scenarios](EN-API-UO-EmptyContainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
