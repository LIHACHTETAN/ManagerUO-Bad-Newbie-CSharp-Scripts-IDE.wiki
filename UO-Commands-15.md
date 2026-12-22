# Команди UO 15

<a name="entry-api-uo-getping"></a>

[Українська](UO-Commands-15#entry-api-uo-getping) · [Русский](RU-UO-Commands-15#entry-api-uo-getping) · [English](EN-UO-Commands-11#entry-api-uo-getping) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getping) · [Français](FR-UO-Commands-13#entry-api-uo-getping) · [Italiano](IT-UO-Commands-12#entry-api-uo-getping) · [Español](ES-UO-Commands-12#entry-api-uo-getping) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getping) · [日本語](JA-UO-Commands-13#entry-api-uo-getping) · [한국어](KO-UO-Commands-13#entry-api-uo-getping)

<a name="entry-api-uo-getping-uogetping"></a>
## UO.GetPing

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getping-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetPing();
int UO.GetPing(object? timeout);
```

Читає затримку відповіді сервера. Без аргументу використовує останній вимір; з тайм-аутом запитує свіжу відповідь.

<a name="entry-api-uo-getping-параметри"></a>
### Параметри

- `timeout` - timeout / timeoutMS - час очікування однієї спроби в мілісекундах, перетворюється на int. Негативне значення обмежується нулем. При 0 запит може бути надісланий, але очікування відповіді немає; це не безкінечний тайм-аут.

<a name="entry-api-uo-getping-повернене-значення"></a>
### Повернене значення

int, мілісекунди. Значення >= 0 — вимір; 0 мс теж допустимі. -1 — виміру немає: для форми з аргументом запит не виконано або відповідь не отримано вчасно. Це НЕ bool; не можна вважати 0 невдачею, а -1 успіхом.

<a name="entry-api-uo-getping-поведінка"></a>
### Поведінка

- GetPing() нічого не відправляє і негайно читає останнє ServerPing. Старе значення саме собою не доводить, що зв'язок зараз справний. Це останній серверний echo-вимір, а не згладжений/резервний TCP ping індикатора і не ICMP Ping(host). GetPing(timeout) чекає нову відповідь і потім читає останній серверний вимір.
- Очікування затримує скрипт, що викликає, а не підтверджує ігрову дію. Команда не перепідключається та не змінює налаштування мережі. Сервер може не відповідати на echo: невдача сама по собі не доводить розриву зв'язку. Термін залежить також від планування потоків; не викликайте активної перевірки на кожному кадрі. Зупинка скрипта перериває очікування.
- [UO.GetPing](UO-Commands-15#entry-api-uo-getping) · [UO.CheckLag](UO-Commands-04#entry-api-uo-checklag) · [UO.IsOnline](UO-Commands-20#entry-api-uo-isonline)

<a name="entry-api-uo-getping-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getping-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetPing();
UO.Print("GetPing: " + Convert.ToString(result));
```

<a name="entry-api-uo-getping-1-getping---1---прямий-скрипт"></a>
#### 1. GetPing - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Читання кешу без нового запиту. Приклад вибирає 50 або 200 мс очікування самого скрипта при порозі 250 мс. Невідомий вимір обробляється окремо. Ці числа – приклад налаштування, не універсальне обмеження сервера.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getping-2-getping--2--функція-сценарію"></a>
#### 2. GetPing — 2 — функція сценарію

**Параметри та порядок виконання:**

- 1000 - максимум очікування свіжої відповіді в мілісекундах. При -1 процедура закінчується. При успішному вимірі запитується Hiding; відповідь echo не доводить успішного застосування навички.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getping-3-getping---3---клас-сценарію"></a>
#### 3. GetPing - 3 - клас сценарію

**Параметри та порядок виконання:**

- MeanPing(samples, timeoutMs) показана повністю: 3 спроби по 500 мс; невдалі виміри виключаються із середнього. За відсутності успішних повертається - 1. samples обмежено 1–10; UO.Wait(100) між спробами зменшує частоту запитів.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getping-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getping-uogetping--uogetping"></a>
#### `UO.GetPing()` — `UO.GetPing()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](Runtime-Helpers-3#helper-3bb5c75fbeec5653).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](Runtime-Helpers-7#helper-7899f3921eaa1062): `bridge.GetPing()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```

<a name="entry-api-uo-getping-uogetpingtimeout--uogetpingany"></a>
#### `UO.GetPing(timeout)` — `UO.GetPing(Any)`

**Параметри:** `timeout` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](Runtime-Helpers-D#helper-d7cf481b45ce31a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getplayerstatustext"></a>

[Українська](UO-Commands-15#entry-api-uo-getplayerstatustext) · [Русский](RU-UO-Commands-15#entry-api-uo-getplayerstatustext) · [English](EN-UO-Commands-11#entry-api-uo-getplayerstatustext) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getplayerstatustext) · [Français](FR-UO-Commands-13#entry-api-uo-getplayerstatustext) · [Italiano](IT-UO-Commands-12#entry-api-uo-getplayerstatustext) · [Español](ES-UO-Commands-12#entry-api-uo-getplayerstatustext) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getplayerstatustext) · [日本語](JA-UO-Commands-13#entry-api-uo-getplayerstatustext) · [한국어](KO-UO-Commands-13#entry-api-uo-getplayerstatustext)

<a name="entry-api-uo-getplayerstatustext-uogetplayerstatustext"></a>
## UO.GetPlayerStatusText

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getplayerstatustext-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetPlayerStatusText(object? objID);
```

Формує короткий текст імені та здоров'я об'єкта.

<a name="entry-api-uo-getplayerstatustext-параметри"></a>
### Параметри

- `objID` — Serial/ID конкретного об'єкта: int, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type.

<a name="entry-api-uo-getplayerstatustext-повернене-значення"></a>
### Повернене значення

string у форматі "імя HP/MaxHP". Наприклад "Raven 75/100". Для невідомого об'єкта зазвичай " 0/0" з початковим пробілом. Це текст, а не структура, bool чи відкритий статус-гамп.

<a name="entry-api-uo-getplayerstatustext-поведінка"></a>
### Поведінка

- Читаються GetName/GetHP/GetMaxHP без запиту на оновлення. Не розбирайте текст за пробілом для отримання ID або HP: ім'я може містити пробіли, використовуйте для чисел окремі getter-команди.

<a name="entry-api-uo-getplayerstatustext-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getplayerstatustext-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetPlayerStatusText("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getplayerstatustext-1-показати-своє-здоровя--прямий-скрипт"></a>
#### 1. Показати своє здоров'я – прямий скрипт

**Параметри та порядок виконання:**

- ObjID = self - поточний персонаж.
- Print показує готовий текст у журналі.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

<a name="entry-api-uo-getplayerstatustext-2-перевірити-ціль-перед-показом--функція-сценарію"></a>
#### 2. Перевірити ціль перед показом – функція сценарію

**Параметри та порядок виконання:**

- ObjID=serial останньої мети.
- Exists запобігає виведенню невідомого об’єкта, наприклад 0/0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getplayerstatustext-3-зберегти-два-знімки--клас-сценарію"></a>
#### 3. Зберегти два знімки – клас сценарію

**Параметри та порядок виконання:**

- 500 — мілісекунди між читаннями.
- Порівнюється текст імені/HP, а не всі характеристики персонажа.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getplayerstatustext-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getplayerstatustext-uogetplayerstatustextobjid--uogetplayerstatustextany"></a>
#### `UO.GetPlayerStatusText(objID)` — `UO.GetPlayerStatusText(Any)`

**Параметри:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-423bfec096c42647).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpoisonresist"></a>

[Українська](UO-Commands-15#entry-api-uo-getpoisonresist) · [Русский](RU-UO-Commands-15#entry-api-uo-getpoisonresist) · [English](EN-UO-Commands-11#entry-api-uo-getpoisonresist) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpoisonresist) · [Français](FR-UO-Commands-13#entry-api-uo-getpoisonresist) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpoisonresist) · [Español](ES-UO-Commands-12#entry-api-uo-getpoisonresist) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpoisonresist) · [日本語](JA-UO-Commands-13#entry-api-uo-getpoisonresist) · [한국어](KO-UO-Commands-13#entry-api-uo-getpoisonresist)

<a name="entry-api-uo-getpoisonresist-uogetpoisonresist"></a>
## UO.GetPoisonResist

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getpoisonresist-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetPoisonResist();
```

Читає поле опору поточного персонажа: отрута.

<a name="entry-api-uo-getpoisonresist-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getpoisonresist-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-getpoisonresist-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. PoisonResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- Стихійні поля приходять у розширеному CharacterStatus (0x11), type >= 4. Сама команда не перевіряє епоху сервера. Компактний/старий статус без цих полів залишає попередній кеш; у нового Player вихідно 0. Опір отрути не є прапор Poisoned; це також не навик Resisting Spells.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getpoisonresist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getpoisonresist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetPoisonResist();
UO.Print("GetPoisonResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getpoisonresist-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.GetPoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getpoisonresist-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPoisonResist();
    await Delay(500);
    var after = UO.GetPoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getpoisonresist-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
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

        var value = UO.GetPoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpoisonresist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getpoisonresist-uogetpoisonresist--uogetpoisonresist"></a>
#### `UO.GetPoisonResist()` — `UO.GetPoisonResist()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`](Runtime-Helpers-4#helper-4d4178d005117dde).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpoisoned"></a>

[Українська](UO-Commands-15#entry-api-uo-getpoisoned) · [Русский](RU-UO-Commands-15#entry-api-uo-getpoisoned) · [English](EN-UO-Commands-11#entry-api-uo-getpoisoned) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpoisoned) · [Français](FR-UO-Commands-13#entry-api-uo-getpoisoned) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpoisoned) · [Español](ES-UO-Commands-12#entry-api-uo-getpoisoned) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpoisoned) · [日本語](JA-UO-Commands-13#entry-api-uo-getpoisoned) · [한국어](KO-UO-Commands-13#entry-api-uo-getpoisoned)

<a name="entry-api-uo-getpoisoned-uogetpoisoned"></a>
## UO.GetPoisoned

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getpoisoned-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetPoisoned();
int UO.GetPoisoned(object? value);
```

Перевіряє отруєння персонажа.

<a name="entry-api-uo-getpoisoned-параметри"></a>
### Параметри

- `value` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-getpoisoned-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана), 0 (умова не виконано). Це числовий прапор: в C# перевіряйте result != 0 або result == 0. Пряме порівняння int з true/false та if (result) неприпустимо. "1" - "mobile" має "IsPoisoned", "0" - прапора немає або "mobile" немає. Ступінь отрути і час, що залишився, не повертаються.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-getpoisoned-поведінка"></a>
### Поведінка

- Читає локальну модель: не відкриває target, не вимагає status, не змінює прапор і не відправляє пакет. Знищений об'єкт вважається відсутнім ще до видалення запису зі словника.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Для Poisoned/Flying враховується версія протоколу: до 7.0.0.0 біт 0x04 означає отруту; починаючи з 7.0.0.0 він означає політ, а отрута зберігається окремо. Політ не обчислюється із Z.

<a name="entry-api-uo-getpoisoned-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getpoisoned-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetPoisoned();
UO.Print("GetPoisoned: " + Convert.ToString(result));
```

<a name="entry-api-uo-getpoisoned-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки читають self. active зберігає результат один раз; true і false задають дві гілки. Print лише виводить приклад повідомлення.

```csharp
var active = UO.GetPoisoned();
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

<a name="entry-api-uo-getpoisoned-2-вибраний-обєкт-та-повна-функція-readstate--функція-сценарію"></a>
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
    return UO.GetPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpoisoned-3-помітити-зміну-за-півсекунди---клас-сценарію"></a>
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
        var before = UO.GetPoisoned();
        await Delay(500);
        var after = UO.GetPoisoned();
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
<a name="entry-api-uo-getpoisoned-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getpoisoned-uogetpoisoned--uogetpoisoned"></a>
#### `UO.GetPoisoned()` — `UO.GetPoisoned()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`](Runtime-Helpers-D#helper-d5cdfc18df78e077).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-5#helper-5da24316ddecfc1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getpoisoned-uogetpoisonedvalue--uogetpoisonedany"></a>
#### `UO.GetPoisoned(value)` — `UO.GetPoisoned(Any)`

**Параметри:** `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`](Runtime-Helpers-D#helper-d5cdfc18df78e077).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-2#helper-2d0fa617d0df9666).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getprice"></a>

[Українська](UO-Commands-15#entry-api-uo-getprice) · [Русский](RU-UO-Commands-15#entry-api-uo-getprice) · [English](EN-UO-Commands-11#entry-api-uo-getprice) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getprice) · [Français](FR-UO-Commands-13#entry-api-uo-getprice) · [Italiano](IT-UO-Commands-12#entry-api-uo-getprice) · [Español](ES-UO-Commands-12#entry-api-uo-getprice) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getprice) · [日本語](JA-UO-Commands-13#entry-api-uo-getprice) · [한국어](KO-UO-Commands-13#entry-api-uo-getprice)

<a name="entry-api-uo-getprice-uogetprice"></a>
## UO.GetPrice

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getprice-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetPrice(object? objID);
```

Читає відому клієнту Item.Price для serial предмета.

<a name="entry-api-uo-getprice-параметри"></a>
### Параметри

- `objID` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

<a name="entry-api-uo-getprice-повернене-значення"></a>
### Повернене значення

int - unchecked-перетворення uint Item.Price в int. Відсутній предмет дає 0; ціни вище 2147483647 відображаються як негативний int.

<a name="entry-api-uo-getprice-поведінка"></a>
### Поведінка

- Команда не просить пропозицію вендора. Значення залежить від раніше отриманих клієнтом даних. Нуль може означати невідому/нульову ціну чи відсутність предмета; Щоб перевірити об'єкт, використовуйте Exists.

<a name="entry-api-uo-getprice-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getprice-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getprice-1-ціна-обраного-предмета--прямий-скрипт"></a>
#### 1. Ціна обраного предмета – прямий скрипт

**Параметри та порядок виконання:**

- Результат є кешованим Item.Price.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getprice-2-нульовий-serial---функція-сценарію"></a>
#### 2. Нульовий serial - функція сценарію

**Параметри та порядок виконання:**

- Відсутній предмет дає 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="entry-api-uo-getprice-3-знімок-ціни--клас-сценарію"></a>
#### 3. Знімок ціни – клас сценарію

**Параметри та порядок виконання:**

- Тільки новий виклик перечитує модель; пауза сама не просить ціни.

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getprice-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**Параметри:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e2ce8e4784b7520d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](Runtime-Helpers-E#helper-e858867fe568fe87): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getprofile"></a>

[Українська](UO-Commands-15#entry-api-uo-getprofile) · [Русский](RU-UO-Commands-15#entry-api-uo-getprofile) · [English](EN-UO-Commands-12#entry-api-uo-getprofile) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getprofile) · [Français](FR-UO-Commands-13#entry-api-uo-getprofile) · [Italiano](IT-UO-Commands-12#entry-api-uo-getprofile) · [Español](ES-UO-Commands-12#entry-api-uo-getprofile) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getprofile) · [日本語](JA-UO-Commands-13#entry-api-uo-getprofile) · [한국어](KO-UO-Commands-13#entry-api-uo-getprofile)

<a name="entry-api-uo-getprofile-uogetprofile"></a>
## UO.GetProfile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getprofile-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetProfile(object? serial);
```

Читає публічний опис персонажа, який сервер надсилає вікна Profile. Корисно для читання нотаток або пошуку тексту в описі вибраного персонажа. Це не налаштування профілю менеджера.

<a name="entry-api-uo-getprofile-параметри"></a>
### Параметри

- `serial` — serial персонажа: число, рядок з ID 0x… або селектор об’єкта, наприклад "self" чи "lasttarget". Це не тип тіла, не ім’я файлу й не профіль менеджера.

<a name="entry-api-uo-getprofile-повернене-значення"></a>
### Повернене значення

string - текст основного опису, без заголовка та підпису. Порожній опис є законним; порожній результат також можливий за відсутності відповіді за 3 секунди. Це не true/false. Запит надсилається при кожному виклику; якщо опис вже збережено в сеансі, він повертається відразу, включаючи чернетку відкритого вікна. Це не гарантія свіжої відповіді сервера.

<a name="entry-api-uo-getprofile-поведінка"></a>
### Поведінка

- Опис та його чернетка належать сеансу. Закриття вікна гри зберігає їх без публікації, відкриття відновлює вікно Profile. Явне закриття власного Profile відправляє змінений текст один раз; чужий текст не вирушає. Нова відповідь сервера замінює старі дані, розрив їх з'єднання очищає. GetProfile сам нічого не редагує.

<a name="entry-api-uo-getprofile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getprofile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="entry-api-uo-getprofile-1-пряме-застосування--прямий-скрипт"></a>
#### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- "self" - опис свого персонажа; не конфігурація облікового запису. Відображається текст, отриманий від сервера або вже збережений у сеансі.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getprofile-2-ігрова-умова--функція-сценарію"></a>
#### 2. Ігрова умова – функція сценарію

**Параметри та порядок виконання:**

- Потрібен існуючий lasttarget. FindText шукає регістрозалежне слово "Healer" у довільному тексті. При збігу AddObject зберігає вибраний serial під ім'ям healerNote. Це нотатка користувача, не доказ професії NPC.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-getprofile-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Вся функція HasPublicNote наведена нижче. Перевіряє існування об'єкта та підрядок, повертає true/false. "Guild" - демонстраційний текст; пуста відповідь не підтверджує відсутність такого запису на сервері.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getprofile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getprofile-uogetprofileserial--uogetprofileany"></a>
#### `UO.GetProfile(serial)` — `UO.GetProfile(Any)`

**Параметри:** `serial` (Any)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](Runtime-Helpers-B#helper-b2188aa159bbcf8f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](Runtime-Helpers-5#helper-5990082e102ee666): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getquantity"></a>

[Українська](UO-Commands-15#entry-api-uo-getquantity) · [Русский](RU-UO-Commands-15#entry-api-uo-getquantity) · [English](EN-UO-Commands-12#entry-api-uo-getquantity) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getquantity) · [Français](FR-UO-Commands-13#entry-api-uo-getquantity) · [Italiano](IT-UO-Commands-12#entry-api-uo-getquantity) · [Español](ES-UO-Commands-12#entry-api-uo-getquantity) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getquantity) · [日本語](JA-UO-Commands-13#entry-api-uo-getquantity) · [한국어](KO-UO-Commands-13#entry-api-uo-getquantity)

<a name="entry-api-uo-getquantity-uogetquantity"></a>
## UO.GetQuantity

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getquantity-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetQuantity(object? id);
```

Читає кількість одиниць у одному стеку предмета.

<a name="entry-api-uo-getquantity-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self. Для цієї команди id обов'язковий.

<a name="entry-api-uo-getquantity-повернене-значення"></a>
### Повернене значення

int – поле Amount конкретного предмета. Стек із 1000 одиниць зазвичай повертає 1000; одиночний предмет - 1. Для невідомого serial і персонажа повертається 0. Це не число дочірніх предметів скрині і не ліміт елементів команди MassMove.

<a name="entry-api-uo-getquantity-поведінка"></a>
### Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

<a name="entry-api-uo-getquantity-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getquantity-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetQuantity("lastobject");
UO.Print("GetQuantity: " + Convert.ToString(result));
```

<a name="entry-api-uo-getquantity-1-подивитися-розмір-знайденої-стопки---прямий-скрипт"></a>
#### 1. Подивитися розмір знайденої стопки - прямий скрипт

**Параметри та порядок виконання:**

- FindType шукає type золота будь-якого кольору в рюкзаку.
- gold містить один serial, тому amount відноситься тільки до одного знайденого стосу.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold != ""))
{
    var amount = UO.GetQuantity(gold);
    UO.Print("Units in this stack: " + Convert.ToString(amount));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getquantity-2-перевірити-мінімальну-кількість--функція-сценарію"></a>
#### 2. Перевірити мінімальну кількість – функція сценарію

**Параметри та порядок виконання:**

- id=sample - останній використаний предмет.
- 50 означає одиниці в даному стеку. Тут не підраховуються 50 окремих items.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        if (Truth(UO.GetQuantity(sample) >= 50))
        {
            UO.Print("At least 50 units in this item");
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getquantity-3-відрізнити-кількість-стопок-від-одиниць--клас-сценарію"></a>
#### 3. Відрізнити кількість стопок від одиниць – клас сценарію

**Параметри та порядок виконання:**

- FindCount відноситься до результатів останнього пошуку; GetQuantity - до одного serial.
- Числа можуть відрізнятися. MassMove quantity обмежує цілі items, включаючи стоси.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        var stacks = UO.FindCount();
        if (Truth(item != ""))
        {
            var units = UO.GetQuantity(item);
            UO.Print("Matching items: " + Convert.ToString(stacks));
            UO.Print("Units in selected item: " + Convert.ToString(units));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getquantity-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getquantity-uogetquantityid--uogetquantityany"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(Any)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-58cc05a6e2682fcf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

<a name="entry-api-uo-getquantity-uogetquantityid--uogetquantityinteger"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(Integer)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](Runtime-Helpers-D#helper-db36dc7962fed657).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

<a name="entry-api-uo-getquantity-uogetquantityid--uogetquantitystring"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(String)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](Runtime-Helpers-0#helper-0218717cf47a5805).
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](Runtime-Helpers-D#helper-db36dc7962fed657): `GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getquestarrow"></a>

[Українська](UO-Commands-15#entry-api-uo-getquestarrow) · [Русский](RU-UO-Commands-15#entry-api-uo-getquestarrow) · [English](EN-UO-Commands-12#entry-api-uo-getquestarrow) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getquestarrow) · [Français](FR-UO-Commands-13#entry-api-uo-getquestarrow) · [Italiano](IT-UO-Commands-12#entry-api-uo-getquestarrow) · [Español](ES-UO-Commands-12#entry-api-uo-getquestarrow) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getquestarrow) · [日本語](JA-UO-Commands-13#entry-api-uo-getquestarrow) · [한국어](KO-UO-Commands-13#entry-api-uo-getquestarrow)

<a name="entry-api-uo-getquestarrow-uogetquestarrow"></a>
## UO.GetQuestArrow

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getquestarrow-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? point);
```

Читає положення серверної стрілки завдання. Дозволяє скрипту дізнатися, куди вказує стрілка, отримана від сервера; команду Track вона не читає.

<a name="entry-api-uo-getquestarrow-параметри"></a>
### Параметри

- `point` — Застарілий необов'язковий заповнювач. Форма UO.GetQuestArrow(point) залишена для сумісності; аргумент не читається та не змінюється. Використовуйте UO.GetQuestArrow() та його масив, що повертається.

<a name="entry-api-uo-getquestarrow-повернене-значення"></a>
### Повернене значення

Array [exists, x, y], рівно три цілих числа. [0] - 1 (true), якщо є серверна стрілка, інакше 0 (false); [1] - X, [2] - Y. Без стрілки [0, 0, 0]. Тільки поле [0] є логічною ознакою; весь масив не bool. Якщо стрілок кілька, читається перша збережена, вибору ID немає.

<a name="entry-api-uo-getquestarrow-поведінка"></a>
### Поведінка

- Серверні та локальні стрілки зберігаються окремо. Track(0) не видаляє серверну стрілку. Без графіки маркер зберігається та з'являється під час відкриття вікна. Закриття вікна не видаляє маркери; розрив з'єднання очищає їх. Сервер може перемістити або усунути свою стрілку. Координати не доводять, що ціль досяжна.
- Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.
- Застарілий необов'язковий заповнювач. Форма UO.GetQuestArrow(point) залишена для сумісності; аргумент не читається та не змінюється. Використовуйте UO.GetQuestArrow() та його масив, що повертається.

<a name="entry-api-uo-getquestarrow-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getquestarrow-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetQuestArrow();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getquestarrow-1-пряме-застосування--прямий-скрипт"></a>
#### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- Спочатку перевіряється [0]; потім [1]/[2] можна читати як X/Y. Не передавайте весь масив як serial або bool.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getquestarrow-2-ігрова-умова--функція-сценарію"></a>
#### 2. Ігрова умова – функція сценарію

**Параметри та порядок виконання:**

- Копіює координати серверної стрілки у локальний маркер Track. Це не рух. Якщо сервер пізніше перемістить стрілку, локальна залишиться на колишній точці.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getquestarrow-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- ArrowDistance повертає дистанцію UO.GetDistance(x,y) до серверної точки або −1, якщо стрілки немає. При відстані до двох клітин забирається лише локальний Track, серверна стрілка залишається.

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
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getquestarrow-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getquestarrow-uogetquestarrow--uogetquestarrow"></a>
#### `UO.GetQuestArrow()` — `UO.GetQuestArrow()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Array`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<a name="entry-api-uo-getquestarrow-uogetquestarrowpoint--uogetquestarrowany"></a>
#### `UO.GetQuestArrow(point)` — `UO.GetQuestArrow(Any)`

**Параметри:** `point` (Any)

**Результат:** `dynamic` / `Array`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getrace"></a>

[Українська](UO-Commands-15#entry-api-uo-getrace) · [Русский](RU-UO-Commands-15#entry-api-uo-getrace) · [English](EN-UO-Commands-12#entry-api-uo-getrace) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getrace) · [Français](FR-UO-Commands-13#entry-api-uo-getrace) · [Italiano](IT-UO-Commands-12#entry-api-uo-getrace) · [Español](ES-UO-Commands-12#entry-api-uo-getrace) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getrace) · [日本語](JA-UO-Commands-14#entry-api-uo-getrace) · [한국어](KO-UO-Commands-13#entry-api-uo-getrace)

<a name="entry-api-uo-getrace-uogetrace"></a>
## UO.GetRace

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getrace-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetRace();
```

Читає расу персонажа із моделі клієнта.

<a name="entry-api-uo-getrace-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getrace-повернене-значення"></a>
### Повернене значення

int — 1=human, 2=elf, 3=gargoyle за моделлю клієнта. 0 означає відсутність завантаженого персонажа. Це не body/graphic та не serial.

<a name="entry-api-uo-getrace-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getrace-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getrace-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(result));
```

<a name="entry-api-uo-getrace-1-вивести-поточне-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести поточне значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів відноситься до self. Раса персонажа зберігається у значенні.
- Convert.ToString перетворює число для виведення і не змінює значення результату.

```csharp
var value = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(value));
```

<a name="entry-api-uo-getrace-2-використовувати-значення-у-прикладній-перевірці--функція-сценарію"></a>
#### 2. Використовувати значення у прикладній перевірці – функція сценарію

**Параметри та порядок виконання:**

- Значення читається одного разу без аргументів. Расу персонажа використовують у показаному розрахунку чи умови.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetRace();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getrace-3-спостерігати-зміну-за-одну-секунду--клас-сценарію"></a>
#### 3. Спостерігати зміну за одну секунду – клас сценарію

**Параметри та порядок виконання:**

- Обидва дзвінки без аргументу читають своє поточне значення. UO.Wait(1000) дає паузу в мілісекундах між знімками.
- Порівнюється зміна: расу персонажа. Приклад нічого не змінює у світі і не чекає нескінченно. Події всередині цієї секунди можуть бути пропущені.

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
        var before = UO.GetRace();
        await Delay(1000);
        var after = UO.GetRace();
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
<a name="entry-api-uo-getrace-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getrace-uogetrace--uogetrace"></a>
#### `UO.GetRace()` — `UO.GetRace()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetRace]`](Runtime-Helpers-0#helper-022aa6993b293706).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Race
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresist"></a>

[Українська](UO-Commands-15#entry-api-uo-getresist) · [Русский](RU-UO-Commands-15#entry-api-uo-getresist) · [English](EN-UO-Commands-12#entry-api-uo-getresist) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getresist) · [Français](FR-UO-Commands-13#entry-api-uo-getresist) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresist) · [Español](ES-UO-Commands-12#entry-api-uo-getresist) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresist) · [日本語](JA-UO-Commands-14#entry-api-uo-getresist) · [한국어](KO-UO-Commands-13#entry-api-uo-getresist)

<a name="entry-api-uo-getresist-uogetresist"></a>
## UO.GetResist

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getresist-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetResist(object? resistance);
```

Читає один опір свого персонажа за числовим або рядковим селектором.

<a name="entry-api-uo-getresist-параметри"></a>
### Параметри

- `resistance` - Resistance обов'язковий. Числа: 0=physical, 1=fire, 2=cold, 3=poison, 4=energy. Рядки: physical/phys/armor, fire, cold, poison, energy. Регістр та крайні прогалини ігноруються. Немає serial, type, hue, прицілу чи другого аргументу.

<a name="entry-api-uo-getresist-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-getresist-поведінка"></a>
### Поведінка

- GetResistance спочатку розрізняє тип значення: рядки "1" та "0" - невідомі імена, дають 0 і не є числовими селекторами. Нестроковий double відкидає дріб до нуля: 1.9 -> fire, -0.9 -> physical. true=1 вибирає fire, false=0 — physical; Array/null також перетворюються на 0. Використовуйте явне ціле чи допустиме ім'я. Імена AddObject не дозволяються.
- GetResistance вибирає одно поле bridge. Невідомі числа/імена дають int 0 без читання поля. Команда не знімає п'ять значень атомарно та не змінює опору.
- PhysicalResistance - серверне поле броні/статусу: класичний сервер може передавати рейтинг броні, а правила з опорами - фізичний опір. API не переводить одне в інше і не обчислює відсоток зниження шкоди. Armor та фізичні псевдоніми читають одне поле.
- Стихійні поля приходять у розширеному CharacterStatus (0x11), type >= 4. Сама команда не перевіряє епоху сервера. Компактний/старий статус без цих полів залишає попередній кеш; у нового Player вихідно 0. Опір отрути не є прапор Poisoned; це також не навик Resisting Spells.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Invoke читає на ігровому потоці з можливістю скасувати очікування на скрипт. Чи не запитує status, не відкриває target, не посилає пакет, не змінює характеристику і не додає затримку.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.

<a name="entry-api-uo-getresist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getresist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetResist("fire");
UO.Print("GetResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresist-1-вибрати-на-імя-з-різним-регістром--прямий-скрипт"></a>
#### 1. Вибрати на ім'я з різним регістром — прямий скрипт

**Параметри та порядок виконання:**

- resistance=" FiRe " вибирає вогонь після видалення крайніх прогалин і без урахування регістру. value залишається знаковим числом; приціл не з'являється.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresist-2-порівняти-числовий-та-рядковий-селектори---функція-сценарію"></a>
#### 2. Порівняти числовий та рядковий селектори - функція сценарію

**Параметри та порядок виконання:**

- 2 вибирає холод; "poison" - отрута. Це селектори, не serial. Порівняння двох знімків повертає bool; опір отрути не каже, чи отруєний персонаж.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getresist-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
#### 3. Повна функція перевірки мінімального опору – клас сценарію

**Параметри та порядок виконання:**

- minimum = 50 - приклад вимоги, не межа клієнта. ResistanceAtLeast відкидає відсутній Player, читає одне значення і повертає bool: true або false за умовою value >= minimum. Сам опір не bool. Функцію повністю оголошено нижче.
- selector передається з функції в GetResist без змін; приклад використовує "fire". Функція перевіряє наявність Player, але не валідує довільний селектор та не підтверджує свіжість статусу. Використовуйте селектор зі списку.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresist-uogetresistresistance--uogetresistany"></a>
#### `UO.GetResist(resistance)` — `UO.GetResist(Any)`

**Параметри:** `resistance` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetResistance`](Runtime-Helpers-5#helper-500232323ccbf448).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(resistance)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private int GetResistance(InjectionValue resistance)

        {

            if (resistance.Kind != InjectionValueKind.String)

            {

                switch (NumberConversions.ToInt(resistance))

                {

                    case 0: return bridge.Armor;

                    case 1: return bridge.FireResistance;

                    case 2: return bridge.ColdResistance;

                    case 3: return bridge.PoisonResistance;

                    case 4: return bridge.EnergyResistance;

                    default: return 0;

                }

            }



            switch ((resistance.String ?? string.Empty).Trim().ToLowerInvariant())

            {

                case "physical":

                case "phys":

                case "armor": return bridge.Armor;

                case "fire": return bridge.FireResistance;

                case "cold": return bridge.ColdResistance;

                case "poison": return bridge.PoisonResistance;

                case "energy": return bridge.EnergyResistance;

                default: return 0;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresistcold"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistcold) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistcold) · [English](EN-UO-Commands-12#entry-api-uo-getresistcold) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistcold) · [Français](FR-UO-Commands-13#entry-api-uo-getresistcold) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresistcold) · [Español](ES-UO-Commands-12#entry-api-uo-getresistcold) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistcold) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistcold) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistcold)

<a name="entry-api-uo-getresistcold-uogetresistcold"></a>
## UO.GetResistCold

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getresistcold-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetResistCold();
```

Читає поле опору поточного персонажа: мороз.

<a name="entry-api-uo-getresistcold-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getresistcold-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-getresistcold-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. ColdResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- Стихійні поля приходять у розширеному CharacterStatus (0x11), type >= 4. Сама команда не перевіряє епоху сервера. Компактний/старий статус без цих полів залишає попередній кеш; у нового Player вихідно 0. Опір отрути не є прапор Poisoned; це також не навик Resisting Spells.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresistcold-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getresistcold-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetResistCold();
UO.Print("GetResistCold: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistcold-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.GetResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistcold-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistCold();
    await Delay(500);
    var after = UO.GetResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistcold-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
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

        var value = UO.GetResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistcold-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresistcold-uogetresistcold--uogetresistcold"></a>
#### `UO.GetResistCold()` — `UO.GetResistCold()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistCold]`](Runtime-Helpers-5#helper-58f32763fb5d5e3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresistenergy"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistenergy) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistenergy) · [English](EN-UO-Commands-12#entry-api-uo-getresistenergy) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistenergy) · [Français](FR-UO-Commands-13#entry-api-uo-getresistenergy) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresistenergy) · [Español](ES-UO-Commands-13#entry-api-uo-getresistenergy) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistenergy) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistenergy) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistenergy)

<a name="entry-api-uo-getresistenergy-uogetresistenergy"></a>
## UO.GetResistEnergy

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getresistenergy-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetResistEnergy();
```

Читає поле опору нинішнього персонажа: енергія.

<a name="entry-api-uo-getresistenergy-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getresistenergy-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-getresistenergy-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. EnergyResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- Стихійні поля приходять у розширеному CharacterStatus (0x11), type >= 4. Сама команда не перевіряє епоху сервера. Компактний/старий статус без цих полів залишає попередній кеш; у нового Player вихідно 0. Опір отрути не є прапор Poisoned; це також не навик Resisting Spells.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresistenergy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getresistenergy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetResistEnergy();
UO.Print("GetResistEnergy: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistenergy-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.GetResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistenergy-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistEnergy();
    await Delay(500);
    var after = UO.GetResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistenergy-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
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

        var value = UO.GetResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistenergy-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresistenergy-uogetresistenergy--uogetresistenergy"></a>
#### `UO.GetResistEnergy()` — `UO.GetResistEnergy()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistEnergy]`](Runtime-Helpers-C#helper-cf70a7a4f293c135).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresistfire"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistfire) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistfire) · [English](EN-UO-Commands-12#entry-api-uo-getresistfire) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistfire) · [Français](FR-UO-Commands-13#entry-api-uo-getresistfire) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresistfire) · [Español](ES-UO-Commands-13#entry-api-uo-getresistfire) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistfire) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistfire) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistfire)

<a name="entry-api-uo-getresistfire-uogetresistfire"></a>
## UO.GetResistFire

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getresistfire-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetResistFire();
```

Читає поле опору нинішнього персонажа: вогонь.

<a name="entry-api-uo-getresistfire-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getresistfire-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-getresistfire-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. FireResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- Стихійні поля приходять у розширеному CharacterStatus (0x11), type >= 4. Сама команда не перевіряє епоху сервера. Компактний/старий статус без цих полів залишає попередній кеш; у нового Player вихідно 0. Опір отрути не є прапор Poisoned; це також не навик Resisting Spells.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresistfire-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getresistfire-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetResistFire();
UO.Print("GetResistFire: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistfire-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.GetResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistfire-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistFire();
    await Delay(500);
    var after = UO.GetResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistfire-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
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

        var value = UO.GetResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistfire-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresistfire-uogetresistfire--uogetresistfire"></a>
#### `UO.GetResistFire()` — `UO.GetResistFire()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistFire]`](Runtime-Helpers-E#helper-ee45721d127728a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresistphysical"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistphysical) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistphysical) · [English](EN-UO-Commands-12#entry-api-uo-getresistphysical) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistphysical) · [Français](FR-UO-Commands-13#entry-api-uo-getresistphysical) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresistphysical) · [Español](ES-UO-Commands-13#entry-api-uo-getresistphysical) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistphysical) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistphysical) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistphysical)

<a name="entry-api-uo-getresistphysical-uogetresistphysical"></a>
## UO.GetResistPhysical

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getresistphysical-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetResistPhysical();
```

Читає поле опору поточного персонажа: фізична броня/опір.

<a name="entry-api-uo-getresistphysical-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getresistphysical-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-getresistphysical-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. PhysicalResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- PhysicalResistance - серверне поле броні/статусу: класичний сервер може передавати рейтинг броні, а правила з опорами - фізичний опір. API не переводить одне в інше і не обчислює відсоток зниження шкоди. Armor та фізичні псевдоніми читають одне поле.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresistphysical-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getresistphysical-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetResistPhysical();
UO.Print("GetResistPhysical: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistphysical-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.GetResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistphysical-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPhysical();
    await Delay(500);
    var after = UO.GetResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistphysical-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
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

        var value = UO.GetResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistphysical-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresistphysical-uogetresistphysical--uogetresistphysical"></a>
#### `UO.GetResistPhysical()` — `UO.GetResistPhysical()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPhysical]`](Runtime-Helpers-2#helper-251466beab753bf2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresistpoison"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistpoison) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistpoison) · [English](EN-UO-Commands-12#entry-api-uo-getresistpoison) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistpoison) · [Français](FR-UO-Commands-13#entry-api-uo-getresistpoison) · [Italiano](IT-UO-Commands-13#entry-api-uo-getresistpoison) · [Español](ES-UO-Commands-13#entry-api-uo-getresistpoison) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistpoison) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistpoison) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistpoison)

<a name="entry-api-uo-getresistpoison-uogetresistpoison"></a>
## UO.GetResistPoison

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getresistpoison-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetResistPoison();
```

Читає поле опору поточного персонажа: отрута.

<a name="entry-api-uo-getresistpoison-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getresistpoison-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-getresistpoison-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. PoisonResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- Стихійні поля приходять у розширеному CharacterStatus (0x11), type >= 4. Сама команда не перевіряє епоху сервера. Компактний/старий статус без цих полів залишає попередній кеш; у нового Player вихідно 0. Опір отрути не є прапор Poisoned; це також не навик Resisting Spells.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresistpoison-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getresistpoison-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetResistPoison();
UO.Print("GetResistPoison: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistpoison-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.GetResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistpoison-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPoison();
    await Delay(500);
    var after = UO.GetResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistpoison-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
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

        var value = UO.GetResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistpoison-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getresistpoison-uogetresistpoison--uogetresistpoison"></a>
#### `UO.GetResistPoison()` — `UO.GetResistPoison()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPoison]`](Runtime-Helpers-E#helper-ea5977adf2a186ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getrun"></a>

<a name="entry-api-uo-getrun-uogetrun"></a>
## UO.GetRun

[Українська](UO-Topic-movement#uo-getrun) · [Русский](RU-UO-Topic-movement#uo-getrun) · [English](EN-UO-Topic-movement#uo-getrun) · [Deutsch](DE-UO-Topic-movement#uo-getrun) · [Français](FR-UO-Topic-movement#uo-getrun) · [Italiano](IT-UO-Topic-movement#uo-getrun) · [Español](ES-UO-Topic-movement#uo-getrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrun) · [日本語](JA-UO-Topic-movement#uo-getrun) · [한국어](KO-UO-Topic-movement#uo-getrun)

<a name="entry-api-uo-getrun-uo-getrun-c-сигнатури"></a>
<a name="entry-api-uo-getrun-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetRun();
int UO.GetRun(object? id);
```

Перевіряє прапор бігу у останньому відомому напрямку mobile.

<a name="entry-api-uo-getrun-uo-getrun-параметри"></a>
<a name="entry-api-uo-getrun-параметри"></a>
### Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. У GetRun також є форма GetRun() для self.

<a name="entry-api-uo-getrun-uo-getrun-повернене-значення"></a>
<a name="entry-api-uo-getrun-повернене-значення"></a>
### Повернене значення

int 1 - завантажений mobile має ознаку Direction.Running. int 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self також використовуйте Moving().

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-getrun-uo-getrun-поведінка"></a>
<a name="entry-api-uo-getrun-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self використовуйте також Moving().

<a name="entry-api-uo-getrun-uo-getrun-самостійні-c-скрипти"></a>
<a name="entry-api-uo-getrun-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getrun-uo-getrun-простий-приклад"></a>
<a name="entry-api-uo-getrun-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetRun("self");
UO.Print("GetRun: " + Convert.ToString(result));
```

<a name="entry-api-uo-getrun-uo-getrun-1-перевірити-власний-стан--прямий-скрипт"></a>
<a name="entry-api-uo-getrun-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Аргумент self явно вибирає свого персонажа. state — лише 1/0.
- Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self використовуйте також Moving().

```csharp
var state = UO.GetRun("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="entry-api-uo-getrun-uo-getrun-2-перевірити-вибраного-mobile---функція-сценарію"></a>
<a name="entry-api-uo-getrun-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на змінний lasttarget.
- Результат відноситься до поля Direction. Running. Дані оновлюються лише після отримання відповідного стану клієнтом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetRun(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getrun-uo-getrun-3-порівняти-стан-до-та-після-паузи--клас-сценарію"></a>
<a name="entry-api-uo-getrun-3-порівняти-стан-до-та-після-паузи--клас-сценарію"></a>
#### 3. Порівняти стан до та після паузи – клас сценарію

**Параметри та порядок виконання:**

- UO.Wait(500) - пауза в мілісекундах. Після неї окремо перевіряється, що mobile ще існує.
- Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна передплата серверних подій.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetRun(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetRun(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getrun-uo-getrun-реалізація-команди"></a>
<a name="entry-api-uo-getrun-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getrun-uo-getrun-uogetrun--uogetrun"></a>
<a name="entry-api-uo-getrun-uogetrun--uogetrun"></a>
#### `UO.GetRun()` — `UO.GetRun()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetRun`](Runtime-Helpers-7#helper-7a1dc780695f5b7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```

<a name="entry-api-uo-getrun-uo-getrun-uogetrunid--uogetrunany"></a>
<a name="entry-api-uo-getrun-uogetrunid--uogetrunany"></a>
#### `UO.GetRun(id)` — `UO.GetRun(Any)`

**Параметри:** `id` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetRun`](Runtime-Helpers-B#helper-b08929da7711b8ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getrun-uo-getrunmounttimer"></a>


<a name="entry-api-uo-getrunmounttimer"></a>

<a name="entry-api-uo-getrunmounttimer-uogetrunmounttimer"></a>
## UO.GetRunMountTimer

[Українська](UO-Topic-movement#uo-getrunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrunmounttimer) · [English](EN-UO-Topic-movement#uo-getrunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrunmounttimer) · [Français](FR-UO-Topic-movement#uo-getrunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrunmounttimer) · [Español](ES-UO-Topic-movement#uo-getrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrunmounttimer)

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-c-сигнатури"></a>
<a name="entry-api-uo-getrunmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetRunMountTimer();
```

Показує налаштований інтервал одного кроку бігу верхи в мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-параметри"></a>
<a name="entry-api-uo-getrunmounttimer-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-повернене-значення"></a>
<a name="entry-api-uo-getrunmounttimer-повернене-значення"></a>
### Повернене значення

int від 100 до 2000 включно — налаштований інтервал у мілісекундах. За замовчуванням 100. Це число часу, не true/false, не ID і не кількість пройдених клітин.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-поведінка"></a>
<a name="entry-api-uo-getrunmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму бігу верхи. Стандартне та мінімально дозволене значення - 100 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-самостійні-c-скрипти"></a>
<a name="entry-api-uo-getrunmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-простий-приклад"></a>
<a name="entry-api-uo-getrunmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetRunMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-1-перевірити-поточний-інтервал--прямий-скрипт"></a>
<a name="entry-api-uo-getrunmounttimer-1-перевірити-поточний-інтервал--прямий-скрипт"></a>
#### 1. Перевірити поточний інтервал – прямий скрипт

**Параметри та порядок виконання:**

- UO.GetRunMountTimer() викликається без аргументів. delayMs - інтервал саме бігу верхи; інші режими тут не вимірюються.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-2-оцінити-внесок-затримок-у-короткий-маршрут--функція-сценарію"></a>
<a name="entry-api-uo-getrunmounttimer-2-оцінити-внесок-затримок-у-короткий-маршрут--функція-сценарію"></a>
#### 2. Оцінити внесок затримок у короткий маршрут – функція сценарію

**Параметри та порядок виконання:**

- steps = 5 - кількість кроків для оцінки, а не параметр команди. Множення дає лише вклад налаштованих затримок; це не обіцянка часу прибуття та не тайм-аут маршруту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetRunMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-3-прибрати-додане-уповільнення---клас-сценарію"></a>
<a name="entry-api-uo-getrunmounttimer-3-прибрати-додане-уповільнення---клас-сценарію"></a>
#### 3. Прибрати додане уповільнення - клас сценарію

**Параметри та порядок виконання:**

- previous порівнюється з 100 мс. Встановлюється стандартний інтервал, три інші режими зберігаються. Персонаж нікуди не рухається від виклику.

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
        var previous = UO.GetRunMountTimer();
        if (Truth(previous > 100))
        {
            UO.SetRunMountTimer(100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-реалізація-команди"></a>
<a name="entry-api-uo-getrunmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-uogetrunmounttimer--uogetrunmounttimer"></a>
<a name="entry-api-uo-getrunmounttimer-uogetrunmounttimer--uogetrunmounttimer"></a>
#### `UO.GetRunMountTimer()` — `UO.GetRunMountTimer()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-30b91a6684eafd46).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getrunmounttimer": return new InjectionValue(state.RunMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getrunmounttimer-uo-getrununmounttimer"></a>


<a name="entry-api-uo-getrununmounttimer"></a>

<a name="entry-api-uo-getrununmounttimer-uogetrununmounttimer"></a>
## UO.GetRunUnMountTimer

[Українська](UO-Topic-movement#uo-getrununmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrununmounttimer) · [English](EN-UO-Topic-movement#uo-getrununmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrununmounttimer) · [Français](FR-UO-Topic-movement#uo-getrununmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrununmounttimer) · [Español](ES-UO-Topic-movement#uo-getrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrununmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrununmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrununmounttimer)

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-c-сигнатури"></a>
<a name="entry-api-uo-getrununmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetRunUnMountTimer();
```

Показує налаштований інтервал одного кроку бігу пішки у мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-параметри"></a>
<a name="entry-api-uo-getrununmounttimer-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-повернене-значення"></a>
<a name="entry-api-uo-getrununmounttimer-повернене-значення"></a>
### Повернене значення

int від 200 до 2000 включно — налаштований інтервал у мілісекундах. За замовчуванням 200. Це число часу, не true/false, не ID і не кількість пройдених клітин.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-поведінка"></a>
<a name="entry-api-uo-getrununmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму бігу пішки. Стандартне та мінімально дозволене значення - 200 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-самостійні-c-скрипти"></a>
<a name="entry-api-uo-getrununmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-простий-приклад"></a>
<a name="entry-api-uo-getrununmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetRunUnMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-1-перевірити-поточний-інтервал--прямий-скрипт"></a>
<a name="entry-api-uo-getrununmounttimer-1-перевірити-поточний-інтервал--прямий-скрипт"></a>
#### 1. Перевірити поточний інтервал – прямий скрипт

**Параметри та порядок виконання:**

- UO.GetRunUnmountTimer() викликається без аргументів. delayMs - інтервал саме бігу пішки; інші режими тут не вимірюються.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-2-оцінити-внесок-затримок-у-короткий-маршрут--функція-сценарію"></a>
<a name="entry-api-uo-getrununmounttimer-2-оцінити-внесок-затримок-у-короткий-маршрут--функція-сценарію"></a>
#### 2. Оцінити внесок затримок у короткий маршрут – функція сценарію

**Параметри та порядок виконання:**

- steps = 5 - кількість кроків для оцінки, а не параметр команди. Множення дає лише вклад налаштованих затримок; це не обіцянка часу прибуття та не тайм-аут маршруту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetRunUnMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-3-прибрати-додане-уповільнення---клас-сценарію"></a>
<a name="entry-api-uo-getrununmounttimer-3-прибрати-додане-уповільнення---клас-сценарію"></a>
#### 3. Прибрати додане уповільнення - клас сценарію

**Параметри та порядок виконання:**

- previous порівнюється з 200 мс. Встановлюється стандартний інтервал, три інші режими зберігаються. Персонаж нікуди не рухається від виклику.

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
        var previous = UO.GetRunUnMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetRunUnmountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-реалізація-команди"></a>
<a name="entry-api-uo-getrununmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-uogetrununmounttimer--uogetrununmounttimer"></a>
<a name="entry-api-uo-getrununmounttimer-uogetrununmounttimer--uogetrununmounttimer"></a>
#### `UO.GetRunUnMountTimer()` — `UO.GetRunUnMountTimer()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-d1ff5c2d53324701).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getrununmounttimer": return new InjectionValue(state.RunUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getrununmounttimer-uo-getwalkmounttimer"></a>


<a name="entry-api-uo-getscriptname"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptname) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptname) · [English](EN-UO-Commands-12#entry-api-uo-getscriptname) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptname) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptname) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptname) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptname) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptname) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptname) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptname)

<a name="entry-api-uo-getscriptname-uogetscriptname"></a>
## UO.GetScriptName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getscriptname-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetScriptName(object? scriptIndex);
```

Читає відображене ім'я активного запуску.

<a name="entry-api-uo-getscriptname-параметри"></a>
### Параметри

- `scriptIndex` — Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

<a name="entry-api-uo-getscriptname-повернене-значення"></a>
### Повернене значення

string: отображаемое имя либо "", если индекса нет. У існуючого запуску ім'я також може бути явно встановлено в порожній рядок.

<a name="entry-api-uo-getscriptname-поведінка"></a>
### Поведінка

- Враховуються виконувані та призупинені запуски; завершені та отримані запит скасування виключаються. Скрипт, що працює, зазвичай враховує і себе. Просто завантажена вкладка IDE запуск не вважається.
- Індекси – поточні позиції у порядку запуску. Запуск/зупинка скриптів може зрушити позиції. Різні дзвінки не утворюють загальний атомарний знімок; перед наступною командою керування перечитайте список.
- "GetScriptsList" дає індекси, "GetScriptsCount" - кількість, "GetScriptState" - код з трьох станів. Не підміняйте одне одним і не вважайте будь-який ненульовий результат true.
- ScriptIndex=0 — перший поточний запуск, який не обов'язково викликає скрипт. SetScriptName змінює ім'я, що відображається, не перейменовуючи файл.

<a name="entry-api-uo-getscriptname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getscriptname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetScriptName(0);
UO.Print("GetScriptName: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptname-1-перший-виклик-і-результат--прямий-скрипт"></a>
#### 1. Перший виклик і результат – прямий скрипт

**Параметри та порядок виконання:**

- Запускайте наведений C#-скрипт. Число 0, де воно передано, позначає індекс; порожні дужки означають відсутність аргументів. Текст Print – лише повідомлення прикладу.
- ScriptIndex=0 — перший поточний запуск, який не обов'язково викликає скрипт. SetScriptName змінює ім'я, що відображається, не перейменовуючи файл.
- string: отображаемое имя либо "", если индекса нет. У існуючого запуску ім'я також може бути явно встановлено в порожній рядок.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

```csharp
var index = 0;
var name = UO.GetScriptName(index);
UO.Print(name);
```

<a name="entry-api-uo-getscriptname-2-використання-в-циклі-чи-умові--функція-сценарію"></a>
#### 2. Використання в циклі чи умові – функція сценарію

**Параметри та порядок виконання:**

- Це окремий приклад спільного використання команд. Індексація масиву починається з нуля; перед зверненням перевіряйте довжину. UO.Wait(250), де він використовується, чекає 250 мілісекунд.
- ScriptIndex=0 — перший поточний запуск, який не обов'язково викликає скрипт. SetScriptName змінює ім'я, що відображається, не перейменовуючи файл.
- string: отображаемое имя либо "", если индекса нет. У існуючого запуску ім'я також може бути явно встановлено в порожній рядок.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        var name = UO.GetScriptName(index);
        UO.Print(Convert.ToString(index) + " = " + name);
    }

    return null;
}
```

<a name="entry-api-uo-getscriptname-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Під Main наведено функцію повністю. Її параметри та результат пояснюються окремо від API-команди, яку вона викликає.
- DescribeScript перевіряє стан та поєднує ім'я з шляхом. Між дзвінками можлива зупинка; "missing" - значення нашої функції, а не результат GetScriptName.
- string: отображаемое имя либо "", если индекса нет. У існуючого запуску ім'я також може бути явно встановлено в порожній рядок.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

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
        UO.Print(DescribeScript(0));
        return null;
    }

    dynamic DescribeScript(dynamic index)
    {
        if (Truth(UO.GetScriptState(index) == 0))
        {
            return "missing";
        }

        return UO.GetScriptName(index) + " | " + UO.GetScriptPath(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptname-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getscriptname-uogetscriptnamescriptindex--uogetscriptnameany"></a>
#### `UO.GetScriptName(scriptIndex)` — `UO.GetScriptName(Any)`

**Параметри:** `scriptIndex` (Any)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-1e01ecd282c95acb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName`](Runtime-Helpers-9#helper-979764bb197ce411): `bridge.GetScriptName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptname": return new InjectionValue(bridge.GetScriptName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptpath"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptpath) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptpath) · [English](EN-UO-Commands-12#entry-api-uo-getscriptpath) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptpath) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptpath) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptpath) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptpath) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptpath) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptpath) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptpath)

<a name="entry-api-uo-getscriptpath-uogetscriptpath"></a>
## UO.GetScriptPath

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getscriptpath-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetScriptPath(object? scriptIndex);
```

Читає шлях вихідного файлу активного запуску.

<a name="entry-api-uo-getscriptpath-параметри"></a>
### Параметри

- `scriptIndex` — Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

<a name="entry-api-uo-getscriptpath-повернене-значення"></a>
### Повернене значення

string: збережений шлях вихідного файлу чи " " , якщо індексу немає. При запуску файлу зазвичай повний шлях; у команди або вихідного файлу в пам'яті звичайного файлу може не бути.

<a name="entry-api-uo-getscriptpath-поведінка"></a>
### Поведінка

- Враховуються виконувані та призупинені запуски; завершені та отримані запит скасування виключаються. Скрипт, що працює, зазвичай враховує і себе. Просто завантажена вкладка IDE запуск не вважається.
- Індекси – поточні позиції у порядку запуску. Запуск/зупинка скриптів може зрушити позиції. Різні дзвінки не утворюють загальний атомарний знімок; перед наступною командою керування перечитайте список.
- "GetScriptsList" дає індекси, "GetScriptsCount" - кількість, "GetScriptState" - код з трьох станів. Не підміняйте одне одним і не вважайте будь-який ненульовий результат true.
- ScriptIndex=0 вибирає перший поточний запуск. Результат указує його вихідник; команда не відкриває, не зберігає та не запускає цей файл.

<a name="entry-api-uo-getscriptpath-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getscriptpath-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetScriptPath(0);
UO.Print("GetScriptPath: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptpath-1-перший-виклик-і-результат--прямий-скрипт"></a>
#### 1. Перший виклик і результат – прямий скрипт

**Параметри та порядок виконання:**

- Запускайте наведений C#-скрипт. Число 0, де воно передано, позначає індекс; порожні дужки означають відсутність аргументів. Текст Print – лише повідомлення прикладу.
- ScriptIndex=0 вибирає перший поточний запуск. Результат указує його вихідник; команда не відкриває, не зберігає та не запускає цей файл.
- string: збережений шлях вихідного файлу чи " " , якщо індексу немає. При запуску файлу зазвичай повний шлях; у команди або вихідного файлу в пам'яті звичайного файлу може не бути.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptpath-2-використання-в-циклі-чи-умові--функція-сценарію"></a>
#### 2. Використання в циклі чи умові – функція сценарію

**Параметри та порядок виконання:**

- Це окремий приклад спільного використання команд. Індексація масиву починається з нуля; перед зверненням перевіряйте довжину. UO.Wait(250), де він використовується, чекає 250 мілісекунд.
- ScriptIndex=0 вибирає перший поточний запуск. Результат указує його вихідник; команда не відкриває, не зберігає та не запускає цей файл.
- string: збережений шлях вихідного файлу чи " " , якщо індексу немає. При запуску файлу зазвичай повний шлях; у команди або вихідного файлу в пам'яті звичайного файлу може не бути.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

<a name="entry-api-uo-getscriptpath-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Під Main наведено функцію повністю. Її параметри та результат пояснюються окремо від API-команди, яку вона викликає.
- ReadScriptPath підставляє параметр fallback тільки при порожньому шляху. Це окрема функція, а не нове навантаження GetScriptPath.
- string: збережений шлях вихідного файлу чи " " , якщо індексу немає. При запуску файлу зазвичай повний шлях; у команди або вихідного файлу в пам'яті звичайного файлу може не бути.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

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
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptpath-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getscriptpath-uogetscriptpathscriptindex--uogetscriptpathany"></a>
#### `UO.GetScriptPath(scriptIndex)` — `UO.GetScriptPath(Any)`

**Параметри:** `scriptIndex` (Any)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-21f819697225012f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`](Runtime-Helpers-6#helper-6f6c1fa4aa5de610): `bridge.GetScriptPath(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptpath": return new InjectionValue(bridge.GetScriptPath(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptstate"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptstate) · [English](EN-UO-Commands-12#entry-api-uo-getscriptstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptstate) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptstate) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptstate) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptstate) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptstate)

<a name="entry-api-uo-getscriptstate-uogetscriptstate"></a>
## UO.GetScriptState

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getscriptstate-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetScriptState(object? scriptIndex);
```

Читає стан виконання за індексом.

<a name="entry-api-uo-getscriptstate-параметри"></a>
### Параметри

- `scriptIndex` — Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

<a name="entry-api-uo-getscriptstate-повернене-значення"></a>
### Повернене значення

int — код стану: 0 = ні/невідомо, 1 = виконується, 2 = пауза. Це не bool: явно порівнюйте з 1 або 2.

<a name="entry-api-uo-getscriptstate-поведінка"></a>
### Поведінка

- Враховуються виконувані та призупинені запуски; завершені та отримані запит скасування виключаються. Скрипт, що працює, зазвичай враховує і себе. Просто завантажена вкладка IDE запуск не вважається.
- Індекси – поточні позиції у порядку запуску. Запуск/зупинка скриптів може зрушити позиції. Різні дзвінки не утворюють загальний атомарний знімок; перед наступною командою керування перечитайте список.
- "GetScriptsList" дає індекси, "GetScriptsCount" - кількість, "GetScriptState" - код з трьох станів. Не підміняйте одне одним і не вважайте будь-який ненульовий результат true.
- Враховується ручна/налагоджувальна пауза та налаштована пауза при вимкненні. Стан 1 не гарантує, що скрипт прямо зараз витрачає процесор або отримує дані сервера.

<a name="entry-api-uo-getscriptstate-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getscriptstate-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetScriptState(0);
UO.Print("GetScriptState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptstate-1-перший-виклик-і-результат--прямий-скрипт"></a>
#### 1. Перший виклик і результат – прямий скрипт

**Параметри та порядок виконання:**

- Запускайте наведений C#-скрипт. Число 0, де воно передано, позначає індекс; порожні дужки означають відсутність аргументів. Текст Print – лише повідомлення прикладу.
- Враховується ручна/налагоджувальна пауза та налаштована пауза при вимкненні. Стан 1 не гарантує, що скрипт прямо зараз витрачає процесор або отримує дані сервера.
- int — код стану: 0 = ні/невідомо, 1 = виконується, 2 = пауза. Це не bool: явно порівнюйте з 1 або 2.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

```csharp
int state = UO.GetScriptState(0);
string text = state switch
{
    1 => "running",
    2 => "paused",
    _ => "unknown"
};
UO.Print(text);
```

<a name="entry-api-uo-getscriptstate-2-використання-в-циклі-чи-умові--функція-сценарію"></a>
#### 2. Використання в циклі чи умові – функція сценарію

**Параметри та порядок виконання:**

- Це окремий приклад спільного використання команд. Індексація масиву починається з нуля; перед зверненням перевіряйте довжину. UO.Wait(250), де він використовується, чекає 250 мілісекунд.
- Враховується ручна/налагоджувальна пауза та налаштована пауза при вимкненні. Стан 1 не гарантує, що скрипт прямо зараз витрачає процесор або отримує дані сервера.
- int — код стану: 0 = ні/невідомо, 1 = виконується, 2 = пауза. Це не bool: явно порівнюйте з 1 або 2.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var paused = 0;
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            paused += 1;
        }
    }

    UO.Print(Convert.ToString(paused));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptstate-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Під Main наведено функцію повністю. Її параметри та результат пояснюються окремо від API-команди, яку вона викликає.
- "IsScriptActive" перетворює "1" і "2" в true, а "0" в false. Сама GetScriptState, як і раніше, повертає числовий код стану.
- int — код стану: 0 = ні/невідомо, 1 = виконується, 2 = пауза. Це не bool: явно порівнюйте з 1 або 2.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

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
        if (Truth(Truth(IsScriptActive(0)) == true))
        {
            UO.Print("running or paused");
        }
        else
        {
            UO.Print("not active");
        }

        return null;
    }

    dynamic IsScriptActive(dynamic index)
    {
        var state = UO.GetScriptState(index);
        return Truth(state == 1) || Truth(state == 2);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptstate-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getscriptstate-uogetscriptstatescriptindex--uogetscriptstateany"></a>
#### `UO.GetScriptState(scriptIndex)` — `UO.GetScriptState(Any)`

**Параметри:** `scriptIndex` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-9499adacc04b2f7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState`](Runtime-Helpers-A#helper-ad680e5140d33730): `bridge.GetScriptState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptstate": return new InjectionValue(bridge.GetScriptState(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


