# Команди UO 16

<a name="entry-api-uo-getscriptscount"></a>

[Українська](UO-Commands-16#entry-api-uo-getscriptscount) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptscount) · [English](EN-UO-Commands-12#entry-api-uo-getscriptscount) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptscount) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptscount) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptscount) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptscount) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptscount) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptscount) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptscount)

<a name="entry-api-uo-getscriptscount-uogetscriptscount"></a>
## UO.GetScriptsCount

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getscriptscount-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetScriptsCount();
```

Вважає активні запуски у цьому клієнті.

<a name="entry-api-uo-getscriptscount-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getscriptscount-повернене-значення"></a>
### Повернене значення

int >= 0: кількість активних запусків, включаючи призупинені. Ця кількість, а не bool і не індекс скрипту.

<a name="entry-api-uo-getscriptscount-поведінка"></a>
### Поведінка

- Враховуються виконувані та призупинені запуски; завершені та отримані запит скасування виключаються. Скрипт, що працює, зазвичай враховує і себе. Просто завантажена вкладка IDE запуск не вважається.
- Індекси – поточні позиції у порядку запуску. Запуск/зупинка скриптів може зрушити позиції. Різні дзвінки не утворюють загальний атомарний знімок; перед наступною командою керування перечитайте список.
- "GetScriptsList" дає індекси, "GetScriptsCount" - кількість, "GetScriptState" - код з трьох станів. Не підміняйте одне одним і не вважайте будь-який ненульовий результат true.
- Аргументів немає. Підрахунок не сортує список та не змінює стан запусків.

<a name="entry-api-uo-getscriptscount-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getscriptscount-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetScriptsCount();
UO.Print("GetScriptsCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptscount-1-перший-виклик-і-результат--прямий-скрипт"></a>
#### 1. Перший виклик і результат – прямий скрипт

**Параметри та порядок виконання:**

- Запускайте наведений C#-скрипт. Число 0, де воно передано, позначає індекс; порожні дужки означають відсутність аргументів. Текст Print – лише повідомлення прикладу.
- Аргументів немає. Підрахунок не сортує список та не змінює стан запусків.
- int >= 0: кількість активних запусків, включаючи призупинені. Ця кількість, а не bool і не індекс скрипту.

```csharp
var count = UO.GetScriptsCount();
UO.Print(Convert.ToString(count));
```

<a name="entry-api-uo-getscriptscount-2-використання-в-циклі-чи-умові--функція-сценарію"></a>
#### 2. Використання в циклі чи умові – функція сценарію

**Параметри та порядок виконання:**

- Це окремий приклад спільного використання команд. Індексація масиву починається з нуля; перед зверненням перевіряйте довжину. UO.Wait(250), де він використовується, чекає 250 мілісекунд.
- Аргументів немає. Підрахунок не сортує список та не змінює стан запусків.
- int >= 0: кількість активних запусків, включаючи призупинені. Ця кількість, а не bool і не індекс скрипту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetScriptsCount();
    await Delay(250);
    var after = UO.GetScriptsCount();
    UO.Print(Convert.ToString(after - before));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getscriptscount-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Під Main наведено функцію повністю. Її параметри та результат пояснюються окремо від API-команди, яку вона викликає.
- HasOtherScripts порівнює кількість з 1: скрипт, що викликає, зазвичай займає один запис. На відміну від GetScriptsCount, допоміжна функція повертає true/false.
- int >= 0: кількість активних запусків, включаючи призупинені. Ця кількість, а не bool і не індекс скрипту.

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
        if (Truth(HasOtherScripts()))
        {
            UO.Print("Other executions are active");
        }
        else
        {
            UO.Print("No other active executions");
        }

        return null;
    }

    dynamic HasOtherScripts()
    {
        var count = UO.GetScriptsCount();
        return count > 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptscount-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getscriptscount-uogetscriptscount--uogetscriptscount"></a>
#### `UO.GetScriptsCount()` — `UO.GetScriptsCount()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-9de90986fa11e19a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount`](Runtime-Helpers-D#helper-d51576b6e7175e89): `bridge.GetScriptsCount()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptscount": return new InjectionValue(bridge.GetScriptsCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptslist"></a>

[Українська](UO-Commands-16#entry-api-uo-getscriptslist) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptslist) · [English](EN-UO-Commands-12#entry-api-uo-getscriptslist) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptslist) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptslist) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptslist) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptslist) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptslist) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptslist) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptslist)

<a name="entry-api-uo-getscriptslist-uogetscriptslist"></a>
## UO.GetScriptsList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getscriptslist-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetScriptsList();
```

Повертає поточні числові індекси скриптів.

<a name="entry-api-uo-getscriptslist-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getscriptslist-повернене-значення"></a>
### Повернене значення

Array з int: індекси 0..N-1 або порожній масив. Елементи – числа, а не імена та не текстові записи.

<a name="entry-api-uo-getscriptslist-поведінка"></a>
### Поведінка

- Враховуються виконувані та призупинені запуски; завершені та отримані запит скасування виключаються. Скрипт, що працює, зазвичай враховує і себе. Просто завантажена вкладка IDE запуск не вважається.
- Індекси – поточні позиції у порядку запуску. Запуск/зупинка скриптів може зрушити позиції. Різні дзвінки не утворюють загальний атомарний знімок; перед наступною командою керування перечитайте список.
- "GetScriptsList" дає індекси, "GetScriptsCount" - кількість, "GetScriptState" - код з трьох станів. Не підміняйте одне одним і не вважайте будь-який ненульовий результат true.
- Аргументів немає. Кожне число передавайте у відповідний getter імені, шляху чи стану. Отриманий масив – окремий знімок; його зміна не керує скриптами.

<a name="entry-api-uo-getscriptslist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getscriptslist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetScriptsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getscriptslist-1-перший-виклик-і-результат--прямий-скрипт"></a>
#### 1. Перший виклик і результат – прямий скрипт

**Параметри та порядок виконання:**

- Запускайте наведений C#-скрипт. Число 0, де воно передано, позначає індекс; порожні дужки означають відсутність аргументів. Текст Print – лише повідомлення прикладу.
- Аргументів немає. Кожне число передавайте у відповідний getter імені, шляху чи стану. Отриманий масив – окремий знімок; його зміна не керує скриптами.
- Array з int: індекси 0..N-1 або порожній масив. Елементи – числа, а не імена та не текстові записи.

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

<a name="entry-api-uo-getscriptslist-2-використання-в-циклі-чи-умові--функція-сценарію"></a>
#### 2. Використання в циклі чи умові – функція сценарію

**Параметри та порядок виконання:**

- Це окремий приклад спільного використання команд. Індексація масиву починається з нуля; перед зверненням перевіряйте довжину. UO.Wait(250), де він використовується, чекає 250 мілісекунд.
- Аргументів немає. Кожне число передавайте у відповідний getter імені, шляху чи стану. Отриманий масив – окремий знімок; його зміна не керує скриптами.
- Array з int: індекси 0..N-1 або порожній масив. Елементи – числа, а не імена та не текстові записи.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    if (Truth(ArrayLength(indices) > 0))
    {
        var firstIndex = indices[0];
        UO.Print(UO.GetScriptPath(firstIndex));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptslist-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Під Main наведено функцію повністю. Її параметри та результат пояснюються окремо від API-команди, яку вона викликає.
- FindNamedScript перебирає поточні індекси і повертає перший точне збіг відображуваного імені або -1. Імена можуть повторюватися, індекси можуть пізніше зрушити.
- Array з int: індекси 0..N-1 або порожній масив. Елементи – числа, а не імена та не текстові записи.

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
        var index = FindNamedScript("Mining");
        if (Truth(index >= 0))
        {
            UO.Print(Convert.ToString(index));
        }
        else
        {
            UO.Print("Name not found");
        }

        return null;
    }

    dynamic FindNamedScript(dynamic wanted)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(UO.GetScriptName(index) == wanted))
            {
                return index;
            }
        }

        return -1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptslist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getscriptslist-uogetscriptslist--uogetscriptslist"></a>
#### `UO.GetScriptsList()` — `UO.GetScriptsList()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Array`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-29d518509a5bdef2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`](Runtime-Helpers-8#helper-81fff8c572040f2d): `bridge.GetScriptsList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptslist": return new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getserial"></a>

[Українська](UO-Commands-16#entry-api-uo-getserial) · [Русский](RU-UO-Commands-16#entry-api-uo-getserial) · [English](EN-UO-Commands-12#entry-api-uo-getserial) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getserial) · [Français](FR-UO-Commands-13#entry-api-uo-getserial) · [Italiano](IT-UO-Commands-13#entry-api-uo-getserial) · [Español](ES-UO-Commands-13#entry-api-uo-getserial) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getserial) · [日本語](JA-UO-Commands-14#entry-api-uo-getserial) · [한국어](KO-UO-Commands-13#entry-api-uo-getserial)

<a name="entry-api-uo-getserial-uogetserial"></a>
## UO.GetSerial

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getserial-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetSerial();
string UO.GetSerial(object? id);
```

Дозволяє ім'я об'єкта в його serial і форматує serial як hex-рядок.

<a name="entry-api-uo-getserial-параметри"></a>
### Параметри

- `id` — Необов'язковий рядок: стандартний аліас, ім'я AddObject або числовий текст (десятковий/hex). Без аргументу використовується serial поточного персонажа.

<a name="entry-api-uo-getserial-повернене-значення"></a>
### Повернене значення

string виду "0x40001234" - унікальний serial/ID об'єкта, вісім hex-цифр після 0x. Не дозволене ім'я дає "0x00000000". Це не type. Числовий текст форматується, навіть якщо такий об'єкт не завантажений; GetSerial сам по собі не перевіряє Exists.

<a name="entry-api-uo-getserial-поведінка"></a>
### Поведінка

- Імена аліасів читаються з поточного стану скрипта/клієнта. Збережений рядок serial не змінюється автоматично, якщо аліас згодом вказує на інший об'єкт.

<a name="entry-api-uo-getserial-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getserial-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSerial();
UO.Print("GetSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getserial-1-отримати-id-свого-персонажа---прямий-скрипт"></a>
#### 1. Отримати ID свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає, вибрано self.
- serial - hex-рядок. Значення 0x00000000 означає відсутність serial персонажа.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

<a name="entry-api-uo-getserial-2-безпечно-використовувати-останнє-обране-імя--функція-сценарію"></a>
#### 2. Безпечно використовувати останнє обране ім'я – функція сценарію

**Параметри та порядок виконання:**

- id="lasttarget" дозволяється у serial останньої мети.
- Exists перевіряє наявність об'єкта, GetName читає його відоме ім'я клієнта.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getserial-3-порівняти-числові-уявлення---клас-сценарію"></a>
#### 3. Порівняти числові уявлення - клас сценарію

**Параметри та порядок виконання:**

- id - рядок з десятковим serial 1073746484.
- Результат 0x40001234 показує форматування. Це приклад числа; він не створює об’єкт і не гарантує його наявність.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getserial-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getserial-uogetserial--uogetserial"></a>
#### `UO.GetSerial()` — `UO.GetSerial()`

**Параметри:** Немає параметрів.

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](Runtime-Helpers-0#helper-07f22fdbc32123e6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

<a name="entry-api-uo-getserial-uogetserialid--uogetserialstring"></a>
#### `UO.GetSerial(id)` — `UO.GetSerial(String)`

**Параметри:** `id` (String)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](Runtime-Helpers-F#helper-f6aaa9b12f9ebb7d).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getsex"></a>

[Українська](UO-Commands-16#entry-api-uo-getsex) · [Русский](RU-UO-Commands-16#entry-api-uo-getsex) · [English](EN-UO-Commands-12#entry-api-uo-getsex) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getsex) · [Français](FR-UO-Commands-13#entry-api-uo-getsex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getsex) · [Español](ES-UO-Commands-13#entry-api-uo-getsex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getsex) · [日本語](JA-UO-Commands-14#entry-api-uo-getsex) · [한국어](KO-UO-Commands-13#entry-api-uo-getsex)

<a name="entry-api-uo-getsex-uogetsex"></a>
## UO.GetSex

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getsex-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetSex();
```

Читає код статі та раси з моделі клієнта.

<a name="entry-api-uo-getsex-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getsex-повернене-значення"></a>
### Повернене значення

int — сумісний код: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle Без персонажа також 0, тому для наявності перевіряйте Exists(self). Це не простий bool female.

<a name="entry-api-uo-getsex-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getsex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getsex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSex();
UO.Print("GetSex: " + Convert.ToString(result));
```

<a name="entry-api-uo-getsex-1-вивести-поточне-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести поточне значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів відноситься до self. Код статі та раси зберігається у value.
- Convert.ToString перетворює число для виведення і не змінює значення результату.

```csharp
var value = UO.GetSex();
UO.Print("GetSex: " + Convert.ToString(value));
```

<a name="entry-api-uo-getsex-2-використовувати-значення-у-прикладній-перевірці--функція-сценарію"></a>
#### 2. Використовувати значення у прикладній перевірці – функція сценарію

**Параметри та порядок виконання:**

- Значення читається одного разу без аргументів. Код статі та раси використовується у наведеному розрахунку або умові.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetSex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getsex-3-спостерігати-зміну-за-одну-секунду--клас-сценарію"></a>
#### 3. Спостерігати зміну за одну секунду – клас сценарію

**Параметри та порядок виконання:**

- Обидва дзвінки без аргументу читають своє поточне значення. UO.Wait(1000) дає паузу в мілісекундах між знімками.
- Порівнюється зміна: код статі та раси. Приклад нічого не змінює у світі і не чекає нескінченно. Події всередині цієї секунди можуть бути пропущені.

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
        var before = UO.GetSex();
        await Delay(1000);
        var after = UO.GetSex();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getsex-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getsex-uogetsex--uogetsex"></a>
#### `UO.GetSex()` — `UO.GetSex()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetSex]`](Runtime-Helpers-9#helper-9df7e57821925d77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](Runtime-Helpers-1#helper-1d76d6b205b0b213): `bridge.Sex`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Sex
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getshoplist"></a>

[Українська](UO-Commands-16#entry-api-uo-getshoplist) · [Русский](RU-UO-Commands-16#entry-api-uo-getshoplist) · [English](EN-UO-Commands-12#entry-api-uo-getshoplist) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getshoplist) · [Français](FR-UO-Commands-14#entry-api-uo-getshoplist) · [Italiano](IT-UO-Commands-13#entry-api-uo-getshoplist) · [Español](ES-UO-Commands-13#entry-api-uo-getshoplist) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getshoplist) · [日本語](JA-UO-Commands-14#entry-api-uo-getshoplist) · [한국어](KO-UO-Commands-14#entry-api-uo-getshoplist)

<a name="entry-api-uo-getshoplist-uogetshoplist"></a>
## UO.GetShopList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getshoplist-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetShopList();
```

Читає товари останньої активної пропозиції NPC-продавця. Дозволяє перевірити тип, кількість та ціну перед купівлею або продажем.

<a name="entry-api-uo-getshoplist-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getshoplist-повернене-значення"></a>
### Повернене значення

Array of string - масив рядків, індекси від 0. Кожен рядок: serial|graphic|hue|amount|price|name. Serial - ID конкретної позиції, graphic - тип, hue - колір; перші три поля записані у 0x-форматі. Amount - доступні одиниці за вирахуванням чернетки у вікні, price - ціна однієї одиниці, name - ім'я. Це не список serial та не bool. Якщо пропозиції немає, масив порожній. Ім'я може містити |: перші п'ять роздільників задають поля, решта є ім'ям.

<a name="entry-api-uo-getshoplist-поведінка"></a>
### Поведінка

- Спочатку звичайним ігровим процесом відкрийте купівлю або продаж у потрібного NPC і дочекайтеся пропозиції сервера. Ці команди самі не шукають продавця, не відкривають торгівлю, не задають ціну особистому vendor і не переносять речі між скриньками. ID продавця параметром не передається: при кількох пропозиціях використовується останнє.
- У менеджері пропозиція зберігається у ігровому сеансі. Закриття графічного клієнта зберігає пропозицію та чернетку, відкриття відновлює вікно. Закриття самого магазину, відповідь, закриття сервером або розрив з'єднання забирають пропозицію. Автокупівля/автопродаж BadNewbie може обробити його раніше за скрипт.
- Читання не надсилає запитів серверу. Це знімок вже одержаної пропозиції, не гарантія поточного запасу NPC. Поле кількості відображає одиниці, а чи не число рядків/стопок. ArrayLength(rows) вважає позиції. Ціни тут читає GetShopList; SendShopReply не приймає ціну.
- Явний список замінює чернетку, не додається до неї. Повторення одного serial підсумовує кількість; результат обмежений повною кількістю позиції у реченні. Невідомий serial, неправильна чи непозитивна кількість відхиляють всю відповідь до відправки, зберігаючи пропозицію. За відсутності пропозиції SendShopReply повідомляє про помилку. Рядок "0" не є командою скасування; використовуйте "".

<a name="entry-api-uo-getshoplist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getshoplist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getshoplist-1-розібрати-першу-позицію--прямий-скрипт"></a>
#### 1. Розібрати першу позицію – прямий скрипт

**Параметри та порядок виконання:**

- "GetWord" використовує індекс від "0": "0" - serial, "1" - graphic, "2" - hue, "3" - кількість, "4" - ціна. Перед rows[0] перевіряється довжина масиву.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="entry-api-uo-getshoplist-2-купити-до-десяти-бинтів-за-обмеженою-ціною--функція-сценарію"></a>
#### 2. Купити до десяти бинтів за обмеженою ціною – функція сценарію

**Параметри та порядок виконання:**

- Тільки для заздалегідь відкритої пропозиції ПОКУПКИ. 0x0E21 - бинти, 5 - максимальна ціна одиниці, 10 - потрібна кількість. Береться перша відповідна позиція; точний serial читається з речення. Код не починає купівлю сам.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="entry-api-uo-getshoplist-3-порахувати-доступний-запас-вибраного-типу--клас-сценарію"></a>
#### 3. Порахувати доступний запас вибраного типу – клас сценарію

**Параметри та порядок виконання:**

- Допоміжна функція наведена повністю: підсумовує поле amount всіх позицій зазначеного типу. При порожній пропозиції повертає 0; це кількість доступних одиниць, не кількість тварин чи предметів на персонажі.

<a name="entry-api-uo-getshoplist-shop-lists--списки-купівлі-та-продажу"></a>
### Shop lists / Списки купівлі та продажу

[Shop lists / Списки купівлі та продажу](Shop-Lists)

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getshoplist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](Runtime-Helpers-3#helper-379443e621178acc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskillcap"></a>

[Українська](UO-Commands-16#entry-api-uo-getskillcap) · [Русский](RU-UO-Commands-16#entry-api-uo-getskillcap) · [English](EN-UO-Commands-12#entry-api-uo-getskillcap) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskillcap) · [Français](FR-UO-Commands-14#entry-api-uo-getskillcap) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskillcap) · [Español](ES-UO-Commands-13#entry-api-uo-getskillcap) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskillcap) · [日本語](JA-UO-Commands-14#entry-api-uo-getskillcap) · [한국어](KO-UO-Commands-14#entry-api-uo-getskillcap)

<a name="entry-api-uo-getskillcap-uogetskillcap"></a>
## UO.GetSkillCap

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getskillcap-c-сигнатури"></a>
### C#-сигнатури

```csharp
double UO.GetSkillCap(object? skillName);
```

Читає межу навички, отриману від сервера.

<a name="entry-api-uo-getskillcap-параметри"></a>
### Параметри

- `skillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.

<a name="entry-api-uo-getskillcap-повернене-значення"></a>
### Повернене значення

double (Double) — пункти навички з кроком 0,1, наприклад 95,1, а не 951. Поле CapFixed ділиться на 10 безпосередньо в Double. 0 означає нульовий рівень навички або відсутність персонажа/навички. Результат не bool. Спадкові SkillVal/BaseVal мають інший масштаб — не змішуйте ці групи функцій.

<a name="entry-api-uo-getskillcap-поведінка"></a>
### Поведінка

- Читання виконується через Invoke на ігровому потоці за отриманими даними; мережні пакети не надсилаються. Навичка не використовується і не тренується. Два запити – два окремі знімки.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="entry-api-uo-getskillcap-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getskillcap-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSkillCap("Mining");
UO.Print("GetSkillCap: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskillcap-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var value = UO.GetSkillCap(selector);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-getskillcap-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCap("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskillcap-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

<a name="entry-api-uo-getskillcap-skills--навички"></a>
### Skills / Навички

[Skills/Навички](Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCap(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskillcap-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getskillcap-uogetskillcapskillname--uogetskillcapany"></a>
#### `UO.GetSkillCap(skillName)` — `UO.GetSkillCap(Any)`

**Параметри:** `skillName` (Any)

**Результат:** `double` / `Decimal`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-41bd3a14bc8cc243).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskillcurrentvalue"></a>

[Українська](UO-Commands-16#entry-api-uo-getskillcurrentvalue) · [Русский](RU-UO-Commands-16#entry-api-uo-getskillcurrentvalue) · [English](EN-UO-Commands-12#entry-api-uo-getskillcurrentvalue) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskillcurrentvalue) · [Français](FR-UO-Commands-14#entry-api-uo-getskillcurrentvalue) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskillcurrentvalue) · [Español](ES-UO-Commands-13#entry-api-uo-getskillcurrentvalue) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskillcurrentvalue) · [日本語](JA-UO-Commands-14#entry-api-uo-getskillcurrentvalue) · [한국어](KO-UO-Commands-14#entry-api-uo-getskillcurrentvalue)

<a name="entry-api-uo-getskillcurrentvalue-uogetskillcurrentvalue"></a>
## UO.GetSkillCurrentValue

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getskillcurrentvalue-c-сигнатури"></a>
### C#-сигнатури

```csharp
double UO.GetSkillCurrentValue(object? skillName);
```

Читає ефективне значення навички з модифікаторами.

<a name="entry-api-uo-getskillcurrentvalue-параметри"></a>
### Параметри

- `skillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.

<a name="entry-api-uo-getskillcurrentvalue-повернене-значення"></a>
### Повернене значення

double (Double) — пункти навички з кроком 0,1, наприклад 95,1, а не 951. Поле ValueFixed ділиться на 10 безпосередньо в Double. 0 означає нульовий рівень навички або відсутність персонажа/навички. Результат не bool. Спадкові SkillVal/BaseVal мають інший масштаб — не змішуйте ці групи функцій.

<a name="entry-api-uo-getskillcurrentvalue-поведінка"></a>
### Поведінка

- Читання виконується через Invoke на ігровому потоці за отриманими даними; мережні пакети не надсилаються. Навичка не використовується і не тренується. Два запити – два окремі знімки.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="entry-api-uo-getskillcurrentvalue-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getskillcurrentvalue-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSkillCurrentValue("Mining");
UO.Print("GetSkillCurrentValue: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskillcurrentvalue-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var value = UO.GetSkillCurrentValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-getskillcurrentvalue-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCurrentValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskillcurrentvalue-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

<a name="entry-api-uo-getskillcurrentvalue-skills--навички"></a>
### Skills / Навички

[Skills/Навички](Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCurrentValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskillcurrentvalue-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getskillcurrentvalue-uogetskillcurrentvalueskillname--uogetskillcurrentvalueany"></a>
#### `UO.GetSkillCurrentValue(skillName)` — `UO.GetSkillCurrentValue(Any)`

**Параметри:** `skillName` (Any)

**Результат:** `double` / `Decimal`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-1cc8aa1bae70065b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), true, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskillcurrentvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskilllockstate"></a>

[Українська](UO-Commands-16#entry-api-uo-getskilllockstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getskilllockstate) · [English](EN-UO-Commands-12#entry-api-uo-getskilllockstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskilllockstate) · [Français](FR-UO-Commands-14#entry-api-uo-getskilllockstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskilllockstate) · [Español](ES-UO-Commands-13#entry-api-uo-getskilllockstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskilllockstate) · [日本語](JA-UO-Commands-14#entry-api-uo-getskilllockstate) · [한국어](KO-UO-Commands-14#entry-api-uo-getskilllockstate)

<a name="entry-api-uo-getskilllockstate-uogetskilllockstate"></a>
## UO.GetSkillLockState

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getskilllockstate-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetSkillLockState(object? skillName);
```

Читає локальний режим зміни навички.

<a name="entry-api-uo-getskilllockstate-параметри"></a>
### Параметри

- `skillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.

<a name="entry-api-uo-getskilllockstate-повернене-значення"></a>
### Повернене значення

int: "0" - підвищення, "1" - зниження, "2" - блокування. Це код режиму, що не true/false. Для невідомої навички чи відсутнього персонажа повертається −1.

<a name="entry-api-uo-getskilllockstate-поведінка"></a>
### Поведінка

- Читання виконується через Invoke на ігровому потоці за отриманими даними; мережні пакети не надсилаються. Навичка не використовується і не тренується. Два запити – два окремі знімки.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="entry-api-uo-getskilllockstate-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getskilllockstate-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSkillLockState("Mining");
UO.Print("GetSkillLockState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskilllockstate-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var mode = UO.GetSkillLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="entry-api-uo-getskilllockstate-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var mode = UO.GetSkillLockState("Mining");
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskilllockstate-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

<a name="entry-api-uo-getskilllockstate-skills--навички"></a>
### Skills / Навички

[Skills/Навички](Skill-Catalog)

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
        var before = ReadMode("Mining");
        await Delay(1000);
        var after = ReadMode("Mining");
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetSkillLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskilllockstate-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getskilllockstate-uogetskilllockstateskillname--uogetskilllockstateany"></a>
#### `UO.GetSkillLockState(skillName)` — `UO.GetSkillLockState(Any)`

**Параметри:** `skillName` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e84fb89f2c16a4fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`](Runtime-Helpers-B#helper-b47b0bdf8849fe10): `bridge.GetSkillLockState(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskilllockstate": return new InjectionValue(bridge.GetSkillLockState(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskillvalue"></a>

[Українська](UO-Commands-16#entry-api-uo-getskillvalue) · [Русский](RU-UO-Commands-16#entry-api-uo-getskillvalue) · [English](EN-UO-Commands-12#entry-api-uo-getskillvalue) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskillvalue) · [Français](FR-UO-Commands-14#entry-api-uo-getskillvalue) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskillvalue) · [Español](ES-UO-Commands-13#entry-api-uo-getskillvalue) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskillvalue) · [日本語](JA-UO-Commands-14#entry-api-uo-getskillvalue) · [한국어](KO-UO-Commands-14#entry-api-uo-getskillvalue)

<a name="entry-api-uo-getskillvalue-uogetskillvalue"></a>
## UO.GetSkillValue

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getskillvalue-c-сигнатури"></a>
### C#-сигнатури

```csharp
double UO.GetSkillValue(object? skillName);
```

Читає базове значення навички без модифікаторів.

<a name="entry-api-uo-getskillvalue-параметри"></a>
### Параметри

- `skillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.

<a name="entry-api-uo-getskillvalue-повернене-значення"></a>
### Повернене значення

double (Double) — пункти навички з кроком 0,1, наприклад 95,1, а не 951. Поле BaseFixed ділиться на 10 безпосередньо в Double. 0 означає нульовий рівень навички або відсутність персонажа/навички. Результат не bool. Спадкові SkillVal/BaseVal мають інший масштаб — не змішуйте ці групи функцій.

<a name="entry-api-uo-getskillvalue-поведінка"></a>
### Поведінка

- Читання виконується через Invoke на ігровому потоці за отриманими даними; мережні пакети не надсилаються. Навичка не використовується і не тренується. Два запити – два окремі знімки.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="entry-api-uo-getskillvalue-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getskillvalue-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSkillValue("Mining");
UO.Print("GetSkillValue: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskillvalue-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-getskillvalue-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskillvalue-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

<a name="entry-api-uo-getskillvalue-skills--навички"></a>
### Skills / Навички

[Skills/Навички](Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskillvalue-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getskillvalue-uogetskillvalueskillname--uogetskillvalueany"></a>
#### `UO.GetSkillValue(skillName)` — `UO.GetSkillValue(Any)`

**Параметри:** `skillName` (Any)

**Результат:** `double` / `Decimal`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-587fbf94ab7ebb1c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskillvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstam"></a>

[Українська](UO-Commands-16#entry-api-uo-getstam) · [Русский](RU-UO-Commands-16#entry-api-uo-getstam) · [English](EN-UO-Commands-12#entry-api-uo-getstam) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstam) · [Français](FR-UO-Commands-14#entry-api-uo-getstam) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstam) · [Español](ES-UO-Commands-13#entry-api-uo-getstam) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstam) · [日本語](JA-UO-Commands-14#entry-api-uo-getstam) · [한국어](KO-UO-Commands-14#entry-api-uo-getstam)

<a name="entry-api-uo-getstam-uogetstam"></a>
## UO.GetStam

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstam-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetStam();
dynamic UO.GetStam(object? objID);
```

Читає поточну витривалість із локальної моделі.

<a name="entry-api-uo-getstam-параметри"></a>
### Параметри

- `objID` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-getstam-повернене-значення"></a>
### Повернене значення

int — значення поля Stamina, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-getstam-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-getstam-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstam-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetStam();
UO.Print("GetStam: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstam-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.GetStam();
UO.Print("GetStam: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstam-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetStam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstam-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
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
        return UO.GetStam(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstam-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstam-uogetstam--uogetstam"></a>
#### `UO.GetStam()` — `UO.GetStam()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStam]`](Runtime-Helpers-1#helper-1e33f9c4cfea6f7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getstam-uogetstamobjid--uogetstamany"></a>
#### `UO.GetStam(objID)` — `UO.GetStam(Any)`

**Параметри:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-fd4389d20cfb353e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStamina`](Runtime-Helpers-B#helper-bb0f8ec9e3c6066a): `bridge.GetStamina(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstam": return new InjectionValue(arguments.Length > 0 ? bridge.GetStamina(Arg(0)) : bridge.Stamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstamina"></a>

[Українська](UO-Commands-16#entry-api-uo-getstamina) · [Русский](RU-UO-Commands-16#entry-api-uo-getstamina) · [English](EN-UO-Commands-12#entry-api-uo-getstamina) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstamina) · [Français](FR-UO-Commands-14#entry-api-uo-getstamina) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstamina) · [Español](ES-UO-Commands-13#entry-api-uo-getstamina) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstamina) · [日本語](JA-UO-Commands-14#entry-api-uo-getstamina) · [한국어](KO-UO-Commands-14#entry-api-uo-getstamina)

<a name="entry-api-uo-getstamina-uogetstamina"></a>
## UO.GetStamina

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstamina-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetStamina();
```

Читає поточну витривалість із локальної моделі.

<a name="entry-api-uo-getstamina-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getstamina-повернене-значення"></a>
### Повернене значення

int — значення поля Stamina, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-getstamina-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-getstamina-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstamina-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetStamina();
UO.Print("GetStamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstamina-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.GetStamina();
UO.Print("GetStamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstamina-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetStamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstamina-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
#### 3. Повна допоміжна функція ReadValue - клас сценарію

**Параметри та порядок виконання:**

- У цього імені немає форми з ID. ReadValue без параметрів читає self; два дзвінки розділені UO.Wait(1000). Порівняння двох знімків може пропустити проміжні зміни.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstamina-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstamina-uogetstamina--uogetstamina"></a>
#### `UO.GetStamina()` — `UO.GetStamina()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStamina]`](Runtime-Helpers-6#helper-6620a19ea778dc7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatlockstate"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatlockstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatlockstate) · [English](EN-UO-Commands-12#entry-api-uo-getstatlockstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatlockstate) · [Français](FR-UO-Commands-14#entry-api-uo-getstatlockstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatlockstate) · [Español](ES-UO-Commands-13#entry-api-uo-getstatlockstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatlockstate) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatlockstate) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatlockstate)

<a name="entry-api-uo-getstatlockstate-uogetstatlockstate"></a>
## UO.GetStatLockState

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstatlockstate-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetStatLockState(object? statNum);
```

Читає локальний режим зміни характеристики.

<a name="entry-api-uo-getstatlockstate-параметри"></a>
### Параметри

- `statNum` - Обов'язковий номер характеристики: 0 — STR, 1 — DEX, 2 — INT. Це не її поточне значення і назва рядком.

<a name="entry-api-uo-getstatlockstate-повернене-значення"></a>
### Повернене значення

int: "0" - підвищення, "1" - зниження, "2" - блокування. Це код режиму, що не true/false. Для номера поза 0..2 повертається −1. Якщо персонаж відсутній, допустимий номер повертає 0 за замовчуванням; це не є підтвердженням стану сервера.

<a name="entry-api-uo-getstatlockstate-поведінка"></a>
### Поведінка

- Читання виконується через Invoke на ігровому потоці за отриманими даними; мережні пакети не надсилаються. Навичка не використовується і не тренується. Два запити – два окремі знімки.
- Обов'язковий номер характеристики: 0 — STR, 1 — DEX, 2 — INT. Це не її поточне значення і назва рядком.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="entry-api-uo-getstatlockstate-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstatlockstate-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetStatLockState(0);
UO.Print("GetStatLockState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstatlockstate-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = 0;
var mode = UO.GetStatLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="entry-api-uo-getstatlockstate-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var mode = UO.GetStatLockState(0);
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatlockstate-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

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
        var before = ReadMode(0);
        await Delay(1000);
        var after = ReadMode(0);
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetStatLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatlockstate-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstatlockstate-uogetstatlockstatestatnum--uogetstatlockstateany"></a>
#### `UO.GetStatLockState(statNum)` — `UO.GetStatLockState(Any)`

**Параметри:** `statNum` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-413947896508f798).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`](Runtime-Helpers-F#helper-f0be3ce657e88344): `bridge.GetStatLockState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstatlockstate": return new InjectionValue(bridge.GetStatLockState(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstaticart"></a>

[Українська](UO-Commands-16#entry-api-uo-getstaticart) · [Русский](RU-UO-Commands-16#entry-api-uo-getstaticart) · [English](EN-UO-Commands-13#entry-api-uo-getstaticart) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstaticart) · [Français](FR-UO-Commands-14#entry-api-uo-getstaticart) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstaticart) · [Español](ES-UO-Commands-13#entry-api-uo-getstaticart) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstaticart) · [日本語](JA-UO-Commands-15#entry-api-uo-getstaticart) · [한국어](KO-UO-Commands-14#entry-api-uo-getstaticart)

<a name="entry-api-uo-getstaticart-uogetstaticart"></a>
## UO.GetStaticArt

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstaticart-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetStaticArt(object? objType, object? hue);
```

Отримує зображення одного Graphic із встановлених файлів графіки Ultima Online та повертає його у пам'яті у форматі BMP. Стане в нагоді для перевірки своїх ігрових ресурсів, розмірів іконки, читання кольору пікселя та порівняння пофарбованих варіантів предмета. Команда сама не відкриває вікно, не зберігає файл та не шукає предметів у світі.

<a name="entry-api-uo-getstaticart-параметри"></a>
### Параметри

- `objType` — Обов'язковий Graphic/type з розділу static art: ціле 0..65535, рядок з таким числом або збережене ім'я AddType. Наприклад 0x0EED - арт стопки золота. Це не serial предмет, не map/tile координата та не номер анімації тіла. Щоб отримати арт завантаженого предмета, передайте UO.GetType(item), де item – його serial. При числовому type поза діапазоном виходить порожній масив; невідоме рядкове ім'я викликає помилку перетворення.
- `hue` - Обов'язкове ціле значення забарвлення: 0 - вихідні кольори арту; позитивне значення - hue з файлів клієнта. Числові рядки допустимі, зокрема результат UO.GetColor(item). Значення обмежується діапазоном 0..65535: негативне перетворюється на 0, занадто велике — на 65535. Тут -1 НЕ означає будь-який колір. Для арту з прапором PartialHue використовується часткове фарбування; для інших – повне. Результат конкретного hue залежить від завантаженої таблиці кольорів.

<a name="entry-api-uo-getstaticart-повернене-значення"></a>
### Повернене значення

Array - одномірний масив int, кожен елемент 0..255 представляє один байт повного BMP-файлу, починаючи з заголовка. Індексація з 0. Це не bool, не ID, не шлях, не об'єкт Bitmap і не масив кольорів RGB. Порожній масив означає, що числовий type неприпустимий, арт відсутня чи необхідні ігрові файли не завантажені. Перед читанням заголовка перевіряйте ArrayLength; порожній масив не дорівнює числу 0.

<a name="entry-api-uo-getstaticart-поведінка"></a>
### Поведінка

- Потрібно рівно два аргументи. Читання виконується з локальних ресурсів клієнта без запиту до сервера. Існування предмета у світі не потрібне. Для mobile число з GetType означає body; тут те число адресує інший розділ ресурсів і дає зображення анімації персонажа.
- Формат результату: несжатий 24-bit BMP. Байти [0] = 66 і [1] = 77 - - BM; [2..5] - розмір всього файлу; [10..13] - початок пікселів, зараз 54; [14..17] - розмір DIB-заголовка, зараз 40; [18..21] - ширина; [22..25] - позитивна висота; [26..27] - 1 площину; [28..29] - 24 біта. Багатобайтові цифри записані little-endian.
- Кожен піксель займає три байти у порядку B, G, R. Рядки йдуть знизу вгору і доповнюються нульовими байтами до кратності 4. Довжина рядка = Int((width * 3 + 3) / 4) * 4. Для координат x,y від лівого верхнього кута зсув = 54 + (height - 1 - y) * stride + x * 3. Перед доступом перевіряйте межі та розмір масиву.
- Прозорість вихідного арту не зберігається: BMP тут містить alpha. Прозоре тло стає чорним, і відрізнити його від вихідного чорного пікселя за результатом не можна. Скріншот екрану, масштабування ігрового вікна, світло, дальність видимості та координати предмета не беруть участь.
- На кожен дзвінок формується масив зображення. Якщо арт потрібний багато разів, збережіть результат змінну і обробляйте його повторно. Не викликайте завантаження/фарбування кожного пікселя всередині циклу. Однакові параметри та постійні файли дають однаковий результат; різні hue не повинні змінювати кожен піксель, особливо при PartialHue.
- Для реального .bmp необхідний двійковий висновок точних байтів без текстового кодування. Звичайний File.WriteLine або JsonSave не створює BMP. Приклади нижче обробляють масив у пам'яті і не обіцяють наявність неіснуючого File. WriteBytes.

<a name="entry-api-uo-getstaticart-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstaticart-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetStaticArt(0x0EED, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstaticart-1-перевірити-розмір-іконки-перед-обробкою--прямий-скрипт"></a>
#### 1. Перевірити розмір іконки перед обробкою — прямий скрипт

**Параметри та порядок виконання:**

- ObjType=0x0EED вибирає ресурс, Hue=0 залишає вихідні кольори. Масив перевіряється до читання зсувів 18 та 22. 64 — власна межа прикладу, не обмеження команди.
- ArtSizeField — функція користувача C#, не команда UO. Складає чотири байти з вагами 1, 256, 65536, 16777216. Скрипт допомагає вибрати розмір свого осередку; автоматично гамп не створює.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstaticart-2-обчислити-rgb-пікселя-з-урахуванням-перегорнутих-рядків-bmp--функція-сценарію"></a>
#### 2. Обчислити RGB пікселя з урахуванням перегорнутих рядків BMP — функція сценарію

**Параметри та порядок виконання:**

- GetStaticArt повертає BMP; ArtPixelRGB – окрема функція прикладу для цього формату. x=0,y=0 означає лівий верхній піксель зображення, а не координати світу. Заміна height-1-y є обов'язковою через порядок рядків знизу вгору.
- Функція повертає RGB int 0..16777215, а -1 використовує лише як свою ознаку відсутності пікселя. Чорний 0 — дійсний колір, не false і не помилка. Тому перевірка if rgb < 0 відокремлена від if rgb = 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstaticart-3-порівняти-вихідну-та-пофарбовану-версію-одного-арту--клас-сценарію"></a>
#### 3. Порівняти вихідну та пофарбовану версію одного арту – клас сценарію

**Параметри та порядок виконання:**

- 0x1F03 - Graphic роби; 0 та 0x0044 — вихідний та вибраний hue. Одинаковий Graphic дає однакові розміри. За порожнього результату порівняння не починається.
- changed вважає байти кольорових каналів, а не предмети і не число пікселів. Один піксель може змінити до трьох байтів. PartialHue, таблиця кольорів та вихідні кольори можуть залишити частину або все зображення колишнім; це не є доказом помилки команди.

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
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstaticart-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstaticart-uogetstaticartobjtype-hue--uogetstaticartanyany"></a>
#### `UO.GetStaticArt(objType, hue)` — `UO.GetStaticArt(Any,Any)`

**Параметри:** `objType` (Any), `hue` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-bcd5ce84ba1f03d7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`](Runtime-Helpers-9#helper-92a5b4644f4a3adb): `bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstaticart":

                    return new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictileat"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictileat) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictileat) · [English](EN-UO-Commands-13#entry-api-uo-getstatictileat) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatictileat) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictileat) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictileat) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictileat) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictileat) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictileat) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictileat)

<a name="entry-api-uo-getstatictileat-uogetstatictileat"></a>
## UO.GetStaticTileAt

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstatictileat-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetStaticTileAt(object? x, object? y, object? index);
dynamic UO.GetStaticTileAt(object? x, object? y, object? map, object? index);
```

Повертає розширений запис одного запису над землею вибраної клітини.

<a name="entry-api-uo-getstatictileat-параметри"></a>
### Параметри

- `x` - X клітини поточної завантаженої карти; світова координата, не позиція всередині гампа.
- `y` - Y клітини поточної завантаженої карти; світова координата, не позиція всередині гампа.
- `map` — Номер картки. Якщо цей аргумент відсутній у вибраній формі, використовується поточна карта. Справжній клієнт читає лише плитки з поточної завантаженої карти.
- `index` — Порядковий номер запису в результатах GetStaticTiles, починаючи з 0. Це не graphic, не Z і не шар екіпіровки. У формі з 3 аргументів index стоїть третім; у формі з 4 аргументів map третій, index четвертий.

<a name="entry-api-uo-getstatictileat-повернене-значення"></a>
### Повернене значення

Array з 11 полів одного запису; індекси починаються з 0:

- `[0] kind` — string: "земля", "статичний" або "object".
- `[1] serial` - int: serial динамічного предмета; для land/static дорівнює 0.
- `[2] graphic` - int: type графіки.
- `[3] x`, `[4] y` - int: світові координати клітини.
- `[5] z` — int: висота основи у світі.
- `[6] hue` — int: колір, біля землі 0.
- `[7] flags` - int: молодші 32 біт прапорів tiledata.
- `[8] name` - string: назва з tiledata.
- `[9] layer` - int: шар екіпірування з tiledata, біля землі 0; не індекс статики.
- `[10] height` - int: висота graphic з tiledata, біля землі 0; не координати Z.

Порожній масив `[]` означає відсутність запису або недоступну картку/клітину. Для GetStaticTileAt негативний/занадто великий index також дає `[]`; переповнення індексу не вибирає чужий запис.

<a name="entry-api-uo-getstatictileat-поведінка"></a>
### Поведінка

- Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.
- Індекси масивів починаються з 0. Перед читанням поля перевіряйте ArrayLength. Z означає висоту у світі; layer – властивість екіпірування з tiledata, а index – порядковий номер запису клітини.

<a name="entry-api-uo-getstatictileat-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstatictileat-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictileat-1-окремо-прочитати-type-z-та-шар--прямий-скрипт"></a>
#### 1. Окремо прочитати type, Z та шар – прямий скрипт

**Параметри та порядок виконання:**

- x/y - становище персонажа; карта опущена та вибирається автоматично. Для GetStaticTileAt index=0 означає перший запис.
- Поля [2], [5], [9] мають різний зміст; усі читаються лише після перевірки довжини 11.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictileat-2-отримати-імя-та-висоту-graphic---функція-сценарію"></a>
#### 2. Отримати ім'я та висоту graphic - функція сценарію

**Параметри та порядок виконання:**

- Використовуються самі координати; GetStaticTileAt читає index=0.
- tile[8] - рядок назви, tile[10] - розмір за висотою з tiledata, а не Z основи.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictileat-3-підготувати-ціль-за-type-та-координатами---клас-сценарію"></a>
#### 3. Підготувати ціль за type та координатами - клас сценарію

**Параметри та порядок виконання:**

- WaitTargetTile отримує graphic, x, y, z з полів 2…5.
- Це тільки підготовка наступного target. Приклад не запускає застосування інструменту або заклинання. serial=0 для статики не слід передавати як ID предмета.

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
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictileat-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstatictileat-uogetstatictileatx-y-index--uogetstatictileatanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, index)` — `UO.GetStaticTileAt(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `index` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](Runtime-Helpers-1#helper-152c28cc9470f65f).
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](Runtime-Helpers-4#helper-46d993294172dfa2): `GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)

            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

<a name="entry-api-uo-getstatictileat-uogetstatictileatx-y-map-index--uogetstatictileatanyanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, map, index)` — `UO.GetStaticTileAt(Any,Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `map` (Any), `index` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](Runtime-Helpers-4#helper-46d993294172dfa2).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();

            int tileIndex = NumberConversions.ToInt(index);

            if (tileIndex < 0 || tileIndex >= statics.Length / 3)

                return new InjectionValue(Array.Empty<InjectionValue>());

            int offset = tileIndex * 3;

            return offset + 2 < statics.Length

                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictiledata"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiledata) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiledata) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiledata) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatictiledata) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiledata) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiledata) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiledata) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiledata) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiledata) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiledata)

<a name="entry-api-uo-getstatictiledata-uogetstatictiledata"></a>
## UO.GetStaticTileData

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstatictiledata-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetStaticTileData(object? tile);
```

Читає розширений довідковий запис static graphic з tiledata.

<a name="entry-api-uo-getstatictiledata-параметри"></a>
### Параметри

- `tile` — graphic/type запису, не serial і не індекс усередині клітинки. Таблицю статики визначає сама назва команди.

<a name="entry-api-uo-getstatictiledata-повернене-значення"></a>
### Повернене значення

Array з 17 полів для допустимого graphic. Усі поля int, крім name (string):

- `[0] graphic` - graphic/type запису.
- `[1] flags` — молодші 32 біта прапорів.
- `[2] name` - назва з tiledata (string).
- `[3] weight` - вага з tiledata.
- `[4] layer` — номер шару екіпірування.
- `[5] count` — поле Count з tiledata, не кількість предметів у світі.
- `[6] animId` - ID анімації.
- `[7] hue` - hue з tiledata.
- `[8] lightIndex` - індекс джерела світла.
- `[9] height` - висота graphic, не світова Z.
- `[10] wet` — 1 якщо встановлено wet, інакше 0.
- `[11] impassable` - 1 якщо impassable, інакше 0.
- `[12] surface` — 1 якщо surface, інакше 0.
- `[13] foliage` — 1 якщо foliage, інакше 0.
- `[14] door` — 1 якщо door, інакше 0.
- `[15] wall` — 1 якщо wall, інакше 0.
- `[16] container` — 1 якщо container, інакше 0.

Для неприпустимого graphic довідкових властивостей немає: повертається короткий масив `[переданный graphic, 0, ""]`. Перевіряйте повну довжину перед читанням властивостей. Це не Pascal record та не список об'єктів.

<a name="entry-api-uo-getstatictiledata-поведінка"></a>
### Поведінка

- Команда читає tiledata і не вимагає предмета з цим graphic у світі. Прапори описують ресурс; результат не замінює повноцінну перевірку маршруту.

<a name="entry-api-uo-getstatictiledata-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstatictiledata-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetStaticTileData(0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiledata-1-прочитати-імя-запису--прямий-скрипт"></a>
#### 1. Прочитати ім'я запису — прямий скрипт

**Параметри та порядок виконання:**

- Tile - числовий graphic вибраної таблиці.
- data[2] містить ім'я. Перевірка довжини відокремлює повноцінний запис від короткого запису неприпустимого graphic.

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiledata-2-перевірте-окремий-логічний-прапор---функція-сценарію"></a>
#### 2. Перевірте окремий логічний прапор - функція сценарію

**Параметри та порядок виконання:**

- data[11] — окреме поле impassable: 1 (умова виконана), 0 (умова не виконана).
- Ця перевірка не враховує інші об'єкти у клітині чи здібності персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiledata-3-вивести-graphic-та-загальну-маску-прапорів---клас-сценарію"></a>
#### 3. Вивести graphic та загальну маску прапорів - клас сценарію

**Параметри та порядок виконання:**

- data[0] повторює переданий graphic, data[1] - загальна маска прапорів.
- Маска може одночасно містити кілька бітів; її числове значення не є serial.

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
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiledata-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstatictiledata-uogetstatictiledatatile--uogetstatictiledataany"></a>
#### `UO.GetStaticTileData(tile)` — `UO.GetStaticTileData(Any)`

**Параметри:** `tile` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-ab74fdfd527bab1a).
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(1, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstatictiledata":

                    return BuildTileData(1, Arg(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictiles"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiles) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiles) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiles) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictiles) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiles) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiles) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiles) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiles) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiles) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiles)

<a name="entry-api-uo-getstatictiles-uogetstatictiles"></a>
## UO.GetStaticTiles

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstatictiles-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetStaticTiles(object? x, object? y, object? map);
```

Читає записи над землею в одній клітці карти.

<a name="entry-api-uo-getstatictiles-параметри"></a>
### Параметри

- `x` - X клітини поточної завантаженої карти; світова координата, не позиція всередині гампа.
- `y` - Y клітини поточної завантаженої карти; світова координата, не позиція всередині гампа.
- `map` — Номер картки. Якщо цей аргумент відсутній у вибраній формі, використовується поточна карта. Справжній клієнт читає лише плитки з поточної завантаженої карти.

<a name="entry-api-uo-getstatictiles-повернене-значення"></a>
### Повернене значення

Array - плоска послідовність int-трійок `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Число записів дорівнює довжині масиву / 3. Для запису i graphic знаходиться в `[i*3]`, Z в `[i*3+1]`, hue в `[i*3+2]`. Порожній масив означає відсутність записів або недоступну картку/клітину. Serial та номер шару тут не повертаються.

<a name="entry-api-uo-getstatictiles-поведінка"></a>
### Поведінка

- Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.
- Індекси масивів починаються з 0. Перед читанням поля перевіряйте ArrayLength. Z означає висоту у світі; layer – властивість екіпірування з tiledata, а index – порядковий номер запису клітини.
- У поточному bridge перераховуються Static, Multi та світові Item у ланцюжку клітини. Назва команди не обмежує результат лише записами statics.mul. Порядок ланцюжка не гарантує сортування Z.

<a name="entry-api-uo-getstatictiles-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstatictiles-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiles-1-порахувати-записи-клітини--прямий-скрипт"></a>
#### 1. Порахувати записи клітини – прямий скрипт

**Параметри та порядок виконання:**

- x/y/map вибирають поточну клітину.
- Довжина масиву – число полів. Розподіл на 3 дає кількість записів.

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictiles-2-перебрати-graphic-та-висоту-всіх-записів--функція-сценарію"></a>
#### 2. Перебрати graphic та висоту всіх записів – функція сценарію

**Параметри та порядок виконання:**

- offset — індекс першого поля чергової трійки, що збільшується на 3.
- Перевірка offset+2 захищає читання всього запису.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiles-3-прочитати-hue-першого-запису--клас-сценарію"></a>
#### 3. Прочитати hue першого запису — клас сценарію

**Параметри та порядок виконання:**

- x+1 вибирає сусідню клітину.
- tiles[2] — колір першого запису; це не третій тайл.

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
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiles-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstatictiles-uogetstatictilesx-y-map--uogetstatictilesanyanyany"></a>
#### `UO.GetStaticTiles(x, y, map)` — `UO.GetStaticTiles(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `map` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`](Runtime-Helpers-0#helper-0c0c22656f1f763f).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarray"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarray) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictilesarray) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarray) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarray) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarray) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarray)

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarray"></a>
## UO.GetStaticTilesArray

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstatictilesarray-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetStaticTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

Шукає запис Static/Multi/Item по graphic/type у прямокутнику.

<a name="entry-api-uo-getstatictilesarray-параметри"></a>
### Параметри

- `xmin` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `ymin` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `xmax` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `ymax` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `worldNum` — Карта/фасет 0..255; використовуйте UO.WorldNum(). Інша карта дає порожній Array. Якщо картка змінюється між порціями, частковий результат відкидається.
- `tileType` — Один graphic/type тайла, зазвичай 0..65535; це не serial. 0 — точний graphic 0, -1 не означає будь-який type. Несупадний type дає порожній результат.

<a name="entry-api-uo-getstatictilesarray-повернене-значення"></a>
### Повернене значення

Array записів [graphic, X, Y, Z, hue]; усі поля int. graphic - type, Z - основа, hue - колір. Декілька записів клітини залишаються окремими. Немає збігів: пустий Array. Кількість - ArrayLength(result), не сам результат. Індекси починаються з 0. Це не bool, serial або Pascal record; сьомого вихідного параметра немає.

<a name="entry-api-uo-getstatictilesarray-поведінка"></a>
### Поведінка

- Читають локальні дані. Пошук не змінює FindItem/FindCount і не виконує рух, target чи мережеву команду.
- Порядок: X за зростанням, усередині X - Y за зростанням. Записи однієї клітини зберігають порядок bridge; це не сортування на відстані або висоті.
- Пошук обробляється порціями до 32 клітин з м'яким бюджетом близько 1 мс. Скасування перевіряється між порціями. Складна клітина чи холодне читання можуть перевищити бюджет. Велику область краще ділити; світ може змінюватись під час читання.
- Static-гілка поточного клієнта включає Static, Multi та Item з клітини, включаючи завантажені предмети на землі; Land та Mobile не включаються. Вона ширша за класичну вибірку тільки статик з файлів.

<a name="entry-api-uo-getstatictilesarray-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstatictilesarray-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarray-1-пошук-поряд-з-персонажем---прямий-скрипт"></a>
#### 1. Пошук поряд з персонажем - прямий скрипт

**Параметри та порядок виконання:**

- x/y – позиція self, map – поточна карта. Область 3×3 включає межі. Ex передаються два type, у звичайній формі один. Змініть зразки під ресурси; це graphic, не ID об'єкта.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArray(x, y, x + 2, y + 2, map, 0x0CCA);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarray-2-переставлені-кути-та-виведення-всіх-полів--функція-сценарію"></a>
#### 2. Переставлені кути та виведення всіх полів – функція сценарію

**Параметри та порядок виконання:**

- Область 2×2 передана від більшого кута до меншого. Алгоритм сам нормалізує межі. row - один запис; PrintTile оголошена повністю і лише форматує числа, нічого не переміщуючи. graphic - type, x / y - координати, z - висота, hue - колір. Для землі переданий умовний hue=0: у записі землі немає поля кольору.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArray(x + 1, y + 1, x, y, map, 0x0CCA);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarray-3-повторне-опитування-з-обмеженням-повторних-спроб--клас-сценарію"></a>
#### 3. Повторне опитування з обмеженням повторних спроб – клас сценарію

**Параметри та порядок виконання:**

- Не більше трьох пошуків однієї клітини; між спробами WaitAsync(250). Кожен дзвінок створює новий результат. Нульова довжина означає відсутність збігів зараз, а чи не постійна відсутність об'єкта на сервері.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArray(x, y, x, y, map, 0x0CCA);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarray-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetstatictilesarrayanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetStaticTilesArray(Any,Any,Any,Any,Any,Any)`

**Параметри:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e29857bed1c7116f).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarrayex"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarrayex) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatictilesarrayex) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarrayex) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarrayex) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarrayex)

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstatictilesarrayex-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetStaticTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

Шукає запис Static/Multi/Item по graphic/type у прямокутнику.

<a name="entry-api-uo-getstatictilesarrayex-параметри"></a>
### Параметри

- `xmin` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `ymin` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `xmax` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `ymax` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `worldNum` — Карта/фасет 0..255; використовуйте UO.WorldNum(). Інша карта дає порожній Array. Якщо картка змінюється між порціями, частковий результат відкидається.
- `tileTypes` — Array числових graphic/type; кожен збігається type включається. Повторення type не дублює запис. Скаляр також приймається як один type. Порожній Array означає все type; масив з одного 0 шукає тільки 0.

<a name="entry-api-uo-getstatictilesarrayex-повернене-значення"></a>
### Повернене значення

Array записів [graphic, X, Y, Z, hue]; усі поля int. graphic - type, Z - основа, hue - колір. Декілька записів клітини залишаються окремими. Немає збігів: пустий Array. Кількість - ArrayLength(result), не сам результат. Індекси починаються з 0. Це не bool, serial або Pascal record; сьомого вихідного параметра немає.

<a name="entry-api-uo-getstatictilesarrayex-поведінка"></a>
### Поведінка

- Читають локальні дані. Пошук не змінює FindItem/FindCount і не виконує рух, target чи мережеву команду.
- Порядок: X за зростанням, усередині X - Y за зростанням. Записи однієї клітини зберігають порядок bridge; це не сортування на відстані або висоті.
- Пошук обробляється порціями до 32 клітин з м'яким бюджетом близько 1 мс. Скасування перевіряється між порціями. Складна клітина чи холодне читання можуть перевищити бюджет. Велику область краще ділити; світ може змінюватись під час читання.
- Static-гілка поточного клієнта включає Static, Multi та Item з клітини, включаючи завантажені предмети на землі; Land та Mobile не включаються. Вона ширша за класичну вибірку тільки статик з файлів.

<a name="entry-api-uo-getstatictilesarrayex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstatictilesarrayex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarrayex-1-пошук-поряд-з-персонажем---прямий-скрипт"></a>
#### 1. Пошук поряд з персонажем - прямий скрипт

**Параметри та порядок виконання:**

- x/y – позиція self, map – поточна карта. Область 3×3 включає межі. Ex передаються два type, у звичайній формі один. Змініть зразки під ресурси; це graphic, не ID об'єкта.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarrayex-2-переставлені-кути-та-виведення-всіх-полів--функція-сценарію"></a>
#### 2. Переставлені кути та виведення всіх полів – функція сценарію

**Параметри та порядок виконання:**

- Область 2×2 передана від більшого кута до меншого. Алгоритм сам нормалізує межі. row - один запис; PrintTile оголошена повністю і лише форматує числа, нічого не переміщуючи. graphic - type, x / y - координати, z - висота, hue - колір. Для землі переданий умовний hue=0: у записі землі немає поля кольору.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarrayex-3-повторне-опитування-з-обмеженням-повторних-спроб--клас-сценарію"></a>
#### 3. Повторне опитування з обмеженням повторних спроб – клас сценарію

**Параметри та порядок виконання:**

- Не більше трьох пошуків однієї клітини; між спробами WaitAsync(250). Кожен дзвінок створює новий результат. Нульова довжина означає відсутність збігів зараз, а чи не постійна відсутність об'єкта на сервері.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarrayex-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetstatictilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetStaticTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**Параметри:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a65e60c1ddd251d1).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatus"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatus) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatus) · [English](EN-UO-Commands-13#entry-api-uo-getstatus) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatus) · [Français](FR-UO-Commands-14#entry-api-uo-getstatus) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatus) · [Español](ES-UO-Commands-14#entry-api-uo-getstatus) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatus) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatus) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatus)

<a name="entry-api-uo-getstatus-uogetstatus"></a>
## UO.GetStatus

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstatus-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GetStatus(object? id);
```

Надсилає серверний запит статусу вказаного mobile.

<a name="entry-api-uo-getstatus-параметри"></a>
### Параметри

- `id` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

<a name="entry-api-uo-getstatus-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-getstatus-поведінка"></a>
### Поведінка

- string-форма дозволяє ім'я через GetObject; int-форма передає serial прямо. Bridge викликає GameActions.RequestMobileStatus(world,serial,true). Команда не повертає дані та не чекає відповіді. Читайте GetHP/GetMaxHP та інші getters окремо після оновлення світу.

<a name="entry-api-uo-getstatus-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstatus-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GetStatus");
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-1-запит-статусу-себе--прямий-скрипт"></a>
#### 1. Запит статусу себе – прямий скрипт

**Параметри та порядок виконання:**

- Надсилається запит статусу, без очікування відповіді.

```csharp
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-2-запит-по-serial--функція-сценарію"></a>
#### 2. Запит по serial — функція сценарію

**Параметри та порядок виконання:**

- int-форма надсилає той самий запит.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

<a name="entry-api-uo-getstatus-3-читання-після-паузи--клас-сценарію"></a>
#### 3. Читання після паузи – клас сценарію

**Параметри та порядок виконання:**

- Пауза не гарантує нової відповіді; getters повертають поточну локальну модель.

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatus-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusinteger"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(Integer)`

**Параметри:** `id` (Integer/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](Runtime-Helpers-F#helper-f77c0bca38007aa5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus`](Runtime-Helpers-D#helper-d1a8167088abf29b): `bridge.GetStatus(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id) => bridge.GetStatus(id);
```

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusstring"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(String)`

**Параметри:** `id` (Integer/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](Runtime-Helpers-8#helper-8148f73a535b4d61).
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](Runtime-Helpers-F#helper-f77c0bca38007aa5): `GetStatus(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(string id) => GetStatus(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstr"></a>

[Українська](UO-Commands-16#entry-api-uo-getstr) · [Русский](RU-UO-Commands-17#entry-api-uo-getstr) · [English](EN-UO-Commands-13#entry-api-uo-getstr) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstr) · [Français](FR-UO-Commands-14#entry-api-uo-getstr) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstr) · [Español](ES-UO-Commands-14#entry-api-uo-getstr) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstr) · [日本語](JA-UO-Commands-15#entry-api-uo-getstr) · [한국어](KO-UO-Commands-14#entry-api-uo-getstr)

<a name="entry-api-uo-getstr-uogetstr"></a>
## UO.GetStr

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstr-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetStr();
int UO.GetStr(object? objID);
```

Читає поточну силу (Strength, Convert. ToString) персонажа.

<a name="entry-api-uo-getstr-параметри"></a>
### Параметри

- `objID` — ObjID тільки у показаній формі з одним аргументом: serial персонажа числом, десятковим/0x hex-рядком, "self", "lasttarget" або ім'ям AddObject. Вибирає об'єкт, не graphic/type. Без аргументів читається поточний персонаж.

<a name="entry-api-uo-getstr-повернене-значення"></a>
### Повернене значення

int — поточні окуляри характеристики, 0..65535 у моделі клієнта; не відсоток, ID, навичка, режим блокування або bool. 0 також означає відсутність/видалення персонажа або недоступний об'єкт. Порівнюйте з числовою вимогою, не == true. Це не межа характеристики та не гарантоване базове значення без модифікаторів.

<a name="entry-api-uo-getstr-поведінка"></a>
### Поведінка

- Підтримуються () для self та (ObjID) для явного об'єкта. Інших додаткових аргументів немає.
- Читає Player.Strength, якщо Player існує й не знищений; інакше 0. Присутній мертвий персонаж не є видаленим об’єктом. Характеристика не обчислюється з HP, мани чи витривалості.
- GetStr/GetInt/GetDex приймають ObjID. Дані PlayerMobile доступні лише для self; для іншого serial - 0, навіть для завантаженого mobile. Чужа характеристика не підставляється і вгадується.
- Invoke читає на ігровому потоці з можливістю скасувати очікування на скрипт. Чи не запитує status, не відкриває target, не посилає пакет, не змінює характеристику і не додає затримку.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.
- ExecuteClientApiCompatibility.Arg спочатку дозволяє ім'я об'єкта, потім перетворює число. Невідомий нечисловий рядок викликає помилку перетворення, не приціл. double наводиться до int, Array/void - до 0. Для вибору персонажа використовуйте коректний serial, не такі перетворення.

<a name="entry-api-uo-getstr-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstr-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetStr();
UO.Print("GetStr: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstr-1-прочитати-та-вивести-окуляри--прямий-скрипт"></a>
#### 1. Прочитати та вивести окуляри — прямий скрипт

**Параметри та порядок виконання:**

- value зберігає числовий результат; Convert.ToString лише форматує його для журналу. Аргументів та дії персонажа немає.

```csharp
var value = UO.GetStr();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstr-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- before та after поділяє 1000 мс; UO.Wait доданий у приклад. change=after-before буває позитивним, нульовим чи негативним. Сам собою він не розрізняє всі проміжні оновлення і вихід зі світу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStr();
    await Delay(1000);
    var after = UO.GetStr();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstr-3-повна-функція-перевірки-вимоги--клас-сценарію"></a>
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

        var value = UO.GetStr();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getstr-4-вибрати-персонажа-по-serial-та-імені-обєкта--прямий-скрипт"></a>
#### 4. Вибрати персонажа по serial та імені об'єкта — прямий скрипт

**Параметри та порядок виконання:**

- id - результат UO.Self(), не type. AddObject зберігає ID під ім'ям statSubject без прицілу, оскільки другий аргумент вказано. Обидва виклики обирають одного персонажа, але читання не є атомарними.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetStr(id);
    var byName = UO.GetStr("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstr-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstr-uogetstr--uogetstr"></a>
#### `UO.GetStr()` — `UO.GetStr()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`](Runtime-Helpers-7#helper-7d51d3220950c429).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getstr-uogetstrobjid--uogetstrany"></a>
#### `UO.GetStr(objID)` — `UO.GetStr(Any)`

**Параметри:** `objID` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-033adff8e390a04d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`](Runtime-Helpers-0#helper-08e7ede148fd8f33): `bridge.GetStrength(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstr": return new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstrength"></a>

[Українська](UO-Commands-16#entry-api-uo-getstrength) · [Русский](RU-UO-Commands-17#entry-api-uo-getstrength) · [English](EN-UO-Commands-13#entry-api-uo-getstrength) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstrength) · [Français](FR-UO-Commands-14#entry-api-uo-getstrength) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstrength) · [Español](ES-UO-Commands-14#entry-api-uo-getstrength) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstrength) · [日本語](JA-UO-Commands-15#entry-api-uo-getstrength) · [한국어](KO-UO-Commands-14#entry-api-uo-getstrength)

<a name="entry-api-uo-getstrength-uogetstrength"></a>
## UO.GetStrength

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getstrength-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetStrength();
```

Читає поточну силу (Strength, Convert. ToString) персонажа.

<a name="entry-api-uo-getstrength-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getstrength-повернене-значення"></a>
### Повернене значення

int — поточні окуляри характеристики, 0..65535 у моделі клієнта; не відсоток, ID, навичка, режим блокування або bool. 0 також означає відсутність/видалення персонажа або недоступний об'єкт. Порівнюйте з числовою вимогою, не == true. Це не межа характеристики та не гарантоване базове значення без модифікаторів.

<a name="entry-api-uo-getstrength-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читає Player.Strength, якщо Player існує й не знищений; інакше 0. Присутній мертвий персонаж не є видаленим об’єктом. Характеристика не обчислюється з HP, мани чи витривалості.
- GetStr/GetInt/GetDex приймають ObjID. Дані PlayerMobile доступні лише для self; для іншого serial - 0, навіть для завантаженого mobile. Чужа характеристика не підставляється і вгадується.
- Invoke читає на ігровому потоці з можливістю скасувати очікування на скрипт. Чи не запитує status, не відкриває target, не посилає пакет, не змінює характеристику і не додає затримку.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-getstrength-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getstrength-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetStrength();
UO.Print("GetStrength: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstrength-1-прочитати-та-вивести-окуляри--прямий-скрипт"></a>
#### 1. Прочитати та вивести окуляри — прямий скрипт

**Параметри та порядок виконання:**

- value зберігає числовий результат; Convert.ToString лише форматує його для журналу. Аргументів та дії персонажа немає.

```csharp
var value = UO.GetStrength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstrength-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- before та after поділяє 1000 мс; UO.Wait доданий у приклад. change=after-before буває позитивним, нульовим чи негативним. Сам собою він не розрізняє всі проміжні оновлення і вихід зі світу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStrength();
    await Delay(1000);
    var after = UO.GetStrength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstrength-3-повна-функція-перевірки-вимоги--клас-сценарію"></a>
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

        var value = UO.GetStrength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstrength-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getstrength-uogetstrength--uogetstrength"></a>
#### `UO.GetStrength()` — `UO.GetStrength()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStrength]`](Runtime-Helpers-0#helper-0410b28080c2b41c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


