[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Risposta manuale con cursore target e risposta preimpostata WaitTarget. L'impostazione di un obiettivo previsto e l'esecuzione di un'azione sono operazioni separate.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Target | [UO.Target](IT-API-UO-Target) |
| TargetID | [UO.TargetID](IT-API-UO-TargetID) |
| TargetToObject | [UO.TargetToObject](IT-API-UO-TargetToObject) |
| TargetToTile | [UO.TargetToTile](IT-API-UO-TargetToTile) |
| TargetToXYZ | [UO.TargetToXYZ](IT-API-UO-TargetToXYZ) |
| TargetByResource | [UO.TargetByResource](IT-API-UO-TargetByResource) |
| WaitTarget | [UO.WaitTarget](IT-API-UO-WaitTarget) |
| WaitTargetObject | [UO.WaitTargetObject](IT-API-UO-WaitTargetObject) |
| WaitTargetType | [UO.WaitTargetType](IT-API-UO-WaitTargetType) |
| WaitTargetTile | [UO.WaitTargetTile](IT-API-UO-WaitTargetTile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](IT-API-UO-WaitTargetXYZ) |
| WaitTargetSelf | [UO.WaitTargetSelf](IT-API-UO-WaitTargetSelf) |
| LastTarget | [UO.LastTarget](IT-API-UO-LastTarget) |
| CancelTarget | [UO.CancelTarget](IT-API-UO-CancelTarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](IT-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](IT-API-UO-ClientRequestTileTarget) · [UO.WaitForClientTargetResponse](IT-API-UO-WaitForClientTargetResponse) · [UO.ClientTargetResponse](IT-API-UO-ClientTargetResponse) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Obiettivi

[UO.Target](IT-API-UO-Target) · [UO.TargetID](IT-API-UO-TargetID) · [UO.Targeting](IT-API-UO-Targeting) · [UO.TargetPresent](IT-API-UO-TargetPresent) · [UO.TargetToObject](IT-API-UO-TargetToObject) · [UO.TargetToTile](IT-API-UO-TargetToTile) · [UO.TargetToXYZ](IT-API-UO-TargetToXYZ) · [UO.TargetByResource](IT-API-UO-TargetByResource) · [UO.LastTarget](IT-API-UO-LastTarget) · [UO.LastTargetX](IT-API-UO-LastTargetX) · [UO.LastTargetY](IT-API-UO-LastTargetY) · [UO.LastTile](IT-API-UO-LastTile) · [UO.TicksTarget](IT-API-UO-TicksTarget)

### Waiting / Annulla

[UO.WaitTarget](IT-API-UO-WaitTarget) · [UO.WaitTargetObject](IT-API-UO-WaitTargetObject) · [UO.WaitTargetType](IT-API-UO-WaitTargetType) · [UO.WaitTargetObjectType](IT-API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](IT-API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](IT-API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](IT-API-UO-WaitTargetSelf) · [UO.WaitTargetGround](IT-API-UO-WaitTargetGround) · [UO.WaitTargetLast](IT-API-UO-WaitTargetLast) · [UO.WaitForTarget](IT-API-UO-WaitForTarget) · [UO.IsWaitTargetActive](IT-API-UO-IsWaitTargetActive) · [UO.CancelTarget](IT-API-UO-CancelTarget) · [UO.CancelWaitTarget](IT-API-UO-CancelWaitTarget)

### Cliente Target Risposta

[UO.ClientRequestObjectTarget](IT-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](IT-API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](IT-API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](IT-API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](IT-API-UO-WaitForClientTargetResponse)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.WaitTargetObject

[Parametri, risultato e tutti gli scenari](IT-API-UO-WaitTargetObject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Parametri, risultato e tutti gli scenari](IT-API-UO-TargetToXYZ)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
