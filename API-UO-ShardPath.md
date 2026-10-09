# UO.ShardPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает путь текущего профиля.

## Точный синтаксис

```text
UO.ShardPath() -> Any
```

## Параметры

Параметров нет.

## Возвращает

String — текст поля bridge.CurrentProfilePath; без доступных данных возможна пустая строка. Это не признак подключения и не числовой ID.

## Поведение

- ExecuteClientApiCompatibility возвращает bridge.CurrentProfilePath без изменения выбора профиля или сервера.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает путь текущего профиля.

String — текст поля bridge.CurrentProfilePath; без доступных данных возможна пустая строка. Это не признак подключения и не числовой ID.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает путь текущего профиля.
#
# String — текст поля bridge.CurrentProfilePath; без доступных данных возможна пустая строка.
# Это не признак подключения и не числовой ID.

Sub Main()
    # Читает путь текущего профиля.

    # Читает путь текущего профиля.
    Dim value = UO.ShardPath()
    UO.Print(value)
End Sub
```

**Разбор параметров и выполнения:**

- Читает путь текущего профиля.

### Явный вариант

```vb
# Явный вариант
#
# Читает путь текущего профиля.
#
# String — текст поля bridge.CurrentProfilePath; без доступных данных возможна пустая строка.
# Это не признак подключения и не числовой ID.

Sub Main()
    # ExecuteClientApiCompatibility возвращает bridge.CurrentProfilePath без изменения выбора
    # профиля или сервера.

    # ExecuteClientApiCompatibility возвращает bridge.CurrentProfilePath без изменения выбора профиля или сервера.
    Dim value = UO.ShardPath()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteClientApiCompatibility возвращает bridge.CurrentProfilePath без изменения выбора профиля или сервера.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает путь текущего профиля.
#
# String — текст поля bridge.CurrentProfilePath; без доступных данных возможна пустая строка.
# Это не признак подключения и не числовой ID.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.ShardPath()
    UO.Wait(500)
    Dim after = UO.ShardPath()
    UO.Print(before = after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-ShardPath) · [en](API-UO-ShardPath-en) · [uk](API-UO-ShardPath-uk) · [de](API-UO-ShardPath-de) · [fr](API-UO-ShardPath-fr) · [it](API-UO-ShardPath-it) · [es](API-UO-ShardPath-es) · [zh-tw](API-UO-ShardPath-zh-tw) · [ja](API-UO-ShardPath-ja) · [ko](API-UO-ShardPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
