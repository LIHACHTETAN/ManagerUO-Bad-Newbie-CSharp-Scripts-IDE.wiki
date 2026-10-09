# UO.GetUserCodepage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Возвращает Encoding.Default.CodePage без чтения настроек профиля.

## Точный синтаксис

```text
UO.GetUserCodepage() -> Integer
```

## Параметры

Параметров нет.

## Возвращает

Integer — Encoding.Default.CodePage текущего процесса. Это кодировка .NET, а не выбранная кодировка речи UO.

## Поведение

- Возвращает Encoding.Default.CodePage без чтения настроек профиля. Значение зависит от среды .NET; его нельзя считать гарантированно Windows ANSI.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. GetUserCodepage

Возвращает Encoding.Default.CodePage без чтения настроек профиля.

Integer — Encoding.Default.CodePage текущего процесса. Это кодировка .NET, а не выбранная кодировка речи UO.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetUserCodepage`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Возвращает Encoding.Default.CodePage без чтения настроек профиля.
#
# Integer — Encoding.Default.CodePage текущего процесса. Это кодировка .NET, а не выбранная
# кодировка речи UO.

Sub Main()
    # Возвращает Encoding.Default.CodePage без чтения настроек профиля.

    # Возвращает Encoding.Default.CodePage без чтения настроек профиля.
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Разбор параметров и выполнения:**

- Возвращает Encoding.Default.CodePage без чтения настроек профиля.

### Явный вариант

```vb
# Явный вариант
#
# Возвращает Encoding.Default.CodePage без чтения настроек профиля.
#
# Integer — Encoding.Default.CodePage текущего процесса. Это кодировка .NET, а не выбранная
# кодировка речи UO.

Sub Main()
    # Возвращает Encoding.Default.CodePage без чтения настроек профиля. Значение зависит от среды
    # .NET; его нельзя считать гарантированно Windows ANSI.

    # Возвращает Encoding.Default.CodePage без чтения настроек профиля. Значение зависит от среды .NET; его нельзя считать гарантированно Windows ANSI.
    Dim codepage = UO.GetUserCodepage()
    If codepage = 65001 Then
        UO.Print("UTF-8")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Возвращает Encoding.Default.CodePage без чтения настроек профиля. Значение зависит от среды .NET; его нельзя считать гарантированно Windows ANSI.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Возвращает Encoding.Default.CodePage без чтения настроек профиля.
#
# Integer — Encoding.Default.CodePage текущего процесса. Это кодировка .NET, а не выбранная
# кодировка речи UO.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.GetUserCodepage()
    UO.Wait(500)
    Dim after = UO.GetUserCodepage()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-GetUserCodepage) · [en](API-UO-GetUserCodepage-en) · [uk](API-UO-GetUserCodepage-uk) · [de](API-UO-GetUserCodepage-de) · [fr](API-UO-GetUserCodepage-fr) · [it](API-UO-GetUserCodepage-it) · [es](API-UO-GetUserCodepage-es) · [zh-tw](API-UO-GetUserCodepage-zh-tw) · [ja](API-UO-GetUserCodepage-ja) · [ko](API-UO-GetUserCodepage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
