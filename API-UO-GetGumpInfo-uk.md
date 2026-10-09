# UO.GetGumpInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає узгоджений знімок одного серверного гампа та його елементів.

## Точний синтаксис

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```

## Параметри

- `GumpIndex` — Обов’язковий Integer: індекс від 0 до GetGumpsCount()-1. Це не serial і не GumpID. Від’ємний індекс та індекс поза списком недійсні. Відкриття, закриття або зміна порядку вікон змінюють індекси.

## Повертає

Array із п’яти полів: [0] Integer serial; [1] Integer GumpID; [2] Array<String> непорожніх текстів; [3] Array<String> описів звичайних кнопок; [4] Array<String> усіх живих елементів, включно з вкладеними. Недійсний, закритий або ігнорований гамп повертає []. ID зі старшим бітом — від’ємні Integer; Hex показує їхні біти.

## Поведінка

- Увесь знімок копіюється одним запитом ігрового потоку. Подальші зміни або закриття вікна не змінюють масиви. Список містить лише активні серверні гампи; локальні вікна рюкзака, мапи та налаштувань не входять до нього.
- Це масив BASIC, а не запис Pascal TGumpInfo чи початковий пакет розмітки. Опис містить тип, page, ID, X/Y та розміри; для кнопок — ButtonID, action, toPage і графіку; для перемикачів — checked та графіку inactive/active. Текст може містити пробіли та знаки =. Радіокнопки входять до [4], а не [3].
- AddGumpIgnoreByID/BySerial приховують результат цього читання в поточному скрипті; ClearGumpsIgnore скидає фільтр. GetGumpsCount не змінюється. Порожні масиви текстів можливі й у наявного гампа. Довжину масиву читає GetArrayLength, а не Len.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Повертає узгоджений знімок ідентифікаторів та елементів одного серверного гампа. У цій стадії викликаються `GetGumpId`, `GetGumpSerial`, `GetGumpTextLines`, `GetGumpButtonsDescription`, `GetGumpFullLines`. Читається чи змінюється стан `IgnoredGumpIds`, `IgnoredGumpSerials`. Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку. Увесь знімок копіюється в одному запиті ігрового потоку. Зміни/закриття вікна після повернення не змінюють збережений масив. Це формат BASIC API проекту, а не Pascal TGumpInfo: іменовані поля Pascal не підтримуються. Елементи представлені рядками опису поточних контролів, а чи не вихідним пакетом розмітки. В описі контролю вказані тип, сторінка, розмір ID, X/Y. Кнопки додатково містять ButtonID, action, toPage та graphic; перемикачі - ID, checked, inactive/active. Тексти можуть містити пробіли та знаки =; Рядок не можна безумовно розбирати за пробілами. AddGumpIgnoreByID/AddGumpIgnoreBySerial приховують результат лише цього читання у поточному скрипті; ClearGumpsIgnore знімає ці фільтри. GetGumpsCount не зменшується.

```csharp
case "getgumpinfo":
                {
                    int index = Arg(0);
                    GumpSnapshot snapshot;
                    if (bridge is IApiGumpAccess reader)
                        snapshot = reader.ReadGump(index);
                    else
                    {
                        int id = bridge.GetGumpId(index);
                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,
                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));
                    }
                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)
                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),
                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)
                    });
                }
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

#### 4. GetGumpId

Метод `GetGumpId` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGumpId`.

#### 5. GetGumpSerial

Метод `GetGumpSerial` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGumpSerial`.

#### 6. GetGumpTextLines

Метод `GetGumpTextLines` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGumpTextLines`.

#### 7. GetGumpButtonsDescription

Метод `GetGumpButtonsDescription` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGumpButtonsDescription`.

#### 8. GetGumpFullLines

