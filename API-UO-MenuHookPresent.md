# UO.MenuHookPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает наличие зарегистрированных menu hooks.

## Точный синтаксис

```text
UO.MenuHookPresent() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer Boolean: 1 — _manager.HasMenuHooks, 0 — hooks нет. Само меню может ещё отсутствовать.

## Поведение

- Читает наличие зарегистрированных menu hooks. Не ждёт меню, не проверяет наличие серверного gump и не расходует hook.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает наличие зарегистрированных menu hooks.

Читает наличие зарегистрированных menu hooks. Не ждёт меню, не проверяет наличие серверного gump и не расходует hook.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MenuHookPresent

Читает наличие зарегистрированных menu hooks. Не ждёт меню, не проверяет наличие серверного gump и не расходует hook.

Integer Boolean: 1 — _manager.HasMenuHooks, 0 — hooks нет. Само меню может ещё отсутствовать.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MenuHookPresent`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает наличие зарегистрированных menu hooks.
#
# Integer Boolean: 1 — _manager.HasMenuHooks, 0 — hooks нет. Само меню может ещё отсутствовать.

Sub Main()
    # Читает наличие зарегистрированных menu hooks.

    # Читает наличие зарегистрированных menu hooks.
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Разбор параметров и выполнения:**

- Читает наличие зарегистрированных menu hooks.

### Явный вариант

```vb
# Явный вариант
#
# Читает наличие зарегистрированных menu hooks.
#
# Integer Boolean: 1 — _manager.HasMenuHooks, 0 — hooks нет. Само меню может ещё отсутствовать.

Sub Main()
    # Читает наличие зарегистрированных menu hooks. Не ждёт меню, не проверяет наличие серверного
    # gump и не расходует hook.

    # Читает наличие зарегистрированных menu hooks. Не ждёт меню, не проверяет наличие серверного gump и не расходует hook.
    UO.WaitMenu("Craft", "Tools")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Разбор параметров и выполнения:**

- Читает наличие зарегистрированных menu hooks. Не ждёт меню, не проверяет наличие серверного gump и не расходует hook.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает наличие зарегистрированных menu hooks.
#
# Integer Boolean: 1 — _manager.HasMenuHooks, 0 — hooks нет. Само меню может ещё отсутствовать.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.MenuHookPresent()
    UO.Wait(500)
    Dim after = UO.MenuHookPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-MenuHookPresent) · [en](API-UO-MenuHookPresent-en) · [uk](API-UO-MenuHookPresent-uk) · [de](API-UO-MenuHookPresent-de) · [fr](API-UO-MenuHookPresent-fr) · [it](API-UO-MenuHookPresent-it) · [es](API-UO-MenuHookPresent-es) · [zh-tw](API-UO-MenuHookPresent-zh-tw) · [ja](API-UO-MenuHookPresent-ja) · [ko](API-UO-MenuHookPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
