# UO.GetBuffBarInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає знімок поточного персонажа buff icons.

## Точний синтаксис

```text
UO.GetBuffBarInfo() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Array рядків формату type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для Timer=uint.MaxValue; інакше max(0,Timer-Time.Ticks). Немає персонажа/іконок – порожній масив.

## Поведінка

- Дані беруться із Player.BuffIcons.Values, без запиту серверу. Значення remainingMilliseconds відноситься до таймера клієнта і може бути застарілим; -1 означає необмежений таймер, а не помилку. Text може містити символи |, тому передбачається рівно чотири простих слова.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Повертає знімок поточного персонажа buff icons. У цій стадії викликаються `GetBuffBarInfo`. Дані беруться із Player.BuffIcons.Values, без запиту серверу. Значення remainingMilliseconds відноситься до таймера клієнта і може бути застарілим; -1 означає необмежений таймер, а не помилку. Text може містити символи |, тому передбачається рівно чотири простих слова.

```csharp
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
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

#### 4. GetBuffBarInfo

Метод `GetBuffBarInfo` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetBuffBarInfo`.

Підсумок зовнішньої команди: Array рядків формату type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для Timer=uint.MaxValue; інакше max(0,Timer-Time.Ticks). Немає персонажа/іконок – порожній масив.


## Приклади

### Вивести знімок buff bar

```vb
# Вивести знімок buff bar
#
# Повертає знімок поточного персонажа buff icons.
#
# Array рядків формату type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для
# Timer=uint.MaxValue; інакше max(0,Timer-Time.Ticks). Немає персонажа/іконок – порожній масив.

SUB Main()
    # Кожен рядок містить type, graphic, залишок таймера та текст.

    # Кожен рядок містить type, graphic, залишок таймера та текст.
    VAR buffs = UO.GetBuffBarInfo()
    FOR i = 0 TO GetArrayLength(buffs)-1
        UO.Print(buffs[i])
    NEXT
END SUB
```

**Пояснення параметрів і виконання:**

- Кожен рядок містить type, graphic, залишок таймера та текст.

### Число відомих buffs

```vb
# Число відомих buffs
#
# Повертає знімок поточного персонажа buff icons.
#
# Array рядків формату type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для
# Timer=uint.MaxValue; інакше max(0,Timer-Time.Ticks). Немає персонажа/іконок – порожній масив.

SUB Main()
    # Розмір відбиває поточні клієнтські іконки.

    # Розмір відбиває поточні клієнтські іконки.
    VAR buffs = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(buffs)))
END SUB
```

**Пояснення параметрів і виконання:**

- Розмір відбиває поточні клієнтські іконки.

### Свіжий знімок після паузи

```vb
# Свіжий знімок після паузи
#
# Повертає знімок поточного персонажа buff icons.
#
# Array рядків формату type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для
# Timer=uint.MaxValue; інакше max(0,Timer-Time.Ticks). Немає персонажа/іконок – порожній масив.

SUB Main()
    # Новий дзвінок перечитує поточний набір; Старий масив залишається знімком.

    # Новий дзвінок перечитує поточний набір; Старий масив залишається знімком.
    VAR before = UO.GetBuffBarInfo()
    WAIT(1000)
    VAR after = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(before))+' '+STR(GetArrayLength(after)))
END SUB
```

**Пояснення параметрів і виконання:**

- Новий дзвінок перечитує поточний набір; Старий масив залишається знімком.

---

[ru](API-UO-GetBuffBarInfo) · [en](API-UO-GetBuffBarInfo-en) · [uk](API-UO-GetBuffBarInfo-uk) · [de](API-UO-GetBuffBarInfo-de) · [fr](API-UO-GetBuffBarInfo-fr) · [it](API-UO-GetBuffBarInfo-it) · [es](API-UO-GetBuffBarInfo-es) · [zh-tw](API-UO-GetBuffBarInfo-zh-tw) · [ja](API-UO-GetBuffBarInfo-ja) · [ko](API-UO-GetBuffBarInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
