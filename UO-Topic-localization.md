[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Локалізація

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Отримання локалізованого тексту cliloc та відомостей про кодування. Імена команд API при зміні мови не перекладаються.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Cliloc | [UO.GetCliloc](API-UO-GetCliloc) |
| Cliloc by ID | [UO.GetClilocByID](API-UO-GetClilocByID) |
| Codepage | [UO.GetUserCodepage](API-UO-GetUserCodepage) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Локалізація

[UO.GetCliloc](API-UO-GetCliloc) · [UO.GetClilocByID](API-UO-GetClilocByID) · [UO.GetUserCodepage](API-UO-GetUserCodepage)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.GetCliloc

[Параметри, результат та всі сценарії](API-UO-GetCliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Параметри, результат та всі сценарії](API-UO-GetClilocByID)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```
