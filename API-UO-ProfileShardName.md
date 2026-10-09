# UO.ProfileShardName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает имя шарда.

## Точный синтаксис

```text
UO.ProfileShardName() -> Any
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
    Dim value = UO.ProfileShardName()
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
    Dim value = UO.ProfileShardName()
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
    Dim before = UO.ProfileShardName()
    UO.Wait(500)
    Dim after = UO.ProfileShardName()
    UO.Print(before = after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-ProfileShardName) · [en](API-UO-ProfileShardName-en) · [uk](API-UO-ProfileShardName-uk) · [de](API-UO-ProfileShardName-de) · [fr](API-UO-ProfileShardName-fr) · [it](API-UO-ProfileShardName-it) · [es](API-UO-ProfileShardName-es) · [zh-tw](API-UO-ProfileShardName-zh-tw) · [ja](API-UO-ProfileShardName-ja) · [ko](API-UO-ProfileShardName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
