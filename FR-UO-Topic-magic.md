[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# Magie

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Sorts, capacités et mouvements avec magie. Pour une action ciblée, fixez l’objectif à l’avance et vérifiez les conditions d’application.

## Sorts : tous les noms et numéros

[Ouvrir le catalogue complet et les exemples](FR-Spell-Catalog)

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Cast | [UO.Cast](FR-API-UO-Cast) |
| CastToObject | [UO.CastToObject](FR-API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](FR-API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](FR-API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](FR-API-UO-TicksSpell) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Fonderie

[UO.Cast](FR-API-UO-Cast) · [UO.CastToObject](FR-API-UO-CastToObject) · [UO.CastAbility](FR-API-UO-CastAbility) · [UO.IsActiveSpellAbility](FR-API-UO-IsActiveSpellAbility) · [UO.TicksSpell](FR-API-UO-TicksSpell)

### Voyage

[UO.AddRecall](FR-API-UO-AddRecall) · [UO.AddGate](FR-API-UO-AddGate)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.Cast

[Paramètres, résultat et tous les scénarios](FR-API-UO-Cast)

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

[Paramètres, résultat et tous les scénarios](FR-API-UO-CastToObject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```
