# Boats

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Управление движением и остановкой лодки; доступность команды определяется текущей лодкой и сервером.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| MoveBoat | [UO.MoveBoat](API-UO-MoveBoat) |
| StopBoat | [UO.StopBoat](API-UO-StopBoat) |


<a id="все-команды-темы"></a>
## Все команды темы


### Boat Control


[UO.MoveBoat](API-UO-MoveBoat) · [UO.StopBoat](API-UO-StopBoat)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.MoveBoat

[Полная карточка: параметры, возврат и разбор](API-UO-MoveBoat)

```vb
SUB Main()
    UO.MoveBoat(0, 0)
END SUB
```

### UO.StopBoat

[Полная карточка: параметры, возврат и разбор](API-UO-StopBoat)

```vb
SUB Main()
    UO.StopBoat()
END SUB
```
