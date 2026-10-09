# UO.GetUserCodepage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає Encoding.Default.CodePage без читання налаштувань профілю.

## Точний синтаксис

```text
UO.GetUserCodepage() -> Integer
```

## Параметри

Параметрів немає.

## Повертає

Integer - Encoding.Default.CodePage поточного процесу. Це кодування .NET, а не вибране кодування мови UO.

## Поведінка

- Повертає Encoding.Default.CodePage без читання налаштувань профілю. Значення залежить від середовища .NET; його не можна вважати гарантовано Windows ANSI.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. GetUserCodepage

Повертає Encoding.Default.CodePage без читання налаштувань профілю.

Integer - Encoding.Default.CodePage поточного процесу. Це кодування .NET, а не вибране кодування мови UO.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetUserCodepage`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Повертає Encoding.Default.CodePage без читання налаштувань профілю.
#
# Integer - Encoding.Default.CodePage поточного процесу. Це кодування .NET, а не вибране
# кодування мови UO.

Sub Main()
    # Повертає Encoding.Default.CodePage без читання налаштувань профілю.

    # Повертає Encoding.Default.CodePage без читання налаштувань профілю.
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Пояснення параметрів і виконання:**

- Повертає Encoding.Default.CodePage без читання налаштувань профілю.

### Явний варіант

```vb
# Явний варіант
#
# Повертає Encoding.Default.CodePage без читання налаштувань профілю.
#
# Integer - Encoding.Default.CodePage поточного процесу. Це кодування .NET, а не вибране
# кодування мови UO.

Sub Main()
    # Повертає Encoding.Default.CodePage без читання налаштувань профілю. Значення залежить від середовища
    # .NET; його не можна вважати гарантовано Windows ANSI.

    # Повертає Encoding.Default.CodePage без читання налаштувань профілю. Значення залежить від середовища .NET; його не можна вважати гарантовано Windows ANSI.
    Dim codepage = UO.GetUserCodepage()
    If codepage = 65001 Then
        UO.Print("UTF-8")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Повертає Encoding.Default.CodePage без читання налаштувань профілю. Значення залежить від середовища .NET; його не можна вважати гарантовано Windows ANSI.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Повертає Encoding.Default.CodePage без читання налаштувань профілю.
#
# Integer - Encoding.Default.CodePage поточного процесу. Це кодування .NET, а не вибране
# кодування мови UO.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.GetUserCodepage()
    UO.Wait(500)
    Dim after = UO.GetUserCodepage()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-GetUserCodepage) · [en](API-UO-GetUserCodepage-en) · [uk](API-UO-GetUserCodepage-uk) · [de](API-UO-GetUserCodepage-de) · [fr](API-UO-GetUserCodepage-fr) · [it](API-UO-GetUserCodepage-it) · [es](API-UO-GetUserCodepage-es) · [zh-tw](API-UO-GetUserCodepage-zh-tw) · [ja](API-UO-GetUserCodepage-ja) · [ko](API-UO-GetUserCodepage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
