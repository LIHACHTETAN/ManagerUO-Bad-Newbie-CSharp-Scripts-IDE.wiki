# Команди UO 12

<a name="entry-api-uo-getfoundedtextcolor"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtextcolor) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtextcolor) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtextcolor) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtextcolor) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtextcolor) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtextcolor) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtextcolor) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextcolor) · [日本語](JA-UO-Commands-10#entry-api-uo-getfoundedtextcolor) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtextcolor)

<a name="entry-api-uo-getfoundedtextcolor-uogetfoundedtextcolor"></a>
## UO.GetFoundedTextColor

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getfoundedtextcolor-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetFoundedTextColor();
```

Повертає колір вибраного запису журналу.

<a name="entry-api-uo-getfoundedtextcolor-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getfoundedtextcolor-повернене-значення"></a>
### Повернене значення

string — UO hue у форматі 0x0044 (4 hex-цифри). Без вибору - 0x0000; hue=0 також допустимо у повідомлення. Це не RGB.

<a name="entry-api-uo-getfoundedtextcolor-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку.
- Первинний довідник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

<a name="entry-api-uo-getfoundedtextcolor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getfoundedtextcolor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetFoundedTextColor();
UO.Print("GetFoundedTextColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtextcolor-1-читати-поле-після-пошуку--прямий-скрипт"></a>
#### 1. Читати поле після пошуку – прямий скрипт

**Параметри та порядок виконання:**

- notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
- string — UO hue у форматі 0x0044 (4 hex-цифри). Без вибору - 0x0000; hue=0 також допустимо у повідомлення. Це не RGB.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextColor();
    UO.Print("Hue: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextcolor-2-прочитати-поле-конкретного-рядка---функція-сценарію"></a>
#### 2. Прочитати поле конкретного рядка - функція сценарію

**Параметри та порядок виконання:**

- Journal(0) вибирає новий запис. index та value читаються до Print.
- Перевірка index дозволяє відрізнити відсутність запису від допустимого нульового чи порожнього поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.GetFoundedTextColor();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextcolor-3-зберегти-поле-перед-наступним-пошуком--клас-сценарію"></a>
#### 3. Зберегти поле перед наступним пошуком – клас сценарію

**Параметри та порядок виконання:**

- Перший пошук вибирає success, другий замінює чи скидає вибір. saved вже містить копію потрібного поля.
- Збережена var не змінюється під час нового пошуку, очищення або надходження повідомлень.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.GetFoundedTextColor();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtextcolor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getfoundedtextcolor-uogetfoundedtextcolor--uogetfoundedtextcolor"></a>
#### `UO.GetFoundedTextColor()` — `UO.GetFoundedTextColor()`

**Параметри:** Немає параметрів.

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor`](Runtime-Helpers-2#helper-2b2c43d5b6c03355).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtextid"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtextid) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtextid) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtextid) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtextid) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtextid) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtextid) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtextid) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextid) · [日本語](JA-UO-Commands-10#entry-api-uo-getfoundedtextid) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtextid)

<a name="entry-api-uo-getfoundedtextid-uogetfoundedtextid"></a>
## UO.GetFoundedTextID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getfoundedtextid-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetFoundedTextID();
```

Повертає номер альтернативи пошукового шаблону.

<a name="entry-api-uo-getfoundedtextid-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getfoundedtextid-повернене-значення"></a>
### Повернене значення

int — індекс від 0 у списку непустих альтернатив через |: success|failed дає 0 для success та 1 для failed. За кількох відповідних альтернатив береться перша в шаблоні. Без збігу або після прямого Journal також 0. Це не serial автора, не номер рядка і не type повідомлення.

<a name="entry-api-uo-getfoundedtextid-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Спочатку перевіряйте результат пошуку > 0. Значення 0 саме собою не підтверджує успіх. Прогалини по краях та порожні альтернативи видаляються до нумерації.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . У цій адаптації ID означає альтернативу, поля автора та типу доступні окремо через LineID/LineMsgType.

<a name="entry-api-uo-getfoundedtextid-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getfoundedtextid-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetFoundedTextID();
UO.Print("GetFoundedTextID: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtextid-1-два-результати--прямий-скрипт"></a>
#### 1. Два результати – прямий скрипт

**Параметри та порядок виконання:**

- success - альтернатива 0, failed - альтернатива 1. Успіх пошуку перевіряється окремо.
- Це аналіз тексту, а чи не підтвердження ігрової операції сервером.

```csharp
if (Truth(UO.InJournal("success|failed") > 0))
{
    var outcome = UO.GetFoundedTextID();
    if (Truth(outcome == 0))
    {
        UO.Print("Success text");
    }
    else
    {
        UO.Print("Failure text");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextid-2-три-результати-без-регістру---функція-сценарію"></a>
#### 2. Три результати без регістру - функція сценарію

**Параметри та порядок виконання:**

- -1 відключає регістр. Результати «0», «1», «2» відповідають порядку альтернатив.
- Якщо рядок містить кілька варіантів, повертається перший відповідний шаблон.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InJournal("mining|ore|empty", -1) > 0))
    {
        var kind = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(kind));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextid-3-зберегти-вихід-перед-читанням-іншого-рядка--клас-сценарію"></a>
#### 3. Зберегти вихід перед читанням іншого рядка – клас сценарію

**Параметри та порядок виконання:**

- Journal(0) змінює вибір і скидає ID альтернативи, тому outcome зберігається заздалегідь.
- Новий виклик getter після Journal не описує попередній шаблон.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success|failed") > 0))
        {
            var outcome = UO.GetFoundedTextID();
            var latest = UO.Journal(0);
            UO.Print("Saved outcome: " + Convert.ToString(outcome));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtextid-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getfoundedtextid-uogetfoundedtextid--uogetfoundedtextid"></a>
#### `UO.GetFoundedTextID()` — `UO.GetFoundedTextID()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextID`](Runtime-Helpers-7#helper-74a835b808fee54b).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextID() => foundedTextId >= 0 ? foundedTextId : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtextindex"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtextindex) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtextindex) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtextindex) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextindex) · [日本語](JA-UO-Commands-11#entry-api-uo-getfoundedtextindex) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtextindex)

<a name="entry-api-uo-getfoundedtextindex-uogetfoundedtextindex"></a>
## UO.GetFoundedTextIndex

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getfoundedtextindex-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetFoundedTextIndex();
```

Повертає поточний індекс вибраного запису, якщо він зберігається в журналі.

<a name="entry-api-uo-getfoundedtextindex-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getfoundedtextindex-повернене-значення"></a>
### Повернене значення

int — поточний індекс від 0 (найновіший рядок). -1 означає, що вибору немає або вибраний запис вже видалено/витіснено. Це не результат InJournal: з індексу не потрібно віднімати 1.

<a name="entry-api-uo-getfoundedtextindex-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Індекс перераховується з ідентичності запису. Нові повідомлення збільшують його. Старий збережений індекс не є постійним ID; для тексту безпечніше GetFoundedText.

<a name="entry-api-uo-getfoundedtextindex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getfoundedtextindex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetFoundedTextIndex();
UO.Print("GetFoundedTextIndex: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtextindex-1-індекс-знайденого-запису--прямий-скрипт"></a>
#### 1. Індекс знайденого запису – прямий скрипт

**Параметри та порядок виконання:**

- Getter без аргументів читає вибір поточного сценарію. 0 - новий рядок, -1 - немає рядка в поточному буфері.
- Текст береться зі збереженого запису, щоб нові повідомлення не підмінили його.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.GetFoundedTextIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextindex-2-перевірити-пряме-читання--функція-сценарію"></a>
#### 2. Перевірити пряме читання – функція сценарію

**Параметри та порядок виконання:**

- Journal(0) вибирає останній запис; перевірка виключає пустий журнал.
- Порожній text допускається у запису, що діє.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextindex-3-оновити-індекс-після-очікування--клас-сценарію"></a>
#### 3. Оновити індекс після очікування – клас сценарію

**Параметри та порядок виконання:**

- Очікування 100 мс дозволяє прийти до нових повідомлень. after заново знаходить той самий запис.
- after може збільшитись або стати -1 при видаленні; GetFoundedText все ще містить збережений текст.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.GetFoundedTextIndex();
            UO.Wait(100);
            var after = UO.GetFoundedTextIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtextindex-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getfoundedtextindex-uogetfoundedtextindex--uogetfoundedtextindex"></a>
#### `UO.GetFoundedTextIndex()` — `UO.GetFoundedTextIndex()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](Runtime-Helpers-7#helper-79dc02fd3f22786f).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader

            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtextserial"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtextserial) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtextserial) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtextserial) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextserial) · [日本語](JA-UO-Commands-11#entry-api-uo-getfoundedtextserial) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtextserial)

<a name="entry-api-uo-getfoundedtextserial-uogetfoundedtextserial"></a>
## UO.GetFoundedTextSerial

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getfoundedtextserial-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetFoundedTextSerial();
```

Повертає serial автора вибраного запису журналу.

<a name="entry-api-uo-getfoundedtextserial-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getfoundedtextserial-повернене-значення"></a>
### Повернене значення

string — serial автора у форматі 0x00001234 (8 hex-цифр). Без вибору - 0x00000000. Це не type предмета і не індекс журналу.

<a name="entry-api-uo-getfoundedtextserial-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку.
- Первинний довідник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

<a name="entry-api-uo-getfoundedtextserial-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getfoundedtextserial-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetFoundedTextSerial();
UO.Print("GetFoundedTextSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtextserial-1-читати-поле-після-пошуку--прямий-скрипт"></a>
#### 1. Читати поле після пошуку – прямий скрипт

**Параметри та порядок виконання:**

- notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
- string — serial автора у форматі 0x00001234 (8 hex-цифр). Без вибору - 0x00000000. Це не type предмета і не індекс журналу.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextSerial();
    UO.Print("Speaker serial: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextserial-2-прочитати-поле-конкретного-рядка---функція-сценарію"></a>
#### 2. Прочитати поле конкретного рядка - функція сценарію

**Параметри та порядок виконання:**

- Journal(0) вибирає новий запис. index та value читаються до Print.
- Перевірка index дозволяє відрізнити відсутність запису від допустимого нульового чи порожнього поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.GetFoundedTextSerial();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextserial-3-зберегти-поле-перед-наступним-пошуком--клас-сценарію"></a>
#### 3. Зберегти поле перед наступним пошуком – клас сценарію

**Параметри та порядок виконання:**

- Перший пошук вибирає success, другий замінює чи скидає вибір. saved вже містить копію потрібного поля.
- Збережена var не змінюється під час нового пошуку, очищення або надходження повідомлень.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.GetFoundedTextSerial();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtextserial-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getfoundedtextserial-uogetfoundedtextserial--uogetfoundedtextserial"></a>
#### `UO.GetFoundedTextSerial()` — `UO.GetFoundedTextSerial()`

**Параметри:** Немає параметрів.

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial`](Runtime-Helpers-7#helper-7bd938355a6f56f6).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextSerial() => selectedJournalEntry != null

            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtexttimer"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtexttimer) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtexttimer) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtexttimer) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtexttimer) · [日本語](JA-UO-Commands-11#entry-api-uo-getfoundedtexttimer) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtexttimer)

<a name="entry-api-uo-getfoundedtexttimer-uogetfoundedtexttimer"></a>
## UO.GetFoundedTextTimer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getfoundedtexttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetFoundedTextTimer();
```

Повертає мілісекундну позначку часу вибраного запису журналу.

<a name="entry-api-uo-getfoundedtexttimer-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getfoundedtexttimer-повернене-значення"></a>
### Повернене значення

int - момент запису в мілісекундах від початку runtime, сумісний з Now (). Записи на початок дають 0. Без вибору також 0; неправильна календарна мітка дає -1. Це не час і не десяті частки секунди UO.Timer().

<a name="entry-api-uo-getfoundedtexttimer-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку.
- Первинний довідник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

<a name="entry-api-uo-getfoundedtexttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getfoundedtexttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetFoundedTextTimer();
UO.Print("GetFoundedTextTimer: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtexttimer-1-читати-поле-після-пошуку--прямий-скрипт"></a>
#### 1. Читати поле після пошуку – прямий скрипт

**Параметри та порядок виконання:**

- notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
- int - момент запису в мілісекундах від початку runtime, сумісний з Now (). Записи на початок дають 0. Без вибору також 0; неправильна календарна мітка дає -1. Це не час і не десяті частки секунди UO.Timer().

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextTimer();
    UO.Print("Timestamp ms: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtexttimer-2-прочитати-поле-конкретного-рядка---функція-сценарію"></a>
#### 2. Прочитати поле конкретного рядка - функція сценарію

**Параметри та порядок виконання:**

- Journal(0) вибирає новий запис. index та value читаються до Print.
- Перевірка index дозволяє відрізнити відсутність запису від допустимого нульового чи порожнього поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.GetFoundedTextTimer();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtexttimer-3-зберегти-поле-перед-наступним-пошуком--клас-сценарію"></a>
#### 3. Зберегти поле перед наступним пошуком – клас сценарію

**Параметри та порядок виконання:**

- Перший пошук вибирає success, другий замінює чи скидає вибір. saved вже містить копію потрібного поля.
- Збережена var не змінюється під час нового пошуку, очищення або надходження повідомлень.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.GetFoundedTextTimer();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtexttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getfoundedtexttimer-uogetfoundedtexttimer--uogetfoundedtexttimer"></a>
#### `UO.GetFoundedTextTimer()` — `UO.GetFoundedTextTimer()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer`](Runtime-Helpers-1#helper-1ec5610288d63166).
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(selectedJournalEntry.Timestamp)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfrozen"></a>

[Українська](UO-Commands-12#entry-api-uo-getfrozen) · [Русский](RU-UO-Commands-12#entry-api-uo-getfrozen) · [English](EN-UO-Commands-09#entry-api-uo-getfrozen) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfrozen) · [Français](FR-UO-Commands-10#entry-api-uo-getfrozen) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfrozen) · [Español](ES-UO-Commands-10#entry-api-uo-getfrozen) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfrozen) · [日本語](JA-UO-Commands-11#entry-api-uo-getfrozen) · [한국어](KO-UO-Commands-10#entry-api-uo-getfrozen)

<a name="entry-api-uo-getfrozen-uogetfrozen"></a>
## UO.GetFrozen

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getfrozen-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetFrozen();
int UO.GetFrozen(object? value);
```

Перевіряє відомий клієнт прапор паралічу персонажа.

<a name="entry-api-uo-getfrozen-параметри"></a>
### Параметри

- `value` — Необов'язковий serial/ID mobile: число, hex-рядок, self, lasttarget або інше стандартне ім'я об'єкта або ім'я AddObject. Це не graphic/type. Без аргументу використається self. Невідоме ім'я дозволяється у 0; target не відкривається.

<a name="entry-api-uo-getfrozen-повернене-значення"></a>
### Повернене значення

Числовий прапор "int": "1" (умова виконано) - завантажений "mobile" має прапор "IsParalyzed"; 0 (умова не виконано) - прапора немає, mobile невідомий, вилучений або об'єкт є предметом. Це не час паралічу і не гарантія можливості руху в результаті 0.

<a name="entry-api-uo-getfrozen-поведінка"></a>
### Поведінка

- Використовуйте Paralyzed для перевірки прапора паралічу. Варіанти Is/Get, GetParalisa, Frozen і GetLocked читають той же прапор.
- Команда лише читає локальні дані. Вона не накладає і не знімає параліч, не чекає його закінчення і не надсилає запит на оновлення серверу.
- Результат цієї команди має тип int: використовуйте if (value != 0) або if (value == 0). Пряме порівняння з true/false та if (value) у C# неприпустимі. Значення зберігає сенс прапора, а чи не кількості чи ID.

<a name="entry-api-uo-getfrozen-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getfrozen-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetFrozen();
UO.Print("GetFrozen: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfrozen-1-перевірити-себе-через-true---прямий-скрипт"></a>
#### 1. Перевірити себе через true - прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки вибирають self. state зберігає один знімок прапора; true - числова константа 1.
- Результат false не виключає стіни, відсутність витривалості або іншу причину зупинки.

```csharp
var state = UO.GetFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfrozen-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- target зберігає hex-рядок serial останньої мети. IsNpc перевіряє, що це завантажений mobile, включаючи гравців.
- Команда з аргументом читає саме target. Вона не вибирає нового персонажа і не змінює lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfrozen-3-обмежене-очікування-для-усунення-паралічу--клас-сценарію"></a>
#### 3. Обмежене очікування для усунення паралічу – клас сценарію

**Параметри та порядок виконання:**

- Не більше 10 пауз по 100 мс. Кожен виклик без аргументу наново читає self.
- Після циклу окремо перевіряється наявність self. Це спостереження приблизно на секунду плюс виконання команд, а не гарантоване зняття паралічу.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var attempts = 0;
        while (Truth(Truth(UO.GetFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfrozen-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getfrozen-uogetfrozen--uogetfrozen"></a>
#### `UO.GetFrozen()` — `UO.GetFrozen()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`](Runtime-Helpers-9#helper-99e1fb1ecc35c432).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-D#helper-d35b2334249500dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getfrozen-uogetfrozenvalue--uogetfrozenany"></a>
#### `UO.GetFrozen(value)` — `UO.GetFrozen(Any)`

**Параметри:** `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`](Runtime-Helpers-9#helper-99e1fb1ecc35c432).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-6#helper-6b3c18c5dc157f6b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgold"></a>

[Українська](UO-Commands-12#entry-api-uo-getgold) · [Русский](RU-UO-Commands-12#entry-api-uo-getgold) · [English](EN-UO-Commands-09#entry-api-uo-getgold) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgold) · [Français](FR-UO-Commands-10#entry-api-uo-getgold) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgold) · [Español](ES-UO-Commands-10#entry-api-uo-getgold) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgold) · [日本語](JA-UO-Commands-11#entry-api-uo-getgold) · [한국어](KO-UO-Commands-10#entry-api-uo-getgold)

<a name="entry-api-uo-getgold-uogetgold"></a>
## UO.GetGold

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getgold-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetGold();
```

Читає кількість золота із статусу поточного персонажа.

<a name="entry-api-uo-getgold-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getgold-повернене-значення"></a>
### Повернене значення

int/double - невід'ємна сума 0..4294967295. До 2147483647 включно повертається int, вище - double (Double), що точно представляє будь-яке 32-бітне беззнакове ціле. 0 також означає відсутність поточного невіддаленого Player або отриманої суми. Це не bool, ID, кількість стопок або обхід рюкзака/банку.

<a name="entry-api-uo-getgold-поведінка"></a>
### Поведінка

- Параметрів немає. Читає кеш Player.Gold з CharacterStatus (0x11). Сервер визначає, яке золото входить у його лічильник; команда не перебирає вкладені сумки і запитує банківський баланс. Ні/знищений Player - 0; Привид може зберігати суму статусу.
- ReadGoldValue один раз читає bridge.Gold. Старий C# bridge зберігає сигнатуру Int32 і передає біти UInt32. unchecked-перетворення відновлює беззнакову суму; Мінімальна сума обертається в int, велика — в double. Старший біт більше не перетворює баланс на негативний. Перетворення локальне, пакетів немає.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.

<a name="entry-api-uo-getgold-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getgold-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetGold();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgold-1-вивести-отриману-суму---прямий-скрипт"></a>
#### 1. Вивести отриману суму - прямий скрипт

**Параметри та порядок виконання:**

- amount зберігає один результат; Convert.ToString форматує його для журналу. Золото не шукається, не переноситься та не витрачається.

```csharp
var amount = UO.GetGold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="entry-api-uo-getgold-2-повна-функція-canafford-з-великою-ціною---функція-сценарію"></a>
#### 2. Повна функція CanAfford з великою ціною - функція сценарію

**Параметри та порядок виконання:**

- price = 3000000000.0 - приклад ціни, не межа. CanAfford(price) відкидає негативну ціну або відсутність Player, один раз читає суму та повертає bool: true або false за умовою amount >= price. Сама сума не bool. Функцію повністю визначено нижче.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.GetGold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgold-3-спостерігати-за-зміною-балансу--клас-сценарію"></a>
#### 3. Спостерігати за зміною балансу — клас сценарію

**Параметри та порядок виконання:**

- before/after поділяє UO.Wait(500) мілісекунд. difference=after-before може бути негативною у разі зменшення балансу; це не виправлене переповнення беззнакового лічильника. Проміжні оновлення та зміна персонажа можуть бути пропущені.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetGold();
        await Delay(500);
        var after = UO.GetGold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgold-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getgold-uogetgold--uogetgold"></a>
#### `UO.GetGold()` — `UO.GetGold()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](Runtime-Helpers-A#helper-a0aed13176f44d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold`](Runtime-Helpers-B#helper-bf63232c3c816c67): `bridge.Gold`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private InjectionValue ReadGoldValue()

        {

            // The existing bridge carries all 32 unsigned status-counter bits in

            // an Int32. Keep small results Integer; Double exactly represents

            // every UInt32 and avoids returning a negative large gold amount.

            uint amount = unchecked((uint)bridge.Gold);

            return amount <= int.MaxValue ? new InjectionValue((int)amount)

                : new InjectionValue((double)amount);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgraphic"></a>

[Українська](UO-Commands-12#entry-api-uo-getgraphic) · [Русский](RU-UO-Commands-12#entry-api-uo-getgraphic) · [English](EN-UO-Commands-09#entry-api-uo-getgraphic) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgraphic) · [Français](FR-UO-Commands-10#entry-api-uo-getgraphic) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgraphic) · [Español](ES-UO-Commands-10#entry-api-uo-getgraphic) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgraphic) · [日本語](JA-UO-Commands-11#entry-api-uo-getgraphic) · [한국어](KO-UO-Commands-10#entry-api-uo-getgraphic)

<a name="entry-api-uo-getgraphic-uogetgraphic"></a>
## UO.GetGraphic

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getgraphic-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? id);
```

Читає graphic предмет або body персонаж і повертає його в шістнадцятковому тексті.

<a name="entry-api-uo-getgraphic-параметри"></a>
### Параметри

- `id` — Serial конкретного об'єкта або аліас, що дозволяється, наприклад "self", "backpack", "lasttarget" або ім'я, збережене AddObject. Graphic/type сюди не передається. У формі без аргументів використовується self.

<a name="entry-api-uo-getgraphic-повернене-значення"></a>
### Повернене значення

string виду "0x0EED" - графічний type/body об'єкта. Це не унікальний ID/serial. Для невідомого об'єкта bridge повертає graphic 0, який форматується як 0x0000. Команда не повертає true/false.

<a name="entry-api-uo-getgraphic-поведінка"></a>
### Поведінка

- Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері.
- Число 0 може бути допустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а чи не лише значенням його властивості.

<a name="entry-api-uo-getgraphic-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getgraphic-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetGraphic();
UO.Print("GetGraphic: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgraphic-1-перевірити-type-знайденого-предмета--прямий-скрипт"></a>
#### 1. Перевірити type знайденого предмета – прямий скрипт

**Параметри та порядок виконання:**

- FindType отримує type золота та повертає serial.
- GetGraphic(serial) повертає текст "0x0EED"; змінні item та graphic мають різний сенс.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgraphic-2-прочитати-body-свого-персонажа--функція-сценарію"></a>
#### 2. Прочитати body свого персонажа – функція сценарію

**Параметри та порядок виконання:**

- Форма без аргументу використовує self.
- body — код зовнішнього вигляду персонажа, а чи не його serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

<a name="entry-api-uo-getgraphic-3-передати-прочитаний-graphic-у-новий-пошук--клас-сценарію"></a>
#### 3. Передати прочитаний graphic у новий пошук – клас сценарію

**Параметри та порядок виконання:**

- lastobject - зразок; graphic — рядок hex, який FindType сприймає як type.
- -1 допускає будь-який колір, backpack задає область пошуку. sameType знову є serial.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgraphic-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getgraphic-uogetgraphic--uogetgraphic"></a>
#### `UO.GetGraphic()` — `UO.GetGraphic()`

**Параметри:** Немає параметрів.

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](Runtime-Helpers-F#helper-f963441b411eda08).
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics() => GetGraphics(bridge.Self);
```

<a name="entry-api-uo-getgraphic-uogetgraphicid--uogetgraphicinteger"></a>
#### `UO.GetGraphic(id)` — `UO.GetGraphic(Integer)`

**Параметри:** `id` (Integer/String)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](Runtime-Helpers-3#helper-3a7f7a6a10f3a52f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

<a name="entry-api-uo-getgraphic-uogetgraphicid--uogetgraphicstring"></a>
#### `UO.GetGraphic(id)` — `UO.GetGraphic(String)`

**Параметри:** `id` (Integer/String)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](Runtime-Helpers-7#helper-721b1565cbfbcc77).
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpbuttonsdescription"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpbuttonsdescription) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpbuttonsdescription) · [English](EN-UO-Commands-09#entry-api-uo-getgumpbuttonsdescription) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpbuttonsdescription) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpbuttonsdescription) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription)

<a name="entry-api-uo-getgumpbuttonsdescription-uogetgumpbuttonsdescription"></a>
## UO.GetGumpButtonsDescription

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getgumpbuttonsdescription-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetGumpButtonsDescription(object? gumpIndex);
```

Повертає опис звичайних кнопок серверного гампа.

<a name="entry-api-uo-getgumpbuttonsdescription-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumpbuttonsdescription-повернене-значення"></a>
### Повернене значення

Array<string> - опис звичайних кнопок. [] - Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.

<a name="entry-api-uo-getgumpbuttonsdescription-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Кожен рядок містить ButtonID, action, toPage та графіку. Кнопки радіо не є звичайними кнопками відповіді.
- При SilentMode=0 непустий результат також додається до текстового вікна та відкриває його. SetSilentMode(1) залишає лише повернення масиву.

<a name="entry-api-uo-getgumpbuttonsdescription-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getgumpbuttonsdescription-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetGumpButtonsDescription(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumpbuttonsdescription-1-прочитати-перший-рядок--прямий-скрипт"></a>
#### 1. Прочитати перший рядок — прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна. ArrayLength перевіряє наявність рядка до звернення до lines[0].

```csharp
var lines = UO.GetGumpButtonsDescription(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpbuttonsdescription-2-обійти-всі-рядки-без-автоматичного-вікна--функція-сценарію"></a>
#### 2. Обійти всі рядки без автоматичного вікна – функція сценарію

**Параметри та порядок виконання:**

- SetSilentMode(1) вимикає додаткове текстове вікно. Явний Print у прикладі все одно виводить рядки.
- i - індекс масиву; ID потрібної кнопки/перемикача беріть із відповідного опису.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpButtonsDescription(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpbuttonsdescription-3-прочитати-дані-останнього-відкритого-серверного-вікна--клас-сценарію"></a>
#### 3. Прочитати дані останнього відкритого серверного вікна – клас сценарію

**Параметри та порядок виконання:**

- Кількість перетворюється на індекс останнього вікна. Дані читаються із завантаженого серверного гампа; локальні вікна сюди не входять.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpButtonsDescription(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpbuttonsdescription-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getgumpbuttonsdescription-uogetgumpbuttonsdescriptiongumpindex--uogetgumpbuttonsdescriptionany"></a>
#### `UO.GetGumpButtonsDescription(gumpIndex)` — `UO.GetGumpButtonsDescription(Any)`

**Параметри:** `gumpIndex` (Any)

**Результат:** `dynamic` / `Array`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-efc928b1f1a7bcd8).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpcount"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpcount) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpcount) · [English](EN-UO-Commands-09#entry-api-uo-getgumpcount) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpcount) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpcount) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpcount) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpcount) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpcount) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpcount) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpcount)

<a name="entry-api-uo-getgumpcount-uogetgumpcount"></a>
## UO.GetGumpCount

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getgumpcount-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetGumpCount();
```

Короткий варіант GetGumpsCount: кількість активних серверних гампів.

<a name="entry-api-uo-getgumpcount-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getgumpcount-повернене-значення"></a>
### Повернене значення

int >= 0 — кількість вікон, не індекс останнього вікна. 0 — список порожній.

<a name="entry-api-uo-getgumpcount-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.

<a name="entry-api-uo-getgumpcount-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getgumpcount-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetGumpCount();
UO.Print("GetGumpCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpcount-1-перевірити-наявність-серверних-вікон--прямий-скрипт"></a>
#### 1. Перевірити наявність серверних вікон – прямий скрипт

**Параметри та порядок виконання:**

- Це кількість серверних гампів, а не індекс вікна; локальні рюкзак та карта сюди не входять.

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

<a name="entry-api-uo-getgumpcount-2-прочитати-ідентифікатори-відкритих-вікон--функція-сценарію"></a>
#### 2. Прочитати ідентифікатори відкритих вікон – функція сценарію

**Параметри та порядок виконання:**

- Індекси починаються з нуля. Між дзвінками список може змінитися, тому перед читанням перевіряється актуальна кількість.

```csharp
return  RunScenario();
 object? RunScenario()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

<a name="entry-api-uo-getgumpcount-3-очікувати-вікно-з-обмеженням-часу--клас-сценарію"></a>
#### 3. Очікувати вікно з обмеженням часу – клас сценарію

**Параметри та порядок виконання:**

- Очікування обмежене тайм-аутом. Сама наявність вікна не доводить, що це необхідний гамп; для вибору перевіряйте його ID.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpcount-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getgumpcount-uogetgumpcount--uogetgumpcount"></a>
#### `UO.GetGumpCount()` — `UO.GetGumpCount()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGumpCount`](Runtime-Helpers-A#helper-a606847703f4d62d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => bridge.GetGumpCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpfulllines"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpfulllines) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpfulllines) · [English](EN-UO-Commands-09#entry-api-uo-getgumpfulllines) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpfulllines) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpfulllines) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpfulllines) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpfulllines) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpfulllines) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpfulllines) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpfulllines)

<a name="entry-api-uo-getgumpfulllines-uogetgumpfulllines"></a>
## UO.GetGumpFullLines

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getgumpfulllines-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetGumpFullLines(object? gumpIndex);
```

Повертає опис усіх живих елементів, у тому числі вкладених серверного гампа.

<a name="entry-api-uo-getgumpfulllines-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumpfulllines-повернене-значення"></a>
### Повернене значення

Array<string> — опис усіх живих елементів, у тому числі вкладених. [] - Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.

<a name="entry-api-uo-getgumpfulllines-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Опис поточного дерева контролів: тип, page, ID, X/Y, розміри та поля, що підтримуються. Це не сирий пакет серверної розмітки.
- При SilentMode=0 непустий результат також додається до текстового вікна та відкриває його. SetSilentMode(1) залишає лише повернення масиву.

<a name="entry-api-uo-getgumpfulllines-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getgumpfulllines-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetGumpFullLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumpfulllines-1-прочитати-перший-рядок--прямий-скрипт"></a>
#### 1. Прочитати перший рядок — прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна. ArrayLength перевіряє наявність рядка до звернення до lines[0].

```csharp
var lines = UO.GetGumpFullLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpfulllines-2-обійти-всі-рядки-без-автоматичного-вікна--функція-сценарію"></a>
#### 2. Обійти всі рядки без автоматичного вікна – функція сценарію

**Параметри та порядок виконання:**

- SetSilentMode(1) вимикає додаткове текстове вікно. Явний Print у прикладі все одно виводить рядки.
- i - індекс масиву; ID потрібної кнопки/перемикача беріть із відповідного опису.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpFullLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpfulllines-3-прочитати-дані-останнього-відкритого-серверного-вікна--клас-сценарію"></a>
#### 3. Прочитати дані останнього відкритого серверного вікна – клас сценарію

**Параметри та порядок виконання:**

- Кількість перетворюється на індекс останнього вікна. Дані читаються із завантаженого серверного гампа; локальні вікна сюди не входять.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpFullLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpfulllines-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getgumpfulllines-uogetgumpfulllinesgumpindex--uogetgumpfulllinesany"></a>
#### `UO.GetGumpFullLines(gumpIndex)` — `UO.GetGumpFullLines(Any)`

**Параметри:** `gumpIndex` (Any)

**Результат:** `dynamic` / `Array`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-98563d7c34c76b81).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpid"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpid) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpid) · [English](EN-UO-Commands-09#entry-api-uo-getgumpid) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpid) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpid) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpid) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpid) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpid) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpid) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpid)

<a name="entry-api-uo-getgumpid-uogetgumpid"></a>
## UO.GetGumpID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getgumpid-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetGumpID(object? gumpIndex);
```

Читає ідентифікатор типу вікна GumpID індексу серверного гампа.

<a name="entry-api-uo-getgumpid-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumpid-повернене-значення"></a>
### Повернене значення

int — 32-бітний ідентифікатор типу вікна GumpID. 0 — недійсний індекс (serial=0 також може бути у самому вікні). При встановленому старшому биті int від'ємний: використовуйте Hex(value) для відображення. Це не type предмета і не індекс.

<a name="entry-api-uo-getgumpid-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Для узгодженої пари serial/GumpID використовуйте один GetGumpInfo: поля info[0] та info[1].

<a name="entry-api-uo-getgumpid-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getgumpid-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetGumpID(0);
UO.Print("GetGumpID: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpid-1-показати-id-у-hex--прямий-скрипт"></a>
#### 1. Показати ID у hex — прямий скрипт

**Параметри та порядок виконання:**

- 0 - перший індекс серверного списку. Hex зберігає бітове уявлення негативного int.

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpid-2-перевірити-межу-списку--функція-сценарію"></a>
#### 2. Перевірити межу списку – функція сценарію

**Параметри та порядок виконання:**

- При незмінному списку count знаходиться за останнім індексом, тому missing = 0. Останній допустимий індекс - count-1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpid-3-знайдіть-відкрите-вікно-за-відомим-id---класом-сценарію"></a>
#### 3. Знайдіть відкрите вікно за відомим ID - класом сценарію

**Параметри та порядок виконання:**

- 0x999 — приклад ID; замініть його реальним ID потрібного вікна. Індекс, ID та serial власника – різні значення.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpid-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getgumpid-uogetgumpidgumpindex--uogetgumpidany"></a>
#### `UO.GetGumpID(gumpIndex)` — `UO.GetGumpID(Any)`

**Параметри:** `gumpIndex` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-928dbd5956640094).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpserial"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpserial) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpserial) · [English](EN-UO-Commands-09#entry-api-uo-getgumpserial) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpserial) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpserial) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpserial) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpserial) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpserial) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpserial) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpserial)

<a name="entry-api-uo-getgumpserial-uogetgumpserial"></a>
## UO.GetGumpSerial

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getgumpserial-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetGumpSerial(object? gumpIndex);
```

Читає serial екземпляра/власника вікна за індексом серверного гампа.

<a name="entry-api-uo-getgumpserial-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumpserial-повернене-значення"></a>
### Повернене значення

int — 32-бітний serial екземпляра/власника вікна. 0 — недійсний індекс (serial=0 також може бути у самому вікні). При встановленому старшому биті int від'ємний: використовуйте Hex(value) для відображення. Це не type предмета і не індекс.

<a name="entry-api-uo-getgumpserial-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Для узгодженої пари serial/GumpID використовуйте один GetGumpInfo: поля info[0] та info[1].

<a name="entry-api-uo-getgumpserial-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getgumpserial-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetGumpSerial(0);
UO.Print("GetGumpSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpserial-1-показати-id-у-hex--прямий-скрипт"></a>
#### 1. Показати ID у hex — прямий скрипт

**Параметри та порядок виконання:**

- 0 - перший індекс серверного списку. Hex зберігає бітове уявлення негативного int.

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpserial-2-перевірити-межу-списку--функція-сценарію"></a>
#### 2. Перевірити межу списку – функція сценарію

**Параметри та порядок виконання:**

- При незмінному списку count знаходиться за останнім індексом, тому missing = 0. Останній допустимий індекс - count-1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpserial-3-показати-власників-усіх-завантажених-серверних-вікон--клас-сценарію"></a>
#### 3. Показати власників усіх завантажених серверних вікон – клас сценарію

**Параметри та порядок виконання:**

- Serial належить серверному вікну або його власнику за контрактом команди. Його не можна використовувати замість індексу гампа.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpserial-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getgumpserial-uogetgumpserialgumpindex--uogetgumpserialany"></a>
#### `UO.GetGumpSerial(gumpIndex)` — `UO.GetGumpSerial(Any)`

**Параметри:** `gumpIndex` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-28cf92173b32bd1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpshortlines"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpshortlines) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpshortlines) · [English](EN-UO-Commands-09#entry-api-uo-getgumpshortlines) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpshortlines) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpshortlines) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpshortlines) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpshortlines) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpshortlines) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpshortlines) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpshortlines)

<a name="entry-api-uo-getgumpshortlines-uogetgumpshortlines"></a>
## UO.GetGumpShortLines

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getgumpshortlines-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetGumpShortLines(object? gumpIndex);
```

Повертає описи текстових елементів та кнопок серверного гампа.

<a name="entry-api-uo-getgumpshortlines-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumpshortlines-повернене-значення"></a>
### Повернене значення

Array<string> — опис текстових елементів та кнопок. [] - Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.

<a name="entry-api-uo-getgumpshortlines-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Короткий список унеможливлює декорації без тексту і без типу Button; включає радіокнопки.
- При SilentMode=0 непустий результат також додається до текстового вікна та відкриває його. SetSilentMode(1) залишає лише повернення масиву.

<a name="entry-api-uo-getgumpshortlines-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getgumpshortlines-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetGumpShortLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumpshortlines-1-прочитати-перший-рядок--прямий-скрипт"></a>
#### 1. Прочитати перший рядок — прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна. ArrayLength перевіряє наявність рядка до звернення до lines[0].

```csharp
var lines = UO.GetGumpShortLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpshortlines-2-обійти-всі-рядки-без-автоматичного-вікна--функція-сценарію"></a>
#### 2. Обійти всі рядки без автоматичного вікна – функція сценарію

**Параметри та порядок виконання:**

- SetSilentMode(1) вимикає додаткове текстове вікно. Явний Print у прикладі все одно виводить рядки.
- i - індекс масиву; ID потрібної кнопки/перемикача беріть із відповідного опису.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpShortLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpshortlines-3-прочитати-дані-останнього-відкритого-серверного-вікна--клас-сценарію"></a>
#### 3. Прочитати дані останнього відкритого серверного вікна – клас сценарію

**Параметри та порядок виконання:**

- Кількість перетворюється на індекс останнього вікна. Дані читаються із завантаженого серверного гампа; локальні вікна сюди не входять.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpShortLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpshortlines-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getgumpshortlines-uogetgumpshortlinesgumpindex--uogetgumpshortlinesany"></a>
#### `UO.GetGumpShortLines(gumpIndex)` — `UO.GetGumpShortLines(Any)`

**Параметри:** `gumpIndex` (Any)

**Результат:** `dynamic` / `Array`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e6c24ae8d103f910).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`](Runtime-Helpers-C#helper-c945c64a1da5990f): `bridge.GetGumpShortLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpshortlines": return GumpLinesResult(bridge.GetGumpShortLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumptextlines"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumptextlines) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumptextlines) · [English](EN-UO-Commands-09#entry-api-uo-getgumptextlines) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumptextlines) · [Français](FR-UO-Commands-11#entry-api-uo-getgumptextlines) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumptextlines) · [Español](ES-UO-Commands-10#entry-api-uo-getgumptextlines) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumptextlines) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumptextlines) · [한국어](KO-UO-Commands-11#entry-api-uo-getgumptextlines)

<a name="entry-api-uo-getgumptextlines-uogetgumptextlines"></a>
## UO.GetGumpTextLines

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getgumptextlines-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetGumpTextLines(object? gumpIndex);
```

Повертає непусті тексти міток, HTML, полів введення та підписів перемикачів серверного гампа.

<a name="entry-api-uo-getgumptextlines-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumptextlines-повернене-значення"></a>
### Повернене значення

Array<string> — непусті тексти міток, HTML, полів введення та підписів перемикачів. [] - Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.

<a name="entry-api-uo-getgumptextlines-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Лише текст; ButtonID, розміри та структура не включаються. Нічого не друкує додатково.
- GetGumpTextLines не відкриває текстове вікно.

<a name="entry-api-uo-getgumptextlines-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getgumptextlines-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetGumpTextLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumptextlines-1-прочитати-перший-рядок--прямий-скрипт"></a>
#### 1. Прочитати перший рядок — прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна. ArrayLength перевіряє наявність рядка до звернення до lines[0].

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumptextlines-2-обійти-всі-рядки-без-автоматичного-вікна--функція-сценарію"></a>
#### 2. Обійти всі рядки без автоматичного вікна – функція сценарію

**Параметри та порядок виконання:**

- SetSilentMode(1) вимикає додаткове текстове вікно. Явний Print у прикладі все одно виводить рядки.
- i - індекс масиву; ID потрібної кнопки/перемикача беріть із відповідного опису.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumptextlines-3-прочитати-дані-останнього-відкритого-серверного-вікна--клас-сценарію"></a>
#### 3. Прочитати дані останнього відкритого серверного вікна – клас сценарію

**Параметри та порядок виконання:**

- Кількість перетворюється на індекс останнього вікна. Дані читаються із завантаженого серверного гампа; локальні вікна сюди не входять.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumptextlines-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getgumptextlines-uogetgumptextlinesgumpindex--uogetgumptextlinesany"></a>
#### `UO.GetGumpTextLines(gumpIndex)` — `UO.GetGumpTextLines(Any)`

**Параметри:** `gumpIndex` (Any)

**Результат:** `dynamic` / `Array`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e929db72c8b3576f).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetGumpTextLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpscount"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpscount) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpscount) · [English](EN-UO-Commands-09#entry-api-uo-getgumpscount) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpscount) · [Français](FR-UO-Commands-11#entry-api-uo-getgumpscount) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpscount) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpscount) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpscount) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpscount) · [한국어](KO-UO-Commands-11#entry-api-uo-getgumpscount)

<a name="entry-api-uo-getgumpscount-uogetgumpscount"></a>
## UO.GetGumpsCount

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getgumpscount-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetGumpsCount();
```

Повертає кількість активних серверних гампів.

<a name="entry-api-uo-getgumpscount-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getgumpscount-повернене-значення"></a>
### Повернене значення

int >= 0 — кількість вікон, не індекс останнього вікна. 0 — список порожній.

<a name="entry-api-uo-getgumpscount-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.

<a name="entry-api-uo-getgumpscount-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getgumpscount-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetGumpsCount();
UO.Print("GetGumpsCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpscount-1-перевірити-наявність-вікон--прямий-скрипт"></a>
#### 1. Перевірити наявність вікон – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає. count=0 означає відсутність серверних вікон у списку.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpscount-2-перелічити-id--функція-сценарію"></a>
#### 2. Перелічити ID — функція сценарію

**Параметри та порядок виконання:**

- i — індекс з 0. Отримані ID ідентифікують типи вікон, а не позиції у списку.
- Якщо вікна змінюються під час обходу, потрібно перечитати список; count не блокує інтерфейс.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpscount-3-прочитати-крайній-елемент-списку--клас-сценарію"></a>
#### 3. Прочитати крайній елемент списку – клас сценарію

**Параметри та порядок виконання:**

- count-1 - останній індекс поточного списку, не гарантія нового вікна. info порожній, якщо вікно зникло до читання.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpscount-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getgumpscount-uogetgumpscount--uogetgumpscount"></a>
#### `UO.GetGumpsCount()` — `UO.GetGumpsCount()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-3787d50e993604b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gethp"></a>

[Українська](UO-Commands-12#entry-api-uo-gethp) · [Русский](RU-UO-Commands-12#entry-api-uo-gethp) · [English](EN-UO-Commands-10#entry-api-uo-gethp) · [Deutsch](DE-UO-Commands-10#entry-api-uo-gethp) · [Français](FR-UO-Commands-11#entry-api-uo-gethp) · [Italiano](IT-UO-Commands-10#entry-api-uo-gethp) · [Español](ES-UO-Commands-10#entry-api-uo-gethp) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-gethp) · [日本語](JA-UO-Commands-11#entry-api-uo-gethp) · [한국어](KO-UO-Commands-11#entry-api-uo-gethp)

<a name="entry-api-uo-gethp-uogethp"></a>
## UO.GetHP

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-gethp-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetHP();
int UO.GetHP(object? id);
```

Читає здоров'я з локальної моделі.

<a name="entry-api-uo-gethp-параметри"></a>
### Параметри

- `id` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-gethp-повернене-значення"></a>
### Повернене значення

int — значення поля Hits, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-gethp-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-gethp-приклад-csx"></a>
### Приклад .csx

```csharp
int hp = UO.GetHP();
UO.Print($"HP = {hp}");
```

<a name="entry-api-uo-gethp-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-gethp-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(result));
```

<a name="entry-api-uo-gethp-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(value));
```

<a name="entry-api-uo-gethp-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetHP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethp-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
#### 3. Повна допоміжна функція ReadValue - клас сценарію

**Параметри та порядок виконання:**

- lasttarget - раніше вибраний об'єкт; Exists перевіряє наявність. obj - єдиний параметр ReadValue. Функція повертає кількість команди без змін та наведена повністю.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gethp-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-gethp-uogethp--uogethp"></a>
#### `UO.GetHP()` — `UO.GetHP()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](Runtime-Helpers-B#helper-b164bb20724f34d7).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](Runtime-Helpers-5#helper-598b9c96f2cbf2d3): `GetHP("self")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetHP() => GetHP("self");
```

<a name="entry-api-uo-gethp-uogethpid--uogethpany"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Any)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-2e7fc7566c0f8715).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-gethp-uogethpid--uogethpinteger"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Integer)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](Runtime-Helpers-9#helper-9edd066e9d76d807).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => bridge.GetHP(id);
```

<a name="entry-api-uo-gethp-uogethpid--uogethpstring"></a>
#### `UO.GetHP(id)` — `UO.GetHP(String)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](Runtime-Helpers-5#helper-598b9c96f2cbf2d3).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](Runtime-Helpers-9#helper-9edd066e9d76d807): `GetHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetHP(string id) => GetHP(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gethidden"></a>

[Українська](UO-Commands-12#entry-api-uo-gethidden) · [Русский](RU-UO-Commands-12#entry-api-uo-gethidden) · [English](EN-UO-Commands-10#entry-api-uo-gethidden) · [Deutsch](DE-UO-Commands-10#entry-api-uo-gethidden) · [Français](FR-UO-Commands-11#entry-api-uo-gethidden) · [Italiano](IT-UO-Commands-10#entry-api-uo-gethidden) · [Español](ES-UO-Commands-10#entry-api-uo-gethidden) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-gethidden) · [日本語](JA-UO-Commands-11#entry-api-uo-gethidden) · [한국어](KO-UO-Commands-11#entry-api-uo-gethidden)

<a name="entry-api-uo-gethidden-uogethidden"></a>
## UO.GetHidden

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-gethidden-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetHidden();
int UO.GetHidden(object? value);
```

Перевіряє скритність персонажа.

<a name="entry-api-uo-gethidden-параметри"></a>
### Параметри

- `value` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-gethidden-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана), 0 (умова не виконано). Це числовий прапор: в C# перевіряйте result != 0 або result == 0. Пряме порівняння int з true/false та if (result) неприпустимо. "1" - "mobile" має "IsHidden", "0" - прапора немає або "mobile" немає. Це серверний прапор, а не видимість за стіною.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-gethidden-поведінка"></a>
### Поведінка

- Читає локальну модель: не відкриває target, не вимагає status, не змінює прапор і не відправляє пакет. Знищений об'єкт вважається відсутнім ще до видалення запису зі словника.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.

<a name="entry-api-uo-gethidden-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-gethidden-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetHidden();
UO.Print("GetHidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-gethidden-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки читають self. active зберігає результат один раз; true і false задають дві гілки. Print лише виводить приклад повідомлення.

```csharp
var active = UO.GetHidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethidden-2-вибраний-обєкт-та-повна-функція-readstate--функція-сценарію"></a>
#### 2. Вибраний об'єкт та повна функція ReadState — функція сценарію

**Параметри та порядок виконання:**

- lasttarget — вибраний раніше об'єкт. Exists перевіряє його наявність. obj - єдиний параметр ReadState; функція повертає результат команди без зміни. Її визначення входить у код, що копіюється.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethidden-3-помітити-зміну-за-півсекунди---клас-сценарію"></a>
#### 3. Помітити зміну за півсекунди - клас сценарію

**Параметри та порядок виконання:**

- Два виклики без аргументів читають self, UO.Wait(500) задає 500 мілісекунд. Порівнюються два знімки; проміжні переходи можуть бути пропущені. Нескінченного очікування немає.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetHidden();
        await Delay(500);
        var after = UO.GetHidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gethidden-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-gethidden-uogethidden--uogethidden"></a>
#### `UO.GetHidden()` — `UO.GetHidden()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](Runtime-Helpers-F#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-D#helper-d11307f8bb1ac9c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-gethidden-uogethiddenvalue--uogethiddenany"></a>
#### `UO.GetHidden(value)` — `UO.GetHidden(Any)`

**Параметри:** `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](Runtime-Helpers-F#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-6#helper-6b134ee3752c3ee2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getignorelist"></a>

[Українська](UO-Commands-12#entry-api-uo-getignorelist) · [Русский](RU-UO-Commands-12#entry-api-uo-getignorelist) · [English](EN-UO-Commands-10#entry-api-uo-getignorelist) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getignorelist) · [Français](FR-UO-Commands-11#entry-api-uo-getignorelist) · [Italiano](IT-UO-Commands-10#entry-api-uo-getignorelist) · [Español](ES-UO-Commands-10#entry-api-uo-getignorelist) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getignorelist) · [日本語](JA-UO-Commands-11#entry-api-uo-getignorelist) · [한국어](KO-UO-Commands-11#entry-api-uo-getignorelist)

<a name="entry-api-uo-getignorelist-uogetignorelist"></a>
## UO.GetIgnoreList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getignorelist-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetIgnoreList();
```

Показує конкретні ID, додані у serial-фільтр через Ignore. Допомагає перевірити, які вже оброблені предмети виключено із повторного пошуку. Іменовані правила type/hue з AddIgnoreList до цього масиву не входять.

<a name="entry-api-uo-getignorelist-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getignorelist-повернене-значення"></a>
### Повернене значення

Array<int> - serial з Ignore-списку за зростанням числового ID. Порожній Array у порожньому списку. ID можуть уже не існувати у світі; це правила пошуку, не список видимих ​​предметів.

<a name="entry-api-uo-getignorelist-поведінка"></a>
### Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- У клієнті набір належить до загального стану скриптів профілю. Масив є копією: IgnoreOff(serial) знімає один виняток, IgnoreReset очищає все serial. Вони не вимикають вибрані правила type/hue; для них потрібні SelectIgnoreList, DeleteIgnoreList або ClearIgnoreList. GetContent/GetEquipment та GetWorldItems без аргументів самі цей фільтр не застосовують.

<a name="entry-api-uo-getignorelist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getignorelist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getignorelist-1-отримати-розмір-списку--прямий-скрипт"></a>
#### 1. Отримати розмір списку – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає; читається знімок явних serial-виключень. Порожній масив не означає, що іменовані правила type/hue відсутні.
- Довжина – число записів/ID. Це не сума Amount у стопках. Порожній список дає 0.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getignorelist-2-обійти-всі-знайдені-id--функція-сценарію"></a>
#### 2. Обійти всі знайдені ID — функція сценарію

**Параметри та порядок виконання:**

- Параметрів немає; читається знімок явних serial-виключень. Порожній масив не означає, що іменовані правила type/hue відсутні.
- items[i] - числовий serial. Hex використовується лише для виведення. Цикл не звертається за останнім індексом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getignorelist-3-перевірити-перший-запис-перед-читанням--клас-сценарію"></a>
#### 3. Перевірити перший запис перед читанням – клас сценарію

**Параметри та порядок виконання:**

- Параметрів немає; читається знімок явних serial-виключень. Порожній масив не означає, що іменовані правила type/hue відсутні.
- Перевіряються дві різні речі: запис у знімку та існування об'єкту зараз. Порядок без явного сортування означає близькість.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getignorelist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getignorelist-uogetignorelist--uogetignorelist"></a>
#### `UO.GetIgnoreList()` — `UO.GetIgnoreList()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-4b08700f5a626ef4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getinfo"></a>

[Українська](UO-Commands-12#entry-api-uo-getinfo) · [Русский](RU-UO-Commands-12#entry-api-uo-getinfo) · [English](EN-UO-Commands-10#entry-api-uo-getinfo) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getinfo) · [Français](FR-UO-Commands-11#entry-api-uo-getinfo) · [Italiano](IT-UO-Commands-10#entry-api-uo-getinfo) · [Español](ES-UO-Commands-10#entry-api-uo-getinfo) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getinfo) · [日本語](JA-UO-Commands-11#entry-api-uo-getinfo) · [한국어](KO-UO-Commands-11#entry-api-uo-getinfo)

<a name="entry-api-uo-getinfo-uogetinfo"></a>
## UO.GetInfo

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getinfo-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetInfo(object? arg);
```

Повертає ім'я персонажа лише для точного селектора character.

<a name="entry-api-uo-getinfo-параметри"></a>
### Параметри

- `arg` - string. Точне реєстрозалежне значення character викликає GetName("self"); будь-яке інше значення не розпізнається.

<a name="entry-api-uo-getinfo-повернене-значення"></a>
### Повернене значення

string – ім'я свого персонажа для character; рядковий літерал UNKNOWN для решти аргументів. За відсутності персонажа ім'я може бути порожнім.

<a name="entry-api-uo-getinfo-поведінка"></a>
### Поведінка

- Порівняння StringComparison. Ordinal реєстрозалежно. Підтримується лише селектор character. Команда не надсилає мережевих запитів: вона читає ім'я з локальної моделі персонажа. Вікно FillInfoWindow керується окремо.

<a name="entry-api-uo-getinfo-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getinfo-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetInfo("character");
UO.Print("GetInfo: " + Convert.ToString(result));
```

<a name="entry-api-uo-getinfo-1-імя-персонажа--прямий-скрипт"></a>
#### 1. Ім'я персонажа – прямий скрипт

**Параметри та порядок виконання:**

- Точний літерал character читає self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

<a name="entry-api-uo-getinfo-2-інший-регістр---функція-сценарію"></a>
#### 2. Інший регістр - функція сценарію

**Параметри та порядок виконання:**

- Character не збігається та повертає UNKNOWN.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

<a name="entry-api-uo-getinfo-3-невідомий-селектор--клас-сценарію"></a>
#### 3. Невідомий селектор – клас сценарію

**Параметри та порядок виконання:**

- profile не підтримується цією реалізацією.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getinfo-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getinfo-uogetinfoarg--uogetinfostring"></a>
#### `UO.GetInfo(arg)` — `UO.GetInfo(String)`

**Параметри:** `arg` (String)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetInfo`](Runtime-Helpers-F#helper-f4bc12154782bfdc).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private string GetInfo(string arg)

        {

            if (arg.Equals("character", StringComparison.Ordinal))

                return GetName("self");



            return "UNKNOWN";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getint"></a>

[Українська](UO-Commands-12#entry-api-uo-getint) · [Русский](RU-UO-Commands-12#entry-api-uo-getint) · [English](EN-UO-Commands-10#entry-api-uo-getint) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getint) · [Français](FR-UO-Commands-11#entry-api-uo-getint) · [Italiano](IT-UO-Commands-10#entry-api-uo-getint) · [Español](ES-UO-Commands-10#entry-api-uo-getint) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getint) · [日本語](JA-UO-Commands-11#entry-api-uo-getint) · [한국어](KO-UO-Commands-11#entry-api-uo-getint)

<a name="entry-api-uo-getint-uogetint"></a>
## UO.GetInt

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getint-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetInt();
int UO.GetInt(object? objID);
```

Читає поточний інтелект (Intelligence, INT) персонажа.

<a name="entry-api-uo-getint-параметри"></a>
### Параметри

- `objID` — ObjID тільки у показаній формі з одним аргументом: serial персонажа числом, десятковим/0x hex-рядком, "self", "lasttarget" або ім'ям AddObject. Вибирає об'єкт, не graphic/type. Без аргументів читається поточний персонаж.

<a name="entry-api-uo-getint-повернене-значення"></a>
### Повернене значення

int — поточні окуляри характеристики, 0..65535 у моделі клієнта; не відсоток, ID, навичка, режим блокування або bool. 0 також означає відсутність/видалення персонажа або недоступний об'єкт. Порівнюйте з числовою вимогою, не == true. Це не межа характеристики та не гарантоване базове значення без модифікаторів.

<a name="entry-api-uo-getint-поведінка"></a>
### Поведінка

- Підтримуються () для self та (ObjID) для явного об'єкта. Інших додаткових аргументів немає.
- Читає Player.Intelligence, якщо Player існує й не знищений; інакше 0. Присутній мертвий персонаж не є видаленим об’єктом. Характеристика не обчислюється з HP, мани чи витривалості.
- GetStr/GetInt/GetDex приймають ObjID. Дані PlayerMobile доступні лише для self; для іншого serial - 0, навіть для завантаженого mobile. Чужа характеристика не підставляється і вгадується.
- Invoke читає на ігровому потоці з можливістю скасувати очікування на скрипт. Чи не запитує status, не відкриває target, не посилає пакет, не змінює характеристику і не додає затримку.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.
- ExecuteClientApiCompatibility.Arg спочатку дозволяє ім'я об'єкта, потім перетворює число. Невідомий нечисловий рядок викликає помилку перетворення, не приціл. double наводиться до int, Array/void - до 0. Для вибору персонажа використовуйте коректний serial, не такі перетворення.

<a name="entry-api-uo-getint-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getint-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetInt();
UO.Print("GetInt: " + Convert.ToString(result));
```

<a name="entry-api-uo-getint-1-прочитати-та-вивести-окуляри--прямий-скрипт"></a>
#### 1. Прочитати та вивести окуляри — прямий скрипт

**Параметри та порядок виконання:**

- value зберігає числовий результат; Convert.ToString лише форматує його для журналу. Аргументів та дії персонажа немає.

```csharp
var value = UO.GetInt();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-getint-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- before та after поділяє 1000 мс; UO.Wait доданий у приклад. change=after-before буває позитивним, нульовим чи негативним. Сам собою він не розрізняє всі проміжні оновлення і вихід зі світу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetInt();
    await Delay(1000);
    var after = UO.GetInt();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getint-3-повна-функція-перевірки-вимоги--клас-сценарію"></a>
#### 3. Повна функція перевірки вимоги – клас сценарію

**Параметри та порядок виконання:**

- minimum = 80 - приклад вимоги, не межа клієнта. AttributeAtLeast(minimum) відкидає відсутнього персонажа, один раз читає характеристику та повертає bool: true або false за умовою >= minimum. Логічне значення дає порівняння, не сама характеристика.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetInt();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getint-4-вибрати-персонажа-по-serial-та-імені-обєкта--прямий-скрипт"></a>
#### 4. Вибрати персонажа по serial та імені об'єкта — прямий скрипт

**Параметри та порядок виконання:**

- id - результат UO.Self(), не type. AddObject зберігає ID під ім'ям statSubject без прицілу, оскільки другий аргумент вказано. Обидва виклики обирають одного персонажа, але читання не є атомарними.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetInt(id);
    var byName = UO.GetInt("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getint-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getint-uogetint--uogetint"></a>
#### `UO.GetInt()` — `UO.GetInt()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`](Runtime-Helpers-3#helper-32d7aea6182bd4ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getint-uogetintobjid--uogetintany"></a>
#### `UO.GetInt(objID)` — `UO.GetInt(Any)`

**Параметри:** `objID` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7cb9ade25d5acaf0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getintelligence"></a>

[Українська](UO-Commands-12#entry-api-uo-getintelligence) · [Русский](RU-UO-Commands-13#entry-api-uo-getintelligence) · [English](EN-UO-Commands-10#entry-api-uo-getintelligence) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getintelligence) · [Français](FR-UO-Commands-11#entry-api-uo-getintelligence) · [Italiano](IT-UO-Commands-10#entry-api-uo-getintelligence) · [Español](ES-UO-Commands-10#entry-api-uo-getintelligence) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getintelligence) · [日本語](JA-UO-Commands-11#entry-api-uo-getintelligence) · [한국어](KO-UO-Commands-11#entry-api-uo-getintelligence)

<a name="entry-api-uo-getintelligence-uogetintelligence"></a>
## UO.GetIntelligence

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getintelligence-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetIntelligence();
```

Читає поточний інтелект (Intelligence, INT) персонажа.

<a name="entry-api-uo-getintelligence-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getintelligence-повернене-значення"></a>
### Повернене значення

int — поточні окуляри характеристики, 0..65535 у моделі клієнта; не відсоток, ID, навичка, режим блокування або bool. 0 також означає відсутність/видалення персонажа або недоступний об'єкт. Порівнюйте з числовою вимогою, не == true. Це не межа характеристики та не гарантоване базове значення без модифікаторів.

<a name="entry-api-uo-getintelligence-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читає Player.Intelligence, якщо Player існує й не знищений; інакше 0. Присутній мертвий персонаж не є видаленим об’єктом. Характеристика не обчислюється з HP, мани чи витривалості.
- GetStr/GetInt/GetDex приймають ObjID. Дані PlayerMobile доступні лише для self; для іншого serial - 0, навіть для завантаженого mobile. Чужа характеристика не підставляється і вгадується.
- Invoke читає на ігровому потоці з можливістю скасувати очікування на скрипт. Чи не запитує status, не відкриває target, не посилає пакет, не змінює характеристику і не додає затримку.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-getintelligence-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getintelligence-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetIntelligence();
UO.Print("GetIntelligence: " + Convert.ToString(result));
```

<a name="entry-api-uo-getintelligence-1-прочитати-та-вивести-окуляри--прямий-скрипт"></a>
#### 1. Прочитати та вивести окуляри — прямий скрипт

**Параметри та порядок виконання:**

- value зберігає числовий результат; Convert.ToString лише форматує його для журналу. Аргументів та дії персонажа немає.

```csharp
var value = UO.GetIntelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-getintelligence-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- before та after поділяє 1000 мс; UO.Wait доданий у приклад. change=after-before буває позитивним, нульовим чи негативним. Сам собою він не розрізняє всі проміжні оновлення і вихід зі світу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetIntelligence();
    await Delay(1000);
    var after = UO.GetIntelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getintelligence-3-повна-функція-перевірки-вимоги--клас-сценарію"></a>
#### 3. Повна функція перевірки вимоги – клас сценарію

**Параметри та порядок виконання:**

- minimum = 80 - приклад вимоги, не межа клієнта. AttributeAtLeast(minimum) відкидає відсутнього персонажа, один раз читає характеристику та повертає bool: true або false за умовою >= minimum. Логічне значення дає порівняння, не сама характеристика.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetIntelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getintelligence-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getintelligence-uogetintelligence--uogetintelligence"></a>
#### `UO.GetIntelligence()` — `UO.GetIntelligence()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetIntelligence]`](Runtime-Helpers-6#helper-6b9b014aeeb20658).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getjournal"></a>

[Українська](UO-Commands-12#entry-api-uo-getjournal) · [Русский](RU-UO-Commands-13#entry-api-uo-getjournal) · [English](EN-UO-Commands-10#entry-api-uo-getjournal) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getjournal) · [Français](FR-UO-Commands-11#entry-api-uo-getjournal) · [Italiano](IT-UO-Commands-10#entry-api-uo-getjournal) · [Español](ES-UO-Commands-10#entry-api-uo-getjournal) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getjournal) · [日本語](JA-UO-Commands-11#entry-api-uo-getjournal) · [한국어](KO-UO-Commands-11#entry-api-uo-getjournal)

<a name="entry-api-uo-getjournal-uogetjournal"></a>
## UO.GetJournal

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getjournal-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetJournal(object? index);
```

Читає текст рядка за поточним індексом та вибирає цей запис для GetFoundedText/Line*.

<a name="entry-api-uo-getjournal-параметри"></a>
### Параметри

- `index` — Обов'язковий int — поточний індекс: 0 означає найновіший рядок, 1 — попередній. Індекси зсуваються при надходженні повідомлень. Це не serial, не ID варіант шаблону і не позитивний результат InJournal.

<a name="entry-api-uo-getjournal-повернене-значення"></a>
### Повернене значення

string — текст рядка або порожній рядок при неправильному індексі/порожньому журналі. У існуючому рядку текст може бути порожнім: після читання LineIndex >= 0 підтверджує, що запис був вибраний. Це не кількість рядків.

<a name="entry-api-uo-getjournal-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Пряме читання скидає ID альтернативи; GetFoundedTextID/FoundedParamId після нього дають 0. Сам Journal не перераховує LineCount.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

<a name="entry-api-uo-getjournal-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getjournal-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetJournal(0);
UO.Print("GetJournal: " + Convert.ToString(result));
```

<a name="entry-api-uo-getjournal-1-останній-рядок-та-його-автор--прямий-скрипт"></a>
#### 1. Останній рядок та його автор — прямий скрипт

**Параметри та порядок виконання:**

- 0 — найновіший рядок. Спочатку читаються текст та автор, потім виводиться результат.
- Print може додати повідомлення; збережені text/author відносяться до попереднього вибраного запису.

```csharp
var text = UO.GetJournal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

<a name="entry-api-uo-getjournal-2-попередній-рядок-якщо-він-існує--функція-сценарію"></a>
#### 2. Попередній рядок, якщо він існує, — функція сценарію.

**Параметри та порядок виконання:**

- 1 - попередній запис, HighJournal - максимальний доступний індекс.
- Журнал може змінюватись між дзвінками. Для даних знайденого рядка використовуйте GetFoundedText.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.GetJournal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournal-3-відрізнити-порожній-текст-від-відсутності-рядка--клас-сценарію"></a>
#### 3. Відрізнити порожній текст від відсутності рядка – клас сценарію

**Параметри та порядок виконання:**

- LineIndex=-1 означає відсутність/видалення вибраного запису. Len(text)=0 саме собою цього означає.
- Зберігайте результат перевірки до діагностичного висновку, який поповнює журнал.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var text = UO.GetJournal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getjournal-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getjournal-uogetjournalindex--uogetjournalinteger"></a>
#### `UO.GetJournal(index)` — `UO.GetJournal(Integer)`

**Параметри:** `index` (Integer)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](Runtime-Helpers-0#helper-06acf6150c9a526d).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(ReadJournalSnapshot(index))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getjournalcolor"></a>

[Українська](UO-Commands-12#entry-api-uo-getjournalcolor) · [Русский](RU-UO-Commands-13#entry-api-uo-getjournalcolor) · [English](EN-UO-Commands-10#entry-api-uo-getjournalcolor) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getjournalcolor) · [Français](FR-UO-Commands-11#entry-api-uo-getjournalcolor) · [Italiano](IT-UO-Commands-10#entry-api-uo-getjournalcolor) · [Español](ES-UO-Commands-10#entry-api-uo-getjournalcolor) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getjournalcolor) · [日本語](JA-UO-Commands-11#entry-api-uo-getjournalcolor) · [한국어](KO-UO-Commands-11#entry-api-uo-getjournalcolor)

<a name="entry-api-uo-getjournalcolor-uogetjournalcolor"></a>
## UO.GetJournalColor

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getjournalcolor-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetJournalColor(object? index);
```

Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.

<a name="entry-api-uo-getjournalcolor-параметри"></a>
### Параметри

- `index` — Обов'язковий int — поточний індекс: 0 означає найновіший рядок, 1 — попередній. Індекси зсуваються при надходженні повідомлень. Це не serial, не ID варіант шаблону і не позитивний результат InJournal.

<a name="entry-api-uo-getjournalcolor-повернене-значення"></a>
### Повернене значення

string - UO hue як 0x0044; при неправильному індексі 0x0000. Це не RGB.

<a name="entry-api-uo-getjournalcolor-поведінка"></a>
### Поведінка

- Кожен дзвінок читає поточну позицію. Для узгодженого тексту та полів одного запису спочатку Journal(index), потім GetFoundedText/Line*. Нульові значення можуть бути реальними даними.

<a name="entry-api-uo-getjournalcolor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getjournalcolor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetJournalColor(0);
UO.Print("GetJournalColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-getjournalcolor-1-поле-нового-запису--прямий-скрипт"></a>
#### 1. Поле нового запису – прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс нового рядка. Перевіряється наявність буфера.
- string - UO hue як 0x0044; при неправильному індексі 0x0000. Це не RGB.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalcolor-2-поле-попереднього-запису--функція-сценарію"></a>
#### 2. Поле попереднього запису – функція сценарію

**Параметри та порядок виконання:**

- 1 — попередній рядок, не serial=1.
- Обраний пошуком запис GetFoundedText/Line* не змінюється.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalcolor-3-зберегти-значення-перед-наступною-дією--клас-сценарію"></a>
#### 3. Зберегти значення перед наступною дією – клас сценарію

**Параметри та порядок виконання:**

- value копіює поле на момент дзвінка. Очікування не оновлює змінну.
- Щоб знову читати поточний рядок 0, викличте команду ще раз; це може бути інший запис.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = UO.GetJournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getjournalcolor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getjournalcolor-uogetjournalcolorindex--uogetjournalcolorinteger"></a>
#### `UO.GetJournalColor(index)` — `UO.GetJournalColor(Integer)`

**Параметри:** `index` (Integer)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalColor`](Runtime-Helpers-8#helper-83a282b59164d61f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`](Runtime-Helpers-D#helper-d9a8be7a6f1f9354): `bridge.JournalColor(index)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getjournalserial"></a>

[Українська](UO-Commands-12#entry-api-uo-getjournalserial) · [Русский](RU-UO-Commands-13#entry-api-uo-getjournalserial) · [English](EN-UO-Commands-10#entry-api-uo-getjournalserial) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getjournalserial) · [Français](FR-UO-Commands-11#entry-api-uo-getjournalserial) · [Italiano](IT-UO-Commands-10#entry-api-uo-getjournalserial) · [Español](ES-UO-Commands-10#entry-api-uo-getjournalserial) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getjournalserial) · [日本語](JA-UO-Commands-11#entry-api-uo-getjournalserial) · [한국어](KO-UO-Commands-11#entry-api-uo-getjournalserial)

<a name="entry-api-uo-getjournalserial-uogetjournalserial"></a>
## UO.GetJournalSerial

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getjournalserial-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetJournalSerial(object? index);
```

Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.

<a name="entry-api-uo-getjournalserial-параметри"></a>
### Параметри

- `index` — Обов'язковий int — поточний індекс: 0 означає найновіший рядок, 1 — попередній. Індекси зсуваються при надходженні повідомлень. Це не serial, не ID варіант шаблону і не позитивний результат InJournal.

<a name="entry-api-uo-getjournalserial-повернене-значення"></a>
### Повернене значення

string - serial автора як 0x00001234; при неправильному індексі 0x00000000.

<a name="entry-api-uo-getjournalserial-поведінка"></a>
### Поведінка

- Кожен дзвінок читає поточну позицію. Для узгодженого тексту та полів одного запису спочатку Journal(index), потім GetFoundedText/Line*. Нульові значення можуть бути реальними даними.

<a name="entry-api-uo-getjournalserial-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getjournalserial-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetJournalSerial(0);
UO.Print("GetJournalSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getjournalserial-1-поле-нового-запису--прямий-скрипт"></a>
#### 1. Поле нового запису – прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс нового рядка. Перевіряється наявність буфера.
- string - serial автора як 0x00001234; при неправильному індексі 0x00000000.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalSerial(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalserial-2-поле-попереднього-запису--функція-сценарію"></a>
#### 2. Поле попереднього запису – функція сценарію

**Параметри та порядок виконання:**

- 1 — попередній рядок, не serial=1.
- Обраний пошуком запис GetFoundedText/Line* не змінюється.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalSerial(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalserial-3-зберегти-значення-перед-наступною-дією--клас-сценарію"></a>
#### 3. Зберегти значення перед наступною дією – клас сценарію

**Параметри та порядок виконання:**

- value копіює поле на момент дзвінка. Очікування не оновлює змінну.
- Щоб знову читати поточний рядок 0, викличте команду ще раз; це може бути інший запис.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = UO.GetJournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getjournalserial-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getjournalserial-uogetjournalserialindex--uogetjournalserialinteger"></a>
#### `UO.GetJournalSerial(index)` — `UO.GetJournalSerial(Integer)`

**Параметри:** `index` (Integer)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalSerial`](Runtime-Helpers-1#helper-14f838d465e5408e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`](Runtime-Helpers-D#helper-d1c5e4d2e9f5248f): `bridge.JournalSerial(index)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


