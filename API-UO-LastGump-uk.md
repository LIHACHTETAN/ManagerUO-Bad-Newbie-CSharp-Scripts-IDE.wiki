# UO.LastGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає одне поле вибраного серверного гампа. Використовує вікно, яке вибрано цим скриптом, або останній елемент поточного списку.

## Точний синтаксис

```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

## Параметри

- `identifier` — String без урахування регістру. Усі підтримувані значення та типи результатів наведено у розділі «Повертає». Невідоме ім'я повертає пустий рядок.
- `key` — Необов'язковий Integer за замовчуванням -1. Індекс із 0 для button/text/object/command; це не ID контролю. Негативний індекс та вихід за кордон дають 0 для button або порожній рядок для текстових полів. Інші identifier не використовують key.

## Повертає

Тип результату залежить від identifier. Integer: buttonlen - Число звичайних кнопок; button - ButtonID за індексом key; textlen - кількість доступних текстових елементів; injid - поточний індекс вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого живого вікна, 0 за відсутності; objectcount – кількість живих контролів, включаючи вкладені. String: serial і gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object - ім'я типу контролю; command — опис контролю (тип, page, ID, координати, розміри та поля, що підтримуються). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок. injid=0 також є допустимим першим індексом: сам собою 0 не доводить відсутність вікна. Це не Array і не Pascal TGumpInfo.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.
- SelectGump/InfoGump задає вибране вікно тільки в поточному runtime. Якщо вибране вікно закрито, використовується останній елемент поточного списку, який не обов'язково є найновішим за часом.
- textlen/text належать до доступних текстових контролів, а не вихідного пулу рядків серверного пакета. object/command відносяться до всього дерева живих контролів. Індекси різних списків не можна змішувати.
- Кожен дзвінок читає поточний стан окремо. Для узгоджених serial, GumpID та списків використовуйте GetGumpInfo.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. LastGump

Читає одне поле вибраного серверного гампа. Використовує вікно, яке вибрано цим скриптом, або останній елемент поточного списку.

Зареєстровані форми:
```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.

Перевірений фрагмент C#:
```csharp
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `LastGump`.

#### 2. LastGump

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

SelectGump/InfoGump задає вибране вікно тільки в поточному runtime. Якщо вибране вікно закрито, використовується останній елемент поточного списку, який не обов'язково є найновішим за часом.

Перевірений фрагмент C#:
```csharp
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `LastGump`.

#### 3. GetGumpValue

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

textlen/text відносяться до доступних текстових контролів, а не вихідного пулу рядків серверного пакета. object/command відносяться до всього дерева живих контролів. Індекси різних списків не можна змішувати.

Перевірений фрагмент C#:
```csharp
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                return string.Empty;
            }

            List<Control> controls = Descendants(gump).ToList();
            List<Control> buttons = controls.Where(IsButtonControl).ToList();
            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();
            switch ((identifier ?? string.Empty).ToLowerInvariant())
            {
                case "serial": return $"0x{gump.LocalSerial:X8}";
                case "gumpid": return $"0x{gump.ServerSerial:X8}";
                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);
                case "replyed": return "0";
                case "inclient": return gump.IsDisposed ? "0" : "1";
                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);
                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";
                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);
                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;
                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);
                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;
                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;
                default: return string.Empty;
            }
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGumpValue`.

Тип результату залежить від identifier. Integer: buttonlen - Число звичайних кнопок; button - ButtonID за індексом key; textlen - кількість доступних текстових елементів; injid - поточний індекс вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого живого вікна, 0 за відсутності; objectcount – кількість живих контролів, включаючи вкладені. String: serial і gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object - ім'я типу контролю; command — опис контролю (тип, page, ID, координати, розміри та поля, що підтримуються). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок. injid=0 також є допустимим першим індексом: сам собою 0 не доводить відсутність вікна. Це не Array і не Pascal TGumpInfo.


## Приклади

### Прочитати ID вибраного вікна

