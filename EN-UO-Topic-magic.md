[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# Magic

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Spells, abilities and movement with magic. For targeted action, set the target in advance and check the application conditions.

## Spells: all names and numbers

[Open full catalog and examples](EN-Spell-Catalog)

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Cast | [UO.Cast](EN-API-UO-Cast) |
| CastToObject | [UO.CastToObject](EN-API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](EN-API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](EN-API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](EN-API-UO-TicksSpell) |

<a id="все-команды-темы"></a>
## All theme commands

### Casting

[UO.Cast](EN-API-UO-Cast) · [UO.CastToObject](EN-API-UO-CastToObject) · [UO.CastAbility](EN-API-UO-CastAbility) · [UO.IsActiveSpellAbility](EN-API-UO-IsActiveSpellAbility) · [UO.TicksSpell](EN-API-UO-TicksSpell)

### Travel

[UO.AddRecall](EN-API-UO-AddRecall) · [UO.AddGate](EN-API-UO-AddGate)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.Cast

[Parameters, result and all scenarios](EN-API-UO-Cast)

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

[Parameters, result and all scenarios](EN-API-UO-CastToObject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```
