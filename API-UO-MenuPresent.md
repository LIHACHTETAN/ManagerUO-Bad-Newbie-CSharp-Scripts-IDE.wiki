# UO.MenuPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

MenuPresent прямо вызывает WaitingMenu.

## Точный синтаксис

```text
UO.MenuPresent() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer Boolean: 1 — есть server menu, 0 — нет.

## Поведение

- MenuPresent прямо вызывает WaitingMenu. Не проверяет GetGumpsCount, контекстные меню или зарегистрированные hooks.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

MenuPresent прямо вызывает WaitingMenu.

MenuPresent прямо вызывает WaitingMenu. Не проверяет GetGumpsCount, контекстные меню или зарегистрированные hooks.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MenuPresent

MenuPresent прямо вызывает WaitingMenu. Не проверяет GetGumpsCount, контекстные меню или зарегистрированные hooks.

Integer Boolean: 1 — есть server menu, 0 — нет.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MenuPresent`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# MenuPresent прямо вызывает WaitingMenu.
#
# Integer Boolean: 1 — есть server menu, 0 — нет.

Sub Main()
    # MenuPresent прямо вызывает WaitingMenu.

    # MenuPresent прямо вызывает WaitingMenu.
    UO.Print(UO.MenuPresent())
End Sub
```

**Разбор параметров и выполнения:**

- MenuPresent прямо вызывает WaitingMenu.

### Явный вариант

```vb
# Явный вариант
#
# MenuPresent прямо вызывает WaitingMenu.
#
# Integer Boolean: 1 — есть server menu, 0 — нет.

Sub Main()
    # MenuPresent прямо вызывает WaitingMenu. Не проверяет GetGumpsCount, контекстные меню или
    # зарегистрированные hooks.

    # MenuPresent прямо вызывает WaitingMenu. Не проверяет GetGumpsCount, контекстные меню или зарегистрированные hooks.
    If UO.MenuPresent() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Разбор параметров и выполнения:**

- MenuPresent прямо вызывает WaitingMenu. Не проверяет GetGumpsCount, контекстные меню или зарегистрированные hooks.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# MenuPresent прямо вызывает WaitingMenu.
#
# Integer Boolean: 1 — есть server menu, 0 — нет.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.MenuPresent()
    UO.Wait(500)
    Dim after = UO.MenuPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-MenuPresent) · [en](API-UO-MenuPresent-en) · [uk](API-UO-MenuPresent-uk) · [de](API-UO-MenuPresent-de) · [fr](API-UO-MenuPresent-fr) · [it](API-UO-MenuPresent-it) · [es](API-UO-MenuPresent-es) · [zh-tw](API-UO-MenuPresent-zh-tw) · [ja](API-UO-MenuPresent-ja) · [ko](API-UO-MenuPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
