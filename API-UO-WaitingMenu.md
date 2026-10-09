# UO.WaitingMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает _world.ServerMenus.Snapshot().Length != 0.

## Точный синтаксис

```text
UO.WaitingMenu() -> Integer
```

## Параметры

Параметров нет.

## Возвращает

Integer Boolean: 1 — в ServerMenus есть хотя бы одно меню, 0 — нет. Это наличие меню, не ожидание скрипта.

## Поведение

- Читает _world.ServerMenus.Snapshot().Length != 0. Legacy server menus отделены от обычных серверных gumps и контекстного меню.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. WaitingMenu

Читает _world.ServerMenus.Snapshot().Length != 0.

Читает _world.ServerMenus.Snapshot().Length != 0. Legacy server menus отделены от обычных серверных gumps и контекстного меню.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitingMenu`.

#### 2. WaitingMenu

Читает _world.ServerMenus.Snapshot().Length != 0. Legacy server menus отделены от обычных серверных gumps и контекстного меню.

Integer Boolean: 1 — в ServerMenus есть хотя бы одно меню, 0 — нет. Это наличие меню, не ожидание скрипта.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitingMenu`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 — в ServerMenus есть хотя бы одно меню, 0 — нет. Это наличие меню, не
# ожидание скрипта.

Sub Main()
    # Читает _world.ServerMenus.Snapshot().Length != 0.

    # Читает _world.ServerMenus.Snapshot().Length != 0.
    UO.Print(UO.WaitingMenu())
End Sub
```

**Разбор параметров и выполнения:**

- Читает _world.ServerMenus.Snapshot().Length != 0.

### Явный вариант

```vb
# Явный вариант
#
# Читает _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 — в ServerMenus есть хотя бы одно меню, 0 — нет. Это наличие меню, не
# ожидание скрипта.

Sub Main()
    # Читает _world.ServerMenus.Snapshot().Length != 0. Legacy server menus отделены от обычных
    # серверных gumps и контекстного меню.

    # Читает _world.ServerMenus.Snapshot().Length != 0. Legacy server menus отделены от обычных серверных gumps и контекстного меню.
    If UO.WaitingMenu() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Читает _world.ServerMenus.Snapshot().Length != 0. Legacy server menus отделены от обычных серверных gumps и контекстного меню.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 — в ServerMenus есть хотя бы одно меню, 0 — нет. Это наличие меню, не
# ожидание скрипта.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.WaitingMenu()
    UO.Wait(500)
    Dim after = UO.WaitingMenu()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-WaitingMenu) · [en](API-UO-WaitingMenu-en) · [uk](API-UO-WaitingMenu-uk) · [de](API-UO-WaitingMenu-de) · [fr](API-UO-WaitingMenu-fr) · [it](API-UO-WaitingMenu-it) · [es](API-UO-WaitingMenu-es) · [zh-tw](API-UO-WaitingMenu-zh-tw) · [ja](API-UO-WaitingMenu-ja) · [ko](API-UO-WaitingMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
