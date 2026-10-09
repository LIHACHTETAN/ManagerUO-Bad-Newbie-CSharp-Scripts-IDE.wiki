# UO.MenuPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

MenuPresent прямо викликає WaitingMenu.

## Точний синтаксис

```text
UO.MenuPresent() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer Boolean: 1 - є server menu, 0 - ні.

## Поведінка

- MenuPresent прямо викликає WaitingMenu. Не перевіряє GetGumpsCount, контекстне меню або зареєстровані hooks.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

MenuPresent прямо викликає WaitingMenu.

MenuPresent прямо викликає WaitingMenu. Не перевіряє GetGumpsCount, контекстне меню або зареєстровані hooks.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. MenuPresent

MenuPresent прямо викликає WaitingMenu. Не перевіряє GetGumpsCount, контекстне меню або зареєстровані hooks.

Integer Boolean: 1 - є server menu, 0 - ні.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `MenuPresent`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# MenuPresent прямо викликає WaitingMenu.
#
# Integer Boolean: 1 - є server menu, 0 - ні.

Sub Main()
    # MenuPresent прямо викликає WaitingMenu.

    # MenuPresent прямо викликає WaitingMenu.
    UO.Print(UO.MenuPresent())
End Sub
```

**Пояснення параметрів і виконання:**

- MenuPresent прямо викликає WaitingMenu.

### Явний варіант

```vb
# Явний варіант
#
# MenuPresent прямо викликає WaitingMenu.
#
# Integer Boolean: 1 - є server menu, 0 - ні.

Sub Main()
    # MenuPresent прямо викликає WaitingMenu. Не перевіряє GetGumpsCount, контекстні меню або
    # зареєстровані hooks.

    # MenuPresent прямо викликає WaitingMenu. Не перевіряє GetGumpsCount, контекстне меню або зареєстровані hooks.
    If UO.MenuPresent() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- MenuPresent прямо викликає WaitingMenu. Не перевіряє GetGumpsCount, контекстне меню або зареєстровані hooks.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# MenuPresent прямо викликає WaitingMenu.
#
# Integer Boolean: 1 - є server menu, 0 - ні.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.MenuPresent()
    UO.Wait(500)
    Dim after = UO.MenuPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-MenuPresent) · [en](API-UO-MenuPresent-en) · [uk](API-UO-MenuPresent-uk) · [de](API-UO-MenuPresent-de) · [fr](API-UO-MenuPresent-fr) · [it](API-UO-MenuPresent-it) · [es](API-UO-MenuPresent-es) · [zh-tw](API-UO-MenuPresent-zh-tw) · [ja](API-UO-MenuPresent-ja) · [ko](API-UO-MenuPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
