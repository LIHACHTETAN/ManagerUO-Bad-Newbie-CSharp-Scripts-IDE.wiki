# UO.LastObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает serial последнего использованного объекта.

## Точный синтаксис

```text
UO.LastObject() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не graphic/type; ненулевой ID может уже отсутствовать в мире.

## Поведение

- Источник поля: _world.LastObject. Команда не выбирает, не использует и не атакует объект.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает serial последнего использованного объекта.

Источник поля: _world.LastObject. Команда не выбирает, не использует и не атакует объект.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLastObject

Источник поля: _world.LastObject. Команда не выбирает, не использует и не атакует объект.

Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не graphic/type; ненулевой ID может уже отсутствовать в мире.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLastObject`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает serial последнего использованного объекта.
#
# Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не
# graphic/type; ненулевой ID может уже отсутствовать в мире.

Sub Main()
    # Читает serial последнего использованного объекта.

    # Читает serial последнего использованного объекта.
    Dim id = UO.LastObject()
    UO.Print(Hex(id))
End Sub
```

**Разбор параметров и выполнения:**

- Читает serial последнего использованного объекта.

### Явный вариант

```vb
# Явный вариант
#
# Читает serial последнего использованного объекта.
#
# Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не
# graphic/type; ненулевой ID может уже отсутствовать в мире.

Sub Main()
    # Источник поля: _world.LastObject. Команда не выбирает, не использует и не атакует объект.

    # Источник поля: _world.LastObject. Команда не выбирает, не использует и не атакует объект.
    Dim id = UO.LastObject()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Источник поля: _world.LastObject. Команда не выбирает, не использует и не атакует объект.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает serial последнего использованного объекта.
#
# Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не
# graphic/type; ненулевой ID может уже отсутствовать в мире.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.LastObject()
    UO.Wait(500)
    Dim after = UO.LastObject()
    UO.Print(before = after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-LastObject) · [en](API-UO-LastObject-en) · [uk](API-UO-LastObject-uk) · [de](API-UO-LastObject-de) · [fr](API-UO-LastObject-fr) · [it](API-UO-LastObject-it) · [es](API-UO-LastObject-es) · [zh-tw](API-UO-LastObject-zh-tw) · [ja](API-UO-LastObject-ja) · [ko](API-UO-LastObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
