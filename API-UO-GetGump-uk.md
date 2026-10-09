# UO.GetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає одне поле вибраного серверного гампа. Дозволяє явно задати селектор вікна.

## Точний синтаксис

```text
UO.GetGump(gumpId:Integer, identifier:String) -> Any
UO.GetGump(gumpId:Integer, identifier:String, key:Integer) -> Any
UO.GetGump(identifier:String) -> Any
UO.GetGump(identifier:String, key:Integer) -> Any
```

## Параметри

- `gumpId` — Необов'язковий перший Integer у формах (gumpId,identifier) та (gumpId,identifier,key). Integer або числовий рядок: спочатку шукається точний збіг GumpID/serial, потім індекс із 0. -1 – вибраний цим скриптом гамп, а якщо його немає – останній у поточному списку. Інші негативні Integer зберігають 32-бітний ID. Це селектор, на відміну від суворого GumpIndex в NumGump*.
- `identifier` — String без урахування регістру. Усі підтримувані значення та типи результатів наведено у розділі «Повертає». Невідоме ім'я повертає пустий рядок.
- `key` — Необов'язковий Integer за замовчуванням -1. Індекс із 0 для button/text/object/command; це не ID контролю. Негативний індекс та вихід за кордон дають 0 для button або порожній рядок для текстових полів. Інші identifier не використовують key.

## Повертає

Тип результату залежить від identifier. Integer: buttonlen - Число звичайних кнопок; button - ButtonID за індексом key; textlen - кількість доступних текстових елементів; injid - поточний індекс вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого живого вікна, 0 за відсутності; objectcount – кількість живих контролів, включаючи вкладені. String: serial і gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object - ім'я типу контролю; command — опис контролю (тип, page, ID, координати, розміри та поля, що підтримуються). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок. injid=0 також є допустимим першим індексом: сам собою 0 не доводить відсутність вікна. Це не Array і не Pascal TGumpInfo.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.
- SelectGump/InfoGump задає вибране вікно тільки в поточному runtime. Якщо вибране вікно закрито, використовується останній елемент поточного списку, який не обов'язково є найновішим за часом.
- textlen/text належать до доступних текстових контролів, а не вихідного пулу рядків серверного пакета. object/command відносяться до всього дерева живих контролів. Індекси різних списків не можна змішувати.
- Кожен дзвінок читає поточний стан окремо. Для узгоджених serial, GumpID та списків використовуйте GetGumpInfo.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetGump

Читає одне поле вибраного серверного гампа. Дозволяє явно задати селектор вікна. Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку. SelectGump/InfoGump задає вибране вікно тільки в поточному runtime. Якщо вибране вікно закрито, використовується останній елемент поточного списку, який не обов'язково є найновішим за часом. textlen/text відносяться до доступних текстових контролів, а не вихідного пулу рядків серверного пакета. object/command відносяться до всього дерева живих контролів. Індекси різних списків не можна змішувати. Кожен дзвінок читає поточний стан окремо. Для узгоджених serial, GumpID та списків використовуйте GetGumpInfo.

```csharp
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetGump`.

#### 2. GetGump

Метод `GetGump` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetGump`.

#### 3. GetGump

Метод `GetGump` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetGump`.

#### 4. GetGump

Метод `GetGump` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetGumpValue`.

```csharp
public InjectionValue GetGump(int gumpId, string identifier, int key)
            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetGump`.

#### 5. GetGumpValue

Метод `GetGumpValue` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Результат зовнішньої команди: Тип результату залежить від identifier. Integer: buttonlen - Число звичайних кнопок; button - ButtonID за індексом key; textlen - кількість доступних текстових елементів; injid - поточний індекс вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого живого вікна, 0 за відсутності; objectcount – кількість живих контролів, включаючи вкладені. String: serial і gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object - ім'я типу контролю; command — опис контролю (тип, page, ID, координати, розміри та поля, що підтримуються). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок. injid=0 також є допустимим першим індексом: сам собою 0 не доводить відсутність вікна. Це не Array і не Pascal TGumpInfo.


## Приклади

### Прочитати ID вибраного вікна

```vb
# Прочитати ID вибраного вікна
#
# Читає одне поле вибраного серверного гампа. Дозволяє явно задати селектор вікна.
#
# Тип результату залежить від identifier. Integer: buttonlen - Число звичайних кнопок; button -
# ButtonID за індексом key; textlen - кількість доступних текстових елементів; injid - поточний
# індекс вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого
# живого вікна, 0 за відсутності; objectcount – кількість живих контролів, включаючи вкладені.
# String: serial і gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object
# - ім'я типу контролю; command — опис контролю (тип, page, ID, координати, розміри та поля, що
# підтримуються). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок.
# injid=0 також є допустимим першим індексом: сам собою 0 не доводить відсутність вікна. Це не
# Array і не Pascal TGumpInfo.

