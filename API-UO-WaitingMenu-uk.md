# UO.WaitingMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає _world.ServerMenus.Snapshot().Length != 0.

## Точний синтаксис

```text
UO.WaitingMenu() -> Integer
```

## Параметри

Параметрів немає.

## Повертає

Integer Boolean: 1 - у ServerMenus є хоча б одне меню, 0 - ні. Це наявність меню, не очікування на скрипт.

## Поведінка

- Читає _world.ServerMenus.Snapshot().Length != 0. Legacy server menus відокремлені від звичайних серверних gumps та контекстного меню.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. WaitingMenu

Читає _world.ServerMenus.Snapshot().Length != 0.

Читає _world.ServerMenus.Snapshot().Length != 0. Legacy server menus відокремлені від звичайних серверних gumps та контекстного меню.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitingMenu`.

#### 2. WaitingMenu

Читає _world.ServerMenus.Snapshot().Length != 0. Legacy server menus відокремлені від звичайних серверних gumps та контекстного меню.

Integer Boolean: 1 - у ServerMenus є хоча б одне меню, 0 - ні. Це наявність меню, не очікування на скрипт.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitingMenu`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - у ServerMenus є хоча б одне меню, 0 - ні. Це наявність меню, не
# очікування на скрипт.

Sub Main()
    # Читає _world.ServerMenus.Snapshot().Length != 0.

    # Читає _world.ServerMenus.Snapshot().Length != 0.
    UO.Print(UO.WaitingMenu())
End Sub
```

**Пояснення параметрів і виконання:**

- Читає _world.ServerMenus.Snapshot().Length != 0.

### Явний варіант

```vb
# Явний варіант
#
# Читає _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - у ServerMenus є хоча б одне меню, 0 - ні. Це наявність меню, не
# очікування на скрипт.

Sub Main()
    # Читає _world.ServerMenus.Snapshot().Length != 0. Legacy server menus відокремлені від звичайних
    # серверних gumps та контекстного меню.

    # Читає _world.ServerMenus.Snapshot().Length != 0. Legacy server menus відокремлені від звичайних серверних gumps та контекстного меню.
    If UO.WaitingMenu() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Читає _world.ServerMenus.Snapshot().Length != 0. Legacy server menus відокремлені від звичайних серверних gumps та контекстного меню.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - у ServerMenus є хоча б одне меню, 0 - ні. Це наявність меню, не
# очікування на скрипт.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.WaitingMenu()
    UO.Wait(500)
    Dim after = UO.WaitingMenu()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-WaitingMenu) · [en](API-UO-WaitingMenu-en) · [uk](API-UO-WaitingMenu-uk) · [de](API-UO-WaitingMenu-de) · [fr](API-UO-WaitingMenu-fr) · [it](API-UO-WaitingMenu-it) · [es](API-UO-WaitingMenu-es) · [zh-tw](API-UO-WaitingMenu-zh-tw) · [ja](API-UO-WaitingMenu-ja) · [ko](API-UO-WaitingMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
