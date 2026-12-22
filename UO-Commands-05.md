# Команди UO 5

<a name="entry-api-uo-clientrequesttiletarget"></a>

[Українська](UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequesttiletarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequesttiletarget)

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget"></a>
## UO.ClientRequestTileTarget

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-clientrequesttiletarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClientRequestTileTarget();
```

Відкриває локальний приціл для вибору точки/тайла або об'єкта вручну.

<a name="entry-api-uo-clientrequesttiletarget-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-clientrequesttiletarget-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="entry-api-uo-clientrequesttiletarget-поведінка"></a>
### Поведінка

- Попередній результат цього runtime скидається. Команда повертає одразу, не чекаючи кліка.
- Результат читається через ClientTargetResponse після WaitForClientTargetResponse або ClientTargetResponsePresent.
- Зупинка процедури, що виконується, знімає приціл, що належить їй, у найближчому кадрі. Якщо інший запит замінив курсор, його скасування не зачіпає.
- Один приціл інтерфейсу клієнта не можна одночасно використовувати для двох незалежних ручних виборів. Не запускайте новий запит, доки не обробили попередній запит.

<a name="entry-api-uo-clientrequesttiletarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-clientrequesttiletarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClientRequestTileTarget");
UO.ClientRequestTileTarget();
```

<a name="entry-api-uo-clientrequesttiletarget-1-прочитати-координати-обраного-тайлу--прямий-скрипт"></a>
#### 1. Прочитати координати обраного тайлу — прямий скрипт

**Параметри та порядок виконання:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. У тайла світу serial result[0] дорівнює 0.
- Тип, координати та serial - окремі поля. Індексу статичного шару у цьому масиві немає.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequesttiletarget-2-зберегти-координати-обраної-клітини--функція-сценарію"></a>
#### 2. Зберегти координати обраної клітини – функція сценарію

**Параметри та порядок виконання:**

- Для клітини X/Y/Z знаходяться в полях 2/3/4. Global зберігає рядки; graphic і serial тут не заміняють координати.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

<a name="entry-api-uo-clientrequesttiletarget-3-перервати-локальний-вибір-клітини--клас-сценарію"></a>
#### 3. Перервати локальний вибір клітини – клас сценарію

**Параметри та порядок виконання:**

- CancelTarget скасовує локальний курсор. Наявність callback після скасування не означає успішного вибору.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequesttiletarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget--uoclientrequesttiletarget"></a>
#### `UO.ClientRequestTileTarget()` — `UO.ClientRequestTileTarget()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-d4ab0f2e13bebcc3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponse"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponse) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponse) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponse) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienttargetresponse) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponse) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponse)

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse"></a>
## UO.ClientTargetResponse

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-clienttargetresponse-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ClientTargetResponse();
```

Копіює результат останнього локального ClientRequest* масив.

<a name="entry-api-uo-clienttargetresponse-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-clienttargetresponse-повернене-значення"></a>
### Повернене значення

Array з п'яти int: [0]=serial об'єкта (0 у землі/статики), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Порожній масив повертається до вибору після скидання новим запитом, при скасуванні або невідповідному виборі. Відсутні hue, map, індекс статичного шару та ознака land/static. Це не об'єкт із іменованими полями.

<a name="entry-api-uo-clienttargetresponse-поведінка"></a>
### Поведінка

- Читання не споживає результату: його можна прочитати повторно. Новий ClientRequest* замінює його.
- Завжди перевіряйте ArrayLength(result)=5 перед зверненням за індексами.

<a name="entry-api-uo-clienttargetresponse-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-clienttargetresponse-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ClientTargetResponse();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponse-1-вибрати-предмет-чи-персонажа---прямий-скрипт"></a>
#### 1. Вибрати предмет чи персонажа - прямий скрипт

**Параметри та порядок виконання:**

- 5000 - тайм-аут очікування кліка в мілісекундах. Новий запит скидає попередній результат.
- Масив із п'яти полів означає обраний об'єкт. result[0] - serial, а не type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponse-2-прочитати-координати-вибраного-тайла--функція-сценарію"></a>
#### 2. Прочитати координати вибраного тайла – функція сценарію

**Параметри та порядок виконання:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. У тайла світу serial result[0] дорівнює 0.
- Тип, координати та serial - окремі поля. Індексу статичного шару у цьому масиві немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponse-3-скасування-є-відповіддю-але-не-обєктом--клас-сценарію"></a>
#### 3. Скасування є відповіддю, але не об'єктом – клас сценарію

**Параметри та порядок виконання:**

- CancelTarget скасовує локальний вибір; callback повертає порожній результат.
- ClientTargetResponsePresent дає 1, але довжина масиву дорівнює 0. Не звертайтеся до result[0] без перевірки довжини.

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponse-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse--uoclienttargetresponse"></a>
#### `UO.ClientTargetResponse()` — `UO.ClientTargetResponse()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-3c581e99cee5b27f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponsepresent"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponsepresent) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponsepresent) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponsepresent)

