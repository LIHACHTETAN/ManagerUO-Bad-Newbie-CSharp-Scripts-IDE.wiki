[Українська](UO-Topic-items) · [Русский](RU-UO-Topic-items) · [English](EN-UO-Topic-items) · [Deutsch](DE-UO-Topic-items) · [Français](FR-UO-Topic-items) · [Italiano](IT-UO-Topic-items) · [Español](ES-UO-Topic-items) · [繁體中文](ZH-TW-UO-Topic-items) · [日本語](JA-UO-Topic-items) · [한국어](KO-UO-Topic-items)

# Предметы

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Свойства, использование и перенос предметов. Serial выбирает конкретный предмет; type/graphic выбирает вид. Перенос единиц стека и число переносимых items имеют разные параметры.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Item Properties | [UO.GetSerial](RU-API-UO-GetSerial) · [UO.GetType](RU-API-UO-GetType) · [UO.GetGraphic](RU-API-UO-GetGraphic) · [UO.GetColor](RU-API-UO-GetColor) · [UO.GetQuantity](RU-API-UO-GetQuantity) · [UO.GetName](RU-API-UO-GetName) · [UO.GetTooltip](RU-API-UO-GetTooltip) · [UO.ContainerOf](RU-API-UO-ContainerOf) · [UO.GetParent](RU-API-UO-GetParent) · [UO.GetLayer](RU-API-UO-GetLayer) · [UO.IsMovable](RU-API-UO-IsMovable) · [UO.GetX](RU-API-UO-GetX) · [UO.GetY](RU-API-UO-GetY) · [UO.GetZ](RU-API-UO-GetZ) |
| Поиск предметов | [UO.FindType](RU-API-UO-FindType) · [UO.FindTypeEx](RU-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](RU-API-UO-FindTypesArrayEx) · [UO.FindItem](RU-API-UO-FindItem) · [UO.FindAnyType](RU-API-UO-FindAnyType) · [UO.FindAtCoord](RU-API-UO-FindAtCoord) · [UO.FindList](RU-API-UO-FindList) · [UO.FindDistance](RU-API-UO-FindDistance) · [UO.FindVertical](RU-API-UO-FindVertical) |
| Использование предметов | [UO.UseObject](RU-API-UO-UseObject) · [UO.UseType](RU-API-UO-UseType) · [UO.UseFromGround](RU-API-UO-UseFromGround) · [UO.UseWorldObject](RU-API-UO-UseWorldObject) · [UO.UseItemOnMobile](RU-API-UO-UseItemOnMobile) |
| Moving Предметы | [UO.Grab](RU-API-UO-Grab) · [UO.Drag](RU-API-UO-Drag) · [UO.Drop](RU-API-UO-Drop) · [UO.MoveItem](RU-API-UO-MoveItem) · [UO.MoveItems](RU-API-UO-MoveItems) · [UO.MassMove](RU-API-UO-MassMove) · [UO.EmptyContainer](RU-API-UO-EmptyContainer) |
| Ground Предметы | [UO.GetWorldItems](RU-API-UO-GetWorldItems) · [UO.FindType](RU-API-UO-FindType) · [UO.CountGround](RU-API-UO-CountGround) · [UO.MoveItem](RU-API-UO-MoveItem) |
| Контейнерные предметы | [UO.GetContent](RU-API-UO-GetContent) · [UO.FindTypeEx](RU-API-UO-FindTypeEx) · [UO.OpenContainer](RU-API-UO-OpenContainer) |
| Поддельные/клиентские товары | [UO.MakeFakeItem](RU-API-UO-MakeFakeItem) · [UO.DeleteObject](RU-API-UO-DeleteObject) |
| Dye | [UO.Dye](RU-API-UO-Dye) |

<a id="все-команды-темы"></a>
## Все команды темы

### Свойства предмета

[UO.Exists](RU-API-UO-Exists) · [UO.IsObjectExists](RU-API-UO-IsObjectExists) · [UO.GetSerial](RU-API-UO-GetSerial) · [UO.GetType](RU-API-UO-GetType) · [UO.GetGraphic](RU-API-UO-GetGraphic) · [UO.GetColor](RU-API-UO-GetColor) · [UO.GetQuantity](RU-API-UO-GetQuantity) · [UO.Name](RU-API-UO-Name) · [UO.GetName](RU-API-UO-GetName) · [UO.GetAltName](RU-API-UO-GetAltName) · [UO.GetTooltip](RU-API-UO-GetTooltip) · [UO.GetTooltipRec](RU-API-UO-GetTooltipRec) · [UO.GetLayer](RU-API-UO-GetLayer) · [UO.GetLocked](RU-API-UO-GetLocked) · [UO.IsMovable](RU-API-UO-IsMovable) · [UO.GetFlags](RU-API-UO-GetFlags) · [UO.ReceiveObjectName](RU-API-UO-ReceiveObjectName) · [UO.UpdateObject](RU-API-UO-UpdateObject)

### Использование предметов

[UO.UseObject](RU-API-UO-UseObject) · [UO.UseType](RU-API-UO-UseType) · [UO.UseFromGround](RU-API-UO-UseFromGround) · [UO.UseWorldObject](RU-API-UO-UseWorldObject) · [UO.UseItemOnMobile](RU-API-UO-UseItemOnMobile) · [UO.ClickOnObject](RU-API-UO-ClickOnObject) · [UO.TicksUse](RU-API-UO-TicksUse)

### Moving Предметы

[UO.Grab](RU-API-UO-Grab) · [UO.Drag](RU-API-UO-Drag) · [UO.DragItem](RU-API-UO-DragItem) · [UO.Drop](RU-API-UO-Drop) · [UO.DropHere](RU-API-UO-DropHere) · [UO.DropItem](RU-API-UO-DropItem) · [UO.MoveItem](RU-API-UO-MoveItem) · [UO.MoveItems](RU-API-UO-MoveItems) · [UO.MassMove](RU-API-UO-MassMove) · [UO.EmptyContainer](RU-API-UO-EmptyContainer) · [UO.DropDelay](RU-API-UO-DropDelay) · [UO.DropCheckCoord](RU-API-UO-DropCheckCoord) · [UO.Picking](RU-API-UO-Picking)

### Поддельные/клиентские предметы

[UO.MakeFakeItem](RU-API-UO-MakeFakeItem) · [UO.DeleteObject](RU-API-UO-DeleteObject)

### Dye

[UO.Dye](RU-API-UO-Dye)

### Сохраненные объекты

[UO.AddObject](RU-API-UO-AddObject) · [UO.AddType](RU-API-UO-AddType) · [UO.EasyObject](RU-API-UO-EasyObject) · [UO.UserObject](RU-API-UO-UserObject) · [UO.LastObject](RU-API-UO-LastObject) · [UO.Forget](RU-API-UO-Forget)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.MoveItem

[Параметры, результат и все сценарии](RU-API-UO-MoveItem)

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### UO.MassMove

[Параметры, результат и все сценарии](RU-API-UO-MassMove)

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```
