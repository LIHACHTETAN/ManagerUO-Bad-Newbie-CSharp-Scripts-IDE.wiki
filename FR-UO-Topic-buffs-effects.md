[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Buffs et effets

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Panneau de vérification des effets et de l'état. Un contrôle de statut négatif ne signifie pas que tous les effets possibles sont absents.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](FR-API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](FR-API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](FR-API-UO-Paralyzed) |
| Frozen | [UO.Frozen](FR-API-UO-Frozen) |
| Flying | [UO.Flying](FR-API-UO-Flying) |
| Résistance | [UO.GetResist](FR-API-UO-GetResist) · [UO.GetPhysicalResist](FR-API-UO-GetPhysicalResist) · [UO.GetFireResist](FR-API-UO-GetFireResist) · [UO.GetColdResist](FR-API-UO-GetColdResist) · [UO.GetPoisonResist](FR-API-UO-GetPoisonResist) · [UO.GetEnergyResist](FR-API-UO-GetEnergyResist) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Barre de buff

[UO.GetBuffBarInfo](FR-API-UO-GetBuffBarInfo)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetBuffBarInfo

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetBuffBarInfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Paramètres, résultat et tous les scénarios](FR-API-UO-Paralyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
