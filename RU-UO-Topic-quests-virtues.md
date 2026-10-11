[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# Квесты и добродетели

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Общие клиентские запросы квестов и добродетелей. Серверные задания Age of Power описаны в отдельном разделе Wiki.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| QuestRequest | [UO.QuestRequest](RU-API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](RU-API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](RU-API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](RU-API-UO-UseVirtue) |

<a id="все-команды-темы"></a>
## Все команды темы

### Квесты/Достоинства

[UO.QuestRequest](RU-API-UO-QuestRequest) · [UO.GetQuestArrow](RU-API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](RU-API-UO-ReqVirtuesGump) · [UO.UseVirtue](RU-API-UO-UseVirtue)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetQuestArrow

[Параметры, результат и все сценарии](RU-API-UO-GetQuestArrow)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[Параметры, результат и все сценарии](RU-API-UO-UseVirtue)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```