```vb
# Прочитати ID вибраного вікна
#
# Читає одне поле вибраного серверного гампа. Використовує вибране цим скриптом вікно або
# останній елемент поточного списку.
#
# Тип результату залежить від identifier. Integer: buttonlen - Число звичайних кнопок; button -
# ButtonID за індексом key; textlen – кількість доступних текстових елементів; injid - поточний індекс
# вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого живого вікна, 0
# за відсутності; objectcount - кількість живих контролів, включаючи вкладені. String: serial та
# gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object - ім'я типу
# контролю; command — опис контролю (тип, page, ID, координати, розміри та підтримувані)
# поля). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок. injid=0
# також є допустимим першим індексом: сам собою 0 не доводить відсутність вікна. Це не
# Array і не Pascal TGumpInfo.

SUB Main()
    # gumpid та serial повертають рядки, вже оформлені в hex; додатковий Hex не потрібний. Порожні
    # рядки означають відсутність вікна під час читання.

    VAR id = UO.LastGump('gumpid')
    VAR serial = UO.LastGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Пояснення параметрів і виконання:**

- gumpid та serial повертають рядки, вже оформлені в hex; додатковий Hex не потрібний. Порожні рядки означають відсутність вікна під час читання.

### Перелічити ButtonID

```vb
# Перелічити ButtonID
#
# Читає одне поле вибраного серверного гампа. Використовує вибране цим скриптом вікно або
# останній елемент поточного списку.
#
# Тип результату залежить від identifier. Integer: buttonlen - Число звичайних кнопок; button -
# ButtonID за індексом key; textlen – кількість доступних текстових елементів; injid - поточний індекс
# вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого живого вікна, 0
# за відсутності; objectcount - кількість живих контролів, включаючи вкладені. String: serial та
# gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object - ім'я типу
# контролю; command — опис контролю (тип, page, ID, координати, розміри та підтримувані)
# поля). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок. injid=0
# також є допустимим першим індексом: сам собою 0 не доводить відсутність вікна. Це не
# Array і не Pascal TGumpInfo.

SUB Main()
    # buttonlen - кількість кнопок; i - індекс рядка від 0 до count-1. button — ID для відповіді
    # графіка та не індекс. Під час зміни вікон перечитайте список.

    VAR count = UO.LastGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.LastGump('button',i)
        UO.Print(STR(button))
        i = i + 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- buttonlen - кількість кнопок; i - індекс рядка від 0 до count-1. button - ID для відповіді, не графіка і не індекс. Під час зміни вікон перечитайте список.

### Прочитати текст після вибору

```vb
# Прочитати текст після вибору
#
# Читає одне поле вибраного серверного гампа. Використовує вибране цим скриптом вікно або
# останній елемент поточного списку.
#
# Тип результату залежить від identifier. Integer: buttonlen - Число звичайних кнопок; button -
# ButtonID за індексом key; textlen – кількість доступних текстових елементів; injid - поточний індекс
# вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого живого вікна, 0
# за відсутності; objectcount - кількість живих контролів, включаючи вкладені. String: serial та
# gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object - ім'я типу
# контролю; command — опис контролю (тип, page, ID, координати, розміри та підтримувані)
# поля). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок. injid=0
# також є допустимим першим індексом: сам собою 0 не доводить відсутність вікна. Це не
# Array і не Pascal TGumpInfo.

SUB Main()
    # 0x12345678 – приклад GumpID/serial, замініть ID потрібної форми. text з key=0 читає перший
    # доступний текстовий контроль; це інший список, ніж button.
    # SelectGump повідомляє про відсутність зазначеного вікна, але не блокує наступне читання:
    # необхідності окремо перевіряйте повернутий gumpid.

    UO.SelectGump(0x12345678)
    IF UO.LastGump('inclient') THEN
        VAR count = UO.LastGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.LastGump('text',0))
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x12345678 – приклад GumpID/serial, замініть ID потрібної форми. text із key=0 читає перший доступний текстовий контроль; це інший список, ніж button.
- SelectGump повідомляє про відсутність зазначеного вікна, але не блокує наступне читання: за потреби окремо перевіряйте повернутий gumpid.

---

[ru](API-UO-LastGump) · [en](API-UO-LastGump-en) · [uk](API-UO-LastGump-uk) · [de](API-UO-LastGump-de) · [fr](API-UO-LastGump-fr) · [it](API-UO-LastGump-it) · [es](API-UO-LastGump-es) · [zh-tw](API-UO-LastGump-zh-tw) · [ja](API-UO-LastGump-ja) · [ko](API-UO-LastGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
