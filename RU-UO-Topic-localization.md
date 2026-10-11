[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Локализация

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Получение локализованного текста cliloc и сведений о кодировке. Имена команд API при смене языка не переводятся.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Cliloc | [UO.GetCliloc](RU-API-UO-GetCliloc) |
| Cliloc by ID | [UO.GetClilocByID](RU-API-UO-GetClilocByID) |
| Codepage | [UO.GetUserCodepage](RU-API-UO-GetUserCodepage) |

<a id="все-команды-темы"></a>
## Все команды темы

### Локализация

[UO.GetCliloc](RU-API-UO-GetCliloc) · [UO.GetClilocByID](RU-API-UO-GetClilocByID) · [UO.GetUserCodepage](RU-API-UO-GetUserCodepage)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetCliloc

[Параметры, результат и все сценарии](RU-API-UO-GetCliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Параметры, результат и все сценарии](RU-API-UO-GetClilocByID)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```
