# UO.CloseMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Скасує всі активні старі серверні меню через CancelForYoko.

## Точний синтаксис

```text
UO.CloseMenu() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Перебирає знімок ServerMenus та скасовує кожну модель. Не видаляє автоматичні menu hooks і не закриває довільні вікна gump/interface.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Скасує всі активні старі серверні меню через CancelForYoko. У цій стадії викликаються `CloseMenu`. Перебирає знімок ServerMenus та скасовує кожну модель. Не видаляє автоматичні menu hooks та не закриває довільні gump/interface вікна.

```csharp
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. CloseMenu

Метод `CloseMenu` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void CloseMenu() => Invoke(() =>
        {
            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())
                menu.CancelForYoko();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CloseMenu`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Скасувати відкриті меню

```vb
# Скасувати відкриті меню
#
# Скасує всі активні старі серверні меню через CancelForYoko.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Скасування стосується старих MenuGump/серверних меню.

    # Скасування стосується старих MenuGump/серверних меню.
    UO.CloseMenu()
END SUB
```

**Пояснення параметрів і виконання:**

- Скасування стосується старих MenuGump/серверних меню.

### Видалити hooks та скасувати меню

```vb
# Видалити hooks та скасувати меню
#
# Скасує всі активні старі серверні меню через CancelForYoko.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Набір автоматичного вибору та відкриті меню обробляються окремими командами.

    # Набір автоматичного вибору та відкриті меню обробляються окремими командами.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Пояснення параметрів і виконання:**

- Набір автоматичного вибору та відкриті меню обробляються окремими командами.

### Скасувати після перегляду

```vb
# Скасувати після перегляду
#
# Скасує всі активні старі серверні меню через CancelForYoko.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Знімок списку зберігається у items навіть після скасування меню.

    # Знімок списку зберігається у items навіть після скасування меню.
    VAR items = UO.GetLastMenuItems()
    UO.Print(STR(GetArrayLength(items)))
    UO.CloseMenu()
END SUB
```

**Пояснення параметрів і виконання:**

- Знімок списку зберігається у items навіть після скасування меню.

---

[ru](API-UO-CloseMenu) · [en](API-UO-CloseMenu-en) · [uk](API-UO-CloseMenu-uk) · [de](API-UO-CloseMenu-de) · [fr](API-UO-CloseMenu-fr) · [it](API-UO-CloseMenu-it) · [es](API-UO-CloseMenu-es) · [zh-tw](API-UO-CloseMenu-zh-tw) · [ja](API-UO-CloseMenu-ja) · [ko](API-UO-CloseMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
