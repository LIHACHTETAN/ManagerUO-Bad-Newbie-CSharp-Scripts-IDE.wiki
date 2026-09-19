# Items

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Свойства, использование и перенос предметов. Serial выбирает конкретный предмет; type/graphic выбирает вид. Перенос единиц стека и число переносимых items имеют разные параметры.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Item Properties | [UO.GetSerial](API-UO-GetSerial) · [UO.GetType](API-UO-GetType) · [UO.GetGraphic](API-UO-GetGraphic) · [UO.GetColor](API-UO-GetColor) · [UO.GetQuantity](API-UO-GetQuantity) · [UO.GetName](API-UO-GetName) · [UO.GetTooltip](API-UO-GetTooltip) · [UO.ContainerOf](API-UO-ContainerOf) · [UO.GetParent](API-UO-GetParent) · [UO.GetLayer](API-UO-GetLayer) · [UO.IsMovable](API-UO-IsMovable) · [UO.GetX](API-UO-GetX) · [UO.GetY](API-UO-GetY) · [UO.GetZ](API-UO-GetZ) |
| Finding Items | [UO.FindType](API-UO-FindType) · [UO.FindTypeEx](API-UO-FindTypeEx) · [UO.FindTypesArrayEx](API-UO-FindTypesArrayEx) · [UO.FindItem](API-UO-FindItem) · [UO.FindAnyType](API-UO-FindAnyType) · [UO.FindAtCoord](API-UO-FindAtCoord) · [UO.FindList](API-UO-FindList) · [UO.FindDistance](API-UO-FindDistance) · [UO.FindVertical](API-UO-FindVertical) |
| Using Items | [UO.UseObject](API-UO-UseObject) · [UO.UseType](API-UO-UseType) · [UO.UseFromGround](API-UO-UseFromGround) · [UO.UseWorldObject](API-UO-UseWorldObject) · [UO.UseItemOnMobile](API-UO-UseItemOnMobile) |
| Moving Items | [UO.Grab](API-UO-Grab) · [UO.Drag](API-UO-Drag) · [UO.Drop](API-UO-Drop) · [UO.MoveItem](API-UO-MoveItem) · [UO.MoveItems](API-UO-MoveItems) · [UO.MassMove](API-UO-MassMove) · [UO.EmptyContainer](API-UO-EmptyContainer) |
| Ground Items | [UO.GetWorldItems](API-UO-GetWorldItems) · [UO.FindType](API-UO-FindType) · [UO.CountGround](API-UO-CountGround) · [UO.MoveItem](API-UO-MoveItem) |
| Container Items | [UO.GetContent](API-UO-GetContent) · [UO.FindTypeEx](API-UO-FindTypeEx) · [UO.OpenContainer](API-UO-OpenContainer) |
| Fake / Client Items | [UO.MakeFakeItem](API-UO-MakeFakeItem) · [UO.DeleteObject](API-UO-DeleteObject) |
| Dye | [UO.Dye](API-UO-Dye) |


<a id="все-команды-темы"></a>
## Все команды темы


### Item Properties


[UO.Exists](API-UO-Exists) · [UO.IsObjectExists](API-UO-IsObjectExists) · [UO.GetSerial](API-UO-GetSerial) · [UO.GetType](API-UO-GetType) · [UO.GetGraphic](API-UO-GetGraphic) · [UO.GetColor](API-UO-GetColor) · [UO.GetQuantity](API-UO-GetQuantity) · [UO.Name](API-UO-Name) · [UO.GetName](API-UO-GetName) · [UO.GetAltName](API-UO-GetAltName) · [UO.GetTooltip](API-UO-GetTooltip) · [UO.GetTooltipRec](API-UO-GetTooltipRec) · [UO.GetLayer](API-UO-GetLayer) · [UO.GetLocked](API-UO-GetLocked) · [UO.IsMovable](API-UO-IsMovable) · [UO.GetFlags](API-UO-GetFlags) · [UO.ReceiveObjectName](API-UO-ReceiveObjectName) · [UO.UpdateObject](API-UO-UpdateObject)


### Using Items


[UO.UseObject](API-UO-UseObject) · [UO.UseType](API-UO-UseType) · [UO.UseFromGround](API-UO-UseFromGround) · [UO.UseWorldObject](API-UO-UseWorldObject) · [UO.UseItemOnMobile](API-UO-UseItemOnMobile) · [UO.ClickOnObject](API-UO-ClickOnObject) · [UO.TicksUse](API-UO-TicksUse)


### Moving Items


[UO.Grab](API-UO-Grab) · [UO.Drag](API-UO-Drag) · [UO.DragItem](API-UO-DragItem) · [UO.Drop](API-UO-Drop) · [UO.DropHere](API-UO-DropHere) · [UO.DropItem](API-UO-DropItem) · [UO.MoveItem](API-UO-MoveItem) · [UO.MoveItems](API-UO-MoveItems) · [UO.MassMove](API-UO-MassMove) · [UO.EmptyContainer](API-UO-EmptyContainer) · [UO.DropDelay](API-UO-DropDelay) · [UO.DropCheckCoord](API-UO-DropCheckCoord) · [UO.Picking](API-UO-Picking)


### Fake / Client Items


[UO.MakeFakeItem](API-UO-MakeFakeItem) · [UO.DeleteObject](API-UO-DeleteObject)


### Dye


[UO.Dye](API-UO-Dye)


### Stored Objects


[UO.AddObject](API-UO-AddObject) · [UO.AddType](API-UO-AddType) · [UO.EasyObject](API-UO-EasyObject) · [UO.UserObject](API-UO-UserObject) · [UO.LastObject](API-UO-LastObject) · [UO.Forget](API-UO-Forget)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.MoveItem

[Полная карточка: параметры, возврат и разбор](API-UO-MoveItem)

```vb
SUB Main()
    # loot — имя AddObject; amount отсутствует и равен 0, назначение — рюкзак.
    # Переносится один предмет/стек, а не все предметы данного типа.

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

### UO.MassMove

[Полная карточка: параметры, возврат и разбор](API-UO-MassMove)

```vb
# Включить перенос мышью без ограничения количества
#
# Включает одноразовый массовый перенос предметов выбранного типа. После Activate MassMove
# перетащите один подходящий предмет мышью: из него определяется исходный контейнер. Остальные
# предметы этого типа из того же источника следуют автоматически. Третий параметр —
# TYPE/Graphic, не ID предмета. Все формы включают ожидание первого ручного переноса; явное
# назначение задаёт, куда он пойдёт.
#
# Unit: значения нет. Activate MassMove означает включение ожидания ручного переноса. Итоговая
# строка сообщает число отдельных items, для которых отправлены запросы, включая первый. Стек
# считается одним item; результат не подтверждает принятие каждого запроса сервером.

# delay=350: следующие запросы разделены минимум 350 мс. quantity=0: верхнего пользовательского
# лимита нет.
# type, destination и X/Y/Z не переданы. После Activate MassMove перетащите образец из сумки в
# сундук: тип и источник берутся из него, назначение — из места сброса.
# Если образец — золото, перемещаются загруженные стеки золота того же исходного контейнера.
# Предметы других типов остаются. Print только поясняет последующее ручное действие.

SUB SortGold()
    UO.MassMove(350, 0)
    UO.Print('Drag one sample item to the destination container')
END SUB
```

Это фрагмент для тела процедуры; полный контекст использования приведён в карточке.
