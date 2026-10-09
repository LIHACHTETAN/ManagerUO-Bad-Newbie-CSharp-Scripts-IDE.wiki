# UO.ClearContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет текущую локальную модель контекстного меню.

## Точный синтаксис

```text
UO.ClearContextMenu() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Вызывает Dispose у ServerMenus.Context, если модель есть; новое серверное меню может появиться после следующего запроса. Это не CloseMenu.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Удаляет текущую локальную модель контекстного меню. В этой стадии вызываются `ClearContextMenu`. Вызывает Dispose у ServerMenus.Context, если модель есть; новое серверное меню может появиться после следующего запроса. Это не CloseMenu.

```csharp
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClearContextMenu

Метод `ClearContextMenu` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClearContextMenu`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Очистить состояние

```vb
# Очистить состояние
#
# Удаляет текущую локальную модель контекстного меню.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удаляет текущую локальную модель контекстного меню.

    # Удаляет текущую локальную модель контекстного меню.
    UO.ClearContextMenu()
END SUB
```

**Разбор параметров и выполнения:**

- Удаляет текущую локальную модель контекстного меню.

### Очистить после настройки

```vb
# Очистить после настройки
#
# Удаляет текущую локальную модель контекстного меню.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Снять локальное контекстное меню после чтения снимка.

    # Снять локальное контекстное меню после чтения снимка.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Разбор параметров и выполнения:**

- Снять локальное контекстное меню после чтения снимка.

### Повторная очистка

```vb
# Повторная очистка
#
# Удаляет текущую локальную модель контекстного меню.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очистка пустого набора допустима и не создаёт новую настройку.

    # Очистка пустого набора допустима и не создаёт новую настройку.
    UO.ClearContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Разбор параметров и выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

---

[ru](API-UO-ClearContextMenu) · [en](API-UO-ClearContextMenu-en) · [uk](API-UO-ClearContextMenu-uk) · [de](API-UO-ClearContextMenu-de) · [fr](API-UO-ClearContextMenu-fr) · [it](API-UO-ClearContextMenu-it) · [es](API-UO-ClearContextMenu-es) · [zh-tw](API-UO-ClearContextMenu-zh-tw) · [ja](API-UO-ClearContextMenu-ja) · [ko](API-UO-ClearContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
