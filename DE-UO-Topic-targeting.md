[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Manuelle Reaktion mit Zielcursor und voreingestellter Reaktion WaitTarget. Das Festlegen eines erwarteten Ziels und das Ausführen einer Aktion sind separate Vorgänge.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Target | [UO.Target](DE-API-UO-Target) |
| TargetID | [UO.TargetID](DE-API-UO-TargetID) |
| TargetToObject | [UO.TargetToObject](DE-API-UO-TargetToObject) |
| TargetToTile | [UO.TargetToTile](DE-API-UO-TargetToTile) |
| TargetToXYZ | [UO.TargetToXYZ](DE-API-UO-TargetToXYZ) |
| TargetByResource | [UO.TargetByResource](DE-API-UO-TargetByResource) |
| WaitTarget | [UO.WaitTarget](DE-API-UO-WaitTarget) |
| WaitTargetObject | [UO.WaitTargetObject](DE-API-UO-WaitTargetObject) |
| WaitTargetType | [UO.WaitTargetType](DE-API-UO-WaitTargetType) |
| WaitTargetTile | [UO.WaitTargetTile](DE-API-UO-WaitTargetTile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](DE-API-UO-WaitTargetXYZ) |
| WaitTargetSelf | [UO.WaitTargetSelf](DE-API-UO-WaitTargetSelf) |
| LastTarget | [UO.LastTarget](DE-API-UO-LastTarget) |
| CancelTarget | [UO.CancelTarget](DE-API-UO-CancelTarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](DE-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](DE-API-UO-ClientRequestTileTarget) · [UO.WaitForClientTargetResponse](DE-API-UO-WaitForClientTargetResponse) · [UO.ClientTargetResponse](DE-API-UO-ClientTargetResponse) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Ziele

[UO.Target](DE-API-UO-Target) · [UO.TargetID](DE-API-UO-TargetID) · [UO.Targeting](DE-API-UO-Targeting) · [UO.TargetPresent](DE-API-UO-TargetPresent) · [UO.TargetToObject](DE-API-UO-TargetToObject) · [UO.TargetToTile](DE-API-UO-TargetToTile) · [UO.TargetToXYZ](DE-API-UO-TargetToXYZ) · [UO.TargetByResource](DE-API-UO-TargetByResource) · [UO.LastTarget](DE-API-UO-LastTarget) · [UO.LastTargetX](DE-API-UO-LastTargetX) · [UO.LastTargetY](DE-API-UO-LastTargetY) · [UO.LastTile](DE-API-UO-LastTile) · [UO.TicksTarget](DE-API-UO-TicksTarget)

### Waiting / Abbrechen

[UO.WaitTarget](DE-API-UO-WaitTarget) · [UO.WaitTargetObject](DE-API-UO-WaitTargetObject) · [UO.WaitTargetType](DE-API-UO-WaitTargetType) · [UO.WaitTargetObjectType](DE-API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](DE-API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](DE-API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](DE-API-UO-WaitTargetSelf) · [UO.WaitTargetGround](DE-API-UO-WaitTargetGround) · [UO.WaitTargetLast](DE-API-UO-WaitTargetLast) · [UO.WaitForTarget](DE-API-UO-WaitForTarget) · [UO.IsWaitTargetActive](DE-API-UO-IsWaitTargetActive) · [UO.CancelTarget](DE-API-UO-CancelTarget) · [UO.CancelWaitTarget](DE-API-UO-CancelWaitTarget)

### Client Target Antwort

[UO.ClientRequestObjectTarget](DE-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](DE-API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](DE-API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](DE-API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](DE-API-UO-WaitForClientTargetResponse)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.WaitTargetObject

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-WaitTargetObject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-TargetToXYZ)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
