[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# Contenedores

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Lea el contenido, abra y seleccione el contenedor de destino. Un contenedor cerrado o aún no cargado no proporciona al cliente una lista completa de artículos.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Backpack | [UO.Backpack](ES-API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](ES-API-UO-ObjAtLayerEx) · [UO.OpenContainer](ES-API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](ES-API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](ES-API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](ES-API-UO-ContainerOf) · [UO.GetParent](ES-API-UO-GetParent) |
| IsContainer | [UO.IsContainer](ES-API-UO-IsContainer) |
| Contenedores anidados | [UO.GetContent](ES-API-UO-GetContent) · [UO.FindTypeEx](ES-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](ES-API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](ES-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](ES-API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](ES-API-UO-SetCatchBag) · [UO.UnsetCatchBag](ES-API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](ES-API-UO-MoveItem) · [UO.MoveItems](ES-API-UO-MoveItems) · [UO.MassMove](ES-API-UO-MassMove) · [UO.EmptyContainer](ES-API-UO-EmptyContainer) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Backpack / Ground

[UO.Backpack](ES-API-UO-Backpack) · [UO.Ground](ES-API-UO-Ground)

### OpenContainer

[UO.OpenContainer](ES-API-UO-OpenContainer)

### LastContainer

[UO.LastContainer](ES-API-UO-LastContainer)

### ContainerOf

[UO.ContainerOf](ES-API-UO-ContainerOf) · [UO.GetParent](ES-API-UO-GetParent) · [UO.ContainerOff](ES-API-UO-ContainerOff)

### IsContainer

[UO.IsContainer](ES-API-UO-IsContainer)

### Contenedores anidados

[UO.GetContent](ES-API-UO-GetContent)

### Contenedor receptor

[UO.SetReceivingContainer](ES-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](ES-API-UO-UnsetReceivingContainer)

### Bolsa de captura

[UO.SetCatchBag](ES-API-UO-SetCatchBag) · [UO.UnsetCatchBag](ES-API-UO-UnsetCatchBag)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.OpenContainer

[Parámetros, resultado y todos los escenarios](ES-API-UO-OpenContainer)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[Parámetros, resultado y todos los escenarios](ES-API-UO-EmptyContainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
