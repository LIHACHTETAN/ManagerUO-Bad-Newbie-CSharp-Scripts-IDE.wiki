[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# Kampf

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Angriff, Kampfmodus, Waffenfähigkeiten und Verbandsheilung. Die Anfrage des Clients und die vom Server ausgeführte Aktion sind unterschiedlich.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Attack | [UO.Attack](DE-API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](DE-API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](DE-API-UO-LastAttack) |
| WarMode | [UO.WarMode](DE-API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](DE-API-UO-WarTargetID) |
| Waffenfähigkeiten | [UO.GetWeaponAbilities](DE-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](DE-API-UO-GetAbilityID) · [UO.GetAbilityName](DE-API-UO-GetAbilityName) · [UO.GetActiveAbility](DE-API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](DE-API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](DE-API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](DE-API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](DE-API-UO-BandageSelf) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Attack

[UO.Attack](DE-API-UO-Attack) · [UO.AttackNearest](DE-API-UO-AttackNearest) · [UO.LastAttack](DE-API-UO-LastAttack) · [UO.WarMode](DE-API-UO-WarMode) · [UO.IsWarMode](DE-API-UO-IsWarMode) · [UO.SetWarMode](DE-API-UO-SetWarMode) · [UO.WarTargetID](DE-API-UO-WarTargetID)

### Waffenfähigkeiten

[UO.GetWeaponAbilities](DE-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](DE-API-UO-GetAbilityID) · [UO.GetAbilityName](DE-API-UO-GetAbilityName) · [UO.GetActiveAbility](DE-API-UO-GetActiveAbility) · [UO.UseAbility](DE-API-UO-UseAbility) · [UO.UsePrimaryAbility](DE-API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](DE-API-UO-UseSecondaryAbility) · [UO.Specmove](DE-API-UO-Specmove)

### BandageSelf

[UO.BandageSelf](DE-API-UO-BandageSelf)

## Benutzerdefinierte Ausrüstungsklassen

[UO.SetClassMask](DE-API-UO-SetClassMask) · [UO.ClearClassMask](DE-API-UO-ClearClassMask) · [UO.AttackNearest](DE-API-UO-AttackNearest)

Die Namen der Gruppen und die Art der getragenen Gegenstände werden durch das Skript festgelegt; Die Reihenfolge der Namen bis `|` gibt die Priorität an.

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Attack

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-Attack)

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetWeaponAbilities

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetWeaponAbilities)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```
