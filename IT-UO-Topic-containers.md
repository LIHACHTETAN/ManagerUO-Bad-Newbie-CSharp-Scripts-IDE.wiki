[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# Contenitori

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Leggi il contenuto, apri e seleziona il contenitore di destinazione. Un contenitore chiuso o non ancora caricato non fornisce al cliente un elenco completo degli articoli.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Backpack | [UO.Backpack](IT-API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](IT-API-UO-ObjAtLayerEx) · [UO.OpenContainer](IT-API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](IT-API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](IT-API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](IT-API-UO-ContainerOf) · [UO.GetParent](IT-API-UO-GetParent) |
| IsContainer | [UO.IsContainer](IT-API-UO-IsContainer) |
| Contenitori nidificati | [UO.GetContent](IT-API-UO-GetContent) · [UO.FindTypeEx](IT-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](IT-API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](IT-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](IT-API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](IT-API-UO-SetCatchBag) · [UO.UnsetCatchBag](IT-API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](IT-API-UO-MoveItem) · [UO.MoveItems](IT-API-UO-MoveItems) · [UO.MassMove](IT-API-UO-MassMove) · [UO.EmptyContainer](IT-API-UO-EmptyContainer) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Backpack / Ground

[UO.Backpack](IT-API-UO-Backpack) · [UO.Ground](IT-API-UO-Ground)

### OpenContainer

[UO.OpenContainer](IT-API-UO-OpenContainer)

### LastContainer

[UO.LastContainer](IT-API-UO-LastContainer)

### ContainerOf

[UO.ContainerOf](IT-API-UO-ContainerOf) · [UO.GetParent](IT-API-UO-GetParent) · [UO.ContainerOff](IT-API-UO-ContainerOff)

### IsContainer

[UO.IsContainer](IT-API-UO-IsContainer)

### Contenitori nidificati

[UO.GetContent](IT-API-UO-GetContent)

### Contenitore ricevente

[UO.SetReceivingContainer](IT-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](IT-API-UO-UnsetReceivingContainer)

### Borsa da cattura

[UO.SetCatchBag](IT-API-UO-SetCatchBag) · [UO.UnsetCatchBag](IT-API-UO-UnsetCatchBag)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.OpenContainer

[Parametri, risultato e tutti gli scenari](IT-API-UO-OpenContainer)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[Parametri, risultato e tutti gli scenari](IT-API-UO-EmptyContainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
