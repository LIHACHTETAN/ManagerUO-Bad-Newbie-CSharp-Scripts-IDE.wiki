# UO.LastContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает serial последнего контейнера.

## Точный синтаксис

```text
UO.LastContainer() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не graphic/type; ненулевой ID может уже отсутствовать в мире.

## Поведение

- Источник поля: _world.LastContainer. Команда не выбирает, не использует и не атакует объект.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает serial последнего контейнера.

Источник поля: _world.LastContainer. Команда не выбирает, не использует и не атакует объект.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLastContainer

Источник поля: _world.LastContainer. Команда не выбирает, не использует и не атакует объект.

Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не graphic/type; ненулевой ID может уже отсутствовать в мире.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLastContainer`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает serial последнего контейнера.
#
# Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не
# graphic/type; ненулевой ID может уже отсутствовать в мире.

Sub Main()
    # Читает serial последнего контейнера.

    # Читает serial последнего контейнера.
    Dim id = UO.LastContainer()
    UO.Print(Hex(id))
End Sub
```

**Разбор параметров и выполнения:**

- Читает serial последнего контейнера.

### Явный вариант

```vb
# Явный вариант
#
# Читает serial последнего контейнера.
#
# Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не
# graphic/type; ненулевой ID может уже отсутствовать в мире.

Sub Main()
    # Источник поля: _world.LastContainer. Команда не выбирает, не использует и не атакует объект.

    # Источник поля: _world.LastContainer. Команда не выбирает, не использует и не атакует объект.
    Dim id = UO.LastContainer()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Источник поля: _world.LastContainer. Команда не выбирает, не использует и не атакует объект.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает serial последнего контейнера.
#
# Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не
# graphic/type; ненулевой ID может уже отсутствовать в мире.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.LastContainer()
    UO.Wait(500)
    Dim after = UO.LastContainer()
    UO.Print(before = after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-LastContainer) · [en](API-UO-LastContainer-en) · [uk](API-UO-LastContainer-uk) · [de](API-UO-LastContainer-de) · [fr](API-UO-LastContainer-fr) · [it](API-UO-LastContainer-it) · [es](API-UO-LastContainer-es) · [zh-tw](API-UO-LastContainer-zh-tw) · [ja](API-UO-LastContainer-ja) · [ko](API-UO-LastContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
