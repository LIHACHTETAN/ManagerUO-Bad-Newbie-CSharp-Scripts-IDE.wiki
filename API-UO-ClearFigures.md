# UO.ClearFigures

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет все пользовательские фигуры карты и их записи runtime.

## Точный синтаксис

```text
UO.ClearFigures() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Очищает WorldMapGump.ClearYokoMapFigures и state.MapFigures. Базовая карта и UserStatics не изменяются.
- ClearYokoMapFigures очищает статическую коллекцию WorldMapGump в процессе, затем команда очищает MapFigures своего runtime state. Эта область очистки определяется общей клиентской коллекцией, а не только именем вызывающего скрипта.
- Обычные пользовательские метки карты (userMarkers.usr) сохраняются.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Удаляет все пользовательские фигуры карты и их записи runtime. В этой стадии вызываются `ClearMapFigures`. Читается или изменяется состояние `MapFigures`. Очищает WorldMapGump.ClearYokoMapFigures и state.MapFigures. Базовая карта и UserStatics не изменяются. Обычные пользовательские метки карты (userMarkers.usr) сохраняются.

```csharp
case "clearfigures":
                    bridge.ClearMapFigures();
                    state.MapFigures.Clear();
                    return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClearMapFigures

Метод `ClearMapFigures` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClearMapFigures`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Очистить состояние

```vb
# Очистить состояние
#
# Удаляет все пользовательские фигуры карты и их записи runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удаляет все пользовательские фигуры карты и их записи runtime.

    # Удаляет все пользовательские фигуры карты и их записи runtime.
    UO.ClearFigures()
END SUB
```

**Разбор параметров и выполнения:**

- Удаляет все пользовательские фигуры карты и их записи runtime.

### Очистить после настройки

```vb
# Очистить после настройки
#
# Удаляет все пользовательские фигуры карты и их записи runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Создать локальную фигуру текущей карты, затем удалить все пользовательские фигуры.

    # Создать локальную фигуру текущей карты, затем удалить все пользовательские фигуры.
    DIM figure(9)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = figure[2] + 1
    figure[5] = figure[3] + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    VAR figureId = UO.AddFigure(figure)
    UO.ClearFigures()
END SUB
```

**Разбор параметров и выполнения:**

- Создать локальную фигуру текущей карты, затем удалить все пользовательские фигуры.

### Повторная очистка

```vb
# Повторная очистка
#
# Удаляет все пользовательские фигуры карты и их записи runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очистка пустого набора допустима и не создаёт новую настройку.

    # Очистка пустого набора допустима и не создаёт новую настройку.
    UO.ClearFigures()
    UO.ClearFigures()
END SUB
```

**Разбор параметров и выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

---

[ru](API-UO-ClearFigures) · [en](API-UO-ClearFigures-en) · [uk](API-UO-ClearFigures-uk) · [de](API-UO-ClearFigures-de) · [fr](API-UO-ClearFigures-fr) · [it](API-UO-ClearFigures-it) · [es](API-UO-ClearFigures-es) · [zh-tw](API-UO-ClearFigures-zh-tw) · [ja](API-UO-ClearFigures-ja) · [ko](API-UO-ClearFigures-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
