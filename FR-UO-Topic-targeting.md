[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Réponse manuelle avec curseur cible et réponse prédéfinie WaitTarget. Fixer un objectif attendu et effectuer une action sont des opérations distinctes.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Target | [UO.Target](FR-API-UO-Target) |
| TargetID | [UO.TargetID](FR-API-UO-TargetID) |
| TargetToObject | [UO.TargetToObject](FR-API-UO-TargetToObject) |
| TargetToTile | [UO.TargetToTile](FR-API-UO-TargetToTile) |
| TargetToXYZ | [UO.TargetToXYZ](FR-API-UO-TargetToXYZ) |
| TargetByResource | [UO.TargetByResource](FR-API-UO-TargetByResource) |
| WaitTarget | [UO.WaitTarget](FR-API-UO-WaitTarget) |
| WaitTargetObject | [UO.WaitTargetObject](FR-API-UO-WaitTargetObject) |
| WaitTargetType | [UO.WaitTargetType](FR-API-UO-WaitTargetType) |
| WaitTargetTile | [UO.WaitTargetTile](FR-API-UO-WaitTargetTile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](FR-API-UO-WaitTargetXYZ) |
| WaitTargetSelf | [UO.WaitTargetSelf](FR-API-UO-WaitTargetSelf) |
| LastTarget | [UO.LastTarget](FR-API-UO-LastTarget) |
| CancelTarget | [UO.CancelTarget](FR-API-UO-CancelTarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](FR-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](FR-API-UO-ClientRequestTileTarget) · [UO.WaitForClientTargetResponse](FR-API-UO-WaitForClientTargetResponse) · [UO.ClientTargetResponse](FR-API-UO-ClientTargetResponse) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Cibles

[UO.Target](FR-API-UO-Target) · [UO.TargetID](FR-API-UO-TargetID) · [UO.Targeting](FR-API-UO-Targeting) · [UO.TargetPresent](FR-API-UO-TargetPresent) · [UO.TargetToObject](FR-API-UO-TargetToObject) · [UO.TargetToTile](FR-API-UO-TargetToTile) · [UO.TargetToXYZ](FR-API-UO-TargetToXYZ) · [UO.TargetByResource](FR-API-UO-TargetByResource) · [UO.LastTarget](FR-API-UO-LastTarget) · [UO.LastTargetX](FR-API-UO-LastTargetX) · [UO.LastTargetY](FR-API-UO-LastTargetY) · [UO.LastTile](FR-API-UO-LastTile) · [UO.TicksTarget](FR-API-UO-TicksTarget)

### Waiting / Annuler

[UO.WaitTarget](FR-API-UO-WaitTarget) · [UO.WaitTargetObject](FR-API-UO-WaitTargetObject) · [UO.WaitTargetType](FR-API-UO-WaitTargetType) · [UO.WaitTargetObjectType](FR-API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](FR-API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](FR-API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](FR-API-UO-WaitTargetSelf) · [UO.WaitTargetGround](FR-API-UO-WaitTargetGround) · [UO.WaitTargetLast](FR-API-UO-WaitTargetLast) · [UO.WaitForTarget](FR-API-UO-WaitForTarget) · [UO.IsWaitTargetActive](FR-API-UO-IsWaitTargetActive) · [UO.CancelTarget](FR-API-UO-CancelTarget) · [UO.CancelWaitTarget](FR-API-UO-CancelWaitTarget)

### Réponse du client Target

[UO.ClientRequestObjectTarget](FR-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](FR-API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](FR-API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](FR-API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](FR-API-UO-WaitForClientTargetResponse)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.WaitTargetObject

[Paramètres, résultat et tous les scénarios](FR-API-UO-WaitTargetObject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Paramètres, résultat et tous les scénarios](FR-API-UO-TargetToXYZ)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