<a name="entry-api-uo-clienttargetresponsepresent-uoclienttargetresponsepresent"></a>
## UO.ClientTargetResponsePresent

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-clienttargetresponsepresent-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ClientTargetResponsePresent();
```

Перевіряє, чи отримано відповідь на останній локальний запит вибору.

<a name="entry-api-uo-clienttargetresponsepresent-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-clienttargetresponsepresent-повернене-значення"></a>
### Повернене значення

int 1 — callback вже відповів, включаючи скасування; 0 — новий вибір ще не завершено. Значення 1 не гарантує наявність об'єкта: при скасуванні ClientTargetResponse повертає порожній Array.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-clienttargetresponsepresent-поведінка"></a>
### Поведінка

- Не означає наявність серверного прицілу й не описує чергу WaitTarget.
- Читання результату не скидає цей прапор; його скидає наступний ClientRequest*.

<a name="entry-api-uo-clienttargetresponsepresent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-clienttargetresponsepresent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ClientTargetResponsePresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponsepresent-1-скасування-є-відповіддю-але-не-обєктом--прямий-скрипт"></a>
#### 1. Скасування є відповіддю, але не об'єктом – прямий скрипт

**Параметри та порядок виконання:**

- CancelTarget скасовує локальний вибір; callback повертає порожній результат.
- ClientTargetResponsePresent дає 1, але довжина масиву дорівнює 0. Не звертайтеся до result[0] без перевірки довжини.

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponsepresent-2-перевірити-готовність-після-вибору-обєкта--функція-сценарію"></a>
#### 2. Перевірити готовність після вибору об'єкта – функція сценарію

**Параметри та порядок виконання:**

- Перевіряються і готовність відповіді, та її вміст. Ознака 1 не є serial об'єкта.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

<a name="entry-api-uo-clienttargetresponsepresent-3-опитування-готовності-вибору-клітини--клас-сценарію"></a>
#### 3. Опитування готовності вибору клітини – клас сценарію

**Параметри та порядок виконання:**

- Поллінг обмежений п'ятьма секундами. За відсутності відповіді курсор скасовується; поля X/Y/Z читаються лише з повної відповіді.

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
        UO.ClientRequestTileTarget();
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponsepresent-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-clienttargetresponsepresent-uoclienttargetresponsepresent--uoclienttargetresponsepresent"></a>
#### `UO.ClientTargetResponsePresent()` — `UO.ClientTargetResponsePresent()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-03a6165886209873).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](Runtime-Helpers-8#helper-8f06eadea671866c): `bridge.ClientTargetResponsePresent()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeclientgump"></a>

[Українська](UO-Commands-05#entry-api-uo-closeclientgump) · [Русский](RU-UO-Commands-05#entry-api-uo-closeclientgump) · [English](EN-UO-Commands-04#entry-api-uo-closeclientgump) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeclientgump) · [Français](FR-UO-Commands-04#entry-api-uo-closeclientgump) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeclientgump) · [Español](ES-UO-Commands-04#entry-api-uo-closeclientgump) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeclientgump) · [日本語](JA-UO-Commands-04#entry-api-uo-closeclientgump) · [한국어](KO-UO-Commands-04#entry-api-uo-closeclientgump)

<a name="entry-api-uo-closeclientgump-uocloseclientgump"></a>
## UO.CloseClientGump

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-closeclientgump-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CloseClientGump(object? id);
```

Видаляє локальні серверні gump, чий ServerSerial збігається з переданим ID.

<a name="entry-api-uo-closeclientgump-параметри"></a>
### Параметри

- `id` — int/числовий ID gump, що порівнюється з ServerSerial. Це не індекс списку та не local serial.

<a name="entry-api-uo-closeclientgump-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-closeclientgump-поведінка"></a>
### Поведінка

- Перебирає ServerGumpsUnsafe, створює знімок усіх збігів та викликає Dispose. Не надсилає кнопку 0 або результату форми серверу. Якщо збігів немає, нічого не змінює.

<a name="entry-api-uo-closeclientgump-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-closeclientgump-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CloseClientGump");
UO.CloseClientGump(UO.GetGumpID(0));
```

<a name="entry-api-uo-closeclientgump-1-закрити-перший-gump-по-id--прямий-скрипт"></a>
#### 1. Закрити перший gump по ID — прямий скрипт

**Параметри та порядок виконання:**

- GetGumpID надає server ID; CloseClientGump видаляє локальні вікна, що збіглися.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeclientgump-2-id-зі-змінної---функція-сценарію"></a>
#### 2. ID зі змінної - функція сценарію

**Параметри та порядок виконання:**

- Вкажіть ID потрібного серверного gump; відсутність збігів допустима.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

<a name="entry-api-uo-closeclientgump-3-повторне-закриття--клас-сценарію"></a>
#### 3. Повторне закриття – клас сценарію

**Параметри та порядок виконання:**

- Після першого Dispose друге закриття зазвичай не знаходить вікно.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeclientgump-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-closeclientgump-uocloseclientgumpid--uocloseclientgumpany"></a>
#### `UO.CloseClientGump(id)` — `UO.CloseClientGump(Any)`

**Параметри:** `id` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-85822abf6387f354).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`](Runtime-Helpers-F#helper-fe5fbb7fdda432f9): `bridge.CloseClientGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeclientuiwindow"></a>

[Українська](UO-Commands-05#entry-api-uo-closeclientuiwindow) · [Русский](RU-UO-Commands-05#entry-api-uo-closeclientuiwindow) · [English](EN-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Français](FR-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Español](ES-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [日本語](JA-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [한국어](KO-UO-Commands-04#entry-api-uo-closeclientuiwindow)

<a name="entry-api-uo-closeclientuiwindow-uocloseclientuiwindow"></a>
## UO.CloseClientUIWindow

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-closeclientuiwindow-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

Закриває локальне вікно клієнта цього виду для конкретного об'єкта. Наприклад, можна прибрати паперову ляльку персонажа, його статус чи вікно рюкзака. Команда не закриває ігровий клієнт та не відповідає на кнопки серверного gump.

<a name="entry-api-uo-closeclientuiwindow-параметри"></a>
### Параметри

- `uiWindowType` - Обов'язковий числовий код вікна: 0 - paperdoll (екіпірування), 1 - статус персонажа, 2 - профіль, 3 - контейнер. Це окремий список із чотирьох кодів, не graphic/type тіла і не ID серверного gump. Інші цифри не знаходять вікно.
- `id` — Serial об'єкта, якому належить вікно: self/serial персонажа для типів 0..2, backpack/serial контейнера для типу 3. Приймаються число, hex-рядок або об'єктний аліас, що дозволяється. Це не номер вікна у списку InfoGumps. Невідомий об'єктний аліас перетворюється на 0.

<a name="entry-api-uo-closeclientuiwindow-повернене-значення"></a>
### Повернене значення

void - значення немає. Виклик пишеться окремим рядком, без var result = і без if UO.CloseClientUIWindow(...). Якщо потрібного відкритого вікна немає, нічого не відбувається; команда не повертає true/false.

<a name="entry-api-uo-closeclientuiwindow-поведінка"></a>
### Поведінка

- Обидва параметри є обов'язковими. Порівнюються і клас вікна, і LocalSerial. Виклик із (3, self) не означає рюкзак: для рюкзака потрібен backpack.
- Обхід охоплює відкриті, ще не знищені вікна цього типу/serial; усі відповідні вікна закриваються в ігровому потоці. Решта вікон залишаються відкритими.
- Закривається інтерфейс, предмети із контейнера не видаляються, персонаж не зникає зі світу. Повторювати безпечно: якщо вікно вже зачинене, збігу немає.
- Для серверних діалогів вивчіть [UO.CloseSimpleGump](UO-Commands-05#entry-api-uo-closesimplegump) та [UO.NumGumpButton](UO-Commands-23#entry-api-uo-numgumpbutton); коди 0..3 цієї команди там не застосовуються.

<a name="entry-api-uo-closeclientuiwindow-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-closeclientuiwindow-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="entry-api-uo-closeclientuiwindow-1-прибрати-свою-паперову-ляльку--прямий-скрипт"></a>
#### 1. Прибрати свою паперову ляльку – прямий скрипт

**Параметри та порядок виконання:**

- Закривається лише вікно екіпірування свого персонажа; його статус, профіль та рюкзак залишаються окремими вікнами.

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="entry-api-uo-closeclientuiwindow-2-закрити-вікно-рюкзака-після-роботи-з-речами--функція-сценарію"></a>
#### 2. Закрити вікно рюкзака після роботи з речами – функція сценарію

**Параметри та порядок виконання:**

- Якщо рюкзак не було відкрито, дія нічого не змінить. Ця команда не переміщає предмети та не повертає результат.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeclientuiwindow-3-прибрати-статус-та-профіль-обраного-персонажа--клас-сценарію"></a>
#### 3. Прибрати статус та профіль обраного персонажа – клас сценарію

**Параметри та порядок виконання:**

- 1 - статус, 2 - профіль. id - serial вибраного mobile. ASC(text,0) тут розбирає рядковий serial у число із запасним 0. Процедура користувача нічого не обіцяє про наявність вікна; обидва виклики мають Unit.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeclientuiwindow-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**Параметри:** `uiWindowType` (Any), `id` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-90ee0776a55f40f1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closehandle"></a>

[Українська](UO-Commands-05#entry-api-uo-closehandle) · [Русский](RU-UO-Commands-05#entry-api-uo-closehandle) · [English](EN-UO-Commands-04#entry-api-uo-closehandle) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closehandle) · [Français](FR-UO-Commands-04#entry-api-uo-closehandle) · [Italiano](IT-UO-Commands-04#entry-api-uo-closehandle) · [Español](ES-UO-Commands-04#entry-api-uo-closehandle) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closehandle) · [日本語](JA-UO-Commands-04#entry-api-uo-closehandle) · [한국어](KO-UO-Commands-04#entry-api-uo-closehandle)

<a name="entry-api-uo-closehandle-uoclosehandle"></a>
## UO.CloseHandle

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-closehandle-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CloseHandle();
```

Запитує вихід поточної програми клієнта через Client.Game.Exit.

<a name="entry-api-uo-closehandle-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-closehandle-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-closehandle-поведінка"></a>
### Поведінка

- CloseUO прямує до того ж bridge.CloseHandle. Exit виконується на ігровому потоці; якщо Client.Game відсутня, дія відсутня. Команда не є закриттям окремого gump.

<a name="entry-api-uo-closehandle-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-closehandle-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="entry-api-uo-closehandle-1-завершити-клієнт--прямий-скрипт"></a>
#### 1. Завершити клієнт – прямий скрипт

**Параметри та порядок виконання:**

- Виклик запитує про завершення програми клієнта.

```csharp
UO.CloseHandle();
```

<a name="entry-api-uo-closehandle-2-явна-умова-завершення--функція-сценарію"></a>
#### 2. Явна умова завершення – функція сценарію

**Параметри та порядок виконання:**

- Приклад показує керовану умову; значення 0 зберігає клієнт відкритим.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closehandle-3-процедура-завершення--клас-сценарію"></a>
#### 3. Процедура завершення – клас сценарію

**Параметри та порядок виконання:**

- Повністю оголошений помічник дозволяє явний вихід.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closehandle-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](Runtime-Helpers-C#helper-cd31cbfe4370e6c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closemenu"></a>

[Українська](UO-Commands-05#entry-api-uo-closemenu) · [Русский](RU-UO-Commands-05#entry-api-uo-closemenu) · [English](EN-UO-Commands-04#entry-api-uo-closemenu) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closemenu) · [Français](FR-UO-Commands-04#entry-api-uo-closemenu) · [Italiano](IT-UO-Commands-04#entry-api-uo-closemenu) · [Español](ES-UO-Commands-04#entry-api-uo-closemenu) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closemenu) · [日本語](JA-UO-Commands-04#entry-api-uo-closemenu) · [한국어](KO-UO-Commands-04#entry-api-uo-closemenu)

<a name="entry-api-uo-closemenu-uoclosemenu"></a>
## UO.CloseMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-closemenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CloseMenu();
```

Скасує всі активні старі серверні меню через CancelForBadNewbie.

<a name="entry-api-uo-closemenu-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-closemenu-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-closemenu-поведінка"></a>
### Поведінка

- Перебирає знімок ServerMenus та скасовує кожну модель. Не видаляє автоматичні menu hooks та не закриває довільні gump/interface вікна.

<a name="entry-api-uo-closemenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-closemenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="entry-api-uo-closemenu-1-скасувати-відкриті-меню--прямий-скрипт"></a>
#### 1. Скасувати відкриті меню – прямий скрипт

**Параметри та порядок виконання:**

- Скасування стосується старих MenuGump/серверних меню.

```csharp
UO.CloseMenu();
```

<a name="entry-api-uo-closemenu-2-видалити-hooks-та-скасувати-меню--функція-сценарію"></a>
#### 2. Видалити hooks та скасувати меню – функція сценарію

**Параметри та порядок виконання:**

- Набір автоматичного вибору та відкриті меню обробляються окремими командами.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="entry-api-uo-closemenu-3-скасувати-після-перегляду--клас-сценарію"></a>
#### 3. Скасувати після перегляду – клас сценарію

**Параметри та порядок виконання:**

- Знімок списку зберігається в items навіть після скасування меню.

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closemenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-closemenu-uoclosemenu--uoclosemenu"></a>
#### `UO.CloseMenu()` — `UO.CloseMenu()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-2101e20177ad39a6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closesimplegump"></a>

[Українська](UO-Commands-05#entry-api-uo-closesimplegump) · [Русский](RU-UO-Commands-05#entry-api-uo-closesimplegump) · [English](EN-UO-Commands-04#entry-api-uo-closesimplegump) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closesimplegump) · [Français](FR-UO-Commands-04#entry-api-uo-closesimplegump) · [Italiano](IT-UO-Commands-04#entry-api-uo-closesimplegump) · [Español](ES-UO-Commands-04#entry-api-uo-closesimplegump) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closesimplegump) · [日本語](JA-UO-Commands-04#entry-api-uo-closesimplegump) · [한국어](KO-UO-Commands-04#entry-api-uo-closesimplegump)

<a name="entry-api-uo-closesimplegump-uoclosesimplegump"></a>
## UO.CloseSimpleGump

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-closesimplegump-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

Локально закриває дозволений до закриття серверний гамп за суворим індексом.

<a name="entry-api-uo-closesimplegump-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-closesimplegump-повернене-значення"></a>
### Повернене значення

void – нічого не повертає. Не можна інтерпретувати результат як підтвердження сервера чи bool.

<a name="entry-api-uo-closesimplegump-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Недійсний індекс та NoClose нічого не змінюють. Команда не надсилає відповідь кнопки серверу. Для такої відповіді використовуйте SendGumpSelect.
- Закриття змінює список та індекси. Для масового закриття обходьте список від останнього до першого індексу.

<a name="entry-api-uo-closesimplegump-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-closesimplegump-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="entry-api-uo-closesimplegump-1-закрити-перше-вікно---прямий-скрипт"></a>
#### 1. Закрити перше вікно - прямий скрипт

**Параметри та порядок виконання:**

- 0 — індекс, а не ID. Якщо вікно забороняє закриття, воно залишається відкритим.

```csharp
UO.CloseSimpleGump(0);
```

<a name="entry-api-uo-closesimplegump-2-закрити-всі-дозволені-вікна--функція-сценарію"></a>
#### 2. Закрити всі дозволені вікна – функція сценарію

**Параметри та порядок виконання:**

- Зворотний обхід зменшує вплив змін індексу після закриття. При паралельному відкритті нових вікон ще раз перевірте список.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closesimplegump-3-зберегти-інформацію-перед-закриттям---клас-сценарію"></a>
#### 3. Зберегти інформацію перед закриттям - клас сценарію

**Параметри та порядок виконання:**

- info[1] - збережений GumpID. Дія нічого не повертає, тому результат не надається змінною.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closesimplegump-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**Параметри:** `gumpIndex` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-306d12871cfc2393).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeuo"></a>

[Українська](UO-Commands-05#entry-api-uo-closeuo) · [Русский](RU-UO-Commands-05#entry-api-uo-closeuo) · [English](EN-UO-Commands-04#entry-api-uo-closeuo) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeuo) · [Français](FR-UO-Commands-04#entry-api-uo-closeuo) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeuo) · [Español](ES-UO-Commands-04#entry-api-uo-closeuo) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeuo) · [日本語](JA-UO-Commands-04#entry-api-uo-closeuo) · [한국어](KO-UO-Commands-04#entry-api-uo-closeuo)

<a name="entry-api-uo-closeuo-uocloseuo"></a>
## UO.CloseUO

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-closeuo-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CloseUO();
```

Запитує вихід поточної програми клієнта через Client.Game.Exit.

<a name="entry-api-uo-closeuo-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-closeuo-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-closeuo-поведінка"></a>
### Поведінка

- CloseUO прямує до того ж bridge.CloseHandle. Exit виконується на ігровому потоці; якщо Client.Game відсутня, дія відсутня. Команда не є закриттям окремого gump.

<a name="entry-api-uo-closeuo-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-closeuo-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="entry-api-uo-closeuo-1-завершити-клієнт--прямий-скрипт"></a>
#### 1. Завершити клієнт – прямий скрипт

**Параметри та порядок виконання:**

- Виклик запитує про завершення програми клієнта.

```csharp
UO.CloseUO();
```

<a name="entry-api-uo-closeuo-2-явна-умова-завершення--функція-сценарію"></a>
#### 2. Явна умова завершення – функція сценарію

**Параметри та порядок виконання:**

- Приклад показує керовану умову; значення 0 зберігає клієнт відкритим.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeuo-3-процедура-завершення--клас-сценарію"></a>
#### 3. Процедура завершення – клас сценарію

**Параметри та порядок виконання:**

- Повністю оголошений помічник дозволяє явний вихід.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeuo-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-closeuo-uocloseuo--uocloseuo"></a>
#### `UO.CloseUO()` — `UO.CloseUO()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#helper-634d90973f26a75a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-coldresist"></a>

[Українська](UO-Commands-05#entry-api-uo-coldresist) · [Русский](RU-UO-Commands-05#entry-api-uo-coldresist) · [English](EN-UO-Commands-04#entry-api-uo-coldresist) · [Deutsch](DE-UO-Commands-04#entry-api-uo-coldresist) · [Français](FR-UO-Commands-04#entry-api-uo-coldresist) · [Italiano](IT-UO-Commands-04#entry-api-uo-coldresist) · [Español](ES-UO-Commands-04#entry-api-uo-coldresist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-coldresist) · [日本語](JA-UO-Commands-04#entry-api-uo-coldresist) · [한국어](KO-UO-Commands-04#entry-api-uo-coldresist)

<a name="entry-api-uo-coldresist-uocoldresist"></a>
## UO.ColdResist

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-coldresist-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.ColdResist();
```

Читає поле опору поточного персонажа: мороз.

<a name="entry-api-uo-coldresist-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-coldresist-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-coldresist-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. ColdResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- Стихійні поля приходять у розширеному CharacterStatus (0x11), type >= 4. Сама команда не перевіряє епоху сервера. Компактний/старий статус без цих полів залишає попередній кеш; у нового Player вихідно 0. Опір отрути не є прапор Poisoned; це також не навик Resisting Spells.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-coldresist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-coldresist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.ColdResist();
UO.Print("ColdResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-coldresist-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.ColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-coldresist-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ColdResist();
    await Delay(500);
    var after = UO.ColdResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-coldresist-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
#### 3. Повна функція перевірки мінімального опору – клас сценарію

**Параметри та порядок виконання:**

- minimum = 50 - приклад вимоги, не межа клієнта. ResistanceAtLeast відкидає відсутній Player, читає одне значення і повертає bool: true або false за умовою value >= minimum. Сам опір не bool. Функцію повністю оголошено нижче.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ColdResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-coldresist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-coldresist-uocoldresist--uocoldresist"></a>
#### `UO.ColdResist()` — `UO.ColdResist()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-54c7b278180982ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "coldresist": return new InjectionValue(bridge.ColdResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-colorprint"></a>

[Українська](UO-Commands-05#entry-api-uo-colorprint) · [Русский](RU-UO-Commands-05#entry-api-uo-colorprint) · [English](EN-UO-Commands-04#entry-api-uo-colorprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-colorprint) · [Français](FR-UO-Commands-04#entry-api-uo-colorprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-colorprint) · [Español](ES-UO-Commands-04#entry-api-uo-colorprint) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-colorprint) · [日本語](JA-UO-Commands-04#entry-api-uo-colorprint) · [한국어](KO-UO-Commands-04#entry-api-uo-colorprint)

<a name="entry-api-uo-colorprint-uocolorprint"></a>
## UO.ColorPrint

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-colorprint-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ColorPrint(object? color, object? msg);
```

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.

<a name="entry-api-uo-colorprint-параметри"></a>
### Параметри

- `color` — UO hue, не RGB. Число або hex-рядок; міст використовує молодші 16 біт. Чи не плутайте з graphic/type. 0x0044 у прикладі - вибраний hue. Без кольору використовується hue 0x03B2. UO.Print(text, color) приймає текст першим; UO.ColorPrint(color, text) - колір першим.

<a name="entry-api-uo-colorprint-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-colorprint-поведінка"></a>
### Поведінка

- Повідомлення йде в нижню ліву область ігрового вікна та локальний журнал. Копія доступна у виведенні IDE. У загальному журналі менеджера увімкніть фільтр повідомлень скриптів (script): запис доступний і без вікна. Фільтр серверних системних повідомлень (system) такі записи не вибирає. Мережевий пакет мови не надсилається. Для напису над головою є UO.CharPrint.
- `UO.Print` додає новий запис до журналу ігрових повідомлень: спочатку прочитайте або збережіть потрібний рядок/результат пошуку, а потім запишіть діагностичне повідомлення. У швидкому циклі записуйте повідомлення за змін, а не на кожній ітерації.
- Без кольору використовується hue 0x03B2. UO.Print(text, color) приймає текст першим; UO.ColorPrint(color, text) - колір першим.
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.Say](UO-Commands-26#entry-api-uo-say) · [UO.ConColor](UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-colorprint-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-colorprint-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком і не повертає значення (`void`). Текст повідомлення наведено безпосередньо у виклику.

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="entry-api-uo-colorprint-1-короткий-звіт---прямий-скрипт"></a>
#### 1. Короткий звіт - прямий скрипт

**Параметри та порядок виконання:**

- processed = 12 - демонстраційне число вже оброблених предметів. Convert.ToString перетворює його на рядок. Цей приклад лише повідомляє число, що сам предмети не переносить.

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-colorprint-2-попередження-про-перевантаження--функція-сценарію"></a>
#### 2. Попередження про перевантаження – функція сценарію

**Параметри та порядок виконання:**

- Читаються вага та максимум персонажа. Нульовий/невідомий максимум не вважається перевантаженням. При weight >= maximum друкується один рядок та Main завершується; предмети не викидаються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-colorprint-3-повідомляти-лише-про-зміну-ваги--клас-сценарію"></a>
#### 3. Повідомляти лише про зміну ваги – клас сценарію

**Параметри та порядок виконання:**

- Main запам'ятовує вагу, чекає 1000 мілісекунд і викликає повністю оголошений ReportWeight. Помічник друкує лише якщо вага змінилася і повертає нову вагу для наступної перевірки. Він не створює нескінченний цикл.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-colorprint-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**Параметри:** `color` (Any), `msg` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](Runtime-Helpers-5#helper-5728cbe63315896a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-commandprefix"></a>

<a name="entry-api-uo-commandprefix-uo-commandprefix"></a>
<a name="entry-api-uo-commandprefix-uocommandprefix"></a>
## UO.CommandPrefix

[Код точки входу](Runtime-Entry-Points#entry-uo-commandprefix)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix)

<a name="entry-api-uo-commandprefix-uo-commandprefix-signatures"></a>
<a name="entry-api-uo-commandprefix-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.CommandPrefix();
void UO.CommandPrefix(string value);
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-purpose"></a>
<a name="entry-api-uo-commandprefix-призначення"></a>
### Призначення

Без параметрів читає; один параметр змінює — префікс команд чату.

<a name="entry-api-uo-commandprefix-uo-commandprefix-parameters"></a>
<a name="entry-api-uo-commandprefix-параметри"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `string` | 1–8 символів, не лише пробіли, без CR/LF/TAB. Новий префікс застосовується до наступного введення в чат. |

Немає параметрів. → getter.

<a name="entry-api-uo-commandprefix-uo-commandprefix-returns"></a>
<a name="entry-api-uo-commandprefix-повернене-значення"></a>
### Повернене значення

`string` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `","`.

<a name="entry-api-uo-commandprefix-uo-commandprefix-ownership"></a>
<a name="entry-api-uo-commandprefix-область-дії"></a>
### Область дії

Це спільне налаштування host для поточного персонажа/сесії. Воно є явним винятком із локальних налаштувань виконання; setter скрипта та команда чату змінюють ту саму перевірену конфігурацію host.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="entry-api-uo-commandprefix-uo-commandprefix-behavior"></a>
<a name="entry-api-uo-commandprefix-реальна-поведінка"></a>
### Реальна поведінка

Префікс вибирає існуючий розбір команд чату. Зміна не надсилає текст на ігровий сервер і не перетворює звичайний текст на C#-код.

`Profile.CommandPrefix → BadNewbieInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="entry-api-uo-commandprefix-uo-commandprefix-examples"></a>
<a name="entry-api-uo-commandprefix-самостійні-приклади"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
string prefix = UO.CommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.CommandPrefix();
try
{
    UO.CommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.CommandPrefix());
}
finally
{
    UO.CommandPrefix(previous);
}
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-chat"></a>
<a name="entry-api-uo-commandprefix-через-чат"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,CommandPrefix
,CommandPrefix "!"
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-related"></a>
<a name="entry-api-uo-commandprefix-повязані-команди"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings)


<a name="entry-api-uo-concolor"></a>

[Українська](UO-Commands-05#entry-api-uo-concolor) · [Русский](RU-UO-Commands-05#entry-api-uo-concolor) · [English](EN-UO-Commands-04#entry-api-uo-concolor) · [Deutsch](DE-UO-Commands-04#entry-api-uo-concolor) · [Français](FR-UO-Commands-04#entry-api-uo-concolor) · [Italiano](IT-UO-Commands-04#entry-api-uo-concolor) · [Español](ES-UO-Commands-04#entry-api-uo-concolor) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-concolor) · [日本語](JA-UO-Commands-05#entry-api-uo-concolor) · [한국어](KO-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-concolor-uoconcolor"></a>
## UO.ConColor

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-concolor-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ConColor(object? color);
```

Задає UO hue для наступних системних повідомлень даного скриптового runtime.

<a name="entry-api-uo-concolor-параметри"></a>
### Параметри

- `color` — UO hue, не RGB. Число або hex-рядок; міст використовує молодші 16 біт. Чи не плутайте з graphic/type. 0x0044 у прикладі - вибраний hue.

<a name="entry-api-uo-concolor-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-concolor-поведінка"></a>
### Поведінка

- Впливає на наступні UO.ClientPrint, UO.AddToJournal та UO.AddToSystemJournal. Не перефарбовує колишні рядки, не змінює SpeechHue профілю та не змінює колір UO.Print без аргументу кольору. Getter колишнього кольору тут відсутня: зберігайте вибраний звичайний hue у своїй змінній.
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.Say](UO-Commands-26#entry-api-uo-say) · [UO.ConColor](UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-concolor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-concolor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="entry-api-uo-concolor-1-uoconcolor---1---прямий-скрипт"></a>
#### 1. UO.ConColor - 1 - прямий скрипт

**Параметри та порядок виконання:**

- 0x0044 стає кольором наступного системного рядка. Сам ConColor нічого не друкує.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="entry-api-uo-concolor-2-uoconcolor--2--функція-сценарію"></a>
#### 2. UO.ConColor — 2 — функція сценарію

**Параметри та порядок виконання:**

- Звичайний Print зберігає свій колір 0x03B2, а AddToJournal використовує заданий 0x0044. Обидва локальні повідомлення.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="entry-api-uo-concolor-3-uoconcolor---3---клас-сценарію"></a>
#### 3. UO.ConColor - 3 - клас сценарію

**Параметри та порядок виконання:**

- usualHue=0x0440 — явно вибраний звичайний колір, а не прочитане старе значення. У try використовується тимчасовий 0x0035; `finally` повертає usualHue, потім наступний рядок знову друкується звичайним кольором.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-concolor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-concolor-uoconcolorcolor--uoconcolorany"></a>
#### `UO.ConColor(color)` — `UO.ConColor(Any)`

**Параметри:** `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](Runtime-Helpers-8#helper-893dcbb12d3c5ddf).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-confirmtrade"></a>

[Українська](UO-Commands-05#entry-api-uo-confirmtrade) · [Русский](RU-UO-Commands-05#entry-api-uo-confirmtrade) · [English](EN-UO-Commands-04#entry-api-uo-confirmtrade) · [Deutsch](DE-UO-Commands-04#entry-api-uo-confirmtrade) · [Français](FR-UO-Commands-04#entry-api-uo-confirmtrade) · [Italiano](IT-UO-Commands-04#entry-api-uo-confirmtrade) · [Español](ES-UO-Commands-04#entry-api-uo-confirmtrade) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-confirmtrade) · [日本語](JA-UO-Commands-05#entry-api-uo-confirmtrade) · [한국어](KO-UO-Commands-04#entry-api-uo-confirmtrade)

<a name="entry-api-uo-confirmtrade-uoconfirmtrade"></a>
## UO.ConfirmTrade

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-confirmtrade-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ConfirmTrade(object? tradeNum);
```

Встановлює власний прапорець згоди у вибраному обміні.

<a name="entry-api-uo-confirmtrade-параметри"></a>
### Параметри

- `tradeNum` — ціле число: поточний номер вікна від 1 до TradeCount(). 0 та негативні значення неприпустимі. Це не serial.

<a name="entry-api-uo-confirmtrade-повернене-значення"></a>
### Повернене значення

int: 1 (умова виконана) - вікно знайдено і власну згоду включено (або вже було включено); 0 (умова не виконана) - вікна немає. Не підтверджує передачу предметів на сервер. Повторний виклик не знімає згоди.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-confirmtrade-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="entry-api-uo-confirmtrade-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-confirmtrade-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ConfirmTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-confirmtrade-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-confirmtrade-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.ConfirmTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-confirmtrade-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.ConfirmTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-confirmtrade-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-confirmtrade-uoconfirmtradetradenum--uoconfirmtradeany"></a>
#### `UO.ConfirmTrade(tradeNum)` — `UO.ConfirmTrade(Any)`

**Параметри:** `tradeNum` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-0fe7128190519bb8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`](Runtime-Helpers-6#helper-62e3ccc8649eaeef): `bridge.ConfirmTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "confirmtrade": return new InjectionValue(bridge.ConfirmTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-connectedtime"></a>

[Українська](UO-Commands-05#entry-api-uo-connectedtime) · [Русский](RU-UO-Commands-05#entry-api-uo-connectedtime) · [English](EN-UO-Commands-04#entry-api-uo-connectedtime) · [Deutsch](DE-UO-Commands-04#entry-api-uo-connectedtime) · [Français](FR-UO-Commands-04#entry-api-uo-connectedtime) · [Italiano](IT-UO-Commands-04#entry-api-uo-connectedtime) · [Español](ES-UO-Commands-04#entry-api-uo-connectedtime) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-connectedtime) · [日本語](JA-UO-Commands-05#entry-api-uo-connectedtime) · [한국어](KO-UO-Commands-04#entry-api-uo-connectedtime)

<a name="entry-api-uo-connectedtime-uoconnectedtime"></a>
## UO.ConnectedTime

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-connectedtime-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ConnectedTime();
```

Повертає календарну позначку останнього успішного входу персонажа у світ. Допомагає зрозуміти, чи змінилося підключення за час очікування або паузи, перш ніж продовжувати колишнє завдання.

<a name="entry-api-uo-connectedtime-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-connectedtime-повернене-значення"></a>
### Повернене значення

double: число днів від 1899-12-30, дробова частина - час доби (OLE Automation date). 0 означає, що цей власник сеансу ще не входив у світ. Після вимкнення остання позначка входу зберігається. Це не bool і не тривалість у секундах.

<a name="entry-api-uo-connectedtime-поведінка"></a>
### Поведінка

- Аргументів немає. Історія спільна для скриптів одного власника сеансу: пізній запуск, пауза та закриття IDE не змінюють позначки. Новий процес сеансу розпочинає нову історію; це не журнал усіх підключень.
- Невдала спроба входу без появи персонажа у світі не вважається успішним підключенням. Повторні перевірки офлайн не змінюють час вимкнення. Для поточного стану використовуйте UO.Connected(), а не ненульову дату.
- Позначки беруться по локальному годиннику комп'ютера. Різниця, помножена на 86400, дає календарні секунди; зміна годин/часового поясу може спотворити результат. Для тайм-аут використовуйте монотонний Timer(). Окремі дзвінки не утворюють атомарний знімок; однакова позначка не є унікальним ID підключення.
- UO.Wait приймає мілісекунди. Автопауза при розриві зв'язку та ручна пауза затримують виконання прикладів: перевірка таймауту продовжиться лише після зняття паузи. Ці команди самі не знімають паузу і не включають автореконнект.

<a name="entry-api-uo-connectedtime-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-connectedtime-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ConnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-connectedtime-1-запитати-перший-вхід--прямий-скрипт"></a>
#### 1. Запитати перший вхід — прямий скрипт

**Параметри та порядок виконання:**

- 0 перевіряє відсутність входів саме у цьому процесі. Connect використовує збережений профіль і лише вимагає вхід. Цей приклад навмисно не поновлює вже завершене підключення.
- UO.Wait приймає мілісекунди. Автопауза при розриві зв'язку та ручна пауза затримують виконання прикладів: перевірка таймауту продовжиться лише після зняття паузи. Ці команди самі не знімають паузу і не включають автореконнект.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-connectedtime-2-скинути-очікувану-мету-після-нового-входу--функція-сценарію"></a>
#### 2. Скинути очікувану мету після нового входу – функція сценарію

**Параметри та порядок виконання:**

- 30.0 - бюджет спостереження в секундах Timer; 250 — інтервал UO.Wait у мс. Після зміни позначки входу CancelWaitTarget очищає колишню відкладену мету. За відсутності нового входу цикл закінчується без цієї дії.
- UO.Wait приймає мілісекунди. Автопауза при розриві зв'язку та ручна пауза затримують виконання прикладів: перевірка таймауту продовжиться лише після зняття паузи. Ці команди самі не знімають паузу і не включають автореконнект.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-connectedtime-3-перевірити-підключення-перед-продовженням-клас-сценарію"></a>
#### 3. Перевірити підключення перед продовженням клас сценарію

**Параметри та порядок виконання:**

- SameConnection(login) повертає bool. Зберігаємо позначку, чекаємо 500 мс, потім забороняємо продовження за відсутності зв'язку або зміни входу. Це повторна перевірка, а не гарантія доступності сервера.
- UO.Wait приймає мілісекунди. Автопауза при розриві зв'язку та ручна пауза затримують виконання прикладів: перевірка таймауту продовжиться лише після зняття паузи. Ці команди самі не знімають паузу і не включають автореконнект.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-connectedtime-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-connectedtime-uoconnectedtime--uoconnectedtime"></a>
#### `UO.ConnectedTime()` — `UO.ConnectedTime()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-06397325882cc544).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleentryreply"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleentryreply) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleentryreply) · [English](EN-UO-Commands-04#entry-api-uo-consoleentryreply) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleentryreply) · [Français](FR-UO-Commands-04#entry-api-uo-consoleentryreply) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleentryreply) · [Español](ES-UO-Commands-04#entry-api-uo-consoleentryreply) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleentryreply) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleentryreply) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleentryreply)

<a name="entry-api-uo-consoleentryreply-uoconsoleentryreply"></a>
## UO.ConsoleEntryReply

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-consoleentryreply-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ConsoleEntryReply(object? text);
```

Відповідає текстом на активний серверний prompt через MessageManager.SendServerPromptResponse.

<a name="entry-api-uo-consoleentryreply-параметри"></a>
### Параметри

- `text` — Значення, яке перетворюється на рядок. Порожній рядок надсилається як порожня відповідь.

<a name="entry-api-uo-consoleentryreply-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-consoleentryreply-поведінка"></a>
### Поведінка

- Обидві команди прямують до ReplyServerPrompt. Тип пакету ASCII/Unicode вибирається за збереженим станом server prompt; Ім'я команди не змушує окреме кодування. За відсутності активного prompt менеджер не надсилає відповіді.

<a name="entry-api-uo-consoleentryreply-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-consoleentryreply-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="entry-api-uo-consoleentryreply-1-відповідь-на-prompt--прямий-скрипт"></a>
#### 1. Відповідь на prompt – прямий скрипт

**Параметри та порядок виконання:**

- Надсилання відноситься до поточного серверного запиту введення.

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="entry-api-uo-consoleentryreply-2-порожня-відповідь--функція-сценарію"></a>
#### 2. Порожня відповідь – функція сценарію

**Параметри та порядок виконання:**

- Порожній текст передається менеджеру як порожня відповідь.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="entry-api-uo-consoleentryreply-3-відповідь-із-змінної--клас-сценарію"></a>
#### 3. Відповідь із змінної – клас сценарію

**Параметри та порядок виконання:**

- Ім'я змінної не впливає на вибраний формат prompt.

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleentryreply-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-consoleentryreply-uoconsoleentryreplytext--uoconsoleentryreplyany"></a>
#### `UO.ConsoleEntryReply(text)` — `UO.ConsoleEntryReply(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b4d790a925d5619c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleentryunicodereply"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [English](EN-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Français](FR-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Español](ES-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleentryunicodereply)

<a name="entry-api-uo-consoleentryunicodereply-uoconsoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-consoleentryunicodereply-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ConsoleEntryUnicodeReply(object? text);
```

Відповідає текстом на активний серверний prompt через MessageManager.SendServerPromptResponse.

<a name="entry-api-uo-consoleentryunicodereply-параметри"></a>
### Параметри

- `text` — Значення, яке перетворюється на рядок. Порожній рядок надсилається як порожня відповідь.

<a name="entry-api-uo-consoleentryunicodereply-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-consoleentryunicodereply-поведінка"></a>
### Поведінка

- Обидві команди прямують до ReplyServerPrompt. Тип пакету ASCII/Unicode вибирається за збереженим станом server prompt; Ім'я команди не змушує окреме кодування. За відсутності активного prompt менеджер не надсилає відповіді.

<a name="entry-api-uo-consoleentryunicodereply-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-consoleentryunicodereply-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="entry-api-uo-consoleentryunicodereply-1-відповідь-на-prompt--прямий-скрипт"></a>
#### 1. Відповідь на prompt – прямий скрипт

**Параметри та порядок виконання:**

- Надсилання відноситься до поточного серверного запиту введення.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="entry-api-uo-consoleentryunicodereply-2-порожня-відповідь--функція-сценарію"></a>
#### 2. Порожня відповідь – функція сценарію

**Параметри та порядок виконання:**

- Порожній текст передається менеджеру як порожня відповідь.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="entry-api-uo-consoleentryunicodereply-3-відповідь-із-змінної--клас-сценарію"></a>
#### 3. Відповідь із змінної – клас сценарію

**Параметри та порядок виконання:**

- Ім'я змінної не впливає на вибраний формат prompt.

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleentryunicodereply-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-consoleentryunicodereply-uoconsoleentryunicodereplytext--uoconsoleentryunicodereplyany"></a>
#### `UO.ConsoleEntryUnicodeReply(text)` — `UO.ConsoleEntryUnicodeReply(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-c42afa26aa1b7747).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleprint"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleprint) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleprint) · [English](EN-UO-Commands-04#entry-api-uo-consoleprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleprint) · [Français](FR-UO-Commands-04#entry-api-uo-consoleprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleprint) · [Español](ES-UO-Commands-04#entry-api-uo-consoleprint) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleprint) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleprint) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleprint)

<a name="entry-api-uo-consoleprint-uoconsoleprint"></a>
## UO.ConsolePrint

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-consoleprint-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ConsolePrint(object? msg);
```

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.

<a name="entry-api-uo-consoleprint-параметри"></a>
### Параметри

<a name="entry-api-uo-consoleprint-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-consoleprint-поведінка"></a>
### Поведінка

- Повідомлення йде в нижню ліву область ігрового вікна та локальний журнал. Копія доступна у виведенні IDE. У загальному журналі менеджера увімкніть фільтр повідомлень скриптів (script): запис доступний і без вікна. Фільтр серверних системних повідомлень (system) такі записи не вибирає. Мережевий пакет мови не надсилається. Для напису над головою є UO.CharPrint.
- `UO.Print` додає новий запис до журналу ігрових повідомлень: спочатку прочитайте або збережіть потрібний рядок/результат пошуку, а потім запишіть діагностичне повідомлення. У швидкому циклі записуйте повідомлення за змін, а не на кожній ітерації.
- Без кольору використовується hue 0x03B2. UO.Print(text, color) приймає текст першим; UO.ColorPrint(color, text) - колір першим.
- Незважаючи на Console у імені, це той самий локальний ігровий висновок, а не окремий термінал Windows.
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.Say](UO-Commands-26#entry-api-uo-say) · [UO.ConColor](UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-consoleprint-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-consoleprint-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком і не повертає значення (`void`). Текст повідомлення наведено безпосередньо у виклику.

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="entry-api-uo-consoleprint-1-короткий-звіт---прямий-скрипт"></a>
#### 1. Короткий звіт - прямий скрипт

**Параметри та порядок виконання:**

- processed = 12 - демонстраційне число вже оброблених предметів. Convert.ToString перетворює його на рядок. Цей приклад лише повідомляє число, що сам предмети не переносить.

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-consoleprint-2-попередження-про-перевантаження--функція-сценарію"></a>
#### 2. Попередження про перевантаження – функція сценарію

**Параметри та порядок виконання:**

- Читаються вага та максимум персонажа. Нульовий/невідомий максимум не вважається перевантаженням. При weight >= maximum друкується один рядок та Main завершується; предмети не викидаються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-consoleprint-3-повідомляти-лише-про-зміну-ваги--клас-сценарію"></a>
#### 3. Повідомляти лише про зміну ваги – клас сценарію

**Параметри та порядок виконання:**

- Main запам'ятовує вагу, чекає 1000 мілісекунд і викликає повністю оголошений ReportWeight. Помічник друкує лише якщо вага змінилася і повертає нову вагу для наступної перевірки. Він не створює нескінченний цикл.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleprint-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-consoleprint-uoconsoleprintmsg--uoconsoleprintany"></a>
#### `UO.ConsolePrint(msg)` — `UO.ConsolePrint(Any)`

**Параметри:** `msg` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](Runtime-Helpers-2#helper-22d94c2148dcd0f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-containerof"></a>

[Українська](UO-Commands-05#entry-api-uo-containerof) · [Русский](RU-UO-Commands-05#entry-api-uo-containerof) · [English](EN-UO-Commands-04#entry-api-uo-containerof) · [Deutsch](DE-UO-Commands-04#entry-api-uo-containerof) · [Français](FR-UO-Commands-04#entry-api-uo-containerof) · [Italiano](IT-UO-Commands-04#entry-api-uo-containerof) · [Español](ES-UO-Commands-04#entry-api-uo-containerof) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-containerof) · [日本語](JA-UO-Commands-05#entry-api-uo-containerof) · [한국어](KO-UO-Commands-04#entry-api-uo-containerof)

<a name="entry-api-uo-containerof-uocontainerof"></a>
## UO.ContainerOf

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-containerof-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.ContainerOf(object? name);
```

Читає безпосереднього батька предмета.

<a name="entry-api-uo-containerof-параметри"></a>
### Параметри

- `name` — Serial/ID конкретного об'єкта: int, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type.

<a name="entry-api-uo-containerof-повернене-значення"></a>
### Повернене значення

string виду "0x40001234" - serial контейнера / персонажа-власника. Для предмета землі це " 0x00000000" чи " 0xFFFFFFFF " . Для невідомого імені/об'єкта або Mobile - "0x00000000". Це не graphic контейнер, не ID самого предмета та не кореневий власник вкладеної сумки.

<a name="entry-api-uo-containerof-поведінка"></a>
### Поведінка

- Читається поле Container локального предмета без рекурсивного обходу і звернення до сервера. Перевіряйте Exists до інтерпретації нульового результату. Ground використовує два допустимі уявлення.

<a name="entry-api-uo-containerof-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-containerof-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.ContainerOf("backpack");
UO.Print("ContainerOf: " + Convert.ToString(result));
```

<a name="entry-api-uo-containerof-1-дізнатись-контейнер-предмета--прямий-скрипт"></a>
#### 1. Дізнатись контейнер предмета — прямий скрипт

**Параметри та порядок виконання:**

- item - serial знайденої стопки. type=0x0EED передається лише FindType.
- parent означає безпосередній рюкзак, не персонажа, в якому знаходиться рюкзак.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.ContainerOf(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-containerof-2-дізнатись-власника-рюкзака--функція-сценарію"></a>
#### 2. Дізнатись власника рюкзака — функція сценарію

**Параметри та порядок виконання:**

- Аргументом є рюкзак.
- Батьком екіпірованого рюкзака буде serial персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.ContainerOf(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-containerof-3-перевірити-предмет-на-землі---клас-сценарію"></a>
#### 3. Перевірити предмет на землі - клас сценарію

**Параметри та порядок виконання:**

- GetContent("ground") дає ID предметів поза контейнерами.
- Обидва уявлення землі допустимі. Одного нульового батька без Exists недостатньо для виведення положення предмета.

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.ContainerOf(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-containerof-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-containerof-uocontainerofname--uocontainerofany"></a>
#### `UO.ContainerOf(name)` — `UO.ContainerOf(Any)`

**Параметри:** `name` (Any)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ContainerOf`](Runtime-Helpers-4#helper-41e73c232bfdd3f0).
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string ContainerOf(InjectionValue name)

        {

            if (TryGetObject(name, out int id))

            {

                var containerId = bridge.ContainerOf(id);

                if (containerId < 0)

                    return "0xFFFFFFFF";



                return $"0x{containerId:X8}";

            }



            return "0x00000000";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-containeroff"></a>

[Українська](UO-Commands-05#entry-api-uo-containeroff) · [Русский](RU-UO-Commands-05#entry-api-uo-containeroff) · [English](EN-UO-Commands-04#entry-api-uo-containeroff) · [Deutsch](DE-UO-Commands-04#entry-api-uo-containeroff) · [Français](FR-UO-Commands-04#entry-api-uo-containeroff) · [Italiano](IT-UO-Commands-04#entry-api-uo-containeroff) · [Español](ES-UO-Commands-04#entry-api-uo-containeroff) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-containeroff) · [日本語](JA-UO-Commands-05#entry-api-uo-containeroff) · [한국어](KO-UO-Commands-04#entry-api-uo-containeroff)

<a name="entry-api-uo-containeroff-uocontaineroff"></a>
## UO.ContainerOff

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-containeroff-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ContainerOff();
```

Скидає призначений одержуючий контейнер runtime.

<a name="entry-api-uo-containeroff-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-containeroff-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-containeroff-поведінка"></a>
### Поведінка

- Викликає UnsetReceivingContainer та записує State.ReceivingContainer=0. Наступні операції Grab без явного призначення використовують рюкзак, якщо він доступний. Предмети не переміщуються та вікно контейнера не закривається.

<a name="entry-api-uo-containeroff-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-containeroff-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ContainerOff");
UO.ContainerOff();
```

<a name="entry-api-uo-containeroff-1-скинути-призначення--прямий-скрипт"></a>
#### 1. Скинути призначення – прямий скрипт

**Параметри та порядок виконання:**

- Стан ReceivingContainer стає 0.

```csharp
UO.ContainerOff();
```

<a name="entry-api-uo-containeroff-2-скидання-після-призначення--функція-сценарію"></a>
#### 2. Скидання після призначення – функція сценарію

**Параметри та порядок виконання:**

- Призначення очищується; дія не переміщує вміст.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

<a name="entry-api-uo-containeroff-3-повторне-скидання---клас-сценарію"></a>
#### 3. Повторне скидання - клас сценарію

**Параметри та порядок виконання:**

- Нульовий стан допускає повторне скидання.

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-containeroff-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-containeroff-uocontaineroff--uocontaineroff"></a>
#### `UO.ContainerOff()` — `UO.ContainerOff()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](Runtime-Helpers-6#helper-6e1579df57826268).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-convertintegertoflags"></a>

[Українська](UO-Commands-05#entry-api-uo-convertintegertoflags) · [Русский](RU-UO-Commands-05#entry-api-uo-convertintegertoflags) · [English](EN-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Deutsch](DE-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Français](FR-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Italiano](IT-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Español](ES-UO-Commands-04#entry-api-uo-convertintegertoflags) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-convertintegertoflags) · [日本語](JA-UO-Commands-05#entry-api-uo-convertintegertoflags) · [한국어](KO-UO-Commands-05#entry-api-uo-convertintegertoflags)

<a name="entry-api-uo-convertintegertoflags-uoconvertintegertoflags"></a>
## UO.ConvertIntegerToFlags

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-convertintegertoflags-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ConvertIntegerToFlags(object? group, object? value);
```

Розбирає числову маску tile flags масив імен перерахування TileFlag.

<a name="entry-api-uo-convertintegertoflags-параметри"></a>
### Параметри

- `group` — int: тільки 1 або 2 включають перетворення; будь-яке інше значення дає порожній масив.
- `value` — Маска, яку Arg перетворює на знаковий 32-бітний int, потім bridge призводить до ulong. Для високих 64-бітних прапорів ця форма не зберігає повну маску.

<a name="entry-api-uo-convertintegertoflags-повернене-значення"></a>
### Повернене значення

Array рядків з іменами ненульових TileFlag, біти яких повністю присутні в масці. Маска 0 дає порожній масив.

<a name="entry-api-uo-convertintegertoflags-поведінка"></a>
### Поведінка

- Group 1 і 2 використовують той самий Enum.GetValues<TileFlag>, а чи не різні каталоги. Це локальне перетворення маски; дані tiledata не запитуються.
- API-реєстрація використовує object?, але диспетчер Arg(1) передає int. Негативний int sign-extends при приведенні до ulong. GetTileFlags також повертає лише молодші 32 біта як signed int: ця сумісна пара не надає повний 64-бітний контракт tiledata.

<a name="entry-api-uo-convertintegertoflags-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-convertintegertoflags-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ConvertIntegerToFlags(1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-convertintegertoflags-1-нульова-маска--прямий-скрипт"></a>
#### 1. Нульова маска – прямий скрипт

**Параметри та порядок виконання:**

- Жоден ненульовий flag немає в масці 0.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-convertintegertoflags-2-маска-нижчого-біта--функція-сценарію"></a>
#### 2. Маска нижчого біта – функція сценарію

**Параметри та порядок виконання:**

- Масив містить реальні імена TileFlag вибраної маски.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-convertintegertoflags-3-невірна-група--клас-сценарію"></a>
#### 3. Невірна група – клас сценарію

**Параметри та порядок виконання:**

- Група 0 не прийнята цією командою та повертає порожній масив.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-convertintegertoflags-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-convertintegertoflags-uoconvertintegertoflagsgroup-value--uoconvertintegertoflagsanyany"></a>
#### `UO.ConvertIntegerToFlags(group, value)` — `UO.ConvertIntegerToFlags(Any,Any)`

**Параметри:** `group` (Any), `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-065d99dba11b5a67).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`](Runtime-Helpers-4#helper-4f3ffd1ca16b0ca3): `bridge.ConvertTileFlags(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "convertintegertoflags":

                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))

                        .Select(flag => new InjectionValue(flag)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-count"></a>

[Українська](UO-Commands-05#entry-api-uo-count) · [Русский](RU-UO-Commands-05#entry-api-uo-count) · [English](EN-UO-Commands-04#entry-api-uo-count) · [Deutsch](DE-UO-Commands-04#entry-api-uo-count) · [Français](FR-UO-Commands-05#entry-api-uo-count) · [Italiano](IT-UO-Commands-04#entry-api-uo-count) · [Español](ES-UO-Commands-04#entry-api-uo-count) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-count) · [日本語](JA-UO-Commands-05#entry-api-uo-count) · [한국어](KO-UO-Commands-05#entry-api-uo-count)

<a name="entry-api-uo-count-uocount"></a>
## UO.Count

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-count-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Count(object? @type);
int UO.Count(object? @type, object? color);
int UO.Count(object? @type, object? color, object? container);
```

Виконує пошук та підсумовує одиниці знайдених предметів.

<a name="entry-api-uo-count-параметри"></a>
### Параметри

- `type` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `color` - Hue предмета; -1 або 0xFFFF - будь-який колір. У Count(type) і CountGround(type) за замовчуванням -1.
- `container` — В Count(type,color,container): my або числовий -1 — всі предмети, кореневий власник яких self (включаючи екіпірування та вкладені сумки); backpack/serial — вміст зазначеного контейнера рекурсивно; "UO.Ground()", явні "0"/"0", "ground" або "1" - предмети і Mobile на землі. У CountEx числовий -1 і 0xFFFFFFFF теж означають землю, а конкретний serial — лише прямий вміст. CountEx приймає backpack та імена AddObject; невідоме ім'я спричиняє помилку скрипта. Перевіряйте отриманий serial до виклику: явний нуль вибирає землю, а не відсутній контейнер.

<a name="entry-api-uo-count-повернене-значення"></a>
### Повернене значення

int - сума max (1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це число одиниць, не число стопок. Одночасно оновлюються "FindItem", "FindCount", "FindFullQuantity" і "GetFoundItems".

<a name="entry-api-uo-count-поведінка"></a>
### Поведінка

- Count з одним або двома аргументами шукає належать self предмети, включаючи екіпірування та вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але виключаючи self.
- Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) — лише прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів.
- Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає.

<a name="entry-api-uo-count-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-count-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="entry-api-uo-count-1-порахувати-одиниці-золота---прямий-скрипт"></a>
#### 1. Порахувати одиниці золота - прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED, color=-1. Область – рюкзак; враховуйте відмінність рекурсивності Count/CountEx.
- Один фут від 1000 dast одиниць=1000, а не 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-count-2-показати-одиниці-та-кількість-обєктів-окремо--функція-сценарію"></a>
#### 2. Показати одиниці та кількість об'єктів окремо — функція сценарію

**Параметри та порядок виконання:**

- FindCount читається відразу після Count, до іншого пошуку.
- Дві стоси по 50 дають 2 items і 100 units.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-count-3-продовжувати-лише-за-достатньої-кількості--клас-сценарію"></a>
#### 3. Продовжувати лише за достатньої кількості — клас сценарію

**Параметри та порядок виконання:**

- 100 - поріг одиниць у цьому прикладі.
- Це перевірка знімка даних, не резервування предметів. Між перевіркою та перенесенням кількість може змінитися.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-count-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-count-uocounttype--uocountany"></a>
#### `UO.Count(type)` — `UO.Count(Any)`

**Параметри:** `type` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](Runtime-Helpers-6#helper-65026387df1d63d1).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), -1, -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type) 

            => Count(ResolveType(type), -1, -1);
```

<a name="entry-api-uo-count-uocounttype-color--uocountanyany"></a>
#### `UO.Count(type, color)` — `UO.Count(Any,Any)`

**Параметри:** `type` (Any), `color` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](Runtime-Helpers-8#helper-86286c7d9d442e61).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color) 

            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

<a name="entry-api-uo-count-uocounttype-color-container--uocountanyanyany"></a>
#### `UO.Count(type, color, container)` — `UO.Count(Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `container` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](Runtime-Helpers-3#helper-3a9452d01780895a).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-countground"></a>

[Українська](UO-Commands-05#entry-api-uo-countground) · [Русский](RU-UO-Commands-05#entry-api-uo-countground) · [English](EN-UO-Commands-04#entry-api-uo-countground) · [Deutsch](DE-UO-Commands-04#entry-api-uo-countground) · [Français](FR-UO-Commands-05#entry-api-uo-countground) · [Italiano](IT-UO-Commands-04#entry-api-uo-countground) · [Español](ES-UO-Commands-04#entry-api-uo-countground) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-countground) · [日本語](JA-UO-Commands-05#entry-api-uo-countground) · [한국어](KO-UO-Commands-05#entry-api-uo-countground)

<a name="entry-api-uo-countground-uocountground"></a>
## UO.CountGround

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-countground-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.CountGround(object? @type);
int UO.CountGround(object? @type, object? color);
```

Виконує пошук та підсумовує одиниці знайдених предметів.

<a name="entry-api-uo-countground-параметри"></a>
### Параметри

- `type` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `color` - Hue предмета; -1 або 0xFFFF - будь-який колір. У Count(type) і CountGround(type) за замовчуванням -1.

<a name="entry-api-uo-countground-повернене-значення"></a>
### Повернене значення

int - сума max (1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це число одиниць, не число стопок. Одночасно оновлюються "FindItem", "FindCount", "FindFullQuantity" і "GetFoundItems".

<a name="entry-api-uo-countground-поведінка"></a>
### Поведінка

- Count з одним або двома аргументами шукає належать self предмети, включаючи екіпірування та вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але виключаючи self.
- Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) — лише прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів.
- Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає.

<a name="entry-api-uo-countground-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-countground-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-countground-1-порахувати-одиниці-золота---прямий-скрипт"></a>
#### 1. Порахувати одиниці золота - прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED, color=-1. Область - земля поруч із персонажем.
- Один фут від 1000 dast одиниць=1000, а не 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-countground-2-показати-одиниці-та-кількість-обєктів-окремо--функція-сценарію"></a>
#### 2. Показати одиниці та кількість об'єктів окремо — функція сценарію

**Параметри та порядок виконання:**

- FindCount читається відразу після Count, до іншого пошуку.
- Дві стоси по 50 дають 2 items і 100 units.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-countground-3-продовжувати-лише-за-достатньої-кількості--клас-сценарію"></a>
#### 3. Продовжувати лише за достатньої кількості — клас сценарію

**Параметри та порядок виконання:**

- 100 - поріг одиниць у цьому прикладі.
- Це перевірка знімка даних, не резервування предметів. Між перевіркою та перенесенням кількість може змінитися.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-countground-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-countground-uocountgroundtype--uocountgroundany"></a>
#### `UO.CountGround(type)` — `UO.CountGround(Any)`

**Параметри:** `type` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](Runtime-Helpers-E#helper-e0d32a58ab49360d).
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](Runtime-Helpers-E#helper-e87bdd60496176ca): `CountGround(type, new InjectionValue(-1))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-countground-uocountgroundtype-color--uocountgroundanyany"></a>
#### `UO.CountGround(type, color)` — `UO.CountGround(Any,Any)`

**Параметри:** `type` (Any), `color` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](Runtime-Helpers-E#helper-e87bdd60496176ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type, InjectionValue color)

            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-date"></a>

[Українська](UO-Commands-05#entry-api-uo-date) · [Русский](RU-UO-Commands-05#entry-api-uo-date) · [English](EN-UO-Commands-04#entry-api-uo-date) · [Deutsch](DE-UO-Commands-05#entry-api-uo-date) · [Français](FR-UO-Commands-05#entry-api-uo-date) · [Italiano](IT-UO-Commands-05#entry-api-uo-date) · [Español](ES-UO-Commands-05#entry-api-uo-date) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-date) · [日本語](JA-UO-Commands-05#entry-api-uo-date) · [한국어](KO-UO-Commands-05#entry-api-uo-date)

<a name="entry-api-uo-date-uodate"></a>
## UO.Date

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-date-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Date();
```

Читає місцеву календарну дату комп'ютера числом YYMMDD. Зручний для назви денної серії дій або виявлення зміни дати.

<a name="entry-api-uo-date-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-date-повернене-значення"></a>
### Повернене значення

int YYMMDD: 2026-09-30 -> 260930. Розділювачів і початкових нулів, що зберігаються, немає. Це не тривалість, не Unix-час і не true/false.

<a name="entry-api-uo-date-поведінка"></a>
### Поведінка

- Параметрів немає, форм із аргументами немає. Порожні дужки лише читають час: виклик не чекає, не запускає таймер та не відправляє пакети у гру.
- RealTimeSource.Now читає DateTime.Now: місцеву дату/час комп'ютера, не UTC, не час шарду та не ігровий годинник. Часовий пояс, літній час та ручний переведення годинника впливають на результат. Кожен дзвінок фіксує окремий момент.
- Зберігаються лише дві останні цифри року: і 2000-01-01, і 2100-01-01 дають 101. Різні сторіччя не відрізняються. Окремі виклики Date та Time можуть потрапити по різні боки опівночі.
- Не віднімайте календарні коди для розрахунку затримки. Використовуйте Timer() та дві позначки одного запуску. Календарний годинник може перевестися назад.

<a name="entry-api-uo-date-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-date-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Date();
UO.Print("Date: " + Convert.ToString(result));
```

<a name="entry-api-uo-date-1-назвати-денну-серію-збору-ресурсів--прямий-скрипт"></a>
#### 1. Назвати денну серію збору ресурсів – прямий скрипт

**Параметри та порядок виконання:**

- Результат дзвінка без настройок зберігається один раз. sessionLabel - рядок на зразок harvest-260930. Print тільки показує назву: файл не створюється, збирання ресурсів не запускається.

```csharp
var dateStamp = UO.Date();
var sessionLabel = "harvest-" + Convert.ToString(dateStamp);
UO.Print(sessionLabel);
```

<a name="entry-api-uo-date-2-завершити-серію-при-зміні-місцевого-дня--функція-сценарію"></a>
#### 2. Завершити серію при зміні місцевого дня – функція сценарію

**Параметри та порядок виконання:**

- originalDate зберігає вихідну дату. Timer обмежує спостереження 60 секундами, UO.Wait(1000) дає перевірку приблизно раз на секунду. Зміна дати завершує Main. Приклад не чекає на півночі нескінченно і не стверджує, що змінився день на сервері.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var originalDate = UO.Date();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 60.0))
    {
        if (Truth(UO.Date() != originalDate))
        {
            UO.Print("Local date changed; end this batch");
            return null;
        }

        await Delay(1000);
    }

    UO.Print("No date change observed within one minute");
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-date-3-виділити-рік-місяць-і-день--клас-сценарію"></a>
#### 3. Виділити рік, місяць і день – клас сценарію

**Параметри та порядок виконання:**

- MonthPart(stamp) показана цілком: розподіл із заокругленням вниз і MOD 100 витягують місяць. day - дві останні цифри; shortYear - Неповний рік. Для 260930 виходять 26, 9, 30.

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
        var stamp = UO.Date();
        var month = MonthPart(stamp);
        var day = stamp % 100;
        var shortYear = stamp / 10000;
        UO.Print(Convert.ToString(shortYear) + "/" + Convert.ToString(month) + "/" + Convert.ToString(day));
        return null;
    }

    dynamic MonthPart(dynamic stamp)
    {
        return stamp / 100 % 100;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-date-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-date-uodate--uodate"></a>
#### `UO.Date()` — `UO.Date()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Date`](Runtime-Helpers-7#helper-7f10b330acaf02c0).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Date()

        {

            var now = timeSource.Now;

            return (now.Year % 100) * 10000 + now.Month * 100 + now.Day;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dead"></a>

[Українська](UO-Commands-05#entry-api-uo-dead) · [Русский](RU-UO-Commands-05#entry-api-uo-dead) · [English](EN-UO-Commands-04#entry-api-uo-dead) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dead) · [Français](FR-UO-Commands-05#entry-api-uo-dead) · [Italiano](IT-UO-Commands-05#entry-api-uo-dead) · [Español](ES-UO-Commands-05#entry-api-uo-dead) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dead) · [日本語](JA-UO-Commands-05#entry-api-uo-dead) · [한국어](KO-UO-Commands-05#entry-api-uo-dead)

<a name="entry-api-uo-dead-uodead"></a>
## UO.Dead

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-dead-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Dead();
int UO.Dead(object? id);
```

Перевіряє смерть персонажа.

<a name="entry-api-uo-dead-параметри"></a>
### Параметри

- `id` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-dead-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана), 0 (умова не виконано). Це числовий прапор: в C# перевіряйте result != 0 або result == 0. Пряме порівняння int з true/false та if (result) неприпустимо. "1" - "mobile" має "IsDead", "0" - ознаки немає або "mobile" відсутня. HP=0 само собою не означає смерть.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-dead-поведінка"></a>
### Поведінка

- Читає локальну модель: не відкриває target, не вимагає status, не змінює прапор і не відправляє пакет. Знищений об'єкт вважається відсутнім ще до видалення запису зі словника.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.

<a name="entry-api-uo-dead-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-dead-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Dead();
UO.Print("Dead: " + Convert.ToString(result));
```

<a name="entry-api-uo-dead-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки читають self. active зберігає результат один раз; true і false задають дві гілки. Print лише виводить приклад повідомлення.

```csharp
var active = UO.Dead();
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

<a name="entry-api-uo-dead-2-вибраний-обєкт-та-повна-функція-readstate--функція-сценарію"></a>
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
    return UO.Dead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dead-3-помітити-зміну-за-півсекунди---клас-сценарію"></a>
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
        var before = UO.Dead();
        await Delay(500);
        var after = UO.Dead();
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
<a name="entry-api-uo-dead-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-dead-uodead--uodead"></a>
#### `UO.Dead()` — `UO.Dead()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](Runtime-Helpers-0#helper-073c12548d615b55).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```

<a name="entry-api-uo-dead-uodeadid--uodeadany"></a>
#### `UO.Dead(id)` — `UO.Dead(Any)`

**Параметри:** `id` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](Runtime-Helpers-F#helper-fdb6ac45845269ee).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](Runtime-Helpers-0#helper-073c12548d615b55): `Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Dead(InjectionValue id)

        {

            int serial = GetObject(id);

            if (serial == bridge.Self)

                return Dead();

            return serial > 0 ? bridge.IsDead(serial) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deletefindlist"></a>

[Українська](UO-Commands-05#entry-api-uo-deletefindlist) · [Русский](RU-UO-Commands-05#entry-api-uo-deletefindlist) · [English](EN-UO-Commands-04#entry-api-uo-deletefindlist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deletefindlist) · [Français](FR-UO-Commands-05#entry-api-uo-deletefindlist) · [Italiano](IT-UO-Commands-05#entry-api-uo-deletefindlist) · [Español](ES-UO-Commands-05#entry-api-uo-deletefindlist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deletefindlist) · [日本語](JA-UO-Commands-05#entry-api-uo-deletefindlist) · [한국어](KO-UO-Commands-05#entry-api-uo-deletefindlist)

<a name="entry-api-uo-deletefindlist-uodeletefindlist"></a>
## UO.DeleteFindList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-deletefindlist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.DeleteFindList(object? list);
void UO.DeleteFindList(object? list, object? @type);
void UO.DeleteFindList(object? list, object? @type, object? color);
```

Видаляє всі визначення, що збігаються із зазначеним префіксом list, list/type або list/type/color. Дозволяє усунути один вид предметів або конкретний hue, зберігши інші правила набору.

<a name="entry-api-uo-deletefindlist-параметри"></a>
### Параметри

- `list` - Ім'я набору правил, наприклад "loot". Передавайте рядок без |: цей знак використовується всередині запису як роздільник. Реєстр імені не враховується. Це не serial контейнер та не масив знайдених предметів.
- `type` — Graphic/type предмета або body mobile, а не його serial. Зазвичай int 0..65535, включаючи 0x0EED; -1 або 0xFFFF означають будь-який type при пошуку. Вказуйте значення на запис. Декілька типів додаються окремими дзвінками. Для видалення порівнюється текст поля; пропуск видаляє всі записи імені.
- `color` — Hue предмета/тіла, не RGB. int 0..65535; 0 - звичайний hue 0, -1 або 0xFFFF - будь-який. У AddFindList пропуск color означає будь-який hue при пошуку. Для видалення це буквальне поле, не wildcard: -1 видаляє тільки записи з явно збереженим -1. Пропускання color видаляє всі записи list/type незалежно від hue.

<a name="entry-api-uo-deletefindlist-повернене-значення"></a>
### Повернене значення

void: значення, що повертається, немає. Не привласнюйте виклик змінною та не перевіряйте його на true/1. Стан визначень можна вивести UO.InfoFindList(); сам пошук запускається окремо через UO.FindList().

<a name="entry-api-uo-deletefindlist-поведінка"></a>
### Поведінка

- Визначення перебувають у стані даного скриптового runtime. Самостійний інший runtime має свій набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал "0x0EED" зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.
- DeleteFindList(list,type,-1) не видаляє двопараметричний запис AddFindList(list,type): вона не має третього поля. Дублікати, що збіглися, видаляються всі; неіснуючий збіг нічого не змінює.

<a name="entry-api-uo-deletefindlist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-deletefindlist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="entry-api-uo-deletefindlist-1-виключити-всі-забарвлення-одного-типу--прямий-скрипт"></a>
#### 1. Виключити всі забарвлення одного типу – прямий скрипт

**Параметри та порядок виконання:**

- Два аргументи видаляють обидві записи золота: і будь-який hue, і hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-deletefindlist-2-прибрати-лише-один-hue---функція-сценарію"></a>
#### 2. Прибрати лише один hue - функція сценарію

**Параметри та порядок виконання:**

- Три аргументи: кольори, graphic золото, конкретний hue. Залишається тільки hue 0. В інших наборах такий graphic не видаляється.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="entry-api-uo-deletefindlist-3-видалити-набір-і-створити-заміну--клас-сценарію"></a>
#### 3. Видалити набір і створити заміну — клас сценарію

**Параметри та порядок виконання:**

- Один аргумент видаляє всі записи old. Якщо правила задаються рядком "0x0190", видаляйте тим же рядком або видаліть набір по імені.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deletefindlist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist--uodeletefindlistany"></a>
#### `UO.DeleteFindList(list)` — `UO.DeleteFindList(Any)`

**Параметри:** `list` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist-type--uodeletefindlistanyany"></a>
#### `UO.DeleteFindList(list, type)` — `UO.DeleteFindList(Any,Any)`

**Параметри:** `list` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist-type-color--uodeletefindlistanyanyany"></a>
#### `UO.DeleteFindList(list, type, color)` — `UO.DeleteFindList(Any,Any,Any)`

**Параметри:** `list` (Any), `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


