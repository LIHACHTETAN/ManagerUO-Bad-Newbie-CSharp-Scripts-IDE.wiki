# UO.GetTileFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає бітову маску властивостей graphic із запису tiledata.

## Точний синтаксис

```text
UO.GetTileFlags(group:Any, tileId:Any) -> Any
```

## Параметри

- `group` — 0 - таблиця землі (land); 1 - таблиця статичних graphic. Реалізація вважає будь-яке ненульове group другою таблицею; Використовуйте 0 або 1.
- `tileId` — Graphic/type записи у tiledata, звичайно ціле 0…65535. Це не предмет serial і не індекс статики всередині клітини.

## Повертає

Integer - молодші 32 біт прапорів tiledata. Встановлений старший біт дає негативне знакове число. 0 означає відсутність цих прапорів чи неприпустимий tileId; це не самостійна ознака помилки та не Boolean. Декілька властивостей можуть бути встановлені одночасно.

## Поведінка

- Ця команда читає довідковий запис graphic; координати світу непотрібні. group=0 та group=1 вибирають різні таблиці навіть за однакового tileId.
- Властивість читається з даних graphic, а чи не з поточного стану конкретного предмета.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetTileFlags

Читає бітову маску властивостей graphic із запису tiledata. У цій стадії викликаються `GetTileFlags`. Ця команда читає довідковий запис graphic; координати світу непотрібні. group=0 та group=1 вибирають різні таблиці навіть за однакового tileId. Властивість читається з даних graphic, а чи не з поточного стану конкретного предмета.

```csharp
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)
            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetTileFlags`.

#### 2. GetTileFlags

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

Підсумок зовнішньої команди: Integer – молодші 32 біта прапорів tiledata. Встановлений старший біт дає негативне знакове число. 0 означає відсутність цих прапорів чи неприпустимий tileId; це не самостійна ознака помилки та не Boolean. Декілька властивостей можуть бути встановлені одночасно.


## Приклади

### Прочитати властивість відомого static graphic

```vb
# Прочитати властивість відомого static graphic
#
# Читає бітову маску властивостей graphic із запису tiledata.
#
# Integer - молодші 32 біт прапорів tiledata. Встановлений старший біт дає негативне знакове
# число. 0 означає відсутність цих прапорів чи неприпустимий tileId; це не самостійна ознака
# помилки та не Boolean. Декілька властивостей можуть бути встановлені одночасно.

SUB Main()
    # group=1 вибирає static tiledata; tileId = 0x0CCA - graphic дерева.
    # value містить результат, описаний у розділі "Повертає"; його сенс не збігається із serial.

    # group=1 вибирає static tiledata; tileId = 0x0CCA - graphic дерева.
    VAR value = UO.GetTileFlags(1, 0x0CCA)
    IF contains(value, 0x40) THEN
        UO.Print('Impassable flag is set')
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
# Читає бітову маску властивостей graphic із запису tiledata.
#
# Integer - молодші 32 біт прапорів tiledata. Встановлений старший біт дає негативне знакове
# число. 0 означає відсутність цих прапорів чи неприпустимий tileId; це не самостійна ознака
# помилки та не Boolean. Декілька властивостей можуть бути встановлені одночасно.

SUB Main()
    # FindType повертає serial. GetType перетворює його на числовій graphic.
    # group=1 використовується для предметів; у tileId передається graphic, не item.

    # FindType повертає serial. GetType перетворює його на числовій graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileFlags(1, graphic)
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
# Читає бітову маску властивостей graphic із запису tiledata.
#
# Integer - молодші 32 біт прапорів tiledata. Встановлений старший біт дає негативне знакове
# число. 0 означає відсутність цих прапорів чи неприпустимий tileId; це не самостійна ознака
# помилки та не Boolean. Декілька властивостей можуть бути встановлені одночасно.

SUB Main()
    # Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
    # land[0] містить graphic землі. group=0 вибирає land tiledata. Для GetTileLayer/GetTileHeight
    # земля дає 0.

    # Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileFlags(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
- land[0] містить graphic землі. group=0 вибирає land tiledata. Для GetTileLayer/GetTileHeight земля дає 0.

---

[ru](API-UO-GetTileFlags) · [en](API-UO-GetTileFlags-en) · [uk](API-UO-GetTileFlags-uk) · [de](API-UO-GetTileFlags-de) · [fr](API-UO-GetTileFlags-fr) · [it](API-UO-GetTileFlags-it) · [es](API-UO-GetTileFlags-es) · [zh-tw](API-UO-GetTileFlags-zh-tw) · [ja](API-UO-GetTileFlags-ja) · [ko](API-UO-GetTileFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
