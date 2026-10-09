# UO.CancelMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.

## Точный синтаксис

```text
UO.CancelMenu() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Вызывает ClearMenuHooks менеджера. Удаляются однократные и постоянные правила выбора, включая AutoMenu и WaitMenu. Уже открытые меню эта команда не закрывает; для этого служит CloseMenu.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента. В этой стадии вызываются `ClearMenuHooks`. Вызывает ClearMenuHooks менеджера. Удаляются однократные и постоянные правила выбора, включая AutoMenu и WaitMenu. Уже открытые меню эта команда не закрывает; для этого служит CloseMenu.

```csharp
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. ClearMenuHooks

Метод `ClearMenuHooks` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClearMenuHooks`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Снять все hooks

```vb
# Снять все hooks
#
# Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удаление относится ко всему набору menu hooks клиента.

    # Удаление относится ко всему набору menu hooks клиента.
    UO.CancelMenu()
END SUB
```

**Разбор параметров и выполнения:**

- Удаление относится ко всему набору menu hooks клиента.

### Ограничить действие AutoMenu

```vb
# Ограничить действие AutoMenu
#
# Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Hook сразу удаляется; будущие совпавшие меню больше не выбираются автоматически.

    # Hook сразу удаляется; будущие совпавшие меню больше не выбираются автоматически.
    UO.AutoMenu('Choose material', 'Iron')
    UO.CancelMenu()
END SUB
```

**Разбор параметров и выполнения:**

- Hook сразу удаляется; будущие совпавшие меню больше не выбираются автоматически.

### Остановить автоматический выбор и закрыть меню

```vb
# Остановить автоматический выбор и закрыть меню
#
# Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Первая команда удаляет hooks; вторая отдельно отменяет открытые старые меню.

    # Первая команда удаляет hooks; вторая отдельно отменяет открытые старые меню.
    UO.CancelMenu()
    UO.CloseMenu()
END SUB
```

**Разбор параметров и выполнения:**

- Первая команда удаляет hooks; вторая отдельно отменяет открытые старые меню.

---

[ru](API-UO-CancelMenu) · [en](API-UO-CancelMenu-en) · [uk](API-UO-CancelMenu-uk) · [de](API-UO-CancelMenu-de) · [fr](API-UO-CancelMenu-fr) · [it](API-UO-CancelMenu-it) · [es](API-UO-CancelMenu-es) · [zh-tw](API-UO-CancelMenu-zh-tw) · [ja](API-UO-CancelMenu-ja) · [ko](API-UO-CancelMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