SUB Main()
    # gumpid та serial повертають рядки, вже оформлені в hex; додатковий Hex не потрібний. Порожні
    # рядки означають відсутність вікна під час читання.

    # gumpid та serial повертають рядки, вже оформлені в hex; додатковий Hex не потрібний. Порожні рядки означають відсутність вікна під час читання.
    VAR id = UO.GetGump('gumpid')
    VAR serial = UO.GetGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Пояснення параметрів і виконання:**

- gumpid та serial повертають рядки, вже оформлені в hex; додатковий Hex не потрібний. Порожні рядки означають відсутність вікна під час читання.

### Перелічити ButtonID

```vb
# Перелічити ButtonID
#
# Читає одне поле вибраного серверного гампа. Дозволяє явно задати селектор вікна.
#
# Тип результату залежить від identifier. Integer: buttonlen - Число звичайних кнопок; button -
# ButtonID за індексом key; textlen - кількість доступних текстових елементів; injid - поточний
# індекс вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого
# живого вікна, 0 за відсутності; objectcount – кількість живих контролів, включаючи вкладені.
# String: serial і gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object
# - ім'я типу контролю; command — опис контролю (тип, page, ID, координати, розміри та поля, що
# підтримуються). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок.
# injid=0 також є допустимим першим індексом: сам собою 0 не доводить відсутність вікна. Це не
# Array і не Pascal TGumpInfo.

SUB Main()
    # buttonlen - кількість кнопок; i - індекс рядка від 0 до count-1. button - ID для відповіді, не
    # графіка і не індекс. Під час зміни вікон перечитайте список.

    # buttonlen - кількість кнопок; i - індекс рядка від 0 до count-1. button - ID для відповіді, не графіка і не індекс. Під час зміни вікон перечитайте список.
    VAR count = UO.GetGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.GetGump('button',i)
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
# Читає одне поле вибраного серверного гампа. Дозволяє явно задати селектор вікна.
#
# Тип результату залежить від identifier. Integer: buttonlen - Число звичайних кнопок; button -
# ButtonID за індексом key; textlen - кількість доступних текстових елементів; injid - поточний
# індекс вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого
# живого вікна, 0 за відсутності; objectcount – кількість живих контролів, включаючи вкладені.
# String: serial і gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object
# - ім'я типу контролю; command — опис контролю (тип, page, ID, координати, розміри та поля, що
# підтримуються). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок.
# injid=0 також є допустимим першим індексом: сам собою 0 не доводить відсутність вікна. Це не
# Array і не Pascal TGumpInfo.

SUB Main()
    # 0x12345678 – приклад GumpID/serial, замініть ID потрібної форми. text із key=0 читає перший
    # доступний текстовий контроль; це інший список, ніж button.
    # SelectGump повідомляє про відсутність зазначеного вікна, але не блокує наступне читання: за
    # потреби окремо перевіряйте повернутий gumpid.

    # 0x12345678 – приклад GumpID/serial, замініть ID потрібної форми. text із key=0 читає перший доступний текстовий контроль; це інший список, ніж button.
    UO.SelectGump(0x12345678)
    IF UO.GetGump('inclient') THEN
        VAR count = UO.GetGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.GetGump('text',0))
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x12345678 – приклад GumpID/serial, замініть ID потрібної форми. text із key=0 читає перший доступний текстовий контроль; це інший список, ніж button.
- SelectGump повідомляє про відсутність зазначеного вікна, але не блокує наступне читання: за потреби окремо перевіряйте повернутий gumpid.

---

[ru](API-UO-GetGump) · [en](API-UO-GetGump-en) · [uk](API-UO-GetGump-uk) · [de](API-UO-GetGump-de) · [fr](API-UO-GetGump-fr) · [it](API-UO-GetGump-it) · [es](API-UO-GetGump-es) · [zh-tw](API-UO-GetGump-zh-tw) · [ja](API-UO-GetGump-ja) · [ko](API-UO-GetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
