[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# Quests und Tugenden

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Allgemeine Kundenanfragen zu Quests und Tugenden. Age of Power-Servermissionen werden in einem separaten Abschnitt des Wikis beschrieben.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| QuestRequest | [UO.QuestRequest](DE-API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](DE-API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](DE-API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](DE-API-UO-UseVirtue) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Quests / Tugenden

[UO.QuestRequest](DE-API-UO-QuestRequest) · [UO.GetQuestArrow](DE-API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](DE-API-UO-ReqVirtuesGump) · [UO.UseVirtue](DE-API-UO-UseVirtue)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetQuestArrow

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetQuestArrow)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-UseVirtue)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```
