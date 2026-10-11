[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# Combat

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Attack, combat mode, weapon abilities and bandage healing. The client's request and the action taken by the server are different.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Attack | [UO.Attack](EN-API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](EN-API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](EN-API-UO-LastAttack) |
| WarMode | [UO.WarMode](EN-API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](EN-API-UO-WarTargetID) |
| Weapon Abilities | [UO.GetWeaponAbilities](EN-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](EN-API-UO-GetAbilityID) · [UO.GetAbilityName](EN-API-UO-GetAbilityName) · [UO.GetActiveAbility](EN-API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](EN-API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](EN-API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](EN-API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](EN-API-UO-BandageSelf) |

<a id="все-команды-темы"></a>
## All theme commands

### Attack

[UO.Attack](EN-API-UO-Attack) · [UO.AttackNearest](EN-API-UO-AttackNearest) · [UO.LastAttack](EN-API-UO-LastAttack) · [UO.WarMode](EN-API-UO-WarMode) · [UO.IsWarMode](EN-API-UO-IsWarMode) · [UO.SetWarMode](EN-API-UO-SetWarMode) · [UO.WarTargetID](EN-API-UO-WarTargetID)

### Weapon Abilities

[UO.GetWeaponAbilities](EN-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](EN-API-UO-GetAbilityID) · [UO.GetAbilityName](EN-API-UO-GetAbilityName) · [UO.GetActiveAbility](EN-API-UO-GetActiveAbility) · [UO.UseAbility](EN-API-UO-UseAbility) · [UO.UsePrimaryAbility](EN-API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](EN-API-UO-UseSecondaryAbility) · [UO.Specmove](EN-API-UO-Specmove)

### BandageSelf

[UO.BandageSelf](EN-API-UO-BandageSelf)

## Custom Equipment Classes

[UO.SetClassMask](EN-API-UO-SetClassMask) · [UO.ClearClassMask](EN-API-UO-ClearClassMask) · [UO.AttackNearest](EN-API-UO-AttackNearest)

The names of the groups and the types of items worn are specified by the script; the order of names through `|` specifies priority.

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.Attack

[Parameters, result and all scenarios](EN-API-UO-Attack)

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

[Parameters, result and all scenarios](EN-API-UO-GetWeaponAbilities)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```
