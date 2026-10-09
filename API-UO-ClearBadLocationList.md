# UO.ClearBadLocationList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет все пары, сохранённые SetBadLocation.

## Точный синтаксис

```text
UO.ClearBadLocationList() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

## Поведение

- Не меняет карту, персонажей или препятствия на сервере. Очищается только прикладной список runtime.
- Уже полученный массив пути и снимок запретов идущего маршрута не изменяются. Для нового результата повторите запрос пути или запустите движение заново. Список SetBadObject очищается отдельно.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Удаляет все пары, сохранённые SetBadLocation. Читается или изменяется состояние `BadLocations`. Не меняет карту, персонажей или препятствия на сервере. Очищается только прикладной список runtime. Уже полученный массив пути и снимок запретов идущего маршрута не изменяются. Для нового результата повторите запрос пути или запустите движение заново. Список SetBadObject очищается отдельно.

```csharp
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Итог внешней команды: Unit — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.


## Примеры

### Очистить список

```vb
# Очистить список
#
# Удаляет все пары, сохранённые SetBadLocation.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число
# шагов.

SUB Main()
    # Параметров нет.
    # Возвращаемого значения нет.

    # Параметров нет.
    UO.ClearBadLocationList()
END SUB
```

**Разбор параметров и выполнения:**

- Параметров нет.
- Возвращаемого значения нет.

### Начать новый набор запретов

```vb
# Начать новый набор запретов
#
# Удаляет все пары, сохранённые SetBadLocation.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число
# шагов.

SUB Main()
    # Сначала удаляются прежние пары, затем добавляется новая.
    # Это не физическое препятствие и не изменение клиентской карты.

    # Сначала удаляются прежние пары, затем добавляется новая.
    UO.ClearBadLocationList()
    UO.SetBadLocation(1445, 1690)
END SUB
```

**Разбор параметров и выполнения:**

- Сначала удаляются прежние пары, затем добавляется новая.
- Это не физическое препятствие и не изменение клиентской карты.

### Повторить расчёт после очистки

```vb
# Повторить расчёт после очистки
#
# Удаляет все пары, сохранённые SetBadLocation.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число
# шагов.

SUB Main()
    # Цель — четыре клетки восточнее, Optimized=TRUE, Accuracy=0.
    # Пустой массив после очистки может объясняться обычным препятствием или лимитом поиска.

    # Цель — четыре клетки восточнее, Optimized=TRUE, Accuracy=0.
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    IF GetArrayLength(path) == 0 THEN
        UO.Print("No complete path under current constraints")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Цель — четыре клетки восточнее, Optimized=TRUE, Accuracy=0.
- Пустой массив после очистки может объясняться обычным препятствием или лимитом поиска.

---

[ru](API-UO-ClearBadLocationList) · [en](API-UO-ClearBadLocationList-en) · [uk](API-UO-ClearBadLocationList-uk) · [de](API-UO-ClearBadLocationList-de) · [fr](API-UO-ClearBadLocationList-fr) · [it](API-UO-ClearBadLocationList-it) · [es](API-UO-ClearBadLocationList-es) · [zh-tw](API-UO-ClearBadLocationList-zh-tw) · [ja](API-UO-ClearBadLocationList-ja) · [ko](API-UO-ClearBadLocationList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
