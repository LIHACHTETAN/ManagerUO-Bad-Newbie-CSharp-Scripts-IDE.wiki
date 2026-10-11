[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Manual response with target cursor and preset response WaitTarget. Setting an expected goal and performing an action are separate operations.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Target | [UO.Target](EN-API-UO-Target) |
| TargetID | [UO.TargetID](EN-API-UO-TargetID) |
| TargetToObject | [UO.TargetToObject](EN-API-UO-TargetToObject) |
| TargetToTile | [UO.TargetToTile](EN-API-UO-TargetToTile) |
| TargetToXYZ | [UO.TargetToXYZ](EN-API-UO-TargetToXYZ) |
| TargetByResource | [UO.TargetByResource](EN-API-UO-TargetByResource) |
| WaitTarget | [UO.WaitTarget](EN-API-UO-WaitTarget) |
| WaitTargetObject | [UO.WaitTargetObject](EN-API-UO-WaitTargetObject) |
| WaitTargetType | [UO.WaitTargetType](EN-API-UO-WaitTargetType) |
| WaitTargetTile | [UO.WaitTargetTile](EN-API-UO-WaitTargetTile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](EN-API-UO-WaitTargetXYZ) |
| WaitTargetSelf | [UO.WaitTargetSelf](EN-API-UO-WaitTargetSelf) |
| LastTarget | [UO.LastTarget](EN-API-UO-LastTarget) |
| CancelTarget | [UO.CancelTarget](EN-API-UO-CancelTarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](EN-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](EN-API-UO-ClientRequestTileTarget) · [UO.WaitForClientTargetResponse](EN-API-UO-WaitForClientTargetResponse) · [UO.ClientTargetResponse](EN-API-UO-ClientTargetResponse) |

<a id="все-команды-темы"></a>
## All theme commands

### Targets

[UO.Target](EN-API-UO-Target) · [UO.TargetID](EN-API-UO-TargetID) · [UO.Targeting](EN-API-UO-Targeting) · [UO.TargetPresent](EN-API-UO-TargetPresent) · [UO.TargetToObject](EN-API-UO-TargetToObject) · [UO.TargetToTile](EN-API-UO-TargetToTile) · [UO.TargetToXYZ](EN-API-UO-TargetToXYZ) · [UO.TargetByResource](EN-API-UO-TargetByResource) · [UO.LastTarget](EN-API-UO-LastTarget) · [UO.LastTargetX](EN-API-UO-LastTargetX) · [UO.LastTargetY](EN-API-UO-LastTargetY) · [UO.LastTile](EN-API-UO-LastTile) · [UO.TicksTarget](EN-API-UO-TicksTarget)

### Waiting / Cancel

[UO.WaitTarget](EN-API-UO-WaitTarget) · [UO.WaitTargetObject](EN-API-UO-WaitTargetObject) · [UO.WaitTargetType](EN-API-UO-WaitTargetType) · [UO.WaitTargetObjectType](EN-API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](EN-API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](EN-API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](EN-API-UO-WaitTargetSelf) · [UO.WaitTargetGround](EN-API-UO-WaitTargetGround) · [UO.WaitTargetLast](EN-API-UO-WaitTargetLast) · [UO.WaitForTarget](EN-API-UO-WaitForTarget) · [UO.IsWaitTargetActive](EN-API-UO-IsWaitTargetActive) · [UO.CancelTarget](EN-API-UO-CancelTarget) · [UO.CancelWaitTarget](EN-API-UO-CancelWaitTarget)

### Client Target Response

[UO.ClientRequestObjectTarget](EN-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](EN-API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](EN-API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](EN-API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](EN-API-UO-WaitForClientTargetResponse)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.WaitTargetObject

[Parameters, result and all scenarios](EN-API-UO-WaitTargetObject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Parameters, result and all scenarios](EN-API-UO-TargetToXYZ)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
