# UO.WarTargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает serial последней цели атаки.

## Точный синтаксис

```text
UO.WarTargetID() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не graphic/type; ненулевой ID может уже отсутствовать в мире.

## Поведение

- Источник поля: bridge.LastAttack. Команда не выбирает, не использует и не атакует объект.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает serial последней цели атаки.

Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не graphic/type; ненулевой ID может уже отсутствовать в мире.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает serial последней цели атаки.
#
# Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не
# graphic/type; ненулевой ID может уже отсутствовать в мире.

Sub Main()
    # Читает serial последней цели атаки.

    # Читает serial последней цели атаки.
    Dim id = UO.WarTargetID()
    UO.Print(Hex(id))
End Sub
```

**Разбор параметров и выполнения:**

- Читает serial последней цели атаки.

### Явный вариант

```vb
# Явный вариант
#
# Читает serial последней цели атаки.
#
# Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не
# graphic/type; ненулевой ID может уже отсутствовать в мире.

Sub Main()
    # Источник поля: bridge.LastAttack. Команда не выбирает, не использует и не атакует объект.

    # Источник поля: bridge.LastAttack. Команда не выбирает, не использует и не атакует объект.
    Dim id = UO.WarTargetID()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Источник поля: bridge.LastAttack. Команда не выбирает, не использует и не атакует объект.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает serial последней цели атаки.
#
# Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не
# graphic/type; ненулевой ID может уже отсутствовать в мире.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.WarTargetID()
    UO.Wait(500)
    Dim after = UO.WarTargetID()
    UO.Print(before = after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-WarTargetID) · [en](API-UO-WarTargetID-en) · [uk](API-UO-WarTargetID-uk) · [de](API-UO-WarTargetID-de) · [fr](API-UO-WarTargetID-fr) · [it](API-UO-WarTargetID-it) · [es](API-UO-WarTargetID-es) · [zh-tw](API-UO-WarTargetID-zh-tw) · [ja](API-UO-WarTargetID-ja) · [ko](API-UO-WarTargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
