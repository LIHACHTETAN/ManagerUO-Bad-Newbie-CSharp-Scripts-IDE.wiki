# UO.CloseMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отменяет все активные старые серверные меню через CancelForYoko.

## Точный синтаксис

```text
UO.CloseMenu() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Перебирает снимок ServerMenus и отменяет каждую модель. Не удаляет автоматические menu hooks и не закрывает произвольные gump/interface окна.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Отменяет все активные старые серверные меню через CancelForYoko. В этой стадии вызываются `CloseMenu`. Перебирает снимок ServerMenus и отменяет каждую модель. Не удаляет автоматические menu hooks и не закрывает произвольные gump/interface окна.

```csharp
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseMenu

Метод `CloseMenu` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void CloseMenu() => Invoke(() =>
        {
            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())
                menu.CancelForYoko();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseMenu`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Отменить открытые меню

```vb
# Отменить открытые меню
#
# Отменяет все активные старые серверные меню через CancelForYoko.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Отмена относится к старым MenuGump/серверным меню.

    # Отмена относится к старым MenuGump/серверным меню.
    UO.CloseMenu()
END SUB
```

**Разбор параметров и выполнения:**

- Отмена относится к старым MenuGump/серверным меню.

### Удалить hooks и отменить меню

```vb
# Удалить hooks и отменить меню
#
# Отменяет все активные старые серверные меню через CancelForYoko.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Набор автоматического выбора и открытые меню обрабатываются отдельными командами.

    # Набор автоматического выбора и открытые меню обрабатываются отдельными командами.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Разбор параметров и выполнения:**

- Набор автоматического выбора и открытые меню обрабатываются отдельными командами.

### Отменить после просмотра

```vb
# Отменить после просмотра
#
# Отменяет все активные старые серверные меню через CancelForYoko.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Снимок списка сохраняется в items даже после отмены меню.

    # Снимок списка сохраняется в items даже после отмены меню.
    VAR items = UO.GetLastMenuItems()
    UO.Print(STR(GetArrayLength(items)))
    UO.CloseMenu()
END SUB
```

**Разбор параметров и выполнения:**

- Снимок списка сохраняется в items даже после отмены меню.

---

[ru](API-UO-CloseMenu) · [en](API-UO-CloseMenu-en) · [uk](API-UO-CloseMenu-uk) · [de](API-UO-CloseMenu-de) · [fr](API-UO-CloseMenu-fr) · [it](API-UO-CloseMenu-it) · [es](API-UO-CloseMenu-es) · [zh-tw](API-UO-CloseMenu-zh-tw) · [ja](API-UO-CloseMenu-ja) · [ko](API-UO-CloseMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
