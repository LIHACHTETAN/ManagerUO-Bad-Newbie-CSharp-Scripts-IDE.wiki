[Українська](UO-Topic-search) · [Русский](RU-UO-Topic-search) · [English](EN-UO-Topic-search) · [Deutsch](DE-UO-Topic-search) · [Français](FR-UO-Topic-search) · [Italiano](IT-UO-Topic-search) · [Español](ES-UO-Topic-search) · [繁體中文](ZH-TW-UO-Topic-search) · [日本語](JA-UO-Topic-search) · [한국어](KO-UO-Topic-search)

# Поиск

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Выбор области и фильтров поиска, обработка результата, списка найденного и исключений. Проверяйте значение «не найдено» по карточке команды: serial, количество и список — разные результаты.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Поиск предметов | [UO.FindType](RU-API-UO-FindType) · [UO.FindTypeEx](RU-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](RU-API-UO-FindTypesArrayEx) · [UO.FindAnyType](RU-API-UO-FindAnyType) |
| Поиск мобильных телефонов | [UO.FindMobile](RU-API-UO-FindMobile) · [UO.FindType](RU-API-UO-FindType) |
| Поиск игроков | [UO.FindMobile](RU-API-UO-FindMobile) · [UO.FindType](RU-API-UO-FindType) |
| Поиск NPC | [UO.FindMobile](RU-API-UO-FindMobile) · [UO.FindType](RU-API-UO-FindType) |
| Поиск монстров | [UO.FindMobile](RU-API-UO-FindMobile) · [UO.FindType](RU-API-UO-FindType) |
| Поиск по серийному номеру | [UO.Exists](RU-API-UO-Exists) · [UO.GetSerial](RU-API-UO-GetSerial) |
| Поиск по типу | [UO.FindType](RU-API-UO-FindType) · [UO.FindTypeEx](RU-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](RU-API-UO-FindTypesArrayEx) |
| Поиск по Notoriety | [UO.FindByNotoriety](RU-API-UO-FindByNotoriety) · [UO.FindNotoriety](RU-API-UO-FindNotoriety) |
| Поиск по расстоянию | [UO.FindDistance](RU-API-UO-FindDistance) · [UO.FindType](RU-API-UO-FindType) |
| Поиск по координатам | [UO.FindAtCoord](RU-API-UO-FindAtCoord) |
| Поиск по Z | [UO.FindVertical](RU-API-UO-FindVertical) · [UO.FindType](RU-API-UO-FindType) |
| Поиск Ground | [UO.FindType](RU-API-UO-FindType) · [UO.CountGround](RU-API-UO-CountGround) |
| Поиск контейнеров | [UO.FindTypeEx](RU-API-UO-FindTypeEx) · [UO.OpenContainer](RU-API-UO-OpenContainer) |
| FindList | [UO.AddFindList](RU-API-UO-AddFindList) · [UO.FindList](RU-API-UO-FindList) · [UO.GetFindedList](RU-API-UO-GetFindedList) · [UO.GetFoundItems](RU-API-UO-GetFoundItems) · [UO.FindItem](RU-API-UO-FindItem) · [UO.FindCount](RU-API-UO-FindCount) · [UO.FindQuantity](RU-API-UO-FindQuantity) · [UO.FindFullQuantity](RU-API-UO-FindFullQuantity) |
| Ignore Lists | [UO.Ignore](RU-API-UO-Ignore) · [UO.IgnoreOff](RU-API-UO-IgnoreOff) · [UO.IgnoreReset](RU-API-UO-IgnoreReset) · [UO.AddIgnoreList](RU-API-UO-AddIgnoreList) · [UO.SelectIgnoreList](RU-API-UO-SelectIgnoreList) |
| Bad Objects | [UO.SetBadObject](RU-API-UO-SetBadObject) · [UO.ClearBadObjectList](RU-API-UO-ClearBadObjectList) |
| Bad Locations | [UO.SetBadLocation](RU-API-UO-SetBadLocation) · [UO.ClearBadLocationList](RU-API-UO-ClearBadLocationList) |

<a id="все-команды-темы"></a>
## Все команды темы

### Поиск предметов

[UO.FindType](RU-API-UO-FindType) · [UO.FindTypeEx](RU-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](RU-API-UO-FindTypesArrayEx) · [UO.FindAnyType](RU-API-UO-FindAnyType) · [UO.FindAtCoord](RU-API-UO-FindAtCoord) · [UO.FindItem](RU-API-UO-FindItem) · [UO.FindCount](RU-API-UO-FindCount) · [UO.FindQuantity](RU-API-UO-FindQuantity) · [UO.FindFullQuantity](RU-API-UO-FindFullQuantity) · [UO.Count](RU-API-UO-Count) · [UO.CountEx](RU-API-UO-CountEx) · [UO.CountGround](RU-API-UO-CountGround) · [UO.GetWorldItems](RU-API-UO-GetWorldItems) · [UO.GetFoundItems](RU-API-UO-GetFoundItems) · [UO.GetFindedList](RU-API-UO-GetFindedList)

### Поиск мобильных телефонов

[UO.FindMobile](RU-API-UO-FindMobile) · [UO.FindMan](RU-API-UO-FindMan) · [UO.FindByNotoriety](RU-API-UO-FindByNotoriety) · [UO.FindNotoriety](RU-API-UO-FindNotoriety)

### Поиск по расстоянию / Z

[UO.FindDistance](RU-API-UO-FindDistance) · [UO.FindVertical](RU-API-UO-FindVertical)

### FindList

[UO.AddFindList](RU-API-UO-AddFindList) · [UO.ClearFindList](RU-API-UO-ClearFindList) · [UO.DeleteFindList](RU-API-UO-DeleteFindList) · [UO.FindList](RU-API-UO-FindList) · [UO.InfoFindList](RU-API-UO-InfoFindList) · [UO.MFGI](RU-API-UO-MFGI)

### Ignore Списки

[UO.Ignore](RU-API-UO-Ignore) · [UO.IgnoreOff](RU-API-UO-IgnoreOff) · [UO.IgnoreReset](RU-API-UO-IgnoreReset) · [UO.AddIgnoreList](RU-API-UO-AddIgnoreList) · [UO.ClearIgnoreList](RU-API-UO-ClearIgnoreList) · [UO.DeleteIgnoreList](RU-API-UO-DeleteIgnoreList) · [UO.SelectIgnoreList](RU-API-UO-SelectIgnoreList) · [UO.GetIgnoreList](RU-API-UO-GetIgnoreList)

### Плохие объекты

[UO.SetBadObject](RU-API-UO-SetBadObject) · [UO.ClearBadObjectList](RU-API-UO-ClearBadObjectList)

### Плохие локации

[UO.SetBadLocation](RU-API-UO-SetBadLocation) · [UO.ClearBadLocationList](RU-API-UO-ClearBadLocationList)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.FindType

[Параметры, результат и все сценарии](RU-API-UO-FindType)

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.FindFullQuantity

[Параметры, результат и все сценарии](RU-API-UO-FindFullQuantity)

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```
