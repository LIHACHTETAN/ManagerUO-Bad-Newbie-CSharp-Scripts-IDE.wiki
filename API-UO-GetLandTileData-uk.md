# UO.GetLandTileData

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає розширений довідковий запис землі із tiledata.

## Точний синтаксис

```text
UO.GetLandTileData(Tile:Any) -> Any
```

## Параметри

- `Tile` — Graphic/type запису, не serial і не індекс всередині клітини. Таблиця землі обрана самим ім'ям команди.

## Повертає

Array із 7 полів для допустимого graphic. Всі поля Integer, крім name (String):

- `[0] graphic` - graphic/type запису.
- `[1] flags` - молодші 32 біт прапори.
- `[2] name` - назва з tiledata (String).
- `[3] texId` - ID текстури землі.
- `[4] wet` - 1 якщо встановлений wet, інакше 0.
- `[5] impassable` - 1 якщо impassable, інакше 0.
- `[6] noDiagonal` - 1 якщо noDiagonal, інакше 0.

Для неприпустимого graphic довідкових властивостей немає: повертається короткий масив `[переданный graphic, 0, ""]`. Перевіряйте повну довжину перед читанням властивостей. Це не Pascal record і не список об'єктів.

## Поведінка

- Команда читає tiledata та не вимагає предмета з цим graphic у світі. Прапори описують ресурс; результат не замінює повноцінну перевірку маршруту.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає розширений довідковий запис землі із tiledata. Команда читає tiledata та не вимагає предмета з цим graphic у світі. Прапори описують ресурс; результат не замінює повноцінну перевірку маршруту.

```csharp
case "getlandtiledata":
                    return BuildTileData(0, Arg(0));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. BuildTileData

Метод `BuildTileData` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `BuildTileData`.

#### 3. BuildTileData

Метод `BuildTileData` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `BuildTileData`.

#### 4. BuildTileData

Метод `BuildTileData` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. У цій стадії викликаються `GetTileFlags`, `GetTileDataName`, `GetTileDataProperties`.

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

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `BuildTileData`.

#### 5. GetTileFlags

Метод `GetTileFlags` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetTileFlags`.

#### 6. GetTileDataName

Метод `GetTileDataName` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetTileDataName`.

#### 7. GetTileDataProperties

Метод `GetTileDataProperties` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetTileDataProperties`.

Підсумок зовнішньої команди: Array із 7 полів для допустимого graphic. Всі поля Integer, крім name (String):

- `[0] graphic` - graphic/type запису.
- `[1] flags` - молодші 32 біт прапори.
- `[2] name` - назва з tiledata (String).
- `[3] texId` - ID текстури землі.
- `[4] wet` - 1 якщо встановлений wet, інакше 0.
- `[5] impassable` - 1 якщо impassable, інакше 0.
- `[6] noDiagonal` - 1 якщо noDiagonal, інакше 0.

Для неприпустимого graphic довідкових властивостей немає: повертається короткий масив `[переданный graphic, 0, ""]`. Перевіряйте повну довжину перед читанням властивостей. Це не Pascal record і не список об'єктів.


## Приклади

### Прочитати ім'я запису

