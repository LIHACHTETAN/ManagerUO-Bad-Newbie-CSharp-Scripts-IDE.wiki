# UO.LastAttack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает serial последней цели атаки.

## Точный синтаксис

```text
UO.LastAttack() -> Any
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
    Dim id = UO.LastAttack()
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
    Dim id = UO.LastAttack()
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
    Dim before = UO.LastAttack()
    UO.Wait(500)
    Dim after = UO.LastAttack()
    UO.Print(before = after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-LastAttack) · [en](API-UO-LastAttack-en) · [uk](API-UO-LastAttack-uk) · [de](API-UO-LastAttack-de) · [fr](API-UO-LastAttack-fr) · [it](API-UO-LastAttack-it) · [es](API-UO-LastAttack-es) · [zh-tw](API-UO-LastAttack-zh-tw) · [ja](API-UO-LastAttack-ja) · [ko](API-UO-LastAttack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
