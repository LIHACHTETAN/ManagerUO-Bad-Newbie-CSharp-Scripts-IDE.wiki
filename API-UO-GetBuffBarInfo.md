# UO.GetBuffBarInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Возвращает снимок buff icons текущего персонажа.

## Точный синтаксис

```text
UO.GetBuffBarInfo() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Array строк формата type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для Timer=uint.MaxValue; иначе max(0,Timer-Time.Ticks). Нет персонажа/иконок — пустой массив.

## Поведение

- Данные берутся из Player.BuffIcons.Values, без запроса серверу. Значение remainingMilliseconds относится к клиентскому таймеру и может быть устаревшим; -1 обозначает неограниченный таймер, а не ошибку. Text может содержать символы |, поэтому не предполагается ровно четыре простых слова.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Возвращает снимок buff icons текущего персонажа. В этой стадии вызываются `GetBuffBarInfo`. Данные берутся из Player.BuffIcons.Values, без запроса серверу. Значение remainingMilliseconds относится к клиентскому таймеру и может быть устаревшим; -1 обозначает неограниченный таймер, а не ошибку. Text может содержать символы |, поэтому не предполагается ровно четыре простых слова.

```csharp
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. StringArray

Метод `StringArray` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `StringArray`.

#### 3. StringArray

Метод `StringArray` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `StringArray`.

#### 4. GetBuffBarInfo

Метод `GetBuffBarInfo` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetBuffBarInfo`.

Итог внешней команды: Array строк формата type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для Timer=uint.MaxValue; иначе max(0,Timer-Time.Ticks). Нет персонажа/иконок — пустой массив.


## Примеры

### Вывести снимок buff bar

```vb
# Вывести снимок buff bar
#
# Возвращает снимок buff icons текущего персонажа.
#
# Array строк формата type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для
# Timer=uint.MaxValue; иначе max(0,Timer-Time.Ticks). Нет персонажа/иконок — пустой массив.

SUB Main()
    # Каждая строка содержит type, graphic, остаток таймера и текст.

    # Каждая строка содержит type, graphic, остаток таймера и текст.
    VAR buffs = UO.GetBuffBarInfo()
    FOR i = 0 TO GetArrayLength(buffs)-1
        UO.Print(buffs[i])
    NEXT
END SUB
```

**Разбор параметров и выполнения:**

- Каждая строка содержит type, graphic, остаток таймера и текст.

### Число известных buffs

```vb
# Число известных buffs
#
# Возвращает снимок buff icons текущего персонажа.
#
# Array строк формата type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для
# Timer=uint.MaxValue; иначе max(0,Timer-Time.Ticks). Нет персонажа/иконок — пустой массив.

SUB Main()
    # Размер отражает текущие клиентские иконки.

    # Размер отражает текущие клиентские иконки.
    VAR buffs = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(buffs)))
END SUB
```

**Разбор параметров и выполнения:**

- Размер отражает текущие клиентские иконки.

### Свежий снимок после паузы

```vb
# Свежий снимок после паузы
#
# Возвращает снимок buff icons текущего персонажа.
#
# Array строк формата type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для
# Timer=uint.MaxValue; иначе max(0,Timer-Time.Ticks). Нет персонажа/иконок — пустой массив.

SUB Main()
    # Новый вызов перечитывает текущий набор; старый массив остаётся снимком.

    # Новый вызов перечитывает текущий набор; старый массив остаётся снимком.
    VAR before = UO.GetBuffBarInfo()
    WAIT(1000)
    VAR after = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(before))+' '+STR(GetArrayLength(after)))
END SUB
```

**Разбор параметров и выполнения:**

- Новый вызов перечитывает текущий набор; старый массив остаётся снимком.

---

[ru](API-UO-GetBuffBarInfo) · [en](API-UO-GetBuffBarInfo-en) · [uk](API-UO-GetBuffBarInfo-uk) · [de](API-UO-GetBuffBarInfo-de) · [fr](API-UO-GetBuffBarInfo-fr) · [it](API-UO-GetBuffBarInfo-it) · [es](API-UO-GetBuffBarInfo-es) · [zh-tw](API-UO-GetBuffBarInfo-zh-tw) · [ja](API-UO-GetBuffBarInfo-ja) · [ko](API-UO-GetBuffBarInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
