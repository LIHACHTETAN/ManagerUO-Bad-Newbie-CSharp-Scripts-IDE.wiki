# UO.GetTileFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает битовую маску свойств graphic из записи tiledata.

## Точный синтаксис

```text
UO.GetTileFlags(group:Any, tileId:Any) -> Any
```

## Параметры

- `group` — 0 — таблица земли (land); 1 — таблица статических graphic. Реализация считает любое ненулевое group второй таблицей; используйте 0 или 1.
- `tileId` — Graphic/type записи в tiledata, обычно целое 0…65535. Это не serial предмета и не индекс статики внутри клетки.

## Возвращает

Integer — младшие 32 бита флагов tiledata. Установленный старший бит даёт отрицательное знаковое число. 0 означает отсутствие этих флагов либо недопустимый tileId; это не самостоятельный признак ошибки и не Boolean. Несколько свойств могут быть установлены одновременно.

## Поведение

- Эта команда читает справочную запись graphic; координаты мира не нужны. group=0 и group=1 выбирают разные таблицы даже при одинаковом tileId.
- Свойство читается из данных graphic, а не из текущего состояния конкретного предмета.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetTileFlags

Читает битовую маску свойств graphic из записи tiledata. В этой стадии вызываются `GetTileFlags`. Эта команда читает справочную запись graphic; координаты мира не нужны. group=0 и group=1 выбирают разные таблицы даже при одинаковом tileId. Свойство читается из данных graphic, а не из текущего состояния конкретного предмета.

```csharp
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)
            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetTileFlags`.

#### 2. GetTileFlags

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

Итог внешней команды: Integer — младшие 32 бита флагов tiledata. Установленный старший бит даёт отрицательное знаковое число. 0 означает отсутствие этих флагов либо недопустимый tileId; это не самостоятельный признак ошибки и не Boolean. Несколько свойств могут быть установлены одновременно.


## Примеры

### Прочитать свойство известного static graphic

```vb
# Прочитать свойство известного static graphic
#
# Читает битовую маску свойств graphic из записи tiledata.
#
# Integer — младшие 32 бита флагов tiledata. Установленный старший бит даёт отрицательное
# знаковое число. 0 означает отсутствие этих флагов либо недопустимый tileId; это не
# самостоятельный признак ошибки и не Boolean. Несколько свойств могут быть установлены
# одновременно.

SUB Main()
    # group=1 выбирает static tiledata; tileId=0x0CCA — graphic дерева.
    # value содержит результат, описанный в разделе «Возвращает»; его смысл не совпадает с serial.

    # group=1 выбирает static tiledata; tileId=0x0CCA — graphic дерева.
    VAR value = UO.GetTileFlags(1, 0x0CCA)
    IF contains(value, 0x40) THEN
        UO.Print('Impassable flag is set')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- group=1 выбирает static tiledata; tileId=0x0CCA — graphic дерева.
- value содержит результат, описанный в разделе «Возвращает»; его смысл не совпадает с serial.

### Прочитать свойство graphic найденного предмета

```vb
# Прочитать свойство graphic найденного предмета
#
# Читает битовую маску свойств graphic из записи tiledata.
#
# Integer — младшие 32 бита флагов tiledata. Установленный старший бит даёт отрицательное
# знаковое число. 0 означает отсутствие этих флагов либо недопустимый tileId; это не
# самостоятельный признак ошибки и не Boolean. Несколько свойств могут быть установлены
# одновременно.

SUB Main()
    # FindType возвращает serial. GetType превращает его в числовой graphic.
    # group=1 используется для предметов; в tileId передаётся graphic, не item.

    # FindType возвращает serial. GetType превращает его в числовой graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileFlags(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- FindType возвращает serial. GetType превращает его в числовой graphic.
- group=1 используется для предметов; в tileId передаётся graphic, не item.

### Прочитать свойство земли под персонажем

```vb
# Прочитать свойство земли под персонажем
#
# Читает битовую маску свойств graphic из записи tiledata.
#
# Integer — младшие 32 бита флагов tiledata. Установленный старший бит даёт отрицательное
# знаковое число. 0 означает отсутствие этих флагов либо недопустимый tileId; это не
# самостоятельный признак ошибки и не Boolean. Несколько свойств могут быть установлены
# одновременно.

SUB Main()
    # Первые два аргумента GetLandscapeTile — текущие мировые X/Y; третий — текущая карта.
    # land[0] содержит graphic земли. group=0 выбирает land tiledata. Для GetTileLayer/GetTileHeight
    # земля даёт 0.

    # Первые два аргумента GetLandscapeTile — текущие мировые X/Y; третий — текущая карта.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileFlags(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Первые два аргумента GetLandscapeTile — текущие мировые X/Y; третий — текущая карта.
- land[0] содержит graphic земли. group=0 выбирает land tiledata. Для GetTileLayer/GetTileHeight земля даёт 0.

---

[ru](API-UO-GetTileFlags) · [en](API-UO-GetTileFlags-en) · [uk](API-UO-GetTileFlags-uk) · [de](API-UO-GetTileFlags-de) · [fr](API-UO-GetTileFlags-fr) · [it](API-UO-GetTileFlags-it) · [es](API-UO-GetTileFlags-es) · [zh-tw](API-UO-GetTileFlags-zh-tw) · [ja](API-UO-GetTileFlags-ja) · [ko](API-UO-GetTileFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
