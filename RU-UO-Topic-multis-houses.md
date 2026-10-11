[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# Мульти и дома

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Составные объекты мира: дома и другие multi, их части и положение на карте.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| GetMultis | [UO.GetMultis](RU-API-UO-GetMultis) |
| Multi Parts | [UO.GetMultiAllParts](RU-API-UO-GetMultiAllParts) |
| Parts at Position | [UO.GetMultiPartsAtPosition](RU-API-UO-GetMultiPartsAtPosition) |
| IsHouse | [UO.IsHouse](RU-API-UO-IsHouse) |

<a id="все-команды-темы"></a>
## Все команды темы

### Мультис / Дома

[UO.GetMultis](RU-API-UO-GetMultis) · [UO.GetMultiAllParts](RU-API-UO-GetMultiAllParts) · [UO.GetMultiPartsAtPosition](RU-API-UO-GetMultiPartsAtPosition) · [UO.IsHouse](RU-API-UO-IsHouse)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetMultis

[Параметры, результат и все сценарии](RU-API-UO-GetMultis)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[Параметры, результат и все сценарии](RU-API-UO-GetMultiAllParts)

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
