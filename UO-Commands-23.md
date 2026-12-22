# Команди UO 23

<a name="entry-api-uo-maxhp"></a>

[Українська](UO-Commands-23#entry-api-uo-maxhp) · [Русский](RU-UO-Commands-23#entry-api-uo-maxhp) · [English](EN-UO-Commands-18#entry-api-uo-maxhp) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxhp) · [Français](FR-UO-Commands-19#entry-api-uo-maxhp) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxhp) · [Español](ES-UO-Commands-19#entry-api-uo-maxhp) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxhp) · [日本語](JA-UO-Commands-20#entry-api-uo-maxhp) · [한국어](KO-UO-Commands-19#entry-api-uo-maxhp)

<a name="entry-api-uo-maxhp-uomaxhp"></a>
## UO.MaxHP

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-maxhp-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.MaxHP();
```

Читає максимальне здоров'я із локальної моделі.

<a name="entry-api-uo-maxhp-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-maxhp-повернене-значення"></a>
### Повернене значення

int — значення поля HitsMax, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-maxhp-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-maxhp-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-maxhp-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(result));
```

<a name="entry-api-uo-maxhp-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxhp-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.MaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-maxhp-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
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
        return UO.MaxHP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxhp-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-maxhp-uomaxhp--uomaxhp"></a>
#### `UO.MaxHP()` — `UO.MaxHP()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxHP]`](Runtime-Helpers-C#helper-c58ba8b32c9a0765).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxlife"></a>

[Українська](UO-Commands-23#entry-api-uo-maxlife) · [Русский](RU-UO-Commands-23#entry-api-uo-maxlife) · [English](EN-UO-Commands-18#entry-api-uo-maxlife) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxlife) · [Français](FR-UO-Commands-19#entry-api-uo-maxlife) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxlife) · [Español](ES-UO-Commands-19#entry-api-uo-maxlife) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxlife) · [日本語](JA-UO-Commands-20#entry-api-uo-maxlife) · [한국어](KO-UO-Commands-19#entry-api-uo-maxlife)

<a name="entry-api-uo-maxlife-uomaxlife"></a>
## UO.MaxLife

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-maxlife-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.MaxLife();
```

Читає максимальне здоров'я із локальної моделі.

<a name="entry-api-uo-maxlife-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-maxlife-повернене-значення"></a>
### Повернене значення

int — значення поля HitsMax, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-maxlife-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-maxlife-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-maxlife-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.MaxLife();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-maxlife-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.MaxLife();
UO.Print("MaxLife: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxlife-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.MaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-maxlife-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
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
        return UO.MaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxlife-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-maxlife-uomaxlife--uomaxlife"></a>
#### `UO.MaxLife()` — `UO.MaxLife()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e2e61172cd859014).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "maxlife": return new InjectionValue(bridge.GetMaxHP(bridge.Self));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxmana"></a>

[Українська](UO-Commands-23#entry-api-uo-maxmana) · [Русский](RU-UO-Commands-23#entry-api-uo-maxmana) · [English](EN-UO-Commands-18#entry-api-uo-maxmana) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxmana) · [Français](FR-UO-Commands-19#entry-api-uo-maxmana) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxmana) · [Español](ES-UO-Commands-19#entry-api-uo-maxmana) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxmana) · [日本語](JA-UO-Commands-21#entry-api-uo-maxmana) · [한국어](KO-UO-Commands-19#entry-api-uo-maxmana)

<a name="entry-api-uo-maxmana-uomaxmana"></a>
## UO.MaxMana

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-maxmana-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.MaxMana();
```

Читає максимальну ману із локальної моделі.

<a name="entry-api-uo-maxmana-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-maxmana-повернене-значення"></a>
### Повернене значення

int — значення поля ManaMax, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-maxmana-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-maxmana-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-maxmana-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.MaxMana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-maxmana-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.MaxMana();
UO.Print("MaxMana: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxmana-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.MaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-maxmana-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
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
        return UO.MaxMana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxmana-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-maxmana-uomaxmana--uomaxmana"></a>
#### `UO.MaxMana()` — `UO.MaxMana()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-30302ce04e3fb103).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](Runtime-Helpers-7#helper-761d2d1a6c5d63f8): `bridge.MaxMana`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "maxmana": return new InjectionValue(bridge.MaxMana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxstam"></a>

[Українська](UO-Commands-23#entry-api-uo-maxstam) · [Русский](RU-UO-Commands-23#entry-api-uo-maxstam) · [English](EN-UO-Commands-18#entry-api-uo-maxstam) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxstam) · [Français](FR-UO-Commands-19#entry-api-uo-maxstam) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxstam) · [Español](ES-UO-Commands-19#entry-api-uo-maxstam) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxstam) · [日本語](JA-UO-Commands-21#entry-api-uo-maxstam) · [한국어](KO-UO-Commands-19#entry-api-uo-maxstam)

<a name="entry-api-uo-maxstam-uomaxstam"></a>
## UO.MaxStam

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-maxstam-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.MaxStam();
```

Читає максимальну витривалість із локальної моделі.

<a name="entry-api-uo-maxstam-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-maxstam-повернене-значення"></a>
### Повернене значення

int — значення поля StaminaMax, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-maxstam-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-maxstam-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-maxstam-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.MaxStam();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-maxstam-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.MaxStam();
UO.Print("MaxStam: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxstam-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.MaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-maxstam-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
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
        return UO.MaxStam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxstam-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-maxstam-uomaxstam--uomaxstam"></a>
#### `UO.MaxStam()` — `UO.MaxStam()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-2772f611bcafdf79).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "maxstam": return new InjectionValue(bridge.MaxStamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxstamina"></a>

[Українська](UO-Commands-23#entry-api-uo-maxstamina) · [Русский](RU-UO-Commands-23#entry-api-uo-maxstamina) · [English](EN-UO-Commands-18#entry-api-uo-maxstamina) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxstamina) · [Français](FR-UO-Commands-19#entry-api-uo-maxstamina) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxstamina) · [Español](ES-UO-Commands-19#entry-api-uo-maxstamina) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxstamina) · [日本語](JA-UO-Commands-21#entry-api-uo-maxstamina) · [한국어](KO-UO-Commands-19#entry-api-uo-maxstamina)

<a name="entry-api-uo-maxstamina-uomaxstamina"></a>
## UO.MaxStamina

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-maxstamina-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.MaxStamina();
```

Читає максимальну витривалість із локальної моделі.

<a name="entry-api-uo-maxstamina-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-maxstamina-повернене-значення"></a>
### Повернене значення

int — значення поля StaminaMax, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-maxstamina-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-maxstamina-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-maxstamina-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-maxstamina-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxstamina-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.MaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-maxstamina-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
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
        return UO.MaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxstamina-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-maxstamina-uomaxstamina--uomaxstamina"></a>
#### `UO.MaxStamina()` — `UO.MaxStamina()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxStamina]`](Runtime-Helpers-0#helper-0655e39bb02ac95f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxweight"></a>

[Українська](UO-Commands-23#entry-api-uo-maxweight) · [Русский](RU-UO-Commands-23#entry-api-uo-maxweight) · [English](EN-UO-Commands-18#entry-api-uo-maxweight) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxweight) · [Français](FR-UO-Commands-19#entry-api-uo-maxweight) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxweight) · [Español](ES-UO-Commands-19#entry-api-uo-maxweight) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxweight) · [日本語](JA-UO-Commands-21#entry-api-uo-maxweight) · [한국어](KO-UO-Commands-19#entry-api-uo-maxweight)

<a name="entry-api-uo-maxweight-uomaxweight"></a>
## UO.MaxWeight

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-maxweight-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.MaxWeight();
```

Читає лічильник статусу свого персонажа: максимальна вага у stones.

<a name="entry-api-uo-maxweight-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-maxweight-повернене-значення"></a>
### Повернене значення

int — максимальна вага в stones, 0..65535 у моделі клієнта. 0 може бути реальним значенням, відсутністю даних або відсутнім/знищеним Player. Ця кількість не bool, ID або type: 1 означає одну одиницю, а не успіх. Команда не перебирає об'єкти та не повертає масив.

<a name="entry-api-uo-maxweight-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. WeightMax, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- MaxWeight читає кеш WeightMax. Власний статус type >= 5 задає серверну межу UInt16, навіть якщо вона дорівнює 0. Старий розширений статус обчислює його один раз під час прийому: протокол UO >= 5.0.0a — 7 * floor(Strength / 2) + 40; старіший - Strength * 4 + 25. Результат зберігається як UInt16; крайні значення обертаються за модулем 65536. Strength=101 дає відповідно 390 або 429. При окремій зміні Strength сам getter межа не перераховує.
- CharacterStatus перевіряє обов'язкове тіло до оновлення. Weight є у своєму розширеному статусі, слоти - з type 3, Luck - з type 4, серверний WeightMax - з type 5. Компактний/старий пакет без необов'язкового лічильника залишає його попередній кеш. Новий Player починає з нулів; дзвінок не доводить отримання свіжого статусу.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.

<a name="entry-api-uo-maxweight-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-maxweight-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.MaxWeight();
UO.Print("MaxWeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-maxweight-1-вивести-збережений-лічильник---прямий-скрипт"></a>
#### 1. Вивести збережений лічильник - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає один виклик без аргументів для свого персонажа; Convert.ToString форматує число для журналу, не змінюючи його значення.

```csharp
var value = UO.MaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxweight-2-спостерігати-зміну--функція-сценарію"></a>
#### 2. Спостерігати зміну – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(500) поділяє before та after на 500 мілісекунд. difference може бути позитивною, нульовою або негативною; проміжні оновлення та зміна персонажа можуть бути пропущені. Пауза належить наприклад.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.MaxWeight();
    await Delay(500);
    var after = UO.MaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-maxweight-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- CanCarry(extra) отримує додаткову вагу в stones; 10 - приклад, не число стопок. Відкидає негативний extra, відсутність Player або maximum <= 0, читає поточну вагу та межу, потім повертає bool: true або false за extra <= maximum - current. Віднімання уникає переповнення current + extra. При перевантаженні результат false навіть для extra=0. Це локальна оцінка, не дозвіл сервера; Читання не атомарні, а нульова вага може бути невідомою.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxweight-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-maxweight-uomaxweight--uomaxweight"></a>
#### `UO.MaxWeight()` — `UO.MaxWeight()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.MaxWeight`](Runtime-Helpers-7#helper-700ab046583b1c4f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int MaxWeight() => bridge.MaxWeight;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-menuhookpresent"></a>

[Українська](UO-Commands-23#entry-api-uo-menuhookpresent) · [Русский](RU-UO-Commands-23#entry-api-uo-menuhookpresent) · [English](EN-UO-Commands-18#entry-api-uo-menuhookpresent) · [Deutsch](DE-UO-Commands-19#entry-api-uo-menuhookpresent) · [Français](FR-UO-Commands-19#entry-api-uo-menuhookpresent) · [Italiano](IT-UO-Commands-19#entry-api-uo-menuhookpresent) · [Español](ES-UO-Commands-19#entry-api-uo-menuhookpresent) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-menuhookpresent) · [日本語](JA-UO-Commands-21#entry-api-uo-menuhookpresent) · [한국어](KO-UO-Commands-19#entry-api-uo-menuhookpresent)

<a name="entry-api-uo-menuhookpresent-uomenuhookpresent"></a>
## UO.MenuHookPresent

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-menuhookpresent-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.MenuHookPresent();
```

`UO.MenuHookPresent()` видаляє прострочені реєстрації та повертає `1`, якщо в клієнті є хоча б одне чинне правило будь-якого власника, інакше `0`.

<a name="entry-api-uo-menuhookpresent-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-menuhookpresent-повернене-значення"></a>
### Повернене значення

Числовий прапор "int": "1" - _manager. "HasMenuHooks", "0" - hooks немає. Саме меню може ще бути відсутнім.

<a name="entry-api-uo-menuhookpresent-поведінка"></a>
### Поведінка

- `UO.MenuHookPresent()` видаляє прострочені реєстрації та повертає `1`, якщо в клієнті є хоча б одне чинне правило будь-якого власника, інакше `0`.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-menuhookpresent-час-життя-автовідповідей"></a>
### Час життя автовідповідей

Створене скриптом правило належить його запуску та поточній іменованій фоновій процедурі. Stop, нормальне завершення або необроблений виняток власника автоматично припиняють дію його правил.

`UO.WaitMenu` витрачає кожне правило після успішного вибору. `UO.AutoMenu` та `UO.VendorMenu` з двома аргументами можуть відповідати повторно лише доки власник активний. «Постійне» означає повторюване протягом цього часу життя.

Зупинка фонової процедури зберігає правила основної процедури, інших скриптів і ручні налаштування консолі. `UO.CancelMenu()` залишається явним очищенням усіх автовідповідей цього клієнта; не додавайте його у `finally` для очищення власника.

`UO.MenuHookPresent()` видаляє прострочені реєстрації та повертає `1`, якщо в клієнті є хоча б одне чинне правило будь-якого власника, інакше `0`.

У прикладах із реєстрацією `UO.Wait(10000)` залишає власника активним на час очікування 10 секунд. Цей виклик не відкриває меню: протягом цього часу відкрийте потрібний ігровий об’єкт. Після завершення невикористане правило припиняє дію.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-menuhookpresent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-menuhookpresent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.MenuHookPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-menuhookpresent-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- `UO.MenuHookPresent()` видаляє прострочені реєстрації та повертає `1`, якщо в клієнті є хоча б одне чинне правило будь-якого власника, інакше `0`.

```csharp
UO.Print(UO.MenuHookPresent());
```

<a name="entry-api-uo-menuhookpresent-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- `UO.MenuHookPresent()` видаляє прострочені реєстрації та повертає `1`, якщо в клієнті є хоча б одне чинне правило будь-якого власника, інакше `0`. Не чекає на меню, не перевіряє наявність серверного gump і не витрачає hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    // Залишаємо власника активним під час очікування меню.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-menuhookpresent-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-menuhookpresent-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-menuhookpresent-uomenuhookpresent--uomenuhookpresent"></a>
#### `UO.MenuHookPresent()` — `UO.MenuHookPresent()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-0f0f8a149464c280).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](Runtime-Helpers-5#helper-5cac47b67425f76b): `bridge.MenuHookPresent()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-menupresent"></a>

[Українська](UO-Commands-23#entry-api-uo-menupresent) · [Русский](RU-UO-Commands-23#entry-api-uo-menupresent) · [English](EN-UO-Commands-18#entry-api-uo-menupresent) · [Deutsch](DE-UO-Commands-19#entry-api-uo-menupresent) · [Français](FR-UO-Commands-19#entry-api-uo-menupresent) · [Italiano](IT-UO-Commands-19#entry-api-uo-menupresent) · [Español](ES-UO-Commands-19#entry-api-uo-menupresent) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-menupresent) · [日本語](JA-UO-Commands-21#entry-api-uo-menupresent) · [한국어](KO-UO-Commands-19#entry-api-uo-menupresent)

<a name="entry-api-uo-menupresent-uomenupresent"></a>
## UO.MenuPresent

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-menupresent-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.MenuPresent();
```

MenuPresent прямо викликає WaitingMenu.

<a name="entry-api-uo-menupresent-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-menupresent-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 - є server menu, '0' - ні.

<a name="entry-api-uo-menupresent-поведінка"></a>
### Поведінка

- MenuPresent прямо викликає WaitingMenu. Не перевіряє GetGumpsCount, контекстні меню чи зареєстровані hooks.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="entry-api-uo-menupresent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-menupresent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.MenuPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-menupresent-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- MenuPresent прямо викликає WaitingMenu.

```csharp
UO.Print(UO.MenuPresent());
```

<a name="entry-api-uo-menupresent-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- MenuPresent прямо викликає WaitingMenu. Не перевіряє GetGumpsCount, контекстні меню чи зареєстровані hooks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-menupresent-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-menupresent-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-menupresent-uomenupresent--uomenupresent"></a>
#### `UO.MenuPresent()` — `UO.MenuPresent()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-d6f4fb62dbe5bb03).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](Runtime-Helpers-0#helper-076caedfd3dc2711): `bridge.MenuPresent()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-messenger"></a>

[Українська](UO-Commands-23#entry-api-uo-messenger) · [Русский](RU-UO-Commands-23#entry-api-uo-messenger) · [English](EN-UO-Commands-18#entry-api-uo-messenger) · [Deutsch](DE-UO-Commands-19#entry-api-uo-messenger) · [Français](FR-UO-Commands-19#entry-api-uo-messenger) · [Italiano](IT-UO-Commands-19#entry-api-uo-messenger) · [Español](ES-UO-Commands-19#entry-api-uo-messenger) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-messenger) · [日本語](JA-UO-Commands-21#entry-api-uo-messenger) · [한국어](KO-UO-Commands-20#entry-api-uo-messenger)

<a name="entry-api-uo-messenger-uomessenger"></a>
## UO.Messenger

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-messenger-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.Messenger(object? provider);
```

Створює об'єкт для текстових повідомлень та отримання повідомлень Telegram, Discord або Viber. Наприклад, скрипт може повідомити про закінчення збору ресурсів або перевірити запит зупинки від вказаного користувача. Створення об'єкта ще не підключає робота і нічого не відправляє.

<a name="entry-api-uo-messenger-параметри"></a>
### Параметри

- `provider` - string: "telegram", "discord" або "viber"; регістр не важливий. Інші значення викликають помилку.

<a name="entry-api-uo-messenger-повернене-значення"></a>
### Повернене значення

Object Messenger. Це не bool і не ID. ID повідомлень, відправників і чатів у цьому об'єкті завжди string: порівнюйте їх з рядками, не перетворюйте через Convert.ToInt32/Convert.ToDouble.

<a name="entry-api-uo-messenger-поведінка"></a>
### Поведінка

- `Provider() → string`; `Connected() → 1/0` (true/false): постачальник та результат останньої перевірки авторизації. Connected не гарантує доступність Інтернету цієї секунди.
- `Connect(token) → null`: перевіряє токен бота; `ConnectFromFile(path) → null`: читає токен UTF-8 з файлу до 1024 байт. Відносний шлях вважається від поточного папки скрипта. Повторне підключення вимагає Disconnect. Помилки можна перехопити Try/Catch.
- `Disconnect() → null`: припиняє локальний прийом, очищує токен та курсори; об'єкт можна знову підключити. `Dispose() → null`: закриває об'єкт остаточно.
- `SendMessage(text, recipient) → string`: ID прийнятого повідомлення. Параметри - текст і рядковий chat ID Telegram, channel ID Discord або ID передплатника Viber. Ліміти довжини: 4096/2000/7000 відповідно; також Viber JSON ≤30000 байт. Порожній текст заборонено. Discord не створює згадки everyone/ролей.
- `WatchChannel(channelId) → null`: Discord, запам'ятовує поточне останнє повідомлення та читає лише наступні. `WatchChannel(channelId, afterMessageId) → null`: починає після заданого рядкового ID; "0" включає історію. До 32 каналів на об'єкт.
- `Receive(timeoutSeconds) → Array`; `Receive()`: таймойт 0. Діапазон 0..20 секунд; пустий масив означає відсутність доступних текстових повідомлень. Telegram використовує long polling, Discord опитує вибрані канали, Viber читає чергу webhook. Запит може зайняти до 30 секунд.
- Кожен «MessengerMessage»: «`Id()`», «`SenderId()`», «`SenderName()`», «`ChatId()`», «`Text()`» → string. Поста Telegram від каналу може не бути SenderId. Вкладення, нетекстові події та повідомлення Discord від роботів не повертаються.
- `RetryAfter() → int`: скільки секунд чекати після обмеження сервісу. До закінчення цього терміну нові HTTP-запити не виконуються. Надсилання після збою не повторюється автоматично: сервер міг уже прийняти повідомлення.
- `StartReceiver(localPort, publicHttpsUrl) → int`: тільки Viber; порт 1..65535, повертає зайнятий локальний порт. Публічна HTTPS-адреса повинна закінчуватися /viber/ і заздалегідь пересилати POST на 127.0.0.1:порт/viber/ з вихідним тілом та заголовком підпису. Метод реєструє webhook у Viber.
- Потрібен токен бота, не пароль особистого облікового запису. Telegram з існуючим webhook відхиляється без його видалення. Discord вимагає прав читання/надсилання каналу та MESSAGE_CONTENT для доступного тексту; Viber відправляє користувачам, що підписалися.
- Receive зберігає курсор лише після розбору всієї пачки. Telegram/Discord повертають до 100 записів за запит; викликайте Receive знову для наступних пачок. Discord без другого аргументу WatchChannel пропускає стару історію.
- Viber перевіряє HMAC-SHA256 вихідного тіла. Черга - 100 повідомлень, повторні ID зберігаються для останніх 2048 доставок; переповнення дає HTTP 503 для повтору сервісом. Потрібен HTTPS-проксі з Content-Length; chunked-запити на локальному вході відхиляються.
- Токен не записується у профіль, текст помилок та історію аргументів Connect. Використовуйте ConnectFromFile, щоб не зберігати його в змінних скриптах, видимих ​​відладчику. Не публікуйте файли токенів.
- Створюйте об'єкт усередині процедури. Не більше 32 одночасно; Using/Dispose звільняє його раніше. При завершенні, помилці або зупинці скрипту всі його messenger-об'єкти закриваються. Закриття Viber-приймача не видаляє webhook у сервісу.
- Це текстовий інтерфейс: він не виконує отриманий текст як код і не підключає ігрові облікові записи. Умови довіри до відправника ставить сам скрипт.

<a name="entry-api-uo-messenger-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-messenger-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
dynamic messenger = UO.Messenger("telegram");
UO.Print(messenger.Provider());
messenger.Dispose();
```

<a name="entry-api-uo-messenger-1-telegram-повідомлення-після-завершення-роботи--прямий-скрипт"></a>
#### 1. Telegram: повідомлення після завершення роботи – прямий скрипт

**Параметри та порядок виконання:**

- Покладіть telegram-token.txt поряд зі скриптом, замініть 12345678 на свій chat ID. Приклад відправляє одне повідомлення та повертає рядковий ID; отримання відповіді сервера не підтверджує прочитання людиною.
- Вам потрібні власні налаштування бота. Приклади перевіряються локальними тестовими відповідями; вони не були надіслані реальним користувачам.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

<a name="entry-api-uo-messenger-2-discord-запит-зупинки-від-вибраного-користувача--функція-сценарію"></a>
#### 2. Discord: запит зупинки від вибраного користувача – функція сценарію

**Параметри та порядок виконання:**

- Вкажіть свій канал і ID дозволеного відправника. true означає, що за цю перевірку надійшов текст stop від нього; сам приклад не зупиняє рух. Цей результат можна використовувати за умови власного робочого циклу.
- Вам потрібні власні налаштування бота. Приклади перевіряються локальними тестовими відповідями; вони не були надіслані реальним користувачам.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-messenger-3-завантажити-налаштування-приймача-з-json-файлу---клас-сценарію"></a>
#### 3. Завантажити налаштування приймача з JSON-файлу - клас сценарію

**Параметри та порядок виконання:**

- System.Text.Json читає локальний port/publicUrl. Токен зберігається в окремому локальному файлі; реальні відправки не виконуються цим прикладом. Перевіряється довірений SenderId, а не довільний вхідний текст.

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-messenger-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-messenger-uomessengerprovider--uomessengerstring"></a>
#### `UO.Messenger(provider)` — `UO.Messenger(String)`

**Параметри:** `provider` (String)

**Результат:** `dynamic` / `Object`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionRuntime.CreateMessenger`](Runtime-Helpers-E#helper-e67c5ad95c8134c0).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private InjectionObject CreateMessenger(string provider)
        {
            var owner=NativeScriptResourceScope.Current??throw new StatementFailedException("Create messenger objects inside an active C# script execution.");owner.Checkpoint();
            var client=MessengerFactory!=null?MessengerFactory(provider,()=>owner.Cancellation,owner.Checkpoint):new Messaging.MessengerClient(provider,()=>owner.Cancellation,owner.Checkpoint);
            var resource=new MessengerObject(client,owner.Forget,file=>Path.GetFullPath(Path.Combine(paths.ScriptPath??string.Empty,file)));owner.Track(resource);return resource;
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mobilecanberenamed"></a>

[Українська](UO-Commands-23#entry-api-uo-mobilecanberenamed) · [Русский](RU-UO-Commands-23#entry-api-uo-mobilecanberenamed) · [English](EN-UO-Commands-18#entry-api-uo-mobilecanberenamed) · [Deutsch](DE-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [Français](FR-UO-Commands-20#entry-api-uo-mobilecanberenamed) · [Italiano](IT-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [Español](ES-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-mobilecanberenamed) · [日本語](JA-UO-Commands-21#entry-api-uo-mobilecanberenamed) · [한국어](KO-UO-Commands-20#entry-api-uo-mobilecanberenamed)

<a name="entry-api-uo-mobilecanberenamed-uomobilecanberenamed"></a>
## UO.MobileCanBeRenamed

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-mobilecanberenamed-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.MobileCanBeRenamed(object? mobID);
```

Перевіряє відомий клієнту ознака можливості перейменувати mobile.

<a name="entry-api-uo-mobilecanberenamed-параметри"></a>
### Параметри

- `mobID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Аргумент обов'язковий; для себе передайте self.

<a name="entry-api-uo-mobilecanberenamed-повернене-значення"></a>
### Повернене значення

int 1 — завантажений mobile має ознаку IsRenamable. int 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-mobilecanberenamed-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.

<a name="entry-api-uo-mobilecanberenamed-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-mobilecanberenamed-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.MobileCanBeRenamed("self");
UO.Print("MobileCanBeRenamed: " + Convert.ToString(result));
```

<a name="entry-api-uo-mobilecanberenamed-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Аргумент self явно вибирає свого персонажа. state — лише 1/0.
- Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.

```csharp
var state = UO.MobileCanBeRenamed("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-mobilecanberenamed-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на змінний lasttarget.
- Результат відноситься до поля IsRenamable. Дані оновлюються лише після отримання відповідного стану клієнтом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.MobileCanBeRenamed(target);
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

<a name="entry-api-uo-mobilecanberenamed-3-порівняти-стан-до-та-після-паузи--клас-сценарію"></a>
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
            var before = UO.MobileCanBeRenamed(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.MobileCanBeRenamed(target);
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
<a name="entry-api-uo-mobilecanberenamed-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-mobilecanberenamed-uomobilecanberenamedmobid--uomobilecanberenamedany"></a>
#### `UO.MobileCanBeRenamed(mobID)` — `UO.MobileCanBeRenamed(Any)`

**Параметри:** `mobID` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-4af8e6f6754d7046).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-morph"></a>

[Українська](UO-Commands-23#entry-api-uo-morph) · [Русский](RU-UO-Commands-23#entry-api-uo-morph) · [English](EN-UO-Commands-18#entry-api-uo-morph) · [Deutsch](DE-UO-Commands-19#entry-api-uo-morph) · [Français](FR-UO-Commands-20#entry-api-uo-morph) · [Italiano](IT-UO-Commands-19#entry-api-uo-morph) · [Español](ES-UO-Commands-19#entry-api-uo-morph) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-morph) · [日本語](JA-UO-Commands-21#entry-api-uo-morph) · [한국어](KO-UO-Commands-20#entry-api-uo-morph)

<a name="entry-api-uo-morph-uomorph"></a>
## UO.Morph

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-morph-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Morph(object? @type);
```

Локально змінює graphic поточного персонажа.

<a name="entry-api-uo-morph-параметри"></a>
### Параметри

- `type` - int body graphic або рядок type, що дозволяється ResolveType. 0 відновлює graphic, збережений у першому Morph; Ненульове число наводиться до ushort.

<a name="entry-api-uo-morph-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-morph-поведінка"></a>
### Поведінка

- Bridge.Morph без Player нічого не змінює. Під час першого виклику зберігає _originalGraphic, потім надає Player.Graphic. Runtime оновлює ticksAnim=Timer, навіть якщо Player відсутній.
- Це локальний зовнішній вигляд, не серверна трансформація й не зміна раси/доступних навичок. Значення за межами ushort не перевіряються цією функцією bridge і приводяться до 16 бітів.

<a name="entry-api-uo-morph-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-morph-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="entry-api-uo-morph-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Локально змінює graphic поточного персонажа.

```csharp
UO.Morph("0x0190");
```

<a name="entry-api-uo-morph-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.Morph без Player нічого не змінює. Під час першого виклику зберігає _originalGraphic, потім надає Player.Graphic. Runtime оновлює ticksAnim=Timer, навіть якщо Player відсутній.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Morph(0);
    return null;
}
```

<a name="entry-api-uo-morph-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це локальний зовнішній вигляд, не серверна трансформація й не зміна раси/доступних навичок. Значення за межами ushort не перевіряються цією функцією bridge і приводяться до 16 бітів.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-morph-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-morph-uomorphtype--uomorphinteger"></a>
#### `UO.Morph(type)` — `UO.Morph(Integer)`

**Параметри:** `type` (Integer/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](Runtime-Helpers-6#helper-602327d3972ac4dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](Runtime-Helpers-1#helper-1cd0af3bc01b64c1): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a name="entry-api-uo-morph-uomorphtype--uomorphstring"></a>
#### `UO.Morph(type)` — `UO.Morph(String)`

**Параметри:** `type` (Integer/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](Runtime-Helpers-5#helper-5a9beab88b0c9f6f).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](Runtime-Helpers-6#helper-602327d3972ac4dc): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveboat"></a>

[Українська](UO-Commands-23#entry-api-uo-moveboat) · [Русский](RU-UO-Commands-23#entry-api-uo-moveboat) · [English](EN-UO-Commands-18#entry-api-uo-moveboat) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveboat) · [Français](FR-UO-Commands-20#entry-api-uo-moveboat) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveboat) · [Español](ES-UO-Commands-19#entry-api-uo-moveboat) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveboat) · [日本語](JA-UO-Commands-21#entry-api-uo-moveboat) · [한국어](KO-UO-Commands-20#entry-api-uo-moveboat)

<a name="entry-api-uo-moveboat-uomoveboat"></a>
## UO.MoveBoat

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-moveboat-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MoveBoat(object? direction, object? speed);
```

Запитує напрямок та швидкість руху човна.

<a name="entry-api-uo-moveboat-параметри"></a>
### Параметри

- `direction` - int, молодші 3 біта задають напрямок 0..7: N,NE,E,SE,S,SW,W,NW.
- `speed` — int, обмежується до 0..255 і наводиться до byte; 0 — запит на зупинку. Код протоколу, не швидкість клітинах/секунду.

<a name="entry-api-uo-moveboat-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-moveboat-поведінка"></a>
### Поведінка

- Bridge.MoveBoat викликає BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Поточний човен та право керування визначаються клієнтом/сервером.
- Не переміщає персонажа Pathfinder, не чекає кроку і не повертає координати човна. Сервер може відхилити запит.

<a name="entry-api-uo-moveboat-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-moveboat-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="entry-api-uo-moveboat-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує напрямок та швидкість руху човна.

```csharp
UO.MoveBoat(0, 1);
```

<a name="entry-api-uo-moveboat-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.MoveBoat викликає BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Поточний човен та право керування визначаються клієнтом/сервером.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="entry-api-uo-moveboat-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не переміщає персонажа Pathfinder, не чекає кроку і не повертає координати човна. Сервер може відхилити запит.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveboat-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-moveboat-uomoveboatdirection-speed--uomoveboatanyany"></a>
#### `UO.MoveBoat(direction, speed)` — `UO.MoveBoat(Any,Any)`

**Параметри:** `direction` (Any), `speed` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7779ba0956bfcc20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveitem"></a>

[Українська](UO-Commands-23#entry-api-uo-moveitem) · [Русский](RU-UO-Commands-23#entry-api-uo-moveitem) · [English](EN-UO-Commands-18#entry-api-uo-moveitem) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveitem) · [Français](FR-UO-Commands-20#entry-api-uo-moveitem) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveitem) · [Español](ES-UO-Commands-19#entry-api-uo-moveitem) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveitem) · [日本語](JA-UO-Commands-21#entry-api-uo-moveitem) · [한국어](KO-UO-Commands-20#entry-api-uo-moveitem)

<a name="entry-api-uo-moveitem-uomoveitem"></a>
## UO.MoveItem

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-moveitem-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.MoveItem(object? id);
int UO.MoveItem(object? id, object? amount);
int UO.MoveItem(object? id, object? amount, object? targetContainer);
int UO.MoveItem(object? item, object? amount, object? container, object? x);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y);
int UO.MoveItem(object? id, object? amount, object? targetContainer, object? x, object? y, object? z);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout, object? waitConfirmation);
```

Переносить один конкретний предмет/стек по serial: захоплення і скидання у контейнер чи землю.

<a name="entry-api-uo-moveitem-параметри"></a>
### Параметри

- `id` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `item` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `amount` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це НЕ число стопок, яке обмежує MassMove. За замовчуванням 0.
- `targetContainer` — Serial контейнера або встановлене ім'я AddObject; backpack/self/my вибирають рюкзак, receiving/catchbag - SetCatchBag, а без нього рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, коли дозволяються в потрібний контейнер. ground або 0 явно вибирає землю; -1 - колишній селектор рюкзака. Невідоме чи невстановлене ім'я викликає помилку до захоплення предмета. Без аргументу призначення використовується рюкзак.
- `container` — Serial контейнера або встановлене ім'я AddObject; backpack/self/my вибирають рюкзак, receiving/catchbag - SetCatchBag, а без нього рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, коли дозволяються в потрібний контейнер. ground або 0 явно вибирає землю; -1 - колишній селектор рюкзака. Невідоме чи невстановлене ім'я викликає помилку до захоплення предмета. Без аргументу призначення використовується рюкзак.
- `x` — При контейнері — X у гампі, за замовчуванням 65535 (автоматично). При землі світова X, за умовчанням X персонажа.
- `y` - Y в гампі або світова Y; за промовчанням 65535 для контейнера або Y персонажа для землі.
- `z` — Висота, за умовчанням 0 у контейнері чи Z персонажа землі.
- `timeout` - Сьомий аргумент: максимум очікування в мс, за умовчанням 1000; негативне значення прирівнюється до 0. Використовується лише з восьмим waitConfirmation=true.
- `waitConfirmation` — Восьмий аргумент: true/1 включає очікування зміни світу, що спостерігається; false/0 (за промовчанням) повертає результат відправки запиту.

<a name="entry-api-uo-moveitem-повернене-значення"></a>
### Повернене значення

int 1 - клієнт прийняв запит захоплення та скидання; 0 — Виконати запит не вдалося. При waitConfirmation=true одиниця додатково вимагає зміни контейнера/координат або зменшення вихідного стека. Це не serial нового стека і не число перенесених елементів. Сервер може відмовити у дії.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-moveitem-поведінка"></a>
### Поведінка

- Підтримуються всі довжини від 1 до 8 аргументів. При заданому x можна опустити y/z: для них застосовуються описані стандартні значення.
- Відоме ім'я призначення дозволяється до захоплення. Для землі використовуйте явно ground/0; друкарська помилка в імені не повинна скидати предмет на підлогу.
- Предмет може бути в скрині, сумці або рюкзаку: ground задає призначення на землі незалежно від вихідного контейнера. У першому аргументі вказується serial самого предмета, а не скрині і не type. Команда сама виконує захоплення; Попередньо брати предмет мишею не потрібно.
- При включеному DropCheckCoord скидання на землю далі двох клітин відхиляється. Сервер додатково перевіряє доступність місця. X/Y - клітини карти, а не пікселі гампа; Z — висота вибраної поверхні, зокрема негативна. Для контейнера X/Y, як і раніше, означають місце всередині його гампа.
- Очікування підтвердження використовує стан світу клієнта: для часткового стека — зменшення кількості, цілого — контейнер, землі ще X/Y/Z. Всередині контейнера точне місце гампа цим очікуванням не підтверджується; зникнення/злиття стека може ускладнити перевірку.
- Це не є підтвердженням окремого transaction ID. Якщо предмет вже був у тому самому контейнері, збіг контейнера не доводить нове переміщення всередині гампа.

<a name="entry-api-uo-moveitem-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-moveitem-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="entry-api-uo-moveitem-1-весь-предмет-у-рюкзак--прямий-скрипт"></a>
#### 1. Весь предмет у рюкзак – прямий скрипт

**Параметри та порядок виконання:**

- loot - ім'я AddObject; amount відсутня і дорівнює 0, призначення рюкзак.
- Передається один предмет/стос, а не всі предмети певного типу.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="entry-api-uo-moveitem-2-частина-стека-в-конкретне-місце-скрині---функція-сценарію"></a>
#### 2. Частина стека в конкретне місце скрині - функція сценарію

**Параметри та порядок виконання:**

- amount=10 одиниць одного стоси, chest - ім'я контейнера, x/y=60/70 усередині гампа, z=0.
- Кількість не має значення «десять стопок», прийнятого у MassMove.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="entry-api-uo-moveitem-3-земля-під-персонажем--клас-сценарію"></a>
#### 3. Земля під персонажем – клас сценарію

**Параметри та порядок виконання:**

- ground явно вибирає землю; відсутні X/Y/Z беруться у персонажа.
- Для іншої точки передайте її світові координати з огляду на дальність і DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="entry-api-uo-moveitem-4-від-скрині-до-землі-поруч-з-персонажем---прямий-сценарій"></a>
#### 4. Від скрині до землі поруч з персонажем - прямий сценарій

**Параметри та порядок виконання:**

- ground_item - збережений serial вибраного предмета у відкритій скрині. Вихідна скриня окремим параметром не передається. amount=0 бере весь стек; наприклад, 10 візьме до десяти одиниць цього стека.
- ground явно вибирає землю. x/y - абсолютні координати клітини на одну клітину по X від персонажа; z береться у персонажа і підходить, якщо сусідня поверхня на тій самій висоті. На сходах, столі або іншому поверсі задайте фактичну Z потрібної поверхні.
- sent=1 означає надсилання запиту клієнтом; без восьмого параметра підтвердження сервера не очікується. Значення 0 означає, що виконати запит не вдалося. Це числовий прапор int 1/0: перевіряйте sent != 0 або sent == 0; порівняння з bool неприпустимо.
- Для скидання безпосередньо під ноги достатньо UO.MoveItem('ground_item', 0, 'ground'): всі три координати будуть взяті у персонажа. Для приміщення всередину скрині замість ground вкажіть serial/ім'я скрині та координати її гампа.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitem-5-запросити-підтвердження-що-спостерігається--функція-сценарію"></a>
#### 5. Запросити підтвердження, що спостерігається — функція сценарію

**Параметри та порядок виконання:**

- timeout=1500 мс використовується, тому що waitConfirmation=true. x/y=-1 - автоматичне місце.
- 0 може означати тайм-аут вже надісланого запиту. Не повторюйте перенесення наосліп; Перевірте поточний стан предмета.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveitem-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-moveitem-uomoveitemid--uomoveitemany"></a>
#### `UO.MoveItem(id)` — `UO.MoveItem(Any)`

**Параметри:** `id` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](Runtime-Helpers-8#helper-868ad4e4b2e9184f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount--uomoveitemanyany"></a>
#### `UO.MoveItem(id, amount)` — `UO.MoveItem(Any,Any)`

**Параметри:** `id` (Any), `amount` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](Runtime-Helpers-4#helper-401eee3cd0f92b94).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount-targetcontainer--uomoveitemanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer)` — `UO.MoveItem(Any,Any,Any)`

**Параметри:** `id` (Any), `amount` (Any), `targetContainer` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](Runtime-Helpers-8#helper-8a3ec2864d6ecb61).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x--uomoveitemanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x)` — `UO.MoveItem(Any,Any,Any,Any)`

**Параметри:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y--uomoveitemanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y)` — `UO.MoveItem(Any,Any,Any,Any,Any)`

**Параметри:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount-targetcontainer-x-y-z--uomoveitemanyanyanyanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer, x, y, z)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any)`

**Параметри:** `id` (Any), `amount` (Any), `targetContainer` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](Runtime-Helpers-C#helper-c6ff602978ef5c0f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer, x, y, z })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout--uomoveitemanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout-waitconfirmation--uomoveitemanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout, waitConfirmation)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any), `waitConfirmation` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveitems"></a>

[Українська](UO-Commands-23#entry-api-uo-moveitems) · [Русский](RU-UO-Commands-23#entry-api-uo-moveitems) · [English](EN-UO-Commands-18#entry-api-uo-moveitems) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveitems) · [Français](FR-UO-Commands-20#entry-api-uo-moveitems) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveitems) · [Español](ES-UO-Commands-19#entry-api-uo-moveitems) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveitems) · [日本語](JA-UO-Commands-21#entry-api-uo-moveitems) · [한국어](KO-UO-Commands-20#entry-api-uo-moveitems)

<a name="entry-api-uo-moveitems-uomoveitems"></a>
## UO.MoveItems

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-moveitems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.MoveItems(object? container, object? itemsType, object? itemsColor, object? moveIntoID, object? x, object? y, object? z, object? delayMS);
```

Перекладає всі відповідні предмети безпосередньо з одного контейнера в інший або землю. Предмети вибираються за graphic та hue; кожен стос переноситься цілком. Це перенесення речей, а чи не ходьба персонажа і інтерактивне включення MassMove.

<a name="entry-api-uo-moveitems-параметри"></a>
### Параметри

- `container` — Serial вихідного контейнера, наприклад backpack, "backpack", ім'я AddObject або hex-ID. Вміст має бути вже завантажений. 0 не є допустимим джерелом; ground не вибирає речі навколо персонажа. Для рюкзака вказуйте backpack, а не self.
- `itemsType` — Graphic предмета, наприклад 0x0EED — золото. Чи не ID речі та не тіло mobile. Негативне число або 0xFFFF - всі типи. Масив/маска типів не приймається.
- `itemsColor` - Hue речі. -1 (або інше від'ємне число) і 0xFFFF - будь-який; 0 — лише hue 0. Чи не serial і не notoriety.
- `moveIntoID` — Serial контейнер призначення або об'єктний аліас. Для свого рюкзака – backpack. Для землі – число 0 (також ground/"ground"/UO.Ground()). Джерело та призначення повинні відрізнятися. -1 не є скороченням backpack у цій команді. Self - serial mobile, а не автоматичне встановлення його рюкзака.
- `x` — При ненульовому контейнері — позиція ВСЕРЕДИНІ його гампа; -1,-1 залишають розміщення серверу. При землі - світові координати 0..65535, обидві обов'язкові та невід'ємні. Чи не екранні пікселі ігрового світу і не кінцева точка маршруту.
- `y` — При ненульовому контейнері — позиція ВСЕРЕДИНІ його гампа; -1,-1 залишають розміщення серверу. При землі - світові координати 0..65535, обидві обов'язкові та невід'ємні. Чи не екранні пікселі ігрового світу і не кінцева точка маршруту.
- `z` - Висота світу при викладанні на землю; використовуйте реальну висоту місця (протокольний діапазон -128..127). У контейнерному прикладі вказують 0. Це не індекс шару екіпірування.
- `delayMS` — Затримка між прийнятими запитами в мілісекундах. Реально застосовується max(?GrabDelay?, max(?0?, DelayMS)); очікування є також після останнього відправленого перенесення. 350 не означає 350 предметів і не гарантує підтвердження за 350 мс.

<a name="entry-api-uo-moveitems-повернене-значення"></a>
### Повернене значення

Зареєструватись object? фактично повертає int 1/true, якщо прийнято хоча б один запит перенесення, інакше 0/false. Це не кількість предметів і не гарантія перенесення всіх збігів. Перевірте вміст після відповіді сервера. Аварійне скасування перериває процедуру і має повертати false.

<a name="entry-api-uo-moveitems-поведінка"></a>
### Поведінка

- Усі вісім аргументів обов'язкові. Одноразово створюється перелік прямих дочірніх предметів вихідного контейнера; рекурсивного обходу немає. Вкладений мішок, що потрапив до списку, переміщається як один предмет разом із вмістом, а не розпаковується.
- Бере весь поточний стос кожного збігу. Межа кількості предметів чи одиниць цією командою не задається; для таких сценаріїв дивіться [UO.MassMove](UO-Commands-22#entry-api-uo-massmove). Ignore не використовується як додатковий фільтр для цієї вибірки.
- Перед кожною дією повторно перевіряє, що предмет у вихідному контейнері. Заборона вкласти контейнер у себе/нащадок та недоступність предмета можуть призвести до пропуску. Черга не є транзакцією: вже надіслані дії не відкочуються.
- При source=0, однакових source/destination або землі з негативними X/Y повертає 0 і повідомляє помилку. Сервер визначає дозвіл, дальність, місткість та остаточний результат. Не виконуйте одночасно інші операції з піднятими речами.

<a name="entry-api-uo-moveitems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-moveitems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-moveitems-1-зібрати-золото-з-вибраної-скрині-в-рюкзак---прямий-скрипт"></a>
#### 1. Зібрати золото з вибраної скрині в рюкзак - прямий скрипт

**Параметри та порядок виконання:**

- 0x0EED - type золота; -1 в ItemsColor - будь-який hue. -1,-1 після backpack - автоматичне положення в гампі, а не земля. 350 мс - мінімальна бажана затримка, з урахуванням GrabDelay. Усі прямі стоси золота беруться цілком.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitems-2-покласти-бинти-в-задане-місце-гампа-скрині---функція-сценарію"></a>
#### 2. Покласти бинти в задане місце гампа скрині - функція сценарію

**Параметри та порядок виконання:**

- 0x0E21 - бинти, не тіло людини. backpack - джерело, destination - serial скрині. Усі збіги прямують в одну точку 30,40; сервер може об'єднати стоси або скоригувати положення.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitems-3-викласти-всі-прямі-стоси-вибраного-type-поряд-на-землю---клас-сценарію"></a>
#### 3. Викласти всі прямі стоси вибраного type поряд на землю - клас сценарію

**Параметри та порядок виконання:**

- itemType задає тип, не кількість; переносяться всі його прямі стоси в рюкзаку. X+1/Y/Z — приклад сусідньої точки на одній висоті: при схилі/стіні оберіть правильну координату. 0 призначення є обов'язковим для світового режиму. true говорить лише про прийнятий запит, не про звільнений рюкзак.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveitems-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-moveitems-uomoveitemscontainer-itemstype-itemscolor-moveintoid-x-y-z-delayms--uomoveitemsanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItems(container, itemsType, itemsColor, moveIntoID, x, y, z, delayMS)` — `UO.MoveItems(Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `container` (Any), `itemsType` (Any), `itemsColor` (Any), `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any), `delayMS` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-4bd96a4eb4b62879).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveoff"></a>

