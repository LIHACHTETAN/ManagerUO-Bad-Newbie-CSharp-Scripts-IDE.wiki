[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Ручна відповідь курсором мети та заздалегідь встановлена ​​відповідь WaitTarget. Встановлення очікуваної мети та виконання дії – окремі операції.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Target | [UO.Target](API-UO-Target) |
| TargetID | [UO.TargetID](API-UO-TargetID) |
| TargetToObject | [UO.TargetToObject](API-UO-TargetToObject) |
| TargetToTile | [UO.TargetToTile](API-UO-TargetToTile) |
| TargetToXYZ | [UO.TargetToXYZ](API-UO-TargetToXYZ) |
| TargetByResource | [UO.TargetByResource](API-UO-TargetByResource) |
| WaitTarget | [UO.WaitTarget](API-UO-WaitTarget) |
| WaitTargetObject | [UO.WaitTargetObject](API-UO-WaitTargetObject) |
| WaitTargetType | [UO.WaitTargetType](API-UO-WaitTargetType) |
| WaitTargetTile | [UO.WaitTargetTile](API-UO-WaitTargetTile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](API-UO-WaitTargetXYZ) |
| WaitTargetSelf | [UO.WaitTargetSelf](API-UO-WaitTargetSelf) |
| LastTarget | [UO.LastTarget](API-UO-LastTarget) |
| CancelTarget | [UO.CancelTarget](API-UO-CancelTarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](API-UO-ClientRequestTileTarget) · [UO.WaitForClientTargetResponse](API-UO-WaitForClientTargetResponse) · [UO.ClientTargetResponse](API-UO-ClientTargetResponse) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Цілі

[UO.Target](API-UO-Target) · [UO.TargetID](API-UO-TargetID) · [UO.Targeting](API-UO-Targeting) · [UO.TargetPresent](API-UO-TargetPresent) · [UO.TargetToObject](API-UO-TargetToObject) · [UO.TargetToTile](API-UO-TargetToTile) · [UO.TargetToXYZ](API-UO-TargetToXYZ) · [UO.TargetByResource](API-UO-TargetByResource) · [UO.LastTarget](API-UO-LastTarget) · [UO.LastTargetX](API-UO-LastTargetX) · [UO.LastTargetY](API-UO-LastTargetY) · [UO.LastTile](API-UO-LastTile) · [UO.TicksTarget](API-UO-TicksTarget)

### Waiting / Скасувати

[UO.WaitTarget](API-UO-WaitTarget) · [UO.WaitTargetObject](API-UO-WaitTargetObject) · [UO.WaitTargetType](API-UO-WaitTargetType) · [UO.WaitTargetObjectType](API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](API-UO-WaitTargetSelf) · [UO.WaitTargetGround](API-UO-WaitTargetGround) · [UO.WaitTargetLast](API-UO-WaitTargetLast) · [UO.WaitForTarget](API-UO-WaitForTarget) · [UO.IsWaitTargetActive](API-UO-IsWaitTargetActive) · [UO.CancelTarget](API-UO-CancelTarget) · [UO.CancelWaitTarget](API-UO-CancelWaitTarget)

### Відповідь клієнта Target

[UO.ClientRequestObjectTarget](API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](API-UO-WaitForClientTargetResponse)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.WaitTargetObject

[Параметри, результат та всі сценарії](API-UO-WaitTargetObject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Параметри, результат та всі сценарії](API-UO-TargetToXYZ)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
