# UO.GetTileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає назву graphic із запису tiledata.

## Точний синтаксис

```text
UO.GetTileName(group:Any, tileId:Any) -> String
```

## Параметри

- `group` — 0 - таблиця землі (land); 1 - таблиця статичних graphic. Реалізація вважає будь-яке ненульове group другою таблицею; Використовуйте 0 або 1.
- `tileId` — Graphic/type записи у tiledata, звичайно ціле 0…65535. Це не предмет serial і не індекс статики всередині клітини.

## Повертає

String - назва з ігрових файлів tiledata. Порожній рядок означає порожнє ім'я або неприпустимий tileId. Назва береться з ресурсів гри і автоматично не перекладається на мову інтерфейсу IDE. Це ім'я конкретного предмета від сервера.

## Поведінка

- Ця команда читає довідковий запис graphic; координати світу непотрібні. group=0 та group=1 вибирають різні таблиці навіть за однакового tileId.
- Властивість читається з даних graphic, а чи не з поточного стану конкретного предмета.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetTileName

Читає назву graphic із запису tiledata. У цій стадії викликаються `GetTileDataName`. Ця команда читає довідковий запис graphic; координати світу непотрібні. group=0 та group=1 вибирають різні таблиці навіть за однакового tileId. Властивість читається з даних graphic, а чи не з поточного стану конкретного предмета.

```csharp
public string GetTileName(InjectionValue group, InjectionValue tileId)
            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetTileName`.

#### 2. GetTileDataName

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

Підсумок зовнішньої команди: String – назва із ігрових файлів tiledata. Порожній рядок означає порожнє ім'я або неприпустимий tileId. Назва береться з ресурсів гри і автоматично не перекладається на мову інтерфейсу IDE. Це ім'я конкретного предмета від сервера.


## Приклади

### Прочитати властивість відомого static graphic

```vb
# Прочитати властивість відомого static graphic
#
# Читає назву graphic із запису tiledata.
#
# String - назва з ігрових файлів tiledata. Порожній рядок означає порожнє ім'я або
# неприпустимий tileId. Назва береться з ресурсів гри і автоматично не перекладається на мову
# інтерфейсу IDE. Це ім'я конкретного предмета від сервера.

SUB Main()
    # group=1 вибирає static tiledata; tileId = 0x0CCA - graphic дерева.
    # value містить результат, описаний у розділі "Повертає"; його сенс не збігається із serial.

    # group=1 вибирає static tiledata; tileId = 0x0CCA - graphic дерева.
    VAR value = UO.GetTileName(1, 0x0CCA)
    IF value <> '' THEN
        UO.Print(value)
    ELSE
        UO.Print('No tiledata name')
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
# Читає назву graphic із запису tiledata.
#
# String - назва з ігрових файлів tiledata. Порожній рядок означає порожнє ім'я або
# неприпустимий tileId. Назва береться з ресурсів гри і автоматично не перекладається на мову
# інтерфейсу IDE. Це ім'я конкретного предмета від сервера.

SUB Main()
    # FindType повертає serial. GetType перетворює його на числовій graphic.
    # group=1 використовується для предметів; у tileId передається graphic, не item.

    # FindType повертає serial. GetType перетворює його на числовій graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileName(1, graphic)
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
# Читає назву graphic із запису tiledata.
#
# String - назва з ігрових файлів tiledata. Порожній рядок означає порожнє ім'я або
# неприпустимий tileId. Назва береться з ресурсів гри і автоматично не перекладається на мову
# інтерфейсу IDE. Це ім'я конкретного предмета від сервера.

SUB Main()
    # Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
    # land[0] містить graphic землі. group=0 вибирає land tiledata. Для GetTileLayer/GetTileHeight
    # земля дає 0.

    # Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileName(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
- land[0] містить graphic землі. group=0 вибирає land tiledata. Для GetTileLayer/GetTileHeight земля дає 0.

---

[ru](API-UO-GetTileName) · [en](API-UO-GetTileName-en) · [uk](API-UO-GetTileName-uk) · [de](API-UO-GetTileName-de) · [fr](API-UO-GetTileName-fr) · [it](API-UO-GetTileName-it) · [es](API-UO-GetTileName-es) · [zh-tw](API-UO-GetTileName-zh-tw) · [ja](API-UO-GetTileName-ja) · [ko](API-UO-GetTileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
