# UO.GetGumpShortLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає описи текстових елементів та кнопок серверного гампа.

## Точний синтаксис

```text
UO.GetGumpShortLines(GumpIndex:Any) -> Array
```

## Параметри

- `GumpIndex` — Обов'язковий Integer — індекс активного серверного гампа від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

## Повертає

Array<String> — опис текстових елементів та кнопок. [] - Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.
- Короткий список виключає декорації без тексту та типу Button; включає радіокнопки.
- При SilentMode=0 непустий результат також додається до текстового вікна та відкриває його. SetSilentMode(1) залишає лише повернення масиву.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Повертає описи текстових елементів та кнопок серверного гампа. У цій стадії викликаються `GetGumpShortLines`. Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку. Короткий список виключає декорації без тексту та типу Button; включає радіокнопки. При SilentMode=0 непустий результат також додається до текстового вікна та відкриває його. SetSilentMode(1) залишає лише повернення масиву.

```csharp
case "getgumpshortlines": return GumpLinesResult(bridge.GetGumpShortLines(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Метод `GumpLinesResult` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. У цій стадії викликаються `TextPrint`, `TextOpen`. Читається чи змінюється стан `SilentMode`.

```csharp
private InjectionValue GumpLinesResult(string[] lines)
        {
            if (lines == null)
                lines = Array.Empty<string>();

            if (state.SilentMode == 0 && lines.Length > 0)
            {
                foreach (string line in lines)
                    bridge.TextPrint(line ?? string.Empty);
                bridge.TextOpen();
            }

            return StringArray(lines);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GumpLinesResult`.

#### 3. GetGumpShortLines

Метод `GetGumpShortLines` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string[] GetGumpShortLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(control => !string.IsNullOrWhiteSpace(GetControlText(control)) || IsButtonControl(control))
                .Select(DescribeControl).ToArray();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGumpShortLines`.

#### 4. TextPrint

Метод `TextPrint` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TextPrint`.

#### 5. TextOpen

Метод `TextOpen` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TextOpen`.

Підсумок зовнішньої команди: Array<String> — опис текстових елементів та кнопок. [] - Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.


## Приклади

### Прочитати перший рядок

```vb
# Прочитати перший рядок
#
# Повертає описи текстових елементів та кнопок серверного гампа.
#
# Array<String> — опис текстових елементів та кнопок. [] - Недійсний індекс або відсутність
# відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.

SUB Main()
    # 0 - індекс вікна. GetArrayLength перевіряє наявність рядка до звернення до lines[0].

    # 0 - індекс вікна. GetArrayLength перевіряє наявність рядка до звернення до lines[0].
    VAR lines = UO.GetGumpShortLines(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0 - індекс вікна. GetArrayLength перевіряє наявність рядка до звернення до lines[0].

### Обійти всі рядки без автоматичного вікна

```vb
# Обійти всі рядки без автоматичного вікна
#
# Повертає описи текстових елементів та кнопок серверного гампа.
#
# Array<String> — опис текстових елементів та кнопок. [] - Недійсний індекс або відсутність
# відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.

SUB Main()
    # SetSilentMode(1) вимикає додаткове текстове вікно. Явний Print у прикладі все одно виводить
    # рядки.
    # i - індекс масиву; ID потрібної кнопки/перемикача беріть із відповідного опису.

    # SetSilentMode(1) вимикає додаткове текстове вікно. Явний Print у прикладі все одно виводить рядки.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpShortLines(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- SetSilentMode(1) вимикає додаткове текстове вікно. Явний Print у прикладі все одно виводить рядки.
- i - індекс масиву; ID потрібної кнопки/перемикача беріть із відповідного опису.

### Прочитати ті ж дані одним знімком

```vb
# Прочитати ті ж дані одним знімком
#
# Повертає описи текстових елементів та кнопок серверного гампа.
#
# Array<String> — опис текстових елементів та кнопок. [] - Недійсний індекс або відсутність
# відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.

SUB Main()
    # GetGumpInfo повертає узгоджені ID та три масиви. Поле [4] містить повні описи; [2] – тексти,
    # [3] – кнопки.

    # GetGumpInfo повертає узгоджені ID та три масиви. Поле [4] містить повні описи; [2] – тексти, [3] – кнопки.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- GetGumpInfo повертає узгоджені ID та три масиви. Поле [4] містить повні описи; [2] – тексти, [3] – кнопки.

---

[ru](API-UO-GetGumpShortLines) · [en](API-UO-GetGumpShortLines-en) · [uk](API-UO-GetGumpShortLines-uk) · [de](API-UO-GetGumpShortLines-de) · [fr](API-UO-GetGumpShortLines-fr) · [it](API-UO-GetGumpShortLines-it) · [es](API-UO-GetGumpShortLines-es) · [zh-tw](API-UO-GetGumpShortLines-zh-tw) · [ja](API-UO-GetGumpShortLines-ja) · [ko](API-UO-GetGumpShortLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
