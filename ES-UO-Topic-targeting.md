[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Respuesta manual con cursor de destino y respuesta preestablecida WaitTarget. Establecer una meta esperada y realizar una acción son operaciones separadas.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Target | [UO.Target](ES-API-UO-Target) |
| TargetID | [UO.TargetID](ES-API-UO-TargetID) |
| TargetToObject | [UO.TargetToObject](ES-API-UO-TargetToObject) |
| TargetToTile | [UO.TargetToTile](ES-API-UO-TargetToTile) |
| TargetToXYZ | [UO.TargetToXYZ](ES-API-UO-TargetToXYZ) |
| TargetByResource | [UO.TargetByResource](ES-API-UO-TargetByResource) |
| WaitTarget | [UO.WaitTarget](ES-API-UO-WaitTarget) |
| WaitTargetObject | [UO.WaitTargetObject](ES-API-UO-WaitTargetObject) |
| WaitTargetType | [UO.WaitTargetType](ES-API-UO-WaitTargetType) |
| WaitTargetTile | [UO.WaitTargetTile](ES-API-UO-WaitTargetTile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](ES-API-UO-WaitTargetXYZ) |
| WaitTargetSelf | [UO.WaitTargetSelf](ES-API-UO-WaitTargetSelf) |
| LastTarget | [UO.LastTarget](ES-API-UO-LastTarget) |
| CancelTarget | [UO.CancelTarget](ES-API-UO-CancelTarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](ES-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](ES-API-UO-ClientRequestTileTarget) · [UO.WaitForClientTargetResponse](ES-API-UO-WaitForClientTargetResponse) · [UO.ClientTargetResponse](ES-API-UO-ClientTargetResponse) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Objetivos

[UO.Target](ES-API-UO-Target) · [UO.TargetID](ES-API-UO-TargetID) · [UO.Targeting](ES-API-UO-Targeting) · [UO.TargetPresent](ES-API-UO-TargetPresent) · [UO.TargetToObject](ES-API-UO-TargetToObject) · [UO.TargetToTile](ES-API-UO-TargetToTile) · [UO.TargetToXYZ](ES-API-UO-TargetToXYZ) · [UO.TargetByResource](ES-API-UO-TargetByResource) · [UO.LastTarget](ES-API-UO-LastTarget) · [UO.LastTargetX](ES-API-UO-LastTargetX) · [UO.LastTargetY](ES-API-UO-LastTargetY) · [UO.LastTile](ES-API-UO-LastTile) · [UO.TicksTarget](ES-API-UO-TicksTarget)

### Waiting / Cancelar

[UO.WaitTarget](ES-API-UO-WaitTarget) · [UO.WaitTargetObject](ES-API-UO-WaitTargetObject) · [UO.WaitTargetType](ES-API-UO-WaitTargetType) · [UO.WaitTargetObjectType](ES-API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](ES-API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](ES-API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](ES-API-UO-WaitTargetSelf) · [UO.WaitTargetGround](ES-API-UO-WaitTargetGround) · [UO.WaitTargetLast](ES-API-UO-WaitTargetLast) · [UO.WaitForTarget](ES-API-UO-WaitForTarget) · [UO.IsWaitTargetActive](ES-API-UO-IsWaitTargetActive) · [UO.CancelTarget](ES-API-UO-CancelTarget) · [UO.CancelWaitTarget](ES-API-UO-CancelWaitTarget)

### Cliente Target Respuesta

[UO.ClientRequestObjectTarget](ES-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](ES-API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](ES-API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](ES-API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](ES-API-UO-WaitForClientTargetResponse)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.WaitTargetObject

[Parámetros, resultado y todos los escenarios](ES-API-UO-WaitTargetObject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Parámetros, resultado y todos los escenarios](ES-API-UO-TargetToXYZ)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
