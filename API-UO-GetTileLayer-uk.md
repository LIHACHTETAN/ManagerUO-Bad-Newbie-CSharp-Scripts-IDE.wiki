# UO.GetTileLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає номер шару екіпірування із запису tiledata.

## Точний синтаксис

```text
UO.GetTileLayer(group:Any, tileId:Any) -> Integer
```

## Параметри

- `group` — 0 - таблиця землі (land); 1 - таблиця статичних graphic. Реалізація вважає будь-яке ненульове group другою таблицею; Використовуйте 0 або 1.
- `tileId` — Graphic/type записи у tiledata, звичайно ціле 0…65535. Це не предмет serial і не індекс статики всередині клітини.

## Повертає

Integer — номер шару екіпіровки graphic: наприклад, 1=Rhand, 2=Lhand, 21=Backpack. Для землі, що відсутній запис або нульовий шар повертається 0. Це не порядок статики у клітці, не поверх і не Z.

## Поведінка

- Ця команда читає довідковий запис graphic; координати світу непотрібні. group=0 та group=1 вибирають різні таблиці навіть за однакового tileId.
- Властивість читається з даних graphic, а чи не з поточного стану конкретного предмета.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetTileLayer

Читає номер шару екіпірування із запису tiledata. У цій стадії викликаються `GetTileDataProperties`. Ця команда читає довідковий запис graphic; координати світу непотрібні. group=0 та group=1 вибирають різні таблиці навіть за однакового tileId. Властивість читається з даних graphic, а чи не з поточного стану конкретного предмета.

```csharp
public int GetTileLayer(InjectionValue group, InjectionValue tileId)
        {
            int tileGroup = NumberConversions.ToInt(group);
            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();
            return tileGroup == 0 || properties.Length < 2 ? 0 : properties[1];
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetTileLayer`.

#### 2. GetTileDataProperties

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

Підсумок зовнішньої команди: Integer — номер шару екіпіровки graphic: наприклад, 1=Rhand, 2=Lhand, 21=Backpack. Для землі, що відсутній запис або нульовий шар повертається 0. Це не порядок статики у клітці, не поверх і не Z.


## Приклади

### Прочитати властивість відомого static graphic

```vb
# Прочитати властивість відомого static graphic
#
# Читає номер шару екіпірування із запису tiledata.
#
# Integer — номер шару екіпіровки graphic: наприклад, 1=Rhand, 2=Lhand, 21=Backpack. Для землі,
# що відсутній запис або нульовий шар повертається 0. Це не порядок статики у клітці, не поверх
# і не Z.

SUB Main()
    # group=1 вибирає static tiledata; tileId = 0x0CCA - graphic дерева.
    # value містить результат, описаний у розділі "Повертає"; його сенс не збігається із serial.

    # group=1 вибирає static tiledata; tileId = 0x0CCA - graphic дерева.
    VAR value = UO.GetTileLayer(1, 0x0CCA)
    IF value = 1 THEN
        UO.Print('Right-hand graphic')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- group=1 вибирає static tiledata; tileId = 0x0CCA - graphic дерева.
- value містить результат, описаний у розділі "Повертає"; його сенс не збігається із serial.

### Прочитати властивість graphic знайденого предмета

```vb
# Прочитати властивість graphic знайденого предмета
#
# Читає номер шару екіпірування із запису tiledata.
#
# Integer — номер шару екіпіровки graphic: наприклад, 1=Rhand, 2=Lhand, 21=Backpack. Для землі,
# що відсутній запис або нульовий шар повертається 0. Це не порядок статики у клітці, не поверх
# і не Z.

SUB Main()
    # FindType повертає serial. GetType перетворює його на числовій graphic.
    # group=1 використовується для предметів; у tileId передається graphic, не item.

    # FindType повертає serial. GetType перетворює його на числовій graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileLayer(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- FindType повертає serial. GetType перетворює його на числовій graphic.
- group=1 використовується для предметів; у tileId передається graphic, не item.

### Прочитати властивість землі під персонажем

```vb
# Прочитати властивість землі під персонажем
#
# Читає номер шару екіпірування із запису tiledata.
#
# Integer — номер шару екіпіровки graphic: наприклад, 1=Rhand, 2=Lhand, 21=Backpack. Для землі,
# що відсутній запис або нульовий шар повертається 0. Це не порядок статики у клітці, не поверх
# і не Z.

SUB Main()
    # Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
    # land[0] містить graphic землі. group=0 вибирає land tiledata. Для GetTileLayer/GetTileHeight
    # земля дає 0.

    # Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileLayer(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
- land[0] містить graphic землі. group=0 вибирає land tiledata. Для GetTileLayer/GetTileHeight земля дає 0.

---

[ru](API-UO-GetTileLayer) · [en](API-UO-GetTileLayer-en) · [uk](API-UO-GetTileLayer-uk) · [de](API-UO-GetTileLayer-de) · [fr](API-UO-GetTileLayer-fr) · [it](API-UO-GetTileLayer-it) · [es](API-UO-GetTileLayer-es) · [zh-tw](API-UO-GetTileLayer-zh-tw) · [ja](API-UO-GetTileLayer-ja) · [ko](API-UO-GetTileLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
