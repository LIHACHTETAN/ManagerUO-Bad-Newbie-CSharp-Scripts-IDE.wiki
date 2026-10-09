# UO.ClearContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє поточну локальну модель контекстного меню.

## Точний синтаксис

```text
UO.ClearContextMenu() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Викликає Dispose у ServerMenus.Context, якщо модель є; нове серверне меню може з'явитись після наступного запиту. Це не CloseMenu.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє поточну локальну модель контекстного меню. У цій стадії викликаються `ClearContextMenu`. Викликає Dispose у ServerMenus.Context, якщо модель є; нове серверне меню може з'явитись після наступного запиту. Це не CloseMenu.

```csharp
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ClearContextMenu

Метод `ClearContextMenu` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ClearContextMenu`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Очистити стан

```vb
# Очистити стан
#
# Видаляє поточну локальну модель контекстного меню.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видаляє поточну локальну модель контекстного меню.

    # Видаляє поточну локальну модель контекстного меню.
    UO.ClearContextMenu()
END SUB
```

**Пояснення параметрів і виконання:**

- Видаляє поточну локальну модель контекстного меню.

### Очистити після налаштування

```vb
# Очистити після налаштування
#
# Видаляє поточну локальну модель контекстного меню.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Зняти локальне контекстне меню після прочитання знімка.

    # Зняти локальне контекстне меню після прочитання знімка.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Пояснення параметрів і виконання:**

- Зняти локальне контекстне меню після прочитання знімка.

### Повторне очищення

```vb
# Повторне очищення
#
# Видаляє поточну локальну модель контекстного меню.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очистка порожнього набору допустима і не створює нового настроювання.

    # Очистка порожнього набору допустима і не створює нового настроювання.
    UO.ClearContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Пояснення параметрів і виконання:**

- Очистка порожнього набору допустима і не створює нового настроювання.

---

[ru](API-UO-ClearContextMenu) · [en](API-UO-ClearContextMenu-en) · [uk](API-UO-ClearContextMenu-uk) · [de](API-UO-ClearContextMenu-de) · [fr](API-UO-ClearContextMenu-fr) · [it](API-UO-ClearContextMenu-it) · [es](API-UO-ClearContextMenu-es) · [zh-tw](API-UO-ClearContextMenu-zh-tw) · [ja](API-UO-ClearContextMenu-ja) · [ko](API-UO-ClearContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
