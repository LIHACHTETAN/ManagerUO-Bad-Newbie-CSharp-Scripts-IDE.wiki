[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# Контейнеры

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Чтение содержимого, открытие и выбор контейнера назначения. Закрытый или ещё не загруженный контейнер не даёт клиенту полного списка предметов.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Backpack | [UO.Backpack](RU-API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](RU-API-UO-ObjAtLayerEx) · [UO.OpenContainer](RU-API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](RU-API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](RU-API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](RU-API-UO-ContainerOf) · [UO.GetParent](RU-API-UO-GetParent) |
| IsContainer | [UO.IsContainer](RU-API-UO-IsContainer) |
| Вложенные контейнеры | [UO.GetContent](RU-API-UO-GetContent) · [UO.FindTypeEx](RU-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](RU-API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](RU-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](RU-API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](RU-API-UO-SetCatchBag) · [UO.UnsetCatchBag](RU-API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](RU-API-UO-MoveItem) · [UO.MoveItems](RU-API-UO-MoveItems) · [UO.MassMove](RU-API-UO-MassMove) · [UO.EmptyContainer](RU-API-UO-EmptyContainer) |

<a id="все-команды-темы"></a>
## Все команды темы

### Backpack / Ground

[UO.Backpack](RU-API-UO-Backpack) · [UO.Ground](RU-API-UO-Ground)

### OpenContainer

[UO.OpenContainer](RU-API-UO-OpenContainer)

### LastContainer

[UO.LastContainer](RU-API-UO-LastContainer)

### ContainerOf

[UO.ContainerOf](RU-API-UO-ContainerOf) · [UO.GetParent](RU-API-UO-GetParent) · [UO.ContainerOff](RU-API-UO-ContainerOff)

### IsContainer

[UO.IsContainer](RU-API-UO-IsContainer)

### Вложенные контейнеры

[UO.GetContent](RU-API-UO-GetContent)

### Приемный контейнер

[UO.SetReceivingContainer](RU-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](RU-API-UO-UnsetReceivingContainer)

### Поймать мешок

[UO.SetCatchBag](RU-API-UO-SetCatchBag) · [UO.UnsetCatchBag](RU-API-UO-UnsetCatchBag)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.OpenContainer

[Параметры, результат и все сценарии](RU-API-UO-OpenContainer)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[Параметры, результат и все сценарии](RU-API-UO-EmptyContainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
