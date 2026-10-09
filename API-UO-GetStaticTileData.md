# UO.GetStaticTileData

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает расширенную справочную запись static graphic из tiledata.

## Точный синтаксис

```text
UO.GetStaticTileData(Tile:Any) -> Any
```

## Параметры

- `Tile` — Graphic/type записи, не serial и не индекс внутри клетки. Таблица статики выбрана самим именем команды.

## Возвращает

Array из 17 полей для допустимого graphic. Все поля Integer, кроме name (String):

- `[0] graphic` — graphic/type записи.
- `[1] flags` — младшие 32 бита флагов.
- `[2] name` — название из tiledata (String).
- `[3] weight` — вес из tiledata.
- `[4] layer` — номер слоя экипировки.
- `[5] count` — поле Count из tiledata, не количество предметов в мире.
- `[6] animId` — ID анимации.
- `[7] hue` — hue из tiledata.
- `[8] lightIndex` — индекс источника света.
- `[9] height` — высота graphic, не мировая Z.
- `[10] wet` — 1 если установлен wet, иначе 0.
- `[11] impassable` — 1 если impassable, иначе 0.
- `[12] surface` — 1 если surface, иначе 0.
- `[13] foliage` — 1 если foliage, иначе 0.
- `[14] door` — 1 если door, иначе 0.
- `[15] wall` — 1 если wall, иначе 0.
- `[16] container` — 1 если container, иначе 0.

Для недопустимого graphic справочные свойства отсутствуют: возвращается короткий массив `[переданный graphic, 0, ""]`. Проверяйте полную длину перед чтением свойств. Это не Pascal record и не список объектов.

## Поведение

- Команда читает tiledata и не требует предмета с этим graphic в мире. Флаги описывают ресурс; результат не заменяет полноценную проверку маршрута.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает расширенную справочную запись static graphic из tiledata. Команда читает tiledata и не требует предмета с этим graphic в мире. Флаги описывают ресурс; результат не заменяет полноценную проверку маршрута.

```csharp
case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. BuildTileData

Метод `BuildTileData` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `BuildTileData`.

#### 3. BuildTileData

Метод `BuildTileData` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `BuildTileData`.

#### 4. BuildTileData

Метод `BuildTileData` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetTileFlags`, `GetTileDataName`, `GetTileDataProperties`.

```csharp
private InjectionValue BuildTileData(int group, int tileId)
        {
            // Preserve the old [graphic, flags] indexes and append richer data.
            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].
            // Static: [graphic, flags, name, weight, layer, count, animId, hue,
            //          lightIndex, height, wet, impassable, surface, foliage,
            //          door, wall, container].
            var values = new List<InjectionValue>
            {
                new InjectionValue(tileId),
                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),
                new InjectionValue(bridge.GetTileDataName(group, tileId))
            };
            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));
            return new InjectionValue(values.ToArray());
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `BuildTileData`.

#### 5. GetTileFlags

Метод `GetTileFlags` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetTileFlags`.

#### 6. GetTileDataName

Метод `GetTileDataName` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;
            return string.Empty;
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetTileDataName`.

#### 7. GetTileDataProperties

Метод `GetTileDataProperties` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];
                return new[]
                {
                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,
                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,
                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0
                };
            }
            return Array.Empty<int>();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetTileDataProperties`.

Итог внешней команды: Array из 17 полей для допустимого graphic. Все поля Integer, кроме name (String):

- `[0] graphic` — graphic/type записи.
- `[1] flags` — младшие 32 бита флагов.
- `[2] name` — название из tiledata (String).
- `[3] weight` — вес из tiledata.
- `[4] layer` — номер слоя экипировки.
- `[5] count` — поле Count из tiledata, не количество предметов в мире.
- `[6] animId` — ID анимации.
- `[7] hue` — hue из tiledata.
- `[8] lightIndex` — индекс источника света.
- `[9] height` — высота graphic, не мировая Z.
- `[10] wet` — 1 если установлен wet, иначе 0.
- `[11] impassable` — 1 если impassable, иначе 0.
- `[12] surface` — 1 если surface, иначе 0.
- `[13] foliage` — 1 если foliage, иначе 0.
- `[14] door` — 1 если door, иначе 0.
- `[15] wall` — 1 если wall, иначе 0.
- `[16] container` — 1 если container, иначе 0.

Для недопустимого graphic справочные свойства отсутствуют: возвращается короткий массив `[переданный graphic, 0, ""]`. Проверяйте полную длину перед чтением свойств. Это не Pascal record и не список объектов.


## Примеры

### Прочитать имя записи

