# UO.ShardName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает имя шарда.

## Точный синтаксис

```text
UO.ShardName() -> Any
```

## Параметры

Параметров нет.

## Возвращает

String — текст поля bridge.ShardName; без доступных данных возможна пустая строка. Это не признак подключения и не числовой ID.

## Поведение

- ExecuteClientApiCompatibility возвращает bridge.ShardName без изменения выбора профиля или сервера.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает имя шарда.

String — текст поля bridge.ShardName; без доступных данных возможна пустая строка. Это не признак подключения и не числовой ID.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает имя шарда.
#
# String — текст поля bridge.ShardName; без доступных данных возможна пустая строка. Это не
# признак подключения и не числовой ID.

Sub Main()
    # Читает имя шарда.

    # Читает имя шарда.
    Dim value = UO.ShardName()
    UO.Print(value)
End Sub
```

**Разбор параметров и выполнения:**

- Читает имя шарда.

### Явный вариант

```vb
# Явный вариант
#
# Читает имя шарда.
#
# String — текст поля bridge.ShardName; без доступных данных возможна пустая строка. Это не
# признак подключения и не числовой ID.

Sub Main()
    # ExecuteClientApiCompatibility возвращает bridge.ShardName без изменения выбора профиля или
    # сервера.

    # ExecuteClientApiCompatibility возвращает bridge.ShardName без изменения выбора профиля или сервера.
    Dim value = UO.ShardName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteClientApiCompatibility возвращает bridge.ShardName без изменения выбора профиля или сервера.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает имя шарда.
#
# String — текст поля bridge.ShardName; без доступных данных возможна пустая строка. Это не
# признак подключения и не числовой ID.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.ShardName()
    UO.Wait(500)
    Dim after = UO.ShardName()
    UO.Print(before = after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-ShardName) · [en](API-UO-ShardName-en) · [uk](API-UO-ShardName-uk) · [de](API-UO-ShardName-de) · [fr](API-UO-ShardName-fr) · [it](API-UO-ShardName-it) · [es](API-UO-ShardName-es) · [zh-tw](API-UO-ShardName-zh-tw) · [ja](API-UO-ShardName-ja) · [ko](API-UO-ShardName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
