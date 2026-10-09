# UO.GetContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає рядки пунктів поточної моделі контекстного меню.

## Точний синтаксис

```text
UO.GetContextMenu() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Array рядків із ServerMenus.Context.GetYokoItems(); за відсутності моделі - порожній масив.

## Поведінка

- Не надсилає RequestContextMenu і не чекає на серверну відповідь. Щоб отримати нове меню, спочатку окремо запитайте його та дочекайтеся появи моделі. ClearContextMenu видаляє модель після прочитання.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає рядки пунктів поточної моделі контекстного меню. У цій стадії викликаються `GetContextMenu`. Не надсилає RequestContextMenu і не чекає на серверну відповідь. Щоб отримати нове меню, спочатку окремо запитайте його та дочекайтеся появи моделі. ClearContextMenu видаляє модель після прочитання.

```csharp
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. StringArray

Метод `StringArray` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `StringArray`.

#### 3. StringArray

Метод `StringArray` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `StringArray`.

#### 4. GetContextMenu

Метод `GetContextMenu` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetContextMenu`.

#### 5. GetYokoItems

Метод `GetYokoItems` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal string[] GetYokoItems() => Items.Select(i => i.Name).ToArray();
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; функція `GetYokoItems`.

#### 6. GetYokoItems

Метод `GetYokoItems` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal string[] GetYokoItems() => IsDisposed ? Array.Empty<string>() : _data.Items.Select(item =>
        $"0x{item.Index:X4}|0x{item.Cliloc:X8}|{Client.UO.FileManager.Clilocs.GetString(item.Cliloc)}|0x{item.Flags:X4}|0x{item.Hue:X4}").ToArray();
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; функція `GetYokoItems`.

Підсумок зовнішньої команди: Array рядків із ServerMenus.Context.GetYokoItems(); за відсутності моделі - порожній масив.


## Приклади

### Прочитати поточне меню

```vb
# Прочитати поточне меню
#
# Читає рядки пунктів поточної моделі контекстного меню.
#
# Array рядків із ServerMenus.Context.GetYokoItems(); за відсутності моделі - порожній масив.

SUB Main()
    # Читається вже існуюча модель.

    # Читається вже існуюча модель.
    VAR entries = UO.GetContextMenu()
    FOR i = 0 TO GetArrayLength(entries)-1
        UO.Print(entries[i])
    NEXT
END SUB
```

**Пояснення параметрів і виконання:**

- Читається вже існуюча модель.

### Запитати та прочитати пізніше

```vb
# Запитати та прочитати пізніше
#
# Читає рядки пунктів поточної моделі контекстного меню.
#
# Array рядків із ServerMenus.Context.GetYokoItems(); за відсутності моделі - порожній масив.

SUB Main()
    # 500 мс - пауза прикладу, не гарантія відповіді сервера; порожній масив допустимо.

    # 500 мс - пауза прикладу, не гарантія відповіді сервера; порожній масив допустимо.
    UO.RequestContextMenu(UO.Self())
    WAIT(500)
    VAR entries = UO.GetContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Пояснення параметрів і виконання:**

- 500 мс - пауза прикладу, не гарантія відповіді сервера; порожній масив допустимо.

### Знімок перед очищенням

```vb
# Знімок перед очищенням
#
# Читає рядки пунктів поточної моделі контекстного меню.
#
# Array рядків із ServerMenus.Context.GetYokoItems(); за відсутності моделі - порожній масив.

SUB Main()
    # Збережений масив не зникає після очищення моделі меню.

    # Збережений масив не зникає після очищення моделі меню.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Пояснення параметрів і виконання:**

- Збережений масив не зникає після очищення моделі меню.

---

[ru](API-UO-GetContextMenu) · [en](API-UO-GetContextMenu-en) · [uk](API-UO-GetContextMenu-uk) · [de](API-UO-GetContextMenu-de) · [fr](API-UO-GetContextMenu-fr) · [it](API-UO-GetContextMenu-it) · [es](API-UO-GetContextMenu-es) · [zh-tw](API-UO-GetContextMenu-zh-tw) · [ja](API-UO-GetContextMenu-ja) · [ko](API-UO-GetContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
