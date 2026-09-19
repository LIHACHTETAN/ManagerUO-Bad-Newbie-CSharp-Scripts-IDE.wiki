# Targeting

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Ручной ответ курсором цели и заранее установленный ответ WaitTarget. Установка ожидаемой цели и выполнение действия — отдельные операции.

## Разделы


| Тема | Команды и пояснения |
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
## Все команды темы


### Targets


[UO.Target](API-UO-Target) · [UO.TargetID](API-UO-TargetID) · [UO.Targeting](API-UO-Targeting) · [UO.TargetPresent](API-UO-TargetPresent) · [UO.TargetToObject](API-UO-TargetToObject) · [UO.TargetToTile](API-UO-TargetToTile) · [UO.TargetToXYZ](API-UO-TargetToXYZ) · [UO.TargetByResource](API-UO-TargetByResource) · [UO.LastTarget](API-UO-LastTarget) · [UO.LastTargetX](API-UO-LastTargetX) · [UO.LastTargetY](API-UO-LastTargetY) · [UO.LastTile](API-UO-LastTile) · [UO.TicksTarget](API-UO-TicksTarget)


### Waiting / Cancel


[UO.WaitTarget](API-UO-WaitTarget) · [UO.WaitTargetObject](API-UO-WaitTargetObject) · [UO.WaitTargetType](API-UO-WaitTargetType) · [UO.WaitTargetObjectType](API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](API-UO-WaitTargetSelf) · [UO.WaitTargetGround](API-UO-WaitTargetGround) · [UO.WaitTargetLast](API-UO-WaitTargetLast) · [UO.WaitForTarget](API-UO-WaitForTarget) · [UO.IsWaitTargetActive](API-UO-IsWaitTargetActive) · [UO.CancelTarget](API-UO-CancelTarget) · [UO.CancelWaitTarget](API-UO-CancelWaitTarget)


### Client Target Response


[UO.ClientRequestObjectTarget](API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](API-UO-WaitForClientTargetResponse)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.WaitTargetObject

[Полная карточка: параметры, возврат и разбор](API-UO-WaitTargetObject)

```vb
SUB Main()
    # id="self" — serial своего персонажа. CancelWaitTarget убирает ранее подготовленные ответы.
    # UseSkill запрашивает навык; его серверный прицел получает подготовленную цель.

    UO.CancelWaitTarget()
    UO.WaitTargetObject('self')
    UO.UseSkill('Anatomy')
END SUB
```

### UO.TargetToXYZ

[Полная карточка: параметры, возврат и разбор](API-UO-TargetToXYZ)

```vb
SUB Main()
    # Параметры задают пример реальной точки: замените координаты и graphic нужными значениями.
    # В очередь будущих прицелов ничего не добавляется.

    IF UO.TargetPresent() THEN
        UO.TargetToXYZ(1445, 1690, 0)
    END IF
END SUB
```