```vb
# Прочитать имя записи
#
# Читает расширенную справочную запись static graphic из tiledata.
#
# Array из 17 полей для допустимого graphic. Все поля Integer, кроме name (String):
#
# - `[0] graphic` — graphic/type записи.
# - `[1] flags` — младшие 32 бита флагов.
# - `[2] name` — название из tiledata (String).
# - `[3] weight` — вес из tiledata.
# - `[4] layer` — номер слоя экипировки.
# - `[5] count` — поле Count из tiledata, не количество предметов в мире.
# - `[6] animId` — ID анимации.
# - `[7] hue` — hue из tiledata.
# - `[8] lightIndex` — индекс источника света.
# - `[9] height` — высота graphic, не мировая Z.
# - `[10] wet` — 1 если установлен wet, иначе 0.
# - `[11] impassable` — 1 если impassable, иначе 0.
# - `[12] surface` — 1 если surface, иначе 0.
# - `[13] foliage` — 1 если foliage, иначе 0.
# - `[14] door` — 1 если door, иначе 0.
# - `[15] wall` — 1 если wall, иначе 0.
# - `[16] container` — 1 если container, иначе 0.
#
# Для недопустимого graphic справочные свойства отсутствуют: возвращается короткий массив
# `[переданный graphic, 0, ""]`. Проверяйте полную длину перед чтением свойств. Это не Pascal
# record и не список объектов.

SUB Main()
    # Tile — числовой graphic выбранной таблицы.
    # data[2] содержит имя. Проверка длины отделяет полноценную запись от короткой записи
    # недопустимого graphic.

    # Tile — числовой graphic выбранной таблицы.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print(data[2])
    ELSE
        UO.Print('Tiledata entry is unavailable')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Tile — числовой graphic выбранной таблицы.
- data[2] содержит имя. Проверка длины отделяет полноценную запись от короткой записи недопустимого graphic.

### Проверить отдельный логический флаг

```vb
# Проверить отдельный логический флаг
#
# Читает расширенную справочную запись static graphic из tiledata.
#
# Array из 17 полей для допустимого graphic. Все поля Integer, кроме name (String):
#
# - `[0] graphic` — graphic/type записи.
# - `[1] flags` — младшие 32 бита флагов.
# - `[2] name` — название из tiledata (String).
# - `[3] weight` — вес из tiledata.
# - `[4] layer` — номер слоя экипировки.
# - `[5] count` — поле Count из tiledata, не количество предметов в мире.
# - `[6] animId` — ID анимации.
# - `[7] hue` — hue из tiledata.
# - `[8] lightIndex` — индекс источника света.
# - `[9] height` — высота graphic, не мировая Z.
# - `[10] wet` — 1 если установлен wet, иначе 0.
# - `[11] impassable` — 1 если impassable, иначе 0.
# - `[12] surface` — 1 если surface, иначе 0.
# - `[13] foliage` — 1 если foliage, иначе 0.
# - `[14] door` — 1 если door, иначе 0.
# - `[15] wall` — 1 если wall, иначе 0.
# - `[16] container` — 1 если container, иначе 0.
#
# Для недопустимого graphic справочные свойства отсутствуют: возвращается короткий массив
# `[переданный graphic, 0, ""]`. Проверяйте полную длину перед чтением свойств. Это не Pascal
# record и не список объектов.

SUB Main()
    # data[11] — отдельное поле impassable: 1=true, 0=false.
    # Эта проверка не учитывает другие объекты в клетке или способности персонажа.

    # data[11] — отдельное поле impassable: 1=true, 0=false.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        IF data[11] THEN
            UO.Print('Impassable flag is set')
        ELSE
            UO.Print('Impassable flag is not set')
        END IF
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- data[11] — отдельное поле impassable: 1=true, 0=false.
- Эта проверка не учитывает другие объекты в клетке или способности персонажа.

### Вывести graphic и общую маску флагов

```vb
# Вывести graphic и общую маску флагов
#
# Читает расширенную справочную запись static graphic из tiledata.
#
# Array из 17 полей для допустимого graphic. Все поля Integer, кроме name (String):
#
# - `[0] graphic` — graphic/type записи.
# - `[1] flags` — младшие 32 бита флагов.
# - `[2] name` — название из tiledata (String).
# - `[3] weight` — вес из tiledata.
# - `[4] layer` — номер слоя экипировки.
# - `[5] count` — поле Count из tiledata, не количество предметов в мире.
# - `[6] animId` — ID анимации.
# - `[7] hue` — hue из tiledata.
# - `[8] lightIndex` — индекс источника света.
# - `[9] height` — высота graphic, не мировая Z.
# - `[10] wet` — 1 если установлен wet, иначе 0.
# - `[11] impassable` — 1 если impassable, иначе 0.
# - `[12] surface` — 1 если surface, иначе 0.
# - `[13] foliage` — 1 если foliage, иначе 0.
# - `[14] door` — 1 если door, иначе 0.
# - `[15] wall` — 1 если wall, иначе 0.
# - `[16] container` — 1 если container, иначе 0.
#
# Для недопустимого graphic справочные свойства отсутствуют: возвращается короткий массив
# `[переданный graphic, 0, ""]`. Проверяйте полную длину перед чтением свойств. Это не Pascal
# record и не список объектов.

SUB Main()
    # data[0] повторяет переданный graphic, data[1] — общая маска флагов.
    # Маска может содержать одновременно несколько битов; её численное значение не является serial.

    # data[0] повторяет переданный graphic, data[1] — общая маска флагов.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print('Graphic: ' + CStr(data[0]))
        UO.Print('Flags: ' + CStr(data[1]))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- data[0] повторяет переданный graphic, data[1] — общая маска флагов.
- Маска может содержать одновременно несколько битов; её численное значение не является serial.

---

[ru](API-UO-GetStaticTileData) · [en](API-UO-GetStaticTileData-en) · [uk](API-UO-GetStaticTileData-uk) · [de](API-UO-GetStaticTileData-de) · [fr](API-UO-GetStaticTileData-fr) · [it](API-UO-GetStaticTileData-it) · [es](API-UO-GetStaticTileData-es) · [zh-tw](API-UO-GetStaticTileData-zh-tw) · [ja](API-UO-GetStaticTileData-ja) · [ko](API-UO-GetStaticTileData-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
