# Search

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Выбор области и фильтров поиска, обработка результата, списка найденного и исключений. Проверяйте значение «не найдено» по карточке команды: serial, количество и список — разные результаты.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Search Items | [UO.FindType](API-UO-FindType) · [UO.FindTypeEx](API-UO-FindTypeEx) · [UO.FindTypesArrayEx](API-UO-FindTypesArrayEx) · [UO.FindAnyType](API-UO-FindAnyType) |
| Search Mobiles | [UO.FindMobile](API-UO-FindMobile) · [UO.FindType](API-UO-FindType) |
| Search Players | [UO.FindMobile](API-UO-FindMobile) · [UO.FindType](API-UO-FindType) |
| Search NPC | [UO.FindMobile](API-UO-FindMobile) · [UO.FindType](API-UO-FindType) |
| Search Monsters | [UO.FindMobile](API-UO-FindMobile) · [UO.FindType](API-UO-FindType) |
| Search by Serial | [UO.Exists](API-UO-Exists) · [UO.GetSerial](API-UO-GetSerial) |
| Search by Type | [UO.FindType](API-UO-FindType) · [UO.FindTypeEx](API-UO-FindTypeEx) · [UO.FindTypesArrayEx](API-UO-FindTypesArrayEx) |
| Search by Notoriety | [UO.FindByNotoriety](API-UO-FindByNotoriety) · [UO.FindNotoriety](API-UO-FindNotoriety) |
| Search by Distance | [UO.FindDistance](API-UO-FindDistance) · [UO.FindType](API-UO-FindType) |
| Search by Coordinates | [UO.FindAtCoord](API-UO-FindAtCoord) |
| Search by Z | [UO.FindVertical](API-UO-FindVertical) · [UO.FindType](API-UO-FindType) |
| Search Ground | [UO.FindType](API-UO-FindType) · [UO.CountGround](API-UO-CountGround) |
| Search Containers | [UO.FindTypeEx](API-UO-FindTypeEx) · [UO.OpenContainer](API-UO-OpenContainer) |
| FindList | [UO.AddFindList](API-UO-AddFindList) · [UO.FindList](API-UO-FindList) · [UO.GetFindedList](API-UO-GetFindedList) · [UO.GetFoundItems](API-UO-GetFoundItems) · [UO.FindItem](API-UO-FindItem) · [UO.FindCount](API-UO-FindCount) · [UO.FindQuantity](API-UO-FindQuantity) · [UO.FindFullQuantity](API-UO-FindFullQuantity) |
| Ignore Lists | [UO.Ignore](API-UO-Ignore) · [UO.IgnoreOff](API-UO-IgnoreOff) · [UO.IgnoreReset](API-UO-IgnoreReset) · [UO.AddIgnoreList](API-UO-AddIgnoreList) · [UO.SelectIgnoreList](API-UO-SelectIgnoreList) |
| Bad Objects | [UO.SetBadObject](API-UO-SetBadObject) · [UO.ClearBadObjectList](API-UO-ClearBadObjectList) |
| Bad Locations | [UO.SetBadLocation](API-UO-SetBadLocation) · [UO.ClearBadLocationList](API-UO-ClearBadLocationList) |


<a id="все-команды-темы"></a>
## Все команды темы


### Search Items


[UO.FindType](API-UO-FindType) · [UO.FindTypeEx](API-UO-FindTypeEx) · [UO.FindTypesArrayEx](API-UO-FindTypesArrayEx) · [UO.FindAnyType](API-UO-FindAnyType) · [UO.FindAtCoord](API-UO-FindAtCoord) · [UO.FindItem](API-UO-FindItem) · [UO.FindCount](API-UO-FindCount) · [UO.FindQuantity](API-UO-FindQuantity) · [UO.FindFullQuantity](API-UO-FindFullQuantity) · [UO.Count](API-UO-Count) · [UO.CountEx](API-UO-CountEx) · [UO.CountGround](API-UO-CountGround) · [UO.GetWorldItems](API-UO-GetWorldItems) · [UO.GetFoundItems](API-UO-GetFoundItems) · [UO.GetFindedList](API-UO-GetFindedList)


### Search Mobiles


[UO.FindMobile](API-UO-FindMobile) · [UO.FindMan](API-UO-FindMan) · [UO.FindByNotoriety](API-UO-FindByNotoriety) · [UO.FindNotoriety](API-UO-FindNotoriety)


### Search by Distance / Z


[UO.FindDistance](API-UO-FindDistance) · [UO.FindVertical](API-UO-FindVertical)


### FindList


[UO.AddFindList](API-UO-AddFindList) · [UO.ClearFindList](API-UO-ClearFindList) · [UO.DeleteFindList](API-UO-DeleteFindList) · [UO.FindList](API-UO-FindList) · [UO.InfoFindList](API-UO-InfoFindList) · [UO.MFGI](API-UO-MFGI)


### Ignore Lists


[UO.Ignore](API-UO-Ignore) · [UO.IgnoreOff](API-UO-IgnoreOff) · [UO.IgnoreReset](API-UO-IgnoreReset) · [UO.AddIgnoreList](API-UO-AddIgnoreList) · [UO.ClearIgnoreList](API-UO-ClearIgnoreList) · [UO.DeleteIgnoreList](API-UO-DeleteIgnoreList) · [UO.SelectIgnoreList](API-UO-SelectIgnoreList) · [UO.GetIgnoreList](API-UO-GetIgnoreList)


### Bad Objects


[UO.SetBadObject](API-UO-SetBadObject) · [UO.ClearBadObjectList](API-UO-ClearBadObjectList)


### Bad Locations


[UO.SetBadLocation](API-UO-SetBadLocation) · [UO.ClearBadLocationList](API-UO-ClearBadLocationList)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.FindType

[Полная карточка: параметры, возврат и разбор](API-UO-FindType)

```vb
SUB Main()
    # 1: type=0x0EED — ищем золото.
    # 2: color=-1 — любой hue.
    # 3: container="backpack" — только прямое содержимое своего рюкзака.
    # gold получает строку serial. Проверка gold="" отделяет отсутствие предмета от найденного
    # объекта. Info(gold) выводит информацию; золото не перемещается.

    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold = '' THEN
        UO.Print('Gold was not found in the loaded backpack')
    ELSE
        UO.Print('Gold serial: ' + gold)
        UO.Info(gold)
    END IF
END SUB
```

### UO.FindFullQuantity

[Полная карточка: параметры, возврат и разбор](API-UO-FindFullQuantity)

```vb
SUB Main()
    # type=0x0EED — золото; color=-1 — любой hue; backpack — только прямое содержимое рюкзака в этой
    # форме FindType.
    # Integer — сумма max(1, Amount) найденных предметов; каждый найденный персонаж добавляет 1. 0
    # без совпадений. Две стопки по 50 дают 100, а FindCount даст 2. Это снимок на момент поиска, не
    # постоянно обновляемая сумма.

    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindFullQuantity()
    UO.Print(STR(value))
END SUB
```