<a name="entry-api-uo-moveoff-uomoveoff"></a>
## UO.MoveOff

[Українська](UO-Topic-movement#uo-moveoff) · [Русский](RU-UO-Topic-movement#uo-moveoff) · [English](EN-UO-Topic-movement#uo-moveoff) · [Deutsch](DE-UO-Topic-movement#uo-moveoff) · [Français](FR-UO-Topic-movement#uo-moveoff) · [Italiano](IT-UO-Topic-movement#uo-moveoff) · [Español](ES-UO-Topic-movement#uo-moveoff) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveoff) · [日本語](JA-UO-Topic-movement#uo-moveoff) · [한국어](KO-UO-Topic-movement#uo-moveoff)

<a name="entry-api-uo-moveoff-uo-moveoff-c-сигнатури"></a>
<a name="entry-api-uo-moveoff-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MoveOff();
```


<a name="entry-api-uo-moveoff-uo-moveoff-параметри"></a>
<a name="entry-api-uo-moveoff-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-moveoff-uo-moveoff-повернене-значення"></a>
<a name="entry-api-uo-moveoff-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="entry-api-uo-moveoff-uo-moveoff-поведінка"></a>
<a name="entry-api-uo-moveoff-поведінка"></a>
### Поведінка

- Змінює прапор MoveEnabled у стані runtime. Це не універсальне блокування персонажа: MoveXYZ, Step і миша не керуються цим прапором.
- MoveOff не зупиняє вже працюючий Pathfinder; йому потрібна MoverStop.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-moveoff-uo-moveoff-самостійні-c-скрипти"></a>
<a name="entry-api-uo-moveoff-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-moveoff-uo-moveoff-простий-приклад"></a>
<a name="entry-api-uo-moveoff-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="entry-api-uo-moveoff-uo-moveoff-1-змінити-роздільну-здатність-клавіш--прямий-скрипт"></a>
<a name="entry-api-uo-moveoff-1-змінити-роздільну-здатність-клавіш--прямий-скрипт"></a>
#### 1. Змінити роздільну здатність клавіш — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.

```csharp
UO.MoveOff();
```

<a name="entry-api-uo-moveoff-uo-moveoff-3-вимкнути-кроки-та-окремо-зняти-автоматичний-маршрут--клас-сценарію"></a>
<a name="entry-api-uo-moveoff-3-вимкнути-кроки-та-окремо-зняти-автоматичний-маршрут--клас-сценарію"></a>
#### 3. Вимкнути кроки та окремо зняти автоматичний маршрут – клас сценарію

**Параметри та порядок виконання:**

- Дві команди керують різними механізмами руху.
- Move() читає автоматичний маршрут; не вважайте його перевіркою MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveoff-uo-moveoff-реалізація-команди"></a>
<a name="entry-api-uo-moveoff-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-moveoff-uo-moveoff-uomoveoff--uomoveoff"></a>
<a name="entry-api-uo-moveoff-uomoveoff--uomoveoff"></a>
#### `UO.MoveOff()` — `UO.MoveOff()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](Runtime-Helpers-E#helper-ea8c1cf03da978bf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(false)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveoff-uo-moveon"></a>


<a name="entry-api-uo-moveon"></a>

<a name="entry-api-uo-moveon-uomoveon"></a>
## UO.MoveOn

[Українська](UO-Topic-movement#uo-moveon) · [Русский](RU-UO-Topic-movement#uo-moveon) · [English](EN-UO-Topic-movement#uo-moveon) · [Deutsch](DE-UO-Topic-movement#uo-moveon) · [Français](FR-UO-Topic-movement#uo-moveon) · [Italiano](IT-UO-Topic-movement#uo-moveon) · [Español](ES-UO-Topic-movement#uo-moveon) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveon) · [日本語](JA-UO-Topic-movement#uo-moveon) · [한국어](KO-UO-Topic-movement#uo-moveon)

<a name="entry-api-uo-moveon-uo-moveon-c-сигнатури"></a>
<a name="entry-api-uo-moveon-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MoveOn();
```


<a name="entry-api-uo-moveon-uo-moveon-параметри"></a>
<a name="entry-api-uo-moveon-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-moveon-uo-moveon-повернене-значення"></a>
<a name="entry-api-uo-moveon-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="entry-api-uo-moveon-uo-moveon-поведінка"></a>
<a name="entry-api-uo-moveon-поведінка"></a>
### Поведінка

- Змінює прапор MoveEnabled у стані runtime. Це не універсальне блокування персонажа: MoveXYZ, Step і миша не керуються цим прапором.
- MoveOff не зупиняє вже працюючий Pathfinder; йому потрібна MoverStop.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-moveon-uo-moveon-самостійні-c-скрипти"></a>
<a name="entry-api-uo-moveon-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-moveon-uo-moveon-простий-приклад"></a>
<a name="entry-api-uo-moveon-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="entry-api-uo-moveon-uo-moveon-1-змінити-роздільну-здатність-клавіш--прямий-скрипт"></a>
<a name="entry-api-uo-moveon-1-змінити-роздільну-здатність-клавіш--прямий-скрипт"></a>
#### 1. Змінити роздільну здатність клавіш — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.

```csharp
UO.MoveOn();
```

<a name="entry-api-uo-moveon-uo-moveon-реалізація-команди"></a>
<a name="entry-api-uo-moveon-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-moveon-uo-moveon-uomoveon--uomoveon"></a>
<a name="entry-api-uo-moveon-uomoveon--uomoveon"></a>
#### `UO.MoveOn()` — `UO.MoveOn()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOn`](Runtime-Helpers-3#helper-390b4557b5fb67a5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(true)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveon-uo-movexy"></a>


<a name="entry-api-uo-moverstop"></a>

<a name="entry-api-uo-moverstop-uomoverstop"></a>
## UO.MoverStop

[Українська](UO-Topic-movement#uo-moverstop) · [Русский](RU-UO-Topic-movement#uo-moverstop) · [English](EN-UO-Topic-movement#uo-moverstop) · [Deutsch](DE-UO-Topic-movement#uo-moverstop) · [Français](FR-UO-Topic-movement#uo-moverstop) · [Italiano](IT-UO-Topic-movement#uo-moverstop) · [Español](ES-UO-Topic-movement#uo-moverstop) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moverstop) · [日本語](JA-UO-Topic-movement#uo-moverstop) · [한국어](KO-UO-Topic-movement#uo-moverstop)

<a name="entry-api-uo-moverstop-uo-moverstop-c-сигнатури"></a>
<a name="entry-api-uo-moverstop-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MoverStop();
```

Зупиняє автоматичний маршрут Pathfinder.

<a name="entry-api-uo-moverstop-uo-moverstop-параметри"></a>
<a name="entry-api-uo-moverstop-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-moverstop-uo-moverstop-повернене-значення"></a>
<a name="entry-api-uo-moverstop-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="entry-api-uo-moverstop-uo-moverstop-поведінка"></a>
<a name="entry-api-uo-moverstop-поведінка"></a>
### Поведінка

- Знімає локальний автоматичний рух. Вже надіслані кроки та серверні підтвердження не відгукуються.
- Це не TerminateAll: виконання інших рядків скрипту та інших процедур продовжується.

<a name="entry-api-uo-moverstop-uo-moverstop-самостійні-c-скрипти"></a>
<a name="entry-api-uo-moverstop-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-moverstop-uo-moverstop-простий-приклад"></a>
<a name="entry-api-uo-moverstop-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="entry-api-uo-moverstop-uo-moverstop-1-зняти-маршрут--прямий-скрипт"></a>
<a name="entry-api-uo-moverstop-1-зняти-маршрут--прямий-скрипт"></a>
#### 1. Зняти маршрут – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Команда не повертає коду успіху.

```csharp
UO.MoverStop();
```

<a name="entry-api-uo-moverstop-uo-moverstop-2-зупинити-лише-за-активного-маршруту--функція-сценарію"></a>
<a name="entry-api-uo-moverstop-2-зупинити-лише-за-активного-маршруту--функція-сценарію"></a>
#### 2. Зупинити лише за активного маршруту — функція сценарію

**Параметри та порядок виконання:**

- Move() читає автоматичний рух.
- Print – локальне повідомлення скрипта; воно не є підтвердженням сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moverstop-uo-moverstop-3-припинити-рух-та-перевірити-позицію--клас-сценарію"></a>
<a name="entry-api-uo-moverstop-3-припинити-рух-та-перевірити-позицію--клас-сценарію"></a>
#### 3. Припинити рух та перевірити позицію – клас сценарію

**Параметри та порядок виконання:**

- UO.Wait=100 мс дає клієнту обробити чергові події.
- Після зупинки координати читаються окремо; затримка не гарантує отримання всіх підтверджень мережі.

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moverstop-uo-moverstop-реалізація-команди"></a>
<a name="entry-api-uo-moverstop-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-moverstop-uo-moverstop-uomoverstop--uomoverstop"></a>
<a name="entry-api-uo-moverstop-uomoverstop--uomoverstop"></a>
#### `UO.MoverStop()` — `UO.MoverStop()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-cb77bbb81037f93d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moverstop-uo-moving"></a>


<a name="entry-api-uo-moving"></a>

<a name="entry-api-uo-moving-uomoving"></a>
## UO.Moving

[Українська](UO-Topic-movement#uo-moving) · [Русский](RU-UO-Topic-movement#uo-moving) · [English](EN-UO-Topic-movement#uo-moving) · [Deutsch](DE-UO-Topic-movement#uo-moving) · [Français](FR-UO-Topic-movement#uo-moving) · [Italiano](IT-UO-Topic-movement#uo-moving) · [Español](ES-UO-Topic-movement#uo-moving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moving) · [日本語](JA-UO-Topic-movement#uo-moving) · [한국어](KO-UO-Topic-movement#uo-moving)

<a name="entry-api-uo-moving-uo-moving-c-сигнатури"></a>
<a name="entry-api-uo-moving-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Moving();
```

Поточне переміщення персонажа клієнтською картою.

<a name="entry-api-uo-moving-uo-moving-параметри"></a>
<a name="entry-api-uo-moving-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-moving-uo-moving-повернене-значення"></a>
<a name="entry-api-uo-moving-повернене-значення"></a>
### Повернене значення

Повертає ціле число. `1` означає поточний крок на іншу клітину. `0` означає зупинку, поворот на місці або очікування розрахунку.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-moving-uo-moving-поведінка"></a>
<a name="entry-api-uo-moving-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-moving-uo-moving-самостійні-c-скрипти"></a>
<a name="entry-api-uo-moving-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-moving-uo-moving-простий-приклад"></a>
<a name="entry-api-uo-moving-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="entry-api-uo-moving-uo-moving-1-перевірити-власний-стан--прямий-скрипт"></a>
<a name="entry-api-uo-moving-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки читають self. active — число 1 або 0; текст повідомлення є прикладом обробки гілок.
- Повертає ціле число. `1` означає поточний крок на іншу клітину. `0` означає зупинку, поворот на місці або очікування розрахунку.

```csharp
var active = UO.Moving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moving-uo-moving-2-перевірка-наявності-символу-є-функцією-сценарію"></a>
<a name="entry-api-uo-moving-2-перевірка-наявності-символу-є-функцією-сценарію"></a>
#### 2. Перевірка наявності символу є функцією сценарію

**Параметри та порядок виконання:**

- У команди немає аргументу об'єкта: навіть після Exists (self) вона читає лише власний стан.
- Exists(self) перевіряє завантаженість гравця окремо від запитуваного прапора. Між перевірками світ може змінитися.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.Moving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moving-uo-moving-3-помітити-зміну-стану-без-нескінченного-очікування--клас-сценарію"></a>
<a name="entry-api-uo-moving-3-помітити-зміну-стану-без-нескінченного-очікування--клас-сценарію"></a>
#### 3. Помітити зміну стану без нескінченного очікування – клас сценарію

**Параметри та порядок виконання:**

- Два виклики без аргументів читають self; UO.Wait(500) - пауза півсекунди.
- Порівнюються два знімки прапора. Перехід між знімками може бути пропущений; це не передплата всіх серверних подій.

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
        var before = UO.Moving();
        await Delay(500);
        var after = UO.Moving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moving-uo-moving-реалізація-команди"></a>
<a name="entry-api-uo-moving-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-moving-uo-moving-uomoving--uomoving"></a>
<a name="entry-api-uo-moving-uomoving--uomoving"></a>
#### `UO.Moving()` — `UO.Moving()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Moving]`](Runtime-Helpers-F#helper-f340681abf4115e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsMoving()
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](API-UO-LimitMove) — Межа дальності руху. Для дальності використовується UO.LimitMove: 2000 за промовчанням, 0 — без межі. Прихованих меж 4096 кроків/вузлів та 10000 вузлів немає. Робота розбита на порції з можливістю Stop. GetPathArray враховує числовий поріг moveThroughNPC і налаштування moveOpenDoor.


<a name="entry-api-uo-msg"></a>

[Українська](UO-Commands-23#entry-api-uo-msg) · [Русский](RU-UO-Commands-23#entry-api-uo-msg) · [English](EN-UO-Commands-18#entry-api-uo-msg) · [Deutsch](DE-UO-Commands-19#entry-api-uo-msg) · [Français](FR-UO-Commands-20#entry-api-uo-msg) · [Italiano](IT-UO-Commands-19#entry-api-uo-msg) · [Español](ES-UO-Commands-19#entry-api-uo-msg) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-msg) · [日本語](JA-UO-Commands-21#entry-api-uo-msg) · [한국어](KO-UO-Commands-20#entry-api-uo-msg)

<a name="entry-api-uo-msg-uomsg"></a>
## UO.Msg

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-msg-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Msg(object? message);
```

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.

<a name="entry-api-uo-msg-параметри"></a>
### Параметри

<a name="entry-api-uo-msg-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-msg-поведінка"></a>
### Поведінка

- Повідомлення йде в нижню ліву область ігрового вікна та локальний журнал. Копія доступна у виведенні IDE. У загальному журналі менеджера увімкніть фільтр повідомлень скриптів (script): запис доступний і без вікна. Фільтр серверних системних повідомлень (system) такі записи не вибирає. Мережевий пакет мови не надсилається. Для напису над головою є UO.CharPrint.
- `UO.Print` додає новий запис до журналу ігрових повідомлень: спочатку прочитайте або збережіть потрібний рядок/результат пошуку, а потім запишіть діагностичне повідомлення. У швидкому циклі записуйте повідомлення за змін, а не на кожній ітерації.
- Без кольору використовується hue 0x03B2. UO.Print(text, color) приймає текст першим; UO.ColorPrint(color, text) - колір першим.
- Незважаючи на Server в імені або подібність до мережного повідомлення, команда тільки друкує локальний текст. Щоб говорити у світ, використовуйте UO.Say.
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.Say](UO-Commands-26#entry-api-uo-say) · [UO.ConColor](UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-msg-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-msg-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком і не повертає значення (`void`). Текст повідомлення наведено безпосередньо у виклику.

```csharp
UO.Msg("Hello from C#");
```

<a name="entry-api-uo-msg-1-короткий-звіт---прямий-скрипт"></a>
#### 1. Короткий звіт - прямий скрипт

**Параметри та порядок виконання:**

- processed = 12 - демонстраційне число вже оброблених предметів. Convert.ToString перетворює його на рядок. Цей приклад лише повідомляє число, що сам предмети не переносить.

```csharp
var processed = 12;
UO.Msg("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-msg-2-попередження-про-перевантаження--функція-сценарію"></a>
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
        UO.Msg("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-msg-3-повідомляти-лише-про-зміну-ваги--клас-сценарію"></a>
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
            UO.Msg("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-msg-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-msg-uomsgmessage--uomsgstring"></a>
#### `UO.Msg(message)` — `UO.Msg(String)`

**Параметри:** `message` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Msg`](Runtime-Helpers-0#helper-0153fb60b97570b9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-name"></a>

[Українська](UO-Commands-23#entry-api-uo-name) · [Русский](RU-UO-Commands-23#entry-api-uo-name) · [English](EN-UO-Commands-18#entry-api-uo-name) · [Deutsch](DE-UO-Commands-19#entry-api-uo-name) · [Français](FR-UO-Commands-20#entry-api-uo-name) · [Italiano](IT-UO-Commands-19#entry-api-uo-name) · [Español](ES-UO-Commands-19#entry-api-uo-name) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-name) · [日本語](JA-UO-Commands-21#entry-api-uo-name) · [한국어](KO-UO-Commands-20#entry-api-uo-name)

<a name="entry-api-uo-name-uoname"></a>
## UO.Name

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-name-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.Name();
```

Читає ім'я персонажа.

<a name="entry-api-uo-name-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-name-повернене-значення"></a>
### Повернене значення

string – відоме клієнту ім'я. Порожній рядок означає порожнє/невідоме значення або відсутність об'єкта. Це не serial та не шлях профілю. Ігрове ім'я/титул не перекладається мовою IDE.

<a name="entry-api-uo-name-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-name-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-name-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="entry-api-uo-name-1-показати-текст-після-входу--прямий-скрипт"></a>
#### 1. Показати текст після входу – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає: читається self.
- Порожній рядок опрацьовується явно; це не текст "0".

```csharp
var text = UO.Name();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-name-2-додати-текст-до-повідомлення-журналу--функція-сценарію"></a>
#### 2. Додати текст до повідомлення журналу — функція сценарію

**Параметри та порядок виконання:**

- Читається свій персонаж, значення зберігається рядком.
- Оператор + з'єднує рядки; Convert.ToString для цього результату не потрібний.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="entry-api-uo-name-3-порівняти-два-знімки--клас-сценарію"></a>
#### 3. Порівняти два знімки – клас сценарію

**Параметри та порядок виконання:**

- Обидва виклики відносяться до self; UO.Wait задає паузу 1000 мс.
- Різниця може означати оновлення даних або вихід зі світу. Приклад не змінює ім'я чи титул.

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
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-name-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-name-uoname--uoname"></a>
#### `UO.Name()` — `UO.Name()`

**Параметри:** Немає параметрів.

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`](Runtime-Helpers-3#helper-32330721e3724d05).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-notoriety"></a>

[Українська](UO-Commands-23#entry-api-uo-notoriety) · [Русский](RU-UO-Commands-24#entry-api-uo-notoriety) · [English](EN-UO-Commands-18#entry-api-uo-notoriety) · [Deutsch](DE-UO-Commands-19#entry-api-uo-notoriety) · [Français](FR-UO-Commands-20#entry-api-uo-notoriety) · [Italiano](IT-UO-Commands-19#entry-api-uo-notoriety) · [Español](ES-UO-Commands-19#entry-api-uo-notoriety) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-notoriety) · [日本語](JA-UO-Commands-21#entry-api-uo-notoriety) · [한국어](KO-UO-Commands-20#entry-api-uo-notoriety)

<a name="entry-api-uo-notoriety-uonotoriety"></a>
## UO.Notoriety

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-notoriety-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Notoriety();
```

Читає репутацію персонажа з моделі клієнта.

<a name="entry-api-uo-notoriety-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-notoriety-повернене-значення"></a>
### Повернене значення

int — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7= invulnerable. Це код стану, а не hue, karma чи fame. Невідомий mobile дає 0.

<a name="entry-api-uo-notoriety-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-notoriety-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-notoriety-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(result));
```

<a name="entry-api-uo-notoriety-1-вивести-поточне-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести поточне значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів відноситься до self. Репутація персонажа зберігається у value.
- Convert.ToString перетворює число для виведення і не змінює значення результату.

```csharp
var value = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(value));
```

<a name="entry-api-uo-notoriety-2-використовувати-значення-у-прикладній-перевірці--функція-сценарію"></a>
#### 2. Використовувати значення у прикладній перевірці – функція сценарію

**Параметри та порядок виконання:**

- Значення читається одного разу без аргументів. Репутацію персонажа використовується у наведеному розрахунку або умові.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Notoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-notoriety-3-спостерігати-зміну-за-одну-секунду--клас-сценарію"></a>
#### 3. Спостерігати зміну за одну секунду – клас сценарію

**Параметри та порядок виконання:**

- Обидва дзвінки без аргументу читають своє поточне значення. UO.Wait(1000) дає паузу в мілісекундах між знімками.
- Порівнюється зміна: репутація персонажа. Приклад нічого не змінює у світі і не чекає нескінченно. Події всередині цієї секунди можуть бути пропущені.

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
        var before = UO.Notoriety();
        await Delay(1000);
        var after = UO.Notoriety();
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
<a name="entry-api-uo-notoriety-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-notoriety-uonotoriety--uonotoriety"></a>
#### `UO.Notoriety()` — `UO.Notoriety()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`](Runtime-Helpers-3#helper-3f96de6c201325eb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpbutton"></a>

[Українська](UO-Commands-23#entry-api-uo-numgumpbutton) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpbutton) · [English](EN-UO-Commands-18#entry-api-uo-numgumpbutton) · [Deutsch](DE-UO-Commands-19#entry-api-uo-numgumpbutton) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpbutton) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpbutton) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpbutton) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-numgumpbutton) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpbutton) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpbutton)

<a name="entry-api-uo-numgumpbutton-uonumgumpbutton"></a>
## UO.NumGumpButton

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-numgumpbutton-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.NumGumpButton(object? gumpIndex, object? value);
```

Активує існуючу кнопку серверного гампа по строгому індексу вікна та точному ButtonID.

<a name="entry-api-uo-numgumpbutton-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.
- `value` — int — ButtonID із опису звичайної кнопки. Чи не номер рядка, не graphic кнопки, не GumpID.

<a name="entry-api-uo-numgumpbutton-повернене-значення"></a>
### Повернене значення

int (bool) — 1, якщо вікно та кнопка знайдені та локальна дія виконана; 0, якщо немає вікна/кнопки. Зміна сторінки теж повертає 1. Це не є підтвердженням обробки сервером.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-numgumpbutton-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Кнопка SwitchPage перемикає сторінку локально. Кнопка Activate викликає відповідь гампа; вікно зазвичай закривається. На відміну від SendGumpSelect, ця команда вимагає існуючого ButtonID у дереві контролів.

<a name="entry-api-uo-numgumpbutton-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-numgumpbutton-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.NumGumpButton(0, 77);
UO.Print("NumGumpButton: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpbutton-1-натиснути-відому-кнопку---прямий-скрипт"></a>
#### 1. Натиснути відому кнопку - прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна, 77 - приклад ButtonID з інспектора. Для вашої форми потрібен її реальний ID.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpbutton-2-спочатку-перевірити-тип-вікна--функція-сценарію"></a>
#### 2. Спочатку перевірити тип вікна – функція сценарію

**Параметри та порядок виконання:**

- 0x12345678 - очікуваний GumpID, 100 - ButtonID. Ці два числа відносяться до різних просторів ID.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpbutton-3-змінити-прапорець-перед-кнопкою--клас-сценарію"></a>
#### 3. Змінити прапорець перед кнопкою – клас сценарію

**Параметри та порядок виконання:**

- 33 — ID прапорець, 1 — увімкнути, 100 — ID кнопки. Стан прапорця потрапить у відповідь лише кнопці Activate.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpbutton-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-numgumpbutton-uonumgumpbuttongumpindex-value--uonumgumpbuttonanyany"></a>
#### `UO.NumGumpButton(gumpIndex, value)` — `UO.NumGumpButton(Any,Any)`

**Параметри:** `gumpIndex` (Any), `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-3eee58472c3d56a3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](Runtime-Helpers-B#helper-b514c45414447071): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpcheckbox"></a>

[Українська](UO-Commands-23#entry-api-uo-numgumpcheckbox) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpcheckbox) · [English](EN-UO-Commands-18#entry-api-uo-numgumpcheckbox) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumpcheckbox) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpcheckbox) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpcheckbox) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpcheckbox) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumpcheckbox) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpcheckbox) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpcheckbox)

<a name="entry-api-uo-numgumpcheckbox-uonumgumpcheckbox"></a>
## UO.NumGumpCheckBox

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-numgumpcheckbox-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.NumGumpCheckBox(object? gumpIndex, object? cbid, object? value);
```

Встановлює стан прапорця у серверному гампі за індексом.

<a name="entry-api-uo-numgumpcheckbox-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.
- `cbid` - int - точний ID елемент з опису гампа. Це порядковий номер елемента; відсутній ID не замінюється індексом.
- `value` — int — 1 увімкнути/вибрати, 0 вимкнути. Також розпізнаються числові ненульові значення, true та checked. Рекомендуються 0 та 1.

<a name="entry-api-uo-numgumpcheckbox-повернене-значення"></a>
### Повернене значення

int (bool) - 1, якщо потрібний елемент знайдено і його підсумкове значення відповідає заданому; 0 при недійсному індексі, відсутності ID/типу елемента або якщо поле не набуло точного значення. Повторная установка уже заданного значения также успешна.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-numgumpcheckbox-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Змінює локальний стан. Поля та зазначені перемикачі відправляються з наступною відповіддю кнопки.
- Вибір радіокнопки знімає вибір сусідньої радіокнопки тієї ж групи; Звичайні прапорці незалежні.

<a name="entry-api-uo-numgumpcheckbox-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-numgumpcheckbox-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.NumGumpCheckBox(0, 33, 1);
UO.Print("NumGumpCheckBox: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpcheckbox-1-встановити-значення-та-перевірити-результат--прямий-скрипт"></a>
#### 1. Встановити значення та перевірити результат – прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна; 33 - точний CBID; 1 - нове значення. Замініть 33 ID зі свого гампа.

```csharp
var ok = UO.NumGumpCheckBox(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpcheckbox-2-очистити-значення--функція-сценарію"></a>
#### 2. Очистити значення – функція сценарію

**Параметри та порядок виконання:**

- 0 очищає поле або знімає позначку. Повертається успіх зміни, а чи не нове значення поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpCheckBox(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumpcheckbox-3-заповнити-перед-відповіддю--клас-сценарію"></a>
#### 3. Заповнити перед відповіддю – клас сценарію

**Параметри та порядок виконання:**

- 100 - приклад серверного ButtonID підтвердження; його потрібно замінити ID вашого вікна. 0 в SendGumpSelect(0,100) - індекс вікна.
- Відповідь може закрити гамп та змінити індекси. sent означає локальне надсилання, не підтверджений сервером результат операції.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpcheckbox-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-numgumpcheckbox-uonumgumpcheckboxgumpindex-cbid-value--uonumgumpcheckboxanyanyany"></a>
#### `UO.NumGumpCheckBox(gumpIndex, cbid, value)` — `UO.NumGumpCheckBox(Any,Any,Any)`

**Параметри:** `gumpIndex` (Any), `cbid` (Any), `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7784e001c8ba1ba0).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


