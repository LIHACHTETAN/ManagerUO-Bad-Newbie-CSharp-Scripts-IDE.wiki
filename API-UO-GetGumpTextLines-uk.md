# UO.GetGumpTextLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає непусті тексти міток, HTML, полів введення та підписів перемикачів серверного гампа.

## Точний синтаксис

```text
UO.GetGumpTextLines(GumpIndex:Any) -> Array
```

## Параметри

- `GumpIndex` — Обов'язковий Integer — індекс активного серверного гампа від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

## Повертає

Array<String> — непусті тексти міток, HTML, полів введення та підписів перемикачів. [] - Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.
- Лише текст; ButtonID, розміри та структура не включаються. Нічого не друкує додатково.
- GetGumpTextLines не відкриває текстове вікно.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Повертає непусті тексти міток, HTML, полів введення та підписів перемикачів серверного гампа. У цій стадії викликаються `GetGumpTextLines`. Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку. Лише текст; ButtonID, розміри та структура не включаються. Нічого не друкує додатково. GetGumpTextLines не відкриває текстове вікно.

```csharp
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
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

#### 4. GetGumpTextLines

Метод `GetGumpTextLines` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGumpTextLines`.

Підсумок зовнішньої команди: Array<String> - непусті тексти міток, HTML, полів введення та підписів перемикачів. [] - Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.


## Приклади

### Прочитати перший рядок

```vb
# Прочитати перший рядок
#
# Повертає непусті тексти міток, HTML, полів введення та підписів перемикачів серверного гампа.
#
# Array<String> — непусті тексти міток, HTML, полів введення та підписів перемикачів. [] -
# Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є
# ID контролю.

SUB Main()
    # 0 - індекс вікна. GetArrayLength перевіряє наявність рядка до звернення до lines[0].

    # 0 - індекс вікна. GetArrayLength перевіряє наявність рядка до звернення до lines[0].
    VAR lines = UO.GetGumpTextLines(0)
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
# Повертає непусті тексти міток, HTML, полів введення та підписів перемикачів серверного гампа.
#
# Array<String> — непусті тексти міток, HTML, полів введення та підписів перемикачів. [] -
# Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є
# ID контролю.

SUB Main()
    # SetSilentMode(1) вимикає додаткове текстове вікно. Явний Print у прикладі все одно виводить
    # рядки.
    # i - індекс масиву; ID потрібної кнопки/перемикача беріть із відповідного опису.

    # SetSilentMode(1) вимикає додаткове текстове вікно. Явний Print у прикладі все одно виводить рядки.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpTextLines(0)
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
# Повертає непусті тексти міток, HTML, полів введення та підписів перемикачів серверного гампа.
#
# Array<String> — непусті тексти міток, HTML, полів введення та підписів перемикачів. [] -
# Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є
# ID контролю.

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

[ru](API-UO-GetGumpTextLines) · [en](API-UO-GetGumpTextLines-en) · [uk](API-UO-GetGumpTextLines-uk) · [de](API-UO-GetGumpTextLines-de) · [fr](API-UO-GetGumpTextLines-fr) · [it](API-UO-GetGumpTextLines-it) · [es](API-UO-GetGumpTextLines-es) · [zh-tw](API-UO-GetGumpTextLines-zh-tw) · [ja](API-UO-GetGumpTextLines-ja) · [ko](API-UO-GetGumpTextLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
