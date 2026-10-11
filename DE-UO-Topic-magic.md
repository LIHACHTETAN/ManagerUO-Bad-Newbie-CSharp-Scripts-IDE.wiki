[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# Magie

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Zauber, Fähigkeiten und Bewegung mit Magie. Für gezieltes Handeln legen Sie vorab das Ziel fest und prüfen Sie die Einsatzbedingungen.

## Zaubersprüche: alle Namen und Zahlen

[Vollständigen Katalog und Beispiele öffnen](DE-Spell-Catalog)

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Cast | [UO.Cast](DE-API-UO-Cast) |
| CastToObject | [UO.CastToObject](DE-API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](DE-API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](DE-API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](DE-API-UO-TicksSpell) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Casting

[UO.Cast](DE-API-UO-Cast) · [UO.CastToObject](DE-API-UO-CastToObject) · [UO.CastAbility](DE-API-UO-CastAbility) · [UO.IsActiveSpellAbility](DE-API-UO-IsActiveSpellAbility) · [UO.TicksSpell](DE-API-UO-TicksSpell)

### Reisen

[UO.AddRecall](DE-API-UO-AddRecall) · [UO.AddGate](DE-API-UO-AddGate)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Cast

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-Cast)

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.CastToObject

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-CastToObject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```
