[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# Мульти і будинки

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Складові об'єкти світу: будинки та інші multi, їх частини та положення на карті.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| GetMultis | [UO.GetMultis](API-UO-GetMultis) |
| Multi Parts | [UO.GetMultiAllParts](API-UO-GetMultiAllParts) |
| Parts at Position | [UO.GetMultiPartsAtPosition](API-UO-GetMultiPartsAtPosition) |
| IsHouse | [UO.IsHouse](API-UO-IsHouse) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Мульти / Будинки

[UO.GetMultis](API-UO-GetMultis) · [UO.GetMultiAllParts](API-UO-GetMultiAllParts) · [UO.GetMultiPartsAtPosition](API-UO-GetMultiPartsAtPosition) · [UO.IsHouse](API-UO-IsHouse)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.GetMultis

[Параметри, результат та всі сценарії](API-UO-GetMultis)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[Параметри, результат та всі сценарії](API-UO-GetMultiAllParts)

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
