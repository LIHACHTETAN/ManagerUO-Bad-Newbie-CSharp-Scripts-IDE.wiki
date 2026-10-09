# UO.ProfileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає ім'я поточного профілю.

## Точний синтаксис

```text
UO.ProfileName() -> Any
```

## Параметри

Параметрів немає.

## Повертає

String - текст поля bridge.ProfileName; без доступних даних можливий порожній рядок. Це не ознака підключення і не цифровий ID.

## Поведінка

- ExecuteClientApiCompatibility повертає bridge.ProfileName без зміни вибору профілю або сервера.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає ім'я поточного профілю.

String - текст поля bridge.ProfileName; без доступних даних можливий порожній рядок. Це не ознака підключення і не цифровий ID.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає ім'я поточного профілю.
#
# String - текст поля bridge.ProfileName; без доступних даних можливий порожній рядок. Це не
# ознака підключення та не числовий ID.

Sub Main()
    # Читає ім'я поточного профілю.

    # Читає ім'я поточного профілю.
    Dim value = UO.ProfileName()
    UO.Print(value)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає ім'я поточного профілю.

### Явний варіант

```vb
# Явний варіант
#
# Читає ім'я поточного профілю.
#
# String - текст поля bridge.ProfileName; без доступних даних можливий порожній рядок. Це не
# ознака підключення та не числовий ID.

Sub Main()
    # ExecuteClientApiCompatibility повертає bridge.ProfileName без зміни вибору профілю або
    # сервера.

    # ExecuteClientApiCompatibility повертає bridge.ProfileName без зміни вибору профілю або сервера.
    Dim value = UO.ProfileName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteClientApiCompatibility повертає bridge.ProfileName без зміни вибору профілю або сервера.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає ім'я поточного профілю.
#
# String - текст поля bridge.ProfileName; без доступних даних можливий порожній рядок. Це не
# ознака підключення та не числовий ID.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.ProfileName()
    UO.Wait(500)
    Dim after = UO.ProfileName()
    UO.Print(before = after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-ProfileName) · [en](API-UO-ProfileName-en) · [uk](API-UO-ProfileName-uk) · [de](API-UO-ProfileName-de) · [fr](API-UO-ProfileName-fr) · [it](API-UO-ProfileName-it) · [es](API-UO-ProfileName-es) · [zh-tw](API-UO-ProfileName-zh-tw) · [ja](API-UO-ProfileName-ja) · [ko](API-UO-ProfileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
