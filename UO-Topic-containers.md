[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# Контейнери

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Читання вмісту, відкриття та вибір контейнера призначення. Закритий або не завантажений контейнер не дає клієнту повного списку предметів.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Backpack | [UO.Backpack](API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx) · [UO.OpenContainer](API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](API-UO-ContainerOf) · [UO.GetParent](API-UO-GetParent) |
| IsContainer | [UO.IsContainer](API-UO-IsContainer) |
| Вкладені контейнери | [UO.GetContent](API-UO-GetContent) · [UO.FindTypeEx](API-UO-FindTypeEx) · [UO.FindTypesArrayEx](API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](API-UO-SetCatchBag) · [UO.UnsetCatchBag](API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](API-UO-MoveItem) · [UO.MoveItems](API-UO-MoveItems) · [UO.MassMove](API-UO-MassMove) · [UO.EmptyContainer](API-UO-EmptyContainer) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Backpack / Ground

[UO.Backpack](API-UO-Backpack) · [UO.Ground](API-UO-Ground)

### OpenContainer

[UO.OpenContainer](API-UO-OpenContainer)

### LastContainer

[UO.LastContainer](API-UO-LastContainer)

### ContainerOf

[UO.ContainerOf](API-UO-ContainerOf) · [UO.GetParent](API-UO-GetParent) · [UO.ContainerOff](API-UO-ContainerOff)

### IsContainer

[UO.IsContainer](API-UO-IsContainer)

### Вкладені контейнери

[UO.GetContent](API-UO-GetContent)

### Приймальний контейнер

[UO.SetReceivingContainer](API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](API-UO-UnsetReceivingContainer)

### Catch Bag

[UO.SetCatchBag](API-UO-SetCatchBag) · [UO.UnsetCatchBag](API-UO-UnsetCatchBag)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.OpenContainer

[Параметри, результат та всі сценарії](API-UO-OpenContainer)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[Параметри, результат та всі сценарії](API-UO-EmptyContainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
