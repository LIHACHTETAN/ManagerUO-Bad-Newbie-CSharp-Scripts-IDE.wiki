[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# Combat

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Attaque, mode de combat, capacités des armes et guérison des bandages. La demande du client et l'action entreprise par le serveur sont différentes.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Attack | [UO.Attack](FR-API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](FR-API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](FR-API-UO-LastAttack) |
| WarMode | [UO.WarMode](FR-API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](FR-API-UO-WarTargetID) |
| Capacités des armes | [UO.GetWeaponAbilities](FR-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](FR-API-UO-GetAbilityID) · [UO.GetAbilityName](FR-API-UO-GetAbilityName) · [UO.GetActiveAbility](FR-API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](FR-API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](FR-API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](FR-API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](FR-API-UO-BandageSelf) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Attack

[UO.Attack](FR-API-UO-Attack) · [UO.AttackNearest](FR-API-UO-AttackNearest) · [UO.LastAttack](FR-API-UO-LastAttack) · [UO.WarMode](FR-API-UO-WarMode) · [UO.IsWarMode](FR-API-UO-IsWarMode) · [UO.SetWarMode](FR-API-UO-SetWarMode) · [UO.WarTargetID](FR-API-UO-WarTargetID)

### Capacités des armes

[UO.GetWeaponAbilities](FR-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](FR-API-UO-GetAbilityID) · [UO.GetAbilityName](FR-API-UO-GetAbilityName) · [UO.GetActiveAbility](FR-API-UO-GetActiveAbility) · [UO.UseAbility](FR-API-UO-UseAbility) · [UO.UsePrimaryAbility](FR-API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](FR-API-UO-UseSecondaryAbility) · [UO.Specmove](FR-API-UO-Specmove)

### BandageSelf

[UO.BandageSelf](FR-API-UO-BandageSelf)

## Classes d'équipement personnalisées

[UO.SetClassMask](FR-API-UO-SetClassMask) · [UO.ClearClassMask](FR-API-UO-ClearClassMask) · [UO.AttackNearest](FR-API-UO-AttackNearest)

Les noms des groupes et les types d'articles portés sont précisés par le script ; l'ordre des noms via `|` spécifie la priorité.

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.Attack

[Paramètres, résultat et tous les scénarios](FR-API-UO-Attack)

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

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetWeaponAbilities)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```
