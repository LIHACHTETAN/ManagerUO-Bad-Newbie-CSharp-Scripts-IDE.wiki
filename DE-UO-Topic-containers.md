[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# Container

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Inhalt lesen, Zielcontainer öffnen und auswählen. Ein geschlossener oder noch nicht beladener Container liefert dem Kunden keine vollständige Liste der Artikel.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Backpack | [UO.Backpack](DE-API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](DE-API-UO-ObjAtLayerEx) · [UO.OpenContainer](DE-API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](DE-API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](DE-API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](DE-API-UO-ContainerOf) · [UO.GetParent](DE-API-UO-GetParent) |
| IsContainer | [UO.IsContainer](DE-API-UO-IsContainer) |
| Verschachtelte Container | [UO.GetContent](DE-API-UO-GetContent) · [UO.FindTypeEx](DE-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](DE-API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](DE-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](DE-API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](DE-API-UO-SetCatchBag) · [UO.UnsetCatchBag](DE-API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](DE-API-UO-MoveItem) · [UO.MoveItems](DE-API-UO-MoveItems) · [UO.MassMove](DE-API-UO-MassMove) · [UO.EmptyContainer](DE-API-UO-EmptyContainer) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Backpack / Ground

[UO.Backpack](DE-API-UO-Backpack) · [UO.Ground](DE-API-UO-Ground)

### OpenContainer

[UO.OpenContainer](DE-API-UO-OpenContainer)

### LastContainer

[UO.LastContainer](DE-API-UO-LastContainer)

### ContainerOf

[UO.ContainerOf](DE-API-UO-ContainerOf) · [UO.GetParent](DE-API-UO-GetParent) · [UO.ContainerOff](DE-API-UO-ContainerOff)

### IsContainer

[UO.IsContainer](DE-API-UO-IsContainer)

### Verschachtelte Container

[UO.GetContent](DE-API-UO-GetContent)

### Empfangscontainer

[UO.SetReceivingContainer](DE-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](DE-API-UO-UnsetReceivingContainer)

### Fangsack

[UO.SetCatchBag](DE-API-UO-SetCatchBag) · [UO.UnsetCatchBag](DE-API-UO-UnsetCatchBag)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.OpenContainer

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-OpenContainer)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-EmptyContainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
