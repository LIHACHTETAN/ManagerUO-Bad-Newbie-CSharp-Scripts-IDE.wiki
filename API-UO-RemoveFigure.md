# UO.RemoveFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет локальную фигуру карты по её ID.

## Точный синтаксис

```text
UO.RemoveFigure(FigureID:Any) -> Any
```

## Параметры

- `FigureID` — Integer ID, возвращённый AddFigure. Это не serial предмета и не ID gump.

## Возвращает

Integer — результат bridge.RemoveMapFigure: 1/0 по наличию удалённой фигуры. Runtime-запись удаляется независимо от результата bridge.

## Поведение

- Сначала вызывает bridge.RemoveMapFigure, затем state.MapFigures.Remove(id), затем возвращает bridge-результат. Неизвестный ID не создаёт фигуру и не вызывает серверного действия.
- Локальная фигура карты не является предметом мира. Другие фигуры и серверная геометрия не меняются.
- WorldMapGump хранит рисунки в статическом словаре процесса. Обычные скрипты/чат/макросы одного мира/профиля используют общий GetPersistentState и счётчик ID; отдельные процессы Manager не делят рисунки. World.Clear/YokoScripts.Clear и загрузка состояния профиля не очищают и не восстанавливают этот словарь (loader восстанавливает только UserStatics). Поэтому рисунки могут пережить смену мира/профиля в том же процессе с учётом worldNum; новое состояние может повторно выделить уже существующий ID рисунка. ClearFigures явно очищает рисунки и записи текущего состояния. Успех — запись/удаление данных, не доказательство показа.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Удаляет локальную фигуру карты по её ID.

Сначала вызывает bridge.RemoveMapFigure, затем state.MapFigures.Remove(id), затем возвращает bridge-результат. Неизвестный ID не создаёт фигуру и не вызывает серверного действия.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. RemoveMapFigure

Сначала вызывает bridge.RemoveMapFigure, затем state.MapFigures.Remove(id), затем возвращает bridge-результат. Неизвестный ID не создаёт фигуру и не вызывает серверного действия.

Integer — результат bridge.RemoveMapFigure: 1/0 по наличию удалённой фигуры. Runtime-запись удаляется независимо от результата bridge.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RemoveMapFigure`.

#### 3. GetPersistentState

WorldMapGump хранит рисунки в статическом словаре процесса. Обычные скрипты/чат/макросы одного мира/профиля используют общий GetPersistentState и счётчик ID; отдельные процессы Manager не делят рисунки. World.Clear/YokoScripts.Clear и загрузка состояния профиля не очищают и не восстанавливают этот словарь (loader восстанавливает только UserStatics). Поэтому рисунки могут пережить смену мира/профиля в том же процессе с учётом worldNum; новое состояние может повторно выделить уже существующий ID рисунка. ClearFigures явно очищает рисунки и записи текущего состояния. Успех — запись/удаление данных, не доказательство показа.

WorldMapGump хранит рисунки в статическом словаре процесса. Обычные скрипты/чат/макросы одного мира/профиля используют общий GetPersistentState и счётчик ID; отдельные процессы Manager не делят рисунки. World.Clear/YokoScripts.Clear и загрузка состояния профиля не очищают и не восстанавливают этот словарь (loader восстанавливает только UserStatics). Поэтому рисунки могут пережить смену мира/профиля в том же процессе с учётом worldNum; новое состояние может повторно выделить уже существующий ID рисунка. ClearFigures явно очищает рисунки и записи текущего состояния. Успех — запись/удаление данных, не доказательство показа.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `GetPersistentState`.

Локальная фигура карты не является предметом мира. Другие фигуры и серверная геометрия не меняются.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Удаляет локальную фигуру карты по её ID.
#
# Integer — результат bridge.RemoveMapFigure: 1/0 по наличию удалённой фигуры. Runtime-запись
# удаляется независимо от результата bridge.

Sub Main()
    # Удаляет локальную фигуру карты по её ID.

    # Удаляет локальную фигуру карты по её ID.
    UO.Print(UO.RemoveFigure(1))
End Sub
```

**Разбор параметров и выполнения:**

- Удаляет локальную фигуру карты по её ID.

### Явный вариант

```vb
# Явный вариант
#
# Удаляет локальную фигуру карты по её ID.
#
# Integer — результат bridge.RemoveMapFigure: 1/0 по наличию удалённой фигуры. Runtime-запись
# удаляется независимо от результата bridge.

Sub Main()
    # Сначала вызывает bridge.RemoveMapFigure, затем state.MapFigures.Remove(id), затем возвращает
    # bridge-результат. Неизвестный ID не создаёт фигуру и не вызывает серверного действия.

    # Сначала вызывает bridge.RemoveMapFigure, затем state.MapFigures.Remove(id), затем возвращает bridge-результат. Неизвестный ID не создаёт фигуру и не вызывает серверного действия.
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.RemoveFigure(id))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Сначала вызывает bridge.RemoveMapFigure, затем state.MapFigures.Remove(id), затем возвращает bridge-результат. Неизвестный ID не создаёт фигуру и не вызывает серверного действия.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Удаляет локальную фигуру карты по её ID.
#
# Integer — результат bridge.RemoveMapFigure: 1/0 по наличию удалённой фигуры. Runtime-запись
# удаляется независимо от результата bridge.

Sub Main()
    # Локальная фигура карты не является предметом мира. Другие фигуры и серверная геометрия не
    # меняются.

    # Локальная фигура карты не является предметом мира. Другие фигуры и серверная геометрия не меняются.
    Dim id = 1
    Dim first = UO.RemoveFigure(id)
    Dim second = UO.RemoveFigure(id)
    UO.Print(STR(first) & " " & STR(second))
End Sub
```

**Разбор параметров и выполнения:**

- Локальная фигура карты не является предметом мира. Другие фигуры и серверная геометрия не меняются.

---

[ru](API-UO-RemoveFigure) · [en](API-UO-RemoveFigure-en) · [uk](API-UO-RemoveFigure-uk) · [de](API-UO-RemoveFigure-de) · [fr](API-UO-RemoveFigure-fr) · [it](API-UO-RemoveFigure-it) · [es](API-UO-RemoveFigure-es) · [zh-tw](API-UO-RemoveFigure-zh-tw) · [ja](API-UO-RemoveFigure-ja) · [ko](API-UO-RemoveFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
