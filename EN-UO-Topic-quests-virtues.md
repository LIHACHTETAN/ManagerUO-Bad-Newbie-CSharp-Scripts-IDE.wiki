[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# Quests & Virtues

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

General client requests for quests and virtues. Age of Power server missions are described in a separate section of the Wiki.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| QuestRequest | [UO.QuestRequest](EN-API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](EN-API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](EN-API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](EN-API-UO-UseVirtue) |

<a id="все-команды-темы"></a>
## All theme commands

### Quests / Virtues

[UO.QuestRequest](EN-API-UO-QuestRequest) · [UO.GetQuestArrow](EN-API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](EN-API-UO-ReqVirtuesGump) · [UO.UseVirtue](EN-API-UO-UseVirtue)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetQuestArrow

[Parameters, result and all scenarios](EN-API-UO-GetQuestArrow)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[Parameters, result and all scenarios](EN-API-UO-UseVirtue)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```