Метод `GetGumpFullLines` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGumpFullLines`.

Підсумок зовнішньої команди: Array - рівно п'ять елементів: [0] Integer serial; [1] Integer GumpID; [2] Array<String> непустих текстів; [3] Array<String> описів звичайних кнопок; [4] Array<String> опис всіх живих елементів, включаючи вкладені. Недійсний/закритий або ігмпований цим скриптом гамп дає порожній масив []. ID зі старшим бітом представлені негативним Integer. Порожній текстовий масив сам собою означає відсутність вікна.


## Приклади

### Прочитати обидва ID

```vb
# Прочитати обидва ID
#
# Читає узгоджений знімок одного серверного гампа та його елементів.
#
# Array із п’яти полів: [0] Integer serial; [1] Integer GumpID; [2] Array<String> непорожніх
# текстів; [3] Array<String> описів звичайних кнопок; [4] Array<String> усіх живих елементів,
# включно з вкладеними. Недійсний, закритий або ігнорований гамп повертає []. ID зі старшим
# бітом — від’ємні Integer; Hex показує їхні біти.

SUB Main()
    # 0 вибирає перший серверний гамп. Перевірте GetArrayLength(info)=5 до звернення до полів.
    # info[0] — serial, info[1] — GumpID того самого знімка.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0 вибирає перший серверний гамп. Перевірте GetArrayLength(info)=5 до звернення до полів. info[0] — serial, info[1] — GumpID того самого знімка.

### Перелічити справжні ButtonID

```vb
# Перелічити справжні ButtonID
#
# Читає узгоджений знімок одного серверного гампа та його елементів.
#
# Array із п’яти полів: [0] Integer serial; [1] Integer GumpID; [2] Array<String> непорожніх
# текстів; [3] Array<String> описів звичайних кнопок; [4] Array<String> усіх живих елементів,
# включно з вкладеними. Недійсний, закритий або ігнорований гамп повертає []. ID зі старшим
# бітом — від’ємні Integer; Hex показує їхні біти.

SUB Main()
    # info[3] містить описи кнопок. i — індекс рядка, а поле ButtonID в описі задає ID для
    # відповіді. Радіокнопки належать до повного списку елементів.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR buttons = info[3]
        VAR i = 0
        WHILE i < GetArrayLength(buttons)
            UO.Print(buttons[i])
            i = i + 1
        WEND
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- info[3] містить описи кнопок. i — індекс рядка, а поле ButtonID в описі задає ID для відповіді. Радіокнопки належать до повного списку елементів.

### Зберегти текст перед закриттям

```vb
# Зберегти текст перед закриттям
#
# Читає узгоджений знімок одного серверного гампа та його елементів.
#
# Array із п’яти полів: [0] Integer serial; [1] Integer GumpID; [2] Array<String> непорожніх
# текстів; [3] Array<String> описів звичайних кнопок; [4] Array<String> усіх живих елементів,
# включно з вкладеними. Недійсний, закритий або ігнорований гамп повертає []. ID зі старшим
# бітом — від’ємні Integer; Hex показує їхні біти.

SUB Main()
    # info[2] — копія текстів. CloseSimpleGump(0) закриває локально лише без заборони NoClose і
    # нічого не повертає. Збережені тексти залишаються; перед texts[0] перевіряється довжина масиву.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        UO.CloseSimpleGump(0)
        IF GetArrayLength(texts) > 0 THEN
            UO.Print(texts[0])
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- info[2] — копія текстів. CloseSimpleGump(0) закриває локально лише без заборони NoClose і нічого не повертає. Збережені тексти залишаються; перед texts[0] перевіряється довжина масиву.

---

[ru](API-UO-GetGumpInfo) · [en](API-UO-GetGumpInfo-en) · [uk](API-UO-GetGumpInfo-uk) · [de](API-UO-GetGumpInfo-de) · [fr](API-UO-GetGumpInfo-fr) · [it](API-UO-GetGumpInfo-it) · [es](API-UO-GetGumpInfo-es) · [zh-tw](API-UO-GetGumpInfo-zh-tw) · [ja](API-UO-GetGumpInfo-ja) · [ko](API-UO-GetGumpInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
