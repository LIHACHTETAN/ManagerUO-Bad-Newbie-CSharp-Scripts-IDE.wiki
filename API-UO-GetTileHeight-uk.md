# UO.GetTileHeight

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає висоту graphic із запису tiledata.

## Точний синтаксис

```text
UO.GetTileHeight(group:Any, tileId:Any) -> Integer
```

## Параметри

- `group` — 0 - таблиця землі (land); 1 - таблиця статичних graphic. Реалізація вважає будь-яке ненульове group другою таблицею; Використовуйте 0 або 1.
- `tileId` — Graphic/type записи у tiledata, звичайно ціле 0…65535. Це не предмет serial і не індекс статики всередині клітини.

## Повертає

Integer — висота графіки в одиницях Z із tiledata. Це розмір графіки за висотою, а чи не світова координата її підстави Z. Для землі, що відсутній запис або нульової висоти, повертається 0. Висота сама собою не доводить прохідність.

## Поведінка

- Ця команда читає довідковий запис graphic; координати світу непотрібні. group=0 та group=1 вибирають різні таблиці навіть за однакового tileId.
- Властивість читається з даних graphic, а чи не з поточного стану конкретного предмета.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetTileHeight

Читає висоту graphic із запису tiledata. У цій стадії викликаються `GetTileDataProperties`. Ця команда читає довідковий запис graphic; координати світу непотрібні. group=0 та group=1 вибирають різні таблиці навіть за однакового tileId. Властивість читається з даних graphic, а чи не з поточного стану конкретного предмета.

```csharp
public int GetTileHeight(InjectionValue group, InjectionValue tileId)
        {
            int tileGroup = NumberConversions.ToInt(group);
            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();
            return tileGroup == 0 || properties.Length < 7 ? 0 : properties[6];
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetTileHeight`.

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

Підсумок зовнішньої команди: Integer – висота графіки в одиницях Z із tiledata. Це розмір графіки за висотою, а чи не світова координата її підстави Z. Для землі, що відсутній запис або нульової висоти, повертається 0. Висота сама собою не доводить прохідність.


## Приклади

### Прочитати властивість відомого static graphic

```vb
# Прочитати властивість відомого static graphic
#
# Читає висоту graphic із запису tiledata.
#
# Integer — висота графіки в одиницях Z із tiledata. Це розмір графіки за висотою, а чи не
# світова координата її підстави Z. Для землі, що відсутній запис або нульової висоти,
# повертається 0. Висота сама собою не доводить прохідність.

SUB Main()
    # group=1 вибирає static tiledata; tileId = 0x0CCA - graphic дерева.
    # value містить результат, описаний у розділі "Повертає"; його сенс не збігається із serial.

    # group=1 вибирає static tiledata; tileId = 0x0CCA - graphic дерева.
    VAR value = UO.GetTileHeight(1, 0x0CCA)
    UO.Print('Tiledata height: ' + CStr(value))
END SUB
```

**Пояснення параметрів і виконання:**

- group=1 вибирає static tiledata; tileId = 0x0CCA - graphic дерева.
- value містить результат, описаний у розділі "Повертає"; його сенс не збігається із serial.

### Прочитати властивість graphic знайденого предмета

```vb
# Прочитати властивість graphic знайденого предмета
#
# Читає висоту graphic із запису tiledata.
#
# Integer — висота графіки в одиницях Z із tiledata. Це розмір графіки за висотою, а чи не
# світова координата її підстави Z. Для землі, що відсутній запис або нульової висоти,
# повертається 0. Висота сама собою не доводить прохідність.

SUB Main()
    # FindType повертає serial. GetType перетворює його на числовій graphic.
    # group=1 використовується для предметів; у tileId передається graphic, не item.

    # FindType повертає serial. GetType перетворює його на числовій graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileHeight(1, graphic)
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
# Читає висоту graphic із запису tiledata.
#
# Integer — висота графіки в одиницях Z із tiledata. Це розмір графіки за висотою, а чи не
# світова координата її підстави Z. Для землі, що відсутній запис або нульової висоти,
# повертається 0. Висота сама собою не доводить прохідність.

SUB Main()
    # Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
    # land[0] містить graphic землі. group=0 вибирає land tiledata. Для GetTileLayer/GetTileHeight
    # земля дає 0.

    # Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileHeight(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
- land[0] містить graphic землі. group=0 вибирає land tiledata. Для GetTileLayer/GetTileHeight земля дає 0.

---

[ru](API-UO-GetTileHeight) · [en](API-UO-GetTileHeight-en) · [uk](API-UO-GetTileHeight-uk) · [de](API-UO-GetTileHeight-de) · [fr](API-UO-GetTileHeight-fr) · [it](API-UO-GetTileHeight-it) · [es](API-UO-GetTileHeight-es) · [zh-tw](API-UO-GetTileHeight-zh-tw) · [ja](API-UO-GetTileHeight-ja) · [ko](API-UO-GetTileHeight-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
