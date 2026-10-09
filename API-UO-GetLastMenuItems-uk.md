# UO.GetLastMenuItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає пункти відкритого старого серверного меню.

## Точний синтаксис

```text
UO.GetLastMenuItems() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Array рядків. Рядки імен/описів пунктів GetYokoItems. Відсутнє відповідне меню дає порожній масив.

## Поведінка

- Вибирається останнє меню знімка ServerMenus. Команда не відкриває меню, не ставить hook та не вибирає пункт. Це не контекстне меню та не звичайний серверний gump.
- Порядок відповідає пунктам моделі. Список є знімком; наступні зміни меню не оновлюють збережений масив.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає пункти відкритого старого серверного меню. У цій стадії викликаються `GetLastMenuItems`. Вибирається останнє меню знімка ServerMenus. Команда не відкриває меню, не ставить hook та не вибирає пункт. Це не контекстне меню та не звичайний серверний gump. Порядок відповідає пунктам моделі. Список є знімком; наступні зміни меню не оновлюють збережений масив.

```csharp
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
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

#### 4. GetLastMenuItems

Метод `GetLastMenuItems` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string[] GetLastMenuItems() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>());
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLastMenuItems`.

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

Підсумок зовнішньої команди: Array рядків. Рядки імен/описів пунктів GetYokoItems. Відсутнє відповідне меню дає порожній масив.


## Приклади

### Вивести усі пункти

```vb
# Вивести усі пункти
#
# Читає пункти відкритого старого серверного меню.
#
# Array рядків. Рядки імен/описів пунктів GetYokoItems. Відсутнє відповідне меню дає порожній
# масив.

SUB Main()
    # Порожній масив безпечно обробляється циклом.

    # Порожній масив безпечно обробляється циклом.
    VAR items = UO.GetLastMenuItems()
    FOR i = 0 TO GetArrayLength(items)-1
        UO.Print(items[i])
    NEXT
END SUB
```

**Пояснення параметрів і виконання:**

- Порожній масив безпечно обробляється циклом.

### Перший пункт

```vb
# Перший пункт
#
# Читає пункти відкритого старого серверного меню.
#
# Array рядків. Рядки імен/описів пунктів GetYokoItems. Відсутнє відповідне меню дає порожній
# масив.

SUB Main()
    # Індекс 0 читається лише після перевірки розміру.

    # Індекс 0 читається лише після перевірки розміру.
    VAR items = UO.GetLastMenuItems()
    IF GetArrayLength(items) > 0 THEN
        UO.Print(items[0])
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Індекс 0 читається лише після перевірки розміру.

### Зберегти знімок перед закриттям

```vb
# Зберегти знімок перед закриттям
#
# Читає пункти відкритого старого серверного меню.
#
# Array рядків. Рядки імен/описів пунктів GetYokoItems. Відсутнє відповідне меню дає порожній
# масив.

SUB Main()
    # Масив залишається доступним після скасування серверного меню.

    # Масив залишається доступним після скасування серверного меню.
    VAR items = UO.GetLastMenuItems()
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Пояснення параметрів і виконання:**

- Масив залишається доступним після скасування серверного меню.

---

[ru](API-UO-GetLastMenuItems) · [en](API-UO-GetLastMenuItems-en) · [uk](API-UO-GetLastMenuItems-uk) · [de](API-UO-GetLastMenuItems-de) · [fr](API-UO-GetLastMenuItems-fr) · [it](API-UO-GetLastMenuItems-it) · [es](API-UO-GetLastMenuItems-es) · [zh-tw](API-UO-GetLastMenuItems-zh-tw) · [ja](API-UO-GetLastMenuItems-ja) · [ko](API-UO-GetLastMenuItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
