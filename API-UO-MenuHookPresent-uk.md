# UO.MenuHookPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає наявність зареєстрованих menu hooks.

## Точний синтаксис

```text
UO.MenuHookPresent() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks немає. Саме меню може ще бути відсутнім.

## Поведінка

- Читає наявність зареєстрованих menu hooks. Не чекає на меню, не перевіряє наявність серверного gump і не витрачає hook.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає наявність зареєстрованих menu hooks.

Читає наявність зареєстрованих menu hooks. Не чекає на меню, не перевіряє наявність серверного gump і не витрачає hook.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. MenuHookPresent

Читає наявність зареєстрованих menu hooks. Не чекає на меню, не перевіряє наявність серверного gump і не витрачає hook.

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks немає. Саме меню може ще бути відсутнім.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `MenuHookPresent`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає наявність зареєстрованих menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks немає. Саме меню може ще бути відсутнім.

Sub Main()
    # Читає наявність зареєстрованих menu hooks.

    # Читає наявність зареєстрованих menu hooks.
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Пояснення параметрів і виконання:**

- Читає наявність зареєстрованих menu hooks.

### Явний варіант

```vb
# Явний варіант
#
# Читає наявність зареєстрованих menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks немає. Саме меню може ще бути відсутнім.

Sub Main()
    # Читає наявність зареєстрованих menu hooks. Не чекає меню, не перевіряє наявність серверного
    # gump і не витрачає hook.

    # Читає наявність зареєстрованих menu hooks. Не чекає на меню, не перевіряє наявність серверного gump і не витрачає hook.
    UO.WaitMenu("Craft", "Tools")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Пояснення параметрів і виконання:**

- Читає наявність зареєстрованих menu hooks. Не чекає на меню, не перевіряє наявність серверного gump і не витрачає hook.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає наявність зареєстрованих menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks немає. Саме меню може ще бути відсутнім.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.MenuHookPresent()
    UO.Wait(500)
    Dim after = UO.MenuHookPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-MenuHookPresent) · [en](API-UO-MenuHookPresent-en) · [uk](API-UO-MenuHookPresent-uk) · [de](API-UO-MenuHookPresent-de) · [fr](API-UO-MenuHookPresent-fr) · [it](API-UO-MenuHookPresent-it) · [es](API-UO-MenuHookPresent-es) · [zh-tw](API-UO-MenuHookPresent-zh-tw) · [ja](API-UO-MenuHookPresent-ja) · [ko](API-UO-MenuHookPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