```vb
# Прочитати ім'я запису
#
# Читає розширений довідковий запис землі із tiledata.
#
# Array із 7 полів для допустимого graphic. Всі поля Integer, крім name (String):
#
# - `[0] graphic` - graphic/type запису.
# - `[1] flags` - молодші 32 біт прапори.
# - `[2] name` - назва з tiledata (String).
# - `[3] texId` - ID текстури землі.
# - `[4] wet` - 1 якщо встановлений wet, інакше 0.
# - `[5] impassable` - 1 якщо impassable, інакше 0.
# - `[6] noDiagonal` - 1 якщо noDiagonal, інакше 0.
#
# Для неприпустимого graphic довідкових властивостей немає: повертається короткий масив
# `[переданный graphic, 0, ""]`. Перевіряйте повну довжину перед читанням властивостей. Це не
# Pascal record і не список об'єктів.

SUB Main()
    # Tile — цифровий graphic вибраної таблиці.
    # data[2] містить ім'я. Перевірка довжини відокремлює повноцінний запис від короткого запису
    # неприпустимого graphic.

    # Tile — цифровий graphic вибраної таблиці.
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        UO.Print(data[2])
    ELSE
        UO.Print('Tiledata entry is unavailable')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Tile — цифровий graphic вибраної таблиці.
- data[2] містить ім'я. Перевірка довжини відокремлює повноцінний запис від короткого запису неприпустимого graphic.

### Перевірити окремий логічний прапор

```vb
# Перевірити окремий логічний прапор
#
# Читає розширений довідковий запис землі із tiledata.
#
# Array із 7 полів для допустимого graphic. Всі поля Integer, крім name (String):
#
# - `[0] graphic` - graphic/type запису.
# - `[1] flags` - молодші 32 біт прапори.
# - `[2] name` - назва з tiledata (String).
# - `[3] texId` - ID текстури землі.
# - `[4] wet` - 1 якщо встановлений wet, інакше 0.
# - `[5] impassable` - 1 якщо impassable, інакше 0.
# - `[6] noDiagonal` - 1 якщо noDiagonal, інакше 0.
#
# Для неприпустимого graphic довідкових властивостей немає: повертається короткий масив
# `[переданный graphic, 0, ""]`. Перевіряйте повну довжину перед читанням властивостей. Це не
# Pascal record і не список об'єктів.

SUB Main()
    # data[5] — окреме поле impassable: 1=true, 0=false.
    # Ця перевірка не враховує інші об'єкти у клітині чи здібності персонажа.

    # data[5] — окреме поле impassable: 1=true, 0=false.
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        IF data[5] THEN
            UO.Print('Impassable flag is set')
        ELSE
            UO.Print('Impassable flag is not set')
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- data[5] — окреме поле impassable: 1=true, 0=false.
- Ця перевірка не враховує інші об'єкти у клітині чи здібності персонажа.

### Вивести graphic та загальну маску прапорів

```vb
# Вивести graphic та загальну маску прапорів
#
# Читає розширений довідковий запис землі із tiledata.
#
# Array із 7 полів для допустимого graphic. Всі поля Integer, крім name (String):
#
# - `[0] graphic` - graphic/type запису.
# - `[1] flags` - молодші 32 біт прапори.
# - `[2] name` - назва з tiledata (String).
# - `[3] texId` - ID текстури землі.
# - `[4] wet` - 1 якщо встановлений wet, інакше 0.
# - `[5] impassable` - 1 якщо impassable, інакше 0.
# - `[6] noDiagonal` - 1 якщо noDiagonal, інакше 0.
#
# Для неприпустимого graphic довідкових властивостей немає: повертається короткий масив
# `[переданный graphic, 0, ""]`. Перевіряйте повну довжину перед читанням властивостей. Це не
# Pascal record і не список об'єктів.

SUB Main()
    # data[0] повторює переданий graphic, data[1] — загальна маска прапорів.
    # Маска може містити одночасно кілька бітів; її чисельне значення перестав бути serial.

    # data[0] повторює переданий graphic, data[1] — загальна маска прапорів.
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        UO.Print('Graphic: ' + CStr(data[0]))
        UO.Print('Flags: ' + CStr(data[1]))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- data[0] повторює переданий graphic, data[1] — загальна маска прапорів.
- Маска може містити одночасно кілька бітів; її чисельне значення перестав бути serial.

---

[ru](API-UO-GetLandTileData) · [en](API-UO-GetLandTileData-en) · [uk](API-UO-GetLandTileData-uk) · [de](API-UO-GetLandTileData-de) · [fr](API-UO-GetLandTileData-fr) · [it](API-UO-GetLandTileData-it) · [es](API-UO-GetLandTileData-es) · [zh-tw](API-UO-GetLandTileData-zh-tw) · [ja](API-UO-GetLandTileData-ja) · [ko](API-UO-GetLandTileData-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
