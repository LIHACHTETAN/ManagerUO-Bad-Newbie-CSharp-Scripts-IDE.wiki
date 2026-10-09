# UO.ProfileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает имя текущего профиля.

## Точный синтаксис

```text
UO.ProfileName() -> Any
```

## Параметры

Параметров нет.

## Возвращает

String — текст поля bridge.ProfileName; без доступных данных возможна пустая строка. Это не признак подключения и не числовой ID.

## Поведение

- ExecuteClientApiCompatibility возвращает bridge.ProfileName без изменения выбора профиля или сервера.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает имя текущего профиля.

String — текст поля bridge.ProfileName; без доступных данных возможна пустая строка. Это не признак подключения и не числовой ID.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает имя текущего профиля.
#
# String — текст поля bridge.ProfileName; без доступных данных возможна пустая строка. Это не
# признак подключения и не числовой ID.

Sub Main()
    # Читает имя текущего профиля.

    # Читает имя текущего профиля.
    Dim value = UO.ProfileName()
    UO.Print(value)
End Sub
```

**Разбор параметров и выполнения:**

- Читает имя текущего профиля.

### Явный вариант

```vb
# Явный вариант
#
# Читает имя текущего профиля.
#
# String — текст поля bridge.ProfileName; без доступных данных возможна пустая строка. Это не
# признак подключения и не числовой ID.

Sub Main()
    # ExecuteClientApiCompatibility возвращает bridge.ProfileName без изменения выбора профиля или
    # сервера.

    # ExecuteClientApiCompatibility возвращает bridge.ProfileName без изменения выбора профиля или сервера.
    Dim value = UO.ProfileName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteClientApiCompatibility возвращает bridge.ProfileName без изменения выбора профиля или сервера.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает имя текущего профиля.
#
# String — текст поля bridge.ProfileName; без доступных данных возможна пустая строка. Это не
# признак подключения и не числовой ID.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.ProfileName()
    UO.Wait(500)
    Dim after = UO.ProfileName()
    UO.Print(before = after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-ProfileName) · [en](API-UO-ProfileName-en) · [uk](API-UO-ProfileName-uk) · [de](API-UO-ProfileName-de) · [fr](API-UO-ProfileName-fr) · [it](API-UO-ProfileName-it) · [es](API-UO-ProfileName-es) · [zh-tw](API-UO-ProfileName-zh-tw) · [ja](API-UO-ProfileName-ja) · [ko](API-UO-ProfileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
