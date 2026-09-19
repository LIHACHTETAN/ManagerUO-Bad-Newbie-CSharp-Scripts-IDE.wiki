# World & Geometry

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Координаты, расстояния, линия видимости, проходимость и данные карты. Получение маршрута описано отдельно в Movement.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| X / Y / Z | [UO.GetX](API-UO-GetX) · [UO.GetY](API-UO-GetY) · [UO.GetZ](API-UO-GetZ) |
| Distance | [UO.GetDistance](API-UO-GetDistance) · [UO.Dist](API-UO-Dist) |
| LOS | [UO.CheckLOS](API-UO-CheckLOS) · [UO.LOSOptions](API-UO-LOSOptions) |
| World Number | [UO.WorldNum](API-UO-WorldNum) |
| World Cells | [UO.GetWorldCell](API-UO-GetWorldCell) · [UO.GetWorldTilesArray](API-UO-GetWorldTilesArray) |
| Passability | [UO.IsWorldCellPassable](API-UO-IsWorldCellPassable) · [UO.GetNextStepZ](API-UO-GetNextStepZ) |
| Surface Z | [UO.GetSurfaceZ](API-UO-GetSurfaceZ) |
| Map Cells | [UO.GetMapCell](API-UO-GetMapCell) |
| Land Tiles | [UO.GetLandTileAt](API-UO-GetLandTileAt) · [UO.GetLandTileData](API-UO-GetLandTileData) · [UO.GetLandTilesArray](API-UO-GetLandTilesArray) · [UO.GetLandTilesArrayEx](API-UO-GetLandTilesArrayEx) |
| Static Tiles | [UO.GetStaticTileAt](API-UO-GetStaticTileAt) · [UO.GetStaticTileData](API-UO-GetStaticTileData) · [UO.GetStaticTiles](API-UO-GetStaticTiles) · [UO.GetStaticTilesArray](API-UO-GetStaticTilesArray) · [UO.GetStaticTilesArrayEx](API-UO-GetStaticTilesArrayEx) |
| Tile Flags | [UO.GetTileFlags](API-UO-GetTileFlags) · [UO.ConvertIntegerToFlags](API-UO-ConvertIntegerToFlags) |
| Tile Height | [UO.GetTileHeight](API-UO-GetTileHeight) |
| Tile Layer | [UO.GetTileLayer](API-UO-GetTileLayer) |
| Tile Name | [UO.GetTileName](API-UO-GetTileName) |
| Water Tiles | [UO.IsWaterTile](API-UO-IsWaterTile) |
| Tree Tiles | [UO.IsTreeTile](API-UO-IsTreeTile) |
| Mine Tiles | [UO.IsMineTile](API-UO-IsMineTile) |


<a id="все-команды-темы"></a>
## Все команды темы


### X / Y / Z


[UO.X](API-UO-X) · [UO.Y](API-UO-Y) · [UO.Z](API-UO-Z) · [UO.GetX](API-UO-GetX) · [UO.GetY](API-UO-GetY) · [UO.GetZ](API-UO-GetZ)


### Distance


[UO.Dist](API-UO-Dist) · [UO.GetDistance](API-UO-GetDistance)


### LOS


[UO.CheckLOS](API-UO-CheckLOS) · [UO.LOSOptions](API-UO-LOSOptions)


### World Number


[UO.WorldNum](API-UO-WorldNum) · [UO.GetWorldNum](API-UO-GetWorldNum)


### World Cells / Passability


[UO.GetWorldCell](API-UO-GetWorldCell) · [UO.GetMapCell](API-UO-GetMapCell) · [UO.IsWorldCellPassable](API-UO-IsWorldCellPassable) · [UO.GetSurfaceZ](API-UO-GetSurfaceZ) · [UO.GetNextStepZ](API-UO-GetNextStepZ) · [UO.GetWorldTilesArray](API-UO-GetWorldTilesArray)


### Land Tiles


[UO.GetLandscapeTile](API-UO-GetLandscapeTile) · [UO.GetLandTileAt](API-UO-GetLandTileAt) · [UO.GetLandTileData](API-UO-GetLandTileData) · [UO.GetLandTilesArray](API-UO-GetLandTilesArray) · [UO.GetLandTilesArrayEx](API-UO-GetLandTilesArrayEx)


### Static Tiles


[UO.GetStaticArt](API-UO-GetStaticArt) · [UO.GetStaticTileAt](API-UO-GetStaticTileAt) · [UO.GetStaticTileData](API-UO-GetStaticTileData) · [UO.GetStaticTiles](API-UO-GetStaticTiles) · [UO.GetStaticTilesArray](API-UO-GetStaticTilesArray) · [UO.GetStaticTilesArrayEx](API-UO-GetStaticTilesArrayEx) · [UO.ReadStaticsXY](API-UO-ReadStaticsXY) · [UO.PrivateGetTile](API-UO-PrivateGetTile) · [UO.GetTileXYM](API-UO-GetTileXYM) · [UO.GetLayerCount](API-UO-GetLayerCount)


### Tile Properties


[UO.GetTileFlags](API-UO-GetTileFlags) · [UO.GetTileHeight](API-UO-GetTileHeight) · [UO.GetTileLayer](API-UO-GetTileLayer) · [UO.GetTileName](API-UO-GetTileName) · [UO.IsWaterTile](API-UO-IsWaterTile) · [UO.IsTreeTile](API-UO-IsTreeTile) · [UO.IsMineTile](API-UO-IsMineTile) · [UO.ConvertIntegerToFlags](API-UO-ConvertIntegerToFlags)


### Client Statics


[UO.AddUserStatic](API-UO-AddUserStatic) · [UO.ClearUserStatics](API-UO-ClearUserStatics) · [UO.GetUserStatic](API-UO-GetUserStatic) · [UO.GetUserStatics](API-UO-GetUserStatics) · [UO.RemoveUserStatic](API-UO-RemoveUserStatic) · [UO.UserStaticExists](API-UO-UserStaticExists)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.GetDistance

[Полная карточка: параметры, возврат и разбор](API-UO-GetDistance)

```vb
SUB Main()
    # target — serial, не type. Проверка Exists не позволяет принять ноль неизвестного объекта за
    # близкую цель.
    # distance<=2 проверяет дальность по X/Y. Видимость и проходимость проверяются отдельно.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

### UO.IsWorldCellPassable

[Полная карточка: параметры, возврат и разбор](API-UO-IsWorldCellPassable)

```vb
SUB Main()
    # x/y/z — исходная позиция, x+1/y — соседняя клетка, шестой параметр z — запасной Z, последний —
    # текущая карта. result[0] проверяется до использования result[1].

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum())
    IF result[0] = TRUE THEN
        UO.Print('Passable, Z=' + CStr(result[1]))
    ELSE
        UO.Print('Blocked')
    END IF
END SUB
```
