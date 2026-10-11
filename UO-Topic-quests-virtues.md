[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# Квести та чесноти

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Загальні клієнтські запити квестів та чеснот. Серверні завдання Age of Power описані в окремому розділі Wiki.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| QuestRequest | [UO.QuestRequest](API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](API-UO-UseVirtue) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Квести / Чесноти

[UO.QuestRequest](API-UO-QuestRequest) · [UO.GetQuestArrow](API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](API-UO-ReqVirtuesGump) · [UO.UseVirtue](API-UO-UseVirtue)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.GetQuestArrow

[Параметри, результат та всі сценарії](API-UO-GetQuestArrow)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[Параметри, результат та всі сценарії](API-UO-UseVirtue)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```
